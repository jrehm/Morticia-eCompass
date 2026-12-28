> Moved from `morticia-project/handoffs/` on 2026-12-27. Paths below may refer to that repo.

# eCompass magnetometer temperature drift (TCO), 2026-09-03

Moved from `TODO.md` on 2026-12-27. Open work: GitHub issue #13 and its sub-issues.

Measured directly from the `Bc` vector over a full diurnal cycle (2026-09-02): the FXOS8700's
zero-flux offset drifts **0.73 µT/°C** along a fixed diagonal direction in the chip frame
pointing toward bow/port/up (+0.72, +0.62, +0.32 in marked axes), linear, reversible, 0.1–0.4 µT hysteresis. Two dock
windows at different headings agree to 4%: d|B|/dT = −0.26 µT/°C, d(incl)/dT = +0.34 °/°C.
At 40 °C this puts the eCompass **100° off** while the fluxgate holds ±1°.
**The NXP datasheet specs TCO_MAG at ±0.8 µT/°C typical — the part is in spec.** It is not
defective and not (necessarily) the epoxy; the FXOS8700 is simply not a precision compass
sensor across a 17 °C swing. FXOS8700CQ is also EOL / not recommended for new designs.
Superseded earlier claims (see the summary's "Corrections" section): the drift is *not*
confined to one chip axis, and the "steepening above 35 °C" was an arctan artifact of
viewing offset drift through `maginclination`. Accelerometer is clean (0.002 °/°C).
Mounting: NXP BRKT-STBC-AGM01 (FXOS8700 + FXAS21002), potted, component-side up on a CF
cross member aft of the daggerboard trunk, J3 row toward the bow so marked +X → bow / +Y → port / +Z → up; I2C twisted pairs
to the SH-ESP32 1 m below; all-CF hull; stainless mast step 20–25 cm above on Z. Published
vector frame (starboard, astern, down) = (−Y, −X, −Z)_marked — see `Morticia-eCompass/README.md`.
(Marked-axis mapping corrected 2026-09-04: the earlier (−Y, +X, −Z) had determinant −1, a
reflection. Published frame, TCO coefficients and firmware are all unaffected — they never
depended on the silkscreen reading.)
Full analysis: `Morticia-eCompass/analysis/calibration/magnoise_diagnostic_summary_20260901.md`.
