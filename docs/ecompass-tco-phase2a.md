> Moved from `morticia-project/handoffs/` on 2026-12-27. Paths below may refer to that repo.

# Handoff: eCompass TCO — Phase 2a flashed, rolled back, root cause found

**Date:** 2026-09-04 (post-mortem; supersedes the pre-flash and flash-attempt revisions —
see git history for those)
**State:** device is on the **Phase 2a lifetime-fix build** (`Morticia-eCompass` `f365077`,
md5 `4d3b85530086d19fdce57739d24fd6c8`), flashed and verified 2026-09-04 ~21:05 UTC — see §5.
Jeff is away from the boat until 2026-09-09; all work is remote via `halos`.
**Rollback if needed:** `~/firmware-archive/firmware-v1.5.0-20260902-rollback.bin`
(md5 `eb2aecdff55f99fa51ac4c9bd2bede29`, re-verified 09-04). Do **not** flash
`firmware-phase2a-20260904-lifetimebug.bin` — that is the archived broken build, kept only
because it is the binary the §3 baseline window covers.

---

## TL;DR of the post-mortem

Three symptoms were reported after the flash. **Only one is a real bug.**

| symptom | verdict |
|---|---|
| `magfieldvectortc.{x,y,z}` never published | **REAL BUG, now fixed.** C++ object-lifetime error in `main.cpp`. Root cause confirmed in SensESP source. Fix in `f365077`. |
| `headingMagneticTC` jittered ~24° / 15 s | **NOT A BUG.** Expected, and quantitatively consistent with the offline prediction. Phase 2a bypasses the Kalman filter and so publishes raw single-sample magnetometer noise. Badly under-communicated when Phase 2a was proposed. |
| `magfieldvector.{x,y,z}` "got noisy" (collateral damage) | **FALSE ALARM.** No regression — see the baseline data in §3. |

The rollback was still the right call: two of four promised paths were not behaving as
specified, and protecting the multi-day baseline under uncertainty was correct. The
verification method (raw Signal K delta stream via `ws` subscription rather than the REST
cache) was also right and should be reused.

---

## 1. REAL BUG — `magfieldvectortc.*` never publishes

**Root cause, confirmed in SensESP source (not a hypothesis).**

`RepeatSensor`'s constructor registers with the event loop capturing a **raw** `this`:
```cpp
repeat_event_ = event_loop()->onRepeat(interval_ms, [this]() { this->emit(...); });
```
and its destructor **unregisters** it:
```cpp
virtual ~RepeatSensor() { repeat_event_->remove(event_loop()); }
```
`ValueProducer::connect_to(std::shared_ptr<VConsumer>)` keeps a strong reference to the
**consumer** only — its own comment says "the observer lambda owns the shared_ptr". *Nothing*
holds a strong reference to the **producer**.

Phase 2a created the three TC vector sensors inside a `for` loop:
```cpp
for (const auto& ax : kTcAxes) {
  auto sensor = std::make_shared<RepeatSensor<float>>(...);   // loop-scoped!
  ...
  sensor->connect_to(std::make_shared<SKOutput<float>>(ax.path, kConfigPathNone, meta));
}   // <-- refcount hits 0 here; destructor removes the repeat event
```
Each sensor is destroyed at the end of its own iteration, before it ever ticks. That fully
explains "never appeared on the wire", and explains why `headingMagneticTC` *did* publish —
its `shared_ptr` is a plain `setup()`-scope local, like the pre-existing `magfieldvector_*`
publishers.

**Fix (applied — `Morticia-eCompass` `f365077`):** the three sensors are pushed into a
function-scope `static std::vector<std::shared_ptr<RepeatSensor<float>>>`. `static` rather
than a plain `setup()` local so the block stays correct if the tail loop below is ever
restructured.

**Why the existing `magfieldvector_x/y/z` are safe — resolved.** `setup()` never returns.
It ends in `while (true) { loop(); }`, commented "Prevent shared_ptr garbage collection",
so every `setup()`-scope local lives for the life of the process. Nothing in this file is
relying on freed-but-not-yet-reused heap, and the vector treatment is **not** needed for the
other `RepeatSensor`s. Only the loop-scoped block was broken: a range-`for` body's scope
ends each iteration regardless of whether the enclosing function ever returns. This also
explains the asymmetry — `heading_tc` is a `setup()`-scope local, which is why
`headingMagneticTC` published while the three vector paths did not.

