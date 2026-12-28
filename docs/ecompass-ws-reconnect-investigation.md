> Moved from `morticia-project/handoffs/` on 2026-12-27. Paths below may refer to that repo.

# Handoff: eCompass recurring Signal K WebSocket reconnect

**Date:** 2026-10-22 · **Repo for the work:** `Morticia-eCompass` · **Firmware state:**
v1.6.2, live on the boat (OTA-flashed, confirmed healthy) · **Deferred to:** a bench session
once both HALPI2 and the eCompass ESP32 are off the boat together (owner estimate: a few
weeks out), with a second WiFi router available to isolate AP-vs-device variables.

> **Scope note (2026-10-23):** this handoff covers only the recurring 1-2 min
> `errno 2/9` reconnects (the `DISCONNECTED`/`ERROR` path, self-healing). A *separate*
> bug, where the eCompass never reconnected after a signalk-server restart, was found
> and fixed in v1.6.3: the 2.34 server sends a close frame, SensESP didn't handle
> `WEBSOCKET_EVENT_CLOSED`. See `TODO.md` and SignalK/SensESP#937. v1.6.3 does not
> change the behaviour described below.

## Where things stand

The eCompass's Signal K WebSocket connection to `signalk-server` disconnects and
reconnects every 1-2 minutes on average (not perfectly periodic). Each occurrence is clean
and self-healing — ~150-300 ms to reconnect, re-subscribe, and resume sending — not a device
reboot, not a WiFi-level association drop, and not currently believed to cause real data
loss beyond that window. Signature in the device's own log (`/api/log` on the ESP32's web
UI, ~2 s retention — see "Diagnostic in place" below for why that matters):

```
E (...) transport_ws: Error transport_poll_write(0)
E (...) websocket_client: esp_transport_write() returned 0, transport_error=ESP_OK, tls_error_code=0, tls_flags=0, errno=2
W (...) signalk_ws_client.cpp: Websocket client error.
E (...) websocket_client: esp_transport_poll_read() returned -1, transport_error=ESP_OK, tls_error_code=0, tls_flags=0, errno=9
W (...) signalk_ws_client.cpp: Websocket client error.
I (...) signalk_ws_client.cpp: Initiating websocket connection with server...
I (...) signalk_ws_client.cpp: Subscribing to Signal K listeners...
```

### Ruled out, with direct evidence

- **Not the GL-X750 AP hanging/rebooting.** The owner's own remote session (SSH/RealVNC)
  over the same AP stayed solid throughout every capture window. Separately: WiFi-level
  disconnect/reconnect (`ARDUINO_EVENT_WIFI_STA_DISCONNECTED`/`_CONNECTED`) **never
  appears in the log** around any of these events — the station stays associated the whole
  time. Only the application-level TCP/WS socket to `signalk-server:3000` dies.
- **Not `signalk-server` or the host.** Converted the ESP32's uptime timestamps to
  wall-clock and checked `journalctl -u marine-signalk-server-container` for the same
  windows on HALPI2 — nothing logged server-side at any of those times.
- **Not Bluetooth/WiFi coexistence.** This firmware never touches BT.
- **Not a race condition in `esp_websocket_client`.** The write-poll-fail → read-poll-fail
  gap is **13-15 ms on every single captured occurrence** (13 so far) — too consistent to
  be contention between concurrent accesses (that would jitter). Reads as the client's own
  fixed poll cadence discovering an already-dead socket twice in a row, not two things
  colliding.
- **Not a stale library version.** Bumped `esp_websocket_client` 1.3.0 → 1.7.0 in v1.6.0
  (matching what `SignalK/SensESP` 3.6.0 itself verified) specifically because 1.6.0/1.6.1
  fixed several race/use-after-free/stale-state bugs in that component. Confirmed the
  1.7.0 `CHANGELOG.md` is genuinely what's installed in `.pio/libdeps`. Zero change in
  recurrence rate after the bump — this wasn't the fix.
- **Not WiFi modem sleep.** v1.6.0 disabled it (`WiFi.setSleep(false)` on every STA
  connect). v1.6.2 added a diagnostic that logs the *live* sleep state at the exact moment
  of every disconnect: **`wifi_sleep=0` (`WIFI_PS_NONE`) on all 7 events captured after
  this landed.** It's genuinely disabled and staying disabled. Not the cause.
- **Not heap/memory pressure.** The same v1.6.2 diagnostic logs free heap at each
  disconnect: consistently 90-101 KB free, stable min-free watermark (~77 KB), no dip, no
  trend toward exhaustion.
- **RSSI stable.** -32 dBm (strong) at every logged event — no gross signal degradation
  visible at the moment of failure. Can't rule out a sub-second interference burst this
  way, though.

