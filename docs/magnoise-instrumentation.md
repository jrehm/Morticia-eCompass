> Moved from `morticia-project/handoffs/` on 2026-12-27. Paths below may refer to that repo.

# Handoff: eCompass magnoise instrumentation

**Date:** 2026-09-01, updated 2026-09-03 · **Repo for the work:** `Morticia-eCompass` ·
**Context doc:** `Morticia-eCompass/analysis/calibration/magnoise_diagnostic_summary_20260901.md`
(read it first; this handoff assumes it).

> **2026-09-03 update — the DC drift is solved (as a diagnosis).** Firmware v1.5.0 shipped
> the `Bc[x,y,z]` vector, and a full diurnal cycle measured the drift directly: **0.73 µT/°C**
> along a fixed diagonal direction in the chip frame, linear and reversible. The NXP
> datasheet specs TCO_MAG at **±0.8 µT/°C typical**, so the FXOS8700 is *in spec* — the part
> is unsuitable for a precision compass over a 17 °C swing, rather than broken. Earlier
> single-chip-axis and "steepening above 35 °C" claims are retracted (details in the
> summary's "Corrections" section). Remaining work is tracked in GitHub issues #15
> and #28: a clean unattended multi-day dock baseline decides
> between two-point temperature compensation in firmware and a sensor swap
> (MMC5983MA / RM3100). Task 1 below (per-axis σ + raw burst) is still the open item for the
> **AC** noise, which remains the minor problem.
>
> **Vector shipped 2026-09-02 (v1.5.0), OTA-flashed and confirmed live** at
> `orientation.calibration.magfieldvector.{x,y,z}` (uT, sensor/boat-frame axes). Required a
> local patch to `OrientationSensorFusion-ESP` (`GetMagneticBcX/Y/Z()` exposing
> `sfg_->Mag.fBc[]`, previously private) — see `Morticia-eCompass/README.md` "Local Library
> Patches". Task 1's per-axis σ and the raw burst API are still open.

## Where things stand

`orientation.calibration.magnoise` = `(|Bc| − B)² / (4B²)` from one raw FXOS8700 register
read per 40 Hz fusion cycle, snapshotted every 4 s. Dock-week data shows an intermittent
**AC-like field of ~4–8 µT amplitude** at the sensor (sample histogram peaks near the
amplitude, not at zero; consecutive samples uncorrelated), on a schedule that follows
nothing onboard. Onboard causes are ruled out with data. Leading hypothesis is off-boat AC
(neighbor loads / dock wiring). The 4-s scalar can't tell us direction or frequency, so the
next step is to build the instrument, not to mine InfluxDB further.

## Task 1 — direction + frequency instrument (firmware, small)

In `src/main.cpp`, alongside the existing `orientation.calibration.*` reporters:

1. Every fusion cycle, grab the calibrated field vector `sfg->Mag.fBc[3]` (already computed
   by `applyMagCal`; check the exact accessor exposed by `SignalK-Orientation` /
   `OrientationSensorFusion-ESP` — there is a `GetMagneticFieldMagnitude()`; a vector getter
   may need adding to `sensor_fusion_class.cc`).
2. Keep a rolling 1-s window (40 samples) and publish at 1 Hz:
   `orientation.calibration.magnoise.sd.{x,y,z}` (µT) — per-axis std-dev of `Bc`.
   The axis carrying the variance is the direction of the AC field → source bearing
   (vertical vs horizontal, fore-aft vs athwartships) relative to the sensor mounting.
3. On-demand raw burst: add an HTTP handler on the existing port-80 API
   (`/api/magburst`?) that returns ~2 s of raw magnetometer samples at the FXOS8700's
   200 Hz hybrid ODR as CSV (x,y,z counts, 0.1 µT/LSB). Read the mag registers directly in
   a tight loop for the burst rather than through the fusion loop, then hand back to normal
   operation. A 60 Hz component shows up unambiguously at 200 Hz; a switcher looks like
   broadband.
4. Add the new paths to the Signal K → InfluxDB pipeline (they'll flow through the blanket
   plugin automatically; confirm with a `$source` check).

Acceptance: one elevated hour (check the 4-s series for at-floor fraction < 20 %) gives a
dominant axis and a spectrum peak. Compare against sensor mounting geometry, shore-power
pedestal, cord run (currently draped on the outside stbd cabin side, ~0.8–1 m), and the
adjacent slip.

## Task 2 — mitigation (firmware, one-line-ish)

`kLoopsPerMagRead = 1` in `sensor_fusion_class.h` and the FXOS8700 mag driver adds one
sample per `ReadSensors()`. Read the magnetometer at the 200 Hz ODR and average 5 samples per
40 Hz fusion cycle (the driver's `addToFifo` + the FIFO-average path in
`conditionSensorReadings` already support this; `MAG_FIFO_SIZE` governs the buffer).
Attenuates 60 Hz ~4× (1.5 cycles per 25 ms window). Do this *after* Task 1 has captured at
least one elevated period, so the mitigation doesn't hide the evidence.

## Task 3 — upstream bug report (no firmware change needed)

`OrientationSensorFusion-ESP/src/fusion/magnetic.c` ~L476:
`fFitErrorpc += 1.0F / (FUSION_HZ * FITERRORAGINGSECS)` = 2.9e-7 per cycle. In float32 this
rounds to 2.4e-7 (×0.82) below 4.0, 4.8e-7 (×1.65) in 4–8, and **0** at ≥ 8.0 — observed
exactly in `magfit`, which now sits at 8.000 permanently. Suggested fix: accumulate age in a
separate counter (or use double), apply as `fFitErrorpc = fStoredFit + age`.

## Verification habits (from the analysis)

- Query helper on HALPI2: `~/bin/fluxq "<flux>"` (token read from the
  `signalk-to-influxdb2` plugin config; InfluxDB is bound to localhost, so the MCP
  InfluxDB connector over Tailscale won't reach it).
- The two numbers that summarize a window: fraction of samples at the floor (0.000183) and
  the histogram mode of `2·B·√magnoise` (µT). Quiet ≈ 73 % at floor; elevated ≈ 1–11 %.
- Don't average hourly and then interpret — the hourly mean hides the sample distribution
  that carries all the information here.