Both halves of the root cause were re-verified against the pinned SensESP source:
`RepeatSensor::~RepeatSensor()` calls `repeat_event_->remove(event_loop())`, and
`ValueProducer::connect_to()` captures the consumer by value but the producer as raw
`this`.

---

## 2. NOT A BUG — the `headingMagneticTC` jitter was predicted

Live values (InfluxDB, 17:03–17:14 UTC 09-04, boat at the dock, n=497): range
179.8–209.2°, mean 195.7°, no NaNs, alternating roughly 188° / 197° sample to sample.

That is **~8° standard deviation — exactly what the offline analysis predicted.** The
2026-09-02 motoring-COG validation gave this same computation 8.1° sd vs the fluxgate, with
4–7° of scatter *within* each heading octant. A ±2σ spread of an 8° sd signal is ~32°, so
"24° over 15 s" is the same number expressed as a range.

**Why:** each axis of `Bc` is a *single raw magnetometer sample*, not an average — that is
precisely what `magnoise` measures (floor ≈ 1.3 µT of per-sample magnitude error, higher
when ambient AC noise is up). Per-axis σ ≈ 0.9 µT against a ~13–16 µT horizontal field gives
several degrees of heading noise. The fusion's normal `headingMagnetic` is Kalman-filtered
and gyro-stabilised, which is exactly what removes this. Phase 2a deliberately bypasses the
fusion and therefore cannot benefit from it.

Comparing raw `headingMagneticTC` against Kalman-filtered `headingMagnetic` and concluding
the former is broken is apples-to-oranges. Both were behaving correctly.

**This was under-communicated when Phase 2a was proposed.** The proposal said the TC heading
"will be noisier than the fused one" and left it at that. It should have said: *expect
roughly ±15–25° of visible sample-to-sample jitter at the dock; it is unusable as a live
heading and only meaningful when averaged.* That framing would have made the flash read as a
success rather than a failure. The 8.5°-vs-16.0° improvement figure is a **statistical**
result over thousands of samples, not something visible on a live display.

**What Phase 2a can and cannot do.** It *can* validate the TCO model and feed deviation-table
work — both are averaging operations. It *cannot* serve as a usable live heading; that always
required Phase 2b (correction inside the fusion, so the Kalman sees it).

If a usable live TC heading is wanted before Phase 2b, add smoothing to `heading_tc` — but
note that smoothing an angle requires circular handling (`atan2` of smoothed sin/cos), not a
scalar low-pass, because of the 0/360 wrap.

---

## 3. FALSE ALARM — `magfieldvector.*` was not corrupted

3-hourly standard deviation of `orientation.calibration.magfieldvector.x` (µT) from the
running baseline. Phase 2a was live 17:03–17:14 UTC on 09-04:

```
09-03T00:00  12.53   <- unrelated spike, see loose end below
09-03T03:00   1.98      09-04T00:00   0.92
09-03T06:00   0.91      09-04T03:00   0.89
09-03T09:00   0.98      09-04T06:00   0.89
09-03T12:00   0.91      09-04T09:00   0.90
09-03T15:00   2.10      09-04T12:00   0.91
09-03T18:00   1.32      09-04T15:00   0.88  <- window containing the Phase 2a run
09-03T21:00   1.19      09-04T17:30   0.94
```

Flat at ~0.9 µT throughout 09-04, including the Phase 2a window. **No regression.** A σ of
0.9 µT produces a peak-to-peak range of ~3–4 µT across 15 samples — precisely the
"2.6–4.9 µT swings over 15 s" that was flagged. Range and standard deviation were being
compared against different intuitions, and the comparison baseline (`headingMagnetic`) was
Kalman-filtered.

The observation that the jitter persisted after rollback was correct and was the right
instinct; it just needed this baseline comparison to close out. It is neither a transient
nor an ambient event — it is this sensor's ordinary per-sample noise.

**Also disposed of:** the "`GetMagneticBcX/Y/Z()` call rate" hypothesis. Those getters and
`GetTemperatureC()` are plain struct reads (`return sfg_->Mag.fBc[CHX];`,
`return sfg_->Temp.temperatureC;`) — no I2C, no locking, negligible cost. Call rate is not
the issue and does not need investigating.