### Still open

Two live hypotheses, not yet distinguished:

1. **TCP retransmit timeout from transient RF packet loss.** 802.11 association doesn't
   require continuous traffic, so a burst of lost packets could exhaust this one
   connection's retransmit budget and get locally aborted by lwIP without ever touching the
   WiFi-level association.
2. **WiFi/lwIP task starvation.** If the networking task gets starved by the orientation
   fusion loop's real-time math for long enough, the TCP stack's own timers could give up
   on an otherwise-fine link.

**One concrete lead:** gaps between disconnect events aren't random. Across the two
post-v1.6.0 capture windows, three gaps measured **78.7 s, 78.9 s, and 79.0 s** — too
consistent across separate occurrences to be coincidence. Something on a roughly 79-second
cadence is implicated, though it hasn't been identified yet (candidates: a periodic task in
this firmware's own housekeeping, something in SensESP's internals, or the GL-X750's own
client-table/ARP housekeeping cycle — not checked). The other gaps (17.3-17.4 s, appearing
twice; 95.8 s; 112.9 s) don't cleanly resolve into multiples of that ~79 s base, so there may
be more than one periodic contributor, or this is a smaller sample than it looks.

### Diagnostic in place (v1.6.2, live now)

`src/main.cpp` subscribes to `SKWSClient`'s own `ValueProducer<SKWSConnectionState>` (via
the public `sensesp_app->get_ws_client()` accessor — no library patch needed) and logs
free heap, min-free heap, RSSI, and WiFi sleep state on every transition to
`kSKWSDisconnected`. This is already flashed and will keep collecting data for free. The
ESP32's own `/api/log` endpoint only retains ~2 s of history (`LogBuffer` default
`max_lines=100, max_age_ms=2000` in `SensESP/src/sensesp/system/log_buffer.h`), so catching
an occurrence requires either watching the WebUI live when it happens, or polling
`/api/log?since=<cursor>` every ~1 s with the cursor chained forward (not reset to 0 each
call, which races the 2 s eviction) — see the polling loop used during this investigation,
reproducible from this handoff's log excerpts.

## Bench session tasks (once HALPI2 + eCompass are both off the boat)

1. **Swap the AP.** Connect the eCompass to a different WiFi router (not the GL-X750) with
   HALPI2 also reachable from it. If the disconnect pattern disappears or changes
   character, that points at something AP-specific (even though the GL-X750-hang theory
   was ruled out above, a different AP-specific mechanism — e.g. its own power-save/
   beacon timing, or 2.4 GHz channel congestion in that specific environment — hasn't been).
   If it persists identically, that's strong evidence for (1) or (2) above, or an
   environment-independent firmware/library bug.
2. **Chase the ~79 s interval.** On the bench, with serial console access (full log
   history, not the 2 s HTTP ring buffer), capture a longer window and check whether the
   ~79 s spacing holds up with more samples. If it does, correlate against:
   - SensESP's own internal timers (NTP re-sync interval if enabled, OTA/ArduinoOTA polling,
     any `enable_*_sensor()` default publish interval)
   - the AP's own DHCP lease renewal / ARP housekeeping cadence (check GL-X750 logs, or
     just try a lease time change)
   - a packet capture (`tcpdump`/Wireshark on a bridged interface, or the AP's own capture
     if it supports one) spanning several of these intervals, looking for what's actually
     happening on the wire in the ~13-15 ms window right before the write-poll failure
3. **Distinguish retransmit-timeout vs task-starvation directly.** With serial console
   access, add (temporarily, bench-only) a FreeRTOS task-runtime/high-water-mark dump
   (`uxTaskGetStackHighWaterMark`, or enable `CONFIG_FREERTOS_USE_TRACE_FACILITY` +
   `uxTaskGetSystemState`) logged alongside the existing heap/RSSI diagnostic. If the
   networking-related tasks (`wifi`, `websocket_task`, `loopTask`) show starvation (long
   gaps since last scheduled) right before a disconnect, that confirms (2). If they look
   normally scheduled, that points back to (1) — genuine RF-level loss — and a packet
   capture becomes the next step instead.
4. **If isolated to this one AP/environment:** consider this closed as an accepted,
   low-severity residual (clean ~150-300 ms self-recovery, no reboot, no sustained data
   loss) and remove or simplify the v1.6.2 diagnostic once satisfied. If reproduced
   independent of AP: escalate — check for an upstream `esp_websocket_client`/SensESP issue
   matching this signature (1.8.0, newer than what's pinned here, has further fixes not yet
   evaluated against this symptom) before writing a custom workaround.

## Acceptance

A root cause identified and either fixed or explicitly accepted as environmental, with the
~79 s interval either explained or shown to be coincidental with a larger sample.