**Loose end (unrelated to Phase 2a):** the 12.53 µT σ at 09-03T00:00 UTC is a genuine
anomaly. 09-02 evening was the sail, so it may simply be real motion — worth confirming.

---

## 4. Explained, so nobody re-chases them

- **`headingMagneticTC` stored at ~0.83 Hz** despite a 10 Hz `RepeatSensor`: this is the
  `signalk-to-influxdb2` plugin's `"resolution": 1000` (ms) throttle, not a firmware issue.
  Use the raw delta stream to see true publish rates.
- **Odd metadata** (`"AC equipment common qualities"`): a Signal K server-side default for an
  unrecognised custom path. Cosmetic; the firmware sends correct metadata.
- **Rollback works.** `firmware-v1.5.0-20260902-rollback.bin`
  (md5 `eb2aecdff55f99fa51ac4c9bd2bede29`) flashed cleanly. The archive-before-build
  discipline paid for itself.
- **Build is reproducible** — a from-scratch rebuild produced a byte-identical binary, so
  this was never a stale-artifact problem and `scripts/apply_patches.py` did its job.

---

## 5. Recommended next steps

1. ~~Fix the lifetime bug (§1).~~ **Done** — `Morticia-eCompass` `f365077`, built clean on
   `halos` (flash 91.7%, RAM 16.9%), binary archived as
   `~/firmware-archive/firmware-phase2a-20260904-lifetimefix.bin`
   (md5 `4d3b85530086d19fdce57739d24fd6c8`). The §1 caveat is resolved, not deferred.
2. ~~Decide what Phase 2a is for before re-flashing.~~ **Decided 2026-09-04 (Jeff):**
   Phase 2a exists to **validate the TCO model and build the deviation table**. Both are
   averaging operations, so the `headingMagneticTC` sample-to-sample jitter is expected and
   in scope — **do not "fix" it**, and do not add circular smoothing on its account. A
   usable live heading is explicitly *not* a Phase 2a goal; that is Phase 2b.
3. ~~Re-flash and verify.~~ **Done 2026-09-04 ~21:05 UTC.** OTA clean, device back in ~25 s,
   NVS coefficients survived (`/api/magtco/config` → 200 with the expected alphas,
   `feeds_fusion:false`). Verified on the raw `ws` delta stream over 60 s:
   - All six vector paths publishing. `magfieldvectortc.{x,y,z}` at 1 Hz, matching
     `magfieldvector.{x,y,z}` exactly; `headingMagneticTC` at ~10 Hz. The §1 bug is gone.
   - **Correction verified numerically, not just present.** Over 54 samples at 28.80 °C
     (T−T_ref = +5.80), mean `tc − raw` vs the predicted −α·(T−T_ref):
     x 2.880/2.807, y 3.273/3.231, z 1.487/1.433 µT — residuals 0.04–0.07 µT, inside the
     noise on a 54-sample mean. Note a *single-shot* REST comparison shows ~1 µT residuals
     purely because the two reads land on different 1 Hz ticks; average before judging.
   - **No regression.** 3-hourly σ of `magfieldvector.x` post-flash: 0.908 and 0.863 µT,
     flat against the 0.877–0.907 pre-flash baseline through 09-04.
     `navigation.headingMagnetic` unchanged at `$source` `derived-data`.
4. **Then let it run** through a warm day and test the actual hypothesis: on **5-minute
   averages**, TC heading should hold steady against the fluxgate while the old eCompass path
   drifts with temperature. Averaged, not instantaneous.
5. **Phase 2b** at the boat (09-09+); flash headroom is 91.6%, watch it.

---

## 6. Unchanged findings (unaffected by the failed flash)

**Read the "Corrections to earlier revisions" section of
`Morticia-eCompass/analysis/calibration/magnoise_diagnostic_summary_20260901.md` first.**
Several confidently-stated claims in this investigation were later retracted; do not rebuild
on them.

- **The finding:** FXOS8700 zero-flux offset drifts **0.76 µT/°C** toward bow/port/up,
  linearly and reversibly. Datasheet TCO_MAG is ±0.8 µT/°C typ — **the part is in spec**,
  just unsuitable for a precision compass across a 17 °C swing. At 40 °C the eCompass was
  100° off while the fluxgate held ±1°.
- **Undecided — walk vs. relaxation.** At 1.31 days, linear (+3.93 µT/day) and exponential
  (τ 3.8 d) fit equally well. Needs ~a week of clean unattended dock data. A relaxation
  settles (compensation suffices); a walk does not (forces a sensor swap — MMC5983MA/MMC5603
  or RM3100). **The baseline has been running since 09-03 — leave it alone.**
- **Undecided — which compass to trust.** Against motoring GPS COG the TCO-corrected
  eCompass beat the fluxgate (~11° vs ~26° sector spread), but that is one dataset, thin
  sectors, and unmeasured current. **Do not move the live `navigation.headingMagnetic`
  source on this evidence.** The fluxgate has never been swung and is the larger error
  source.
- **Settled:** onboard auto-calibration cannot run on this boat (at 71° dip the field stays
  5–35° off the sensor's +z, so ~25 of 392 direction bins are ever visited against a
  110/330 requirement) — therefore **nothing onboard tracks the hard-iron walk**. `magfit`
  is not a quality signal (float32 aging stalls at 8.0). Load-step test negative.
  Accelerometer clean (0.002 °/°C).
- **Frames — check the determinant.** Published frame is `(starboard, astern, down)`,
  derived from the measured dock field, not the silkscreen. Board is component-side up with
  J3 toward the bow → marked **+X = bow, +Y = port, +Z = up**, so
  `(x,y,z)_published = (−Y, −X, −Z)_marked`. Before asserting any frame mapping, take the
  determinant: **+1 is a proper rotation, −1 is a reflection and therefore wrong.** This was
  gotten wrong twice in this investigation.
- **Phase 2b sketch:** move the correction into `processMagData()` in
  `fusion/sensor_fusion.c` so the Kalman sees corrected data. Needs new `struct MagSensor`
  fields (raw copy + coefficients) with **explicit initialisation** (garbage
  `iThermalEnabled` at boot would silently corrupt heading), plus class accessors — four new
  library patches. Add them to `scripts/apply_patches.py`, never by hand. Temperature is at
  `sfg->Temp.temperatureC` (`MagSensor` has none). Note `fInvertMagCal` runs immediately
  before `iUpdateMagBuffer`, so correcting `fBc` there also changes what the calibration
  buffer sees.

## 7. Tools

- `~/bin/fluxq "<flux>"` on `halos`. InfluxDB is localhost-only — the MCP InfluxDB connector
  over Tailscale will **not** reach it. CSV column order varies (`_value,_time` vs
  `_time,_value`) — parse by header, never by position.
- Flash (only `halos` can reach the device):
  `~/.platformio/packages/framework-arduinoespressif32/tools/espota.py -i 192.168.8.214 -f <bin> -a morticia`
- Build: `~/.platformio/penv/bin/pio run -e shesp32_ota` in
  `/home/pi/GitHub/Morticia-eCompass`. **`pio run` overwrites the build artifact — archive
  before building.** Rollback binaries: `~/firmware-archive/` on `halos`,
  `~/Documents/morticia-firmware-archive/` on the Mac.
- Runtime TCO config (Phase 2a only): `GET/POST http://192.168.8.214/api/magtco/config`,
  `{"alpha_x":-0.484,"alpha_y":-0.557,"alpha_z":-0.247,"tref_c":23.0,"enabled":true}`.
  `{"enabled":false}` zeroes the correction — the A/B test without a reflash.
- `analysis/calibration/magvector_vs_temp.py` — per-axis dB/dT from live InfluxDB.
- `analysis/calibration/swing_calibration_prototype.py` — read the docstring; it records why
  the swing fit adds nothing on top of TCO.
- `scripts/apply_patches.py` — idempotent library patching, PlatformIO pre-hook.
- GPS COG/SOG freeze bug affects ~13.5% of rows — filter before using COG.
- `docs/snapshots/device-config-20260904.json` — live config before any change. Its README
  wrongly claims the −0.17 deg/C thermal setting was undocumented; it is documented in
  `src/main.cpp` and traces to ADR-013. Fix when convenient.
