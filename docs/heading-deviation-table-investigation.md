> Moved from `morticia-project/handoffs/` on 2026-12-27. Paths below may refer to that repo.

# Heading Deviation Table — Investigation & Direction

**Status:** In progress — motoring diagnostic complete, first sailing-mode session analyzed, not yet a finished table
**Date:** 2026-08-10/11/12
**Audience:** Chris — context on how we got here and why, not just the numbers

## Related work — 2026-08-11 heading jump investigation

A separate but connected thread: a ~15° dockside heading jump on 2026-08-11
was traced to the vendored `OrientationSensorFusion-ESP` library's
continuous 5-minute auto-recalibration silently promoting a trial
calibration over the in-use one — an easy failure mode at a mooring, where
hours on one heading gives the re-solve a narrow, low-diversity sample
buffer. Same underlying magnetic-calibration subsystem as this deviation
table work, not the same root cause.

That investigation added three new diagnostics to firmware v1.4.0
(committed and OTA-flashed 2026-08-12): `orientation.calibration.
{magfieldmagnitude,magfieldmagnitudetrial,maginclination}` (B-field
magnitude/inclination — the recommended way to tell a genuine magnetic
disturbance from an ordinary recalibration) and a change detector
publishing `orientation.calibration.{lastcaleventfitdeltapct,
lastcaleventheadingdeltadeg}` whenever a new calibration is actually
accepted. Both are directly useful here: `magfieldmagnitude`/
`maginclination` give a non-GPS-based way to check whether the engine
introduces a real magnetic disturbance during the down/running vs. up/off
test below, and the cal-event fields let us rule out an unrelated
auto-recalibration contaminating that test's result. Full narrative:
`Morticia-eCompass/docs/magcal-heading-jump-2026-08-11-handoff.md`.

## Goal

Replace the current single-point compass calibration (COG vs. `headingTrue`,
matched once in calm water/no wind, ~±1-2° accuracy) with a full heading
deviation table — deviation measured at ~12 headings around the compass,
~30° apart — applied at the SensESP firmware level the same way the
thermal-drift coefficient is (NVS-backed, runtime-updatable, no reflash).
See `TODO.md` → "Compass Deviation Correction Table".

## What happened

Jeff collected an hour and a half of 1Hz logged data on 2026-08-10
(`Morticia-eCompass/analysis/calibration/sailing_20260810_153000_to_20260810_171000.csv`)
intending it as an input to this table. The file's naming made it look like
a normal sail, so the first step was figuring out what it actually was and
whether COG-vs-heading was a trustworthy comparison for it at all.

**First pass, binning `COGt - HDGt` by heading, found something surprising:**
a ~70° peak-to-peak swing across the compass — much larger than the
6-18° figure already on record from earlier analysis. Before trusting that
number, we ran it down:

- **Leeway?** Split the data by which side the apparent wind was on (a
  tack proxy). If leeway were driving this, the offset should flip sign
  between tacks at the same heading. It didn't — same sign, same
  magnitude on both sides. Not leeway.
- **Heel?** `ROLL` stayed under ~1° throughout (trimaran, as expected),
  and the residual after removing the per-heading mean showed ~0
  correlation with roll. Not heel.
- **Current?** Jeff confirmed ~5cm/s (0.1 kn) N→S current during
  collection. At the boat's actual steady-state speed (~7-9 kn) that
  caps the possible angular error at well under 1°. Not current.
- **It turned out the data was collected entirely under power, not
  sailing.** That explains the tack-independence directly — no leeway
  to speak of while motoring — and means `COGt` is about as clean a
  heading reference as we're going to get for this dataset (current
  negligible, leeway negligible). So the 70° swing isn't a data
  artifact. It's real, and it's in the heading signal itself.

**So what's causing a real 70° deviation swing?** The shape was the
tell — one smooth minimum, one smooth maximum, one cycle per 360°. That's
the textbook signature of a single fixed magnetic source in the boat's own
frame (classic "semicircular" deviation), not sensor noise or a mounting
offset (which would just shift the whole curve, not reshape it).

The obvious candidate: **the outboard moves.** Jeff confirmed it tilts down
and shifts ~18in aft for motoring, vs. up and forward for sailing — and
critically, the original `magfit` hard/soft-iron calibration (the one that
got residual fit error under 3% after the sensor relocation, ADR-013) was
done with the engine in the *sailing* position. Today's data was collected
with the engine in a position the calibration never saw.

Two follow-up questions and answers narrowed this further:
- *Does the outboard have an alternator?* No — and it's ~15ft from the
  sensor, which argues against it as a strong source on its own.
- *Is the block ferrous?* No — 2023 Tohatsu 20hp, aluminum block and
  head. Rules out the block itself as a hard-iron mass, though there's
  still steel in the lower unit, prop shaft, and clamp bracket, and the
  flywheel carries ignition-trigger magnets (though those spin at engine
  RPM, which would show up as high-frequency jitter, not the smooth
  heading-locked curve we see — so it's specifically the *fixed* steel
  components under suspicion, not the spinning flywheel).

None of this fully proves the engine-position hypothesis on its own — it's
the leading explanation, consistent with the curve's shape and with the
calibration timeline, but not yet independently confirmed.

## What we built

A small analysis pipeline in `Morticia-eCompass/analysis/calibration/`
(mirrors the existing `analysis/thermal-drift/` convention):

- `clean_data.py` — loads the raw export, filters to heading-steady
  segments (circular rolling std of `HDGt` < 3° over ~21s, plus SOG ≥ 1kn
  since COG is meaningless below that), computes the circular deviation.
  Writes `data_quality_summary.md`.
- `fit_deviation.py` — fits the standard maritime deviation-curve model
  (`A + B·sin(h) + C·cos(h) + D·sin(2h) + E·cos(2h)` — constant +
  semicircular + quadrantal terms) by least squares, evaluates it at the
  target 12 headings, and writes plots + `deviation_summary.md`.

**Result on today's data:** R² = 0.974. The semicircular terms (B=-27.8,
C=21.8) dominate completely over the quadrantal terms (D=-0.4, E=-2.2) —
exactly what you'd expect from a single fixed hard-iron source, and
further supporting evidence for the engine-position idea specifically
(quadrantal/soft-iron effects wouldn't care where the engine is). Residual
after the fit shows no meaningful correlation with SOG or ROLL — the curve
is capturing essentially all of the heading-locked signal.

See `Morticia-eCompass/analysis/calibration/plots/motoring_deviation_curve.png`
for the fitted curve against the raw data.

**One coverage gap:** 60-90° heading had almost no steady-state samples in
this session (boat was transiting through that heading, not holding it) —
the fit interpolates through it, but it's unvalidated by direct data.

## Why this isn't the table we're deploying

The whole point of this table is heading accuracy for wind calcs, which
only happen under sail — engine up, forward, tilted out of the water. The
motoring curve above describes a different physical configuration than
the one that matters. Building firmware around it risks correcting for a
distortion that isn't even present, or present differently, when actually
racing.

There's a silver lining here, not just a complication: since the *original*
`magfit` calibration was done with the engine already in the sailing
position, sailing-mode deviation may already be smaller than what we found
today — that's a hypothesis, not a conclusion, since quadrantal (soft-iron)
deviation doesn't depend on engine position at all, but it's a reasonable
prior going in.

We also discussed just using `COGt` directly as the heading source while
motoring, rather than building and maintaining a second table — Great
Lakes current is small enough that COG is a fine heading proxy under power,
and the actual project need (wind calcs) doesn't apply to motoring anyway.
That's the current plan: no motoring table gets built or deployed. Today's
data and this pipeline exist as a diagnostic, not a deliverable.

## First sailing-mode session (2026-08-12)

The planned engine down/running vs. up/off test at ~130°/~300° didn't
happen — ran out of time on the water. But the full race session got
logged and exported (17:45–20:15: dock → motor out → sail/pre-start →
race → motor back), and now includes the `orientation.calibration.*`
fields from the magcal investigation (the exporter gap noted in that
addendum is closed).

Initially exported at 10s resolution as a quick sanity check; Jeff then
pulled the full 1Hz export, which is what the numbers below use — partly
for a better-founded steady-state filter (the 21s rolling-window std
needs enough samples per window to mean anything), and it turned up two
real data-quality issues along the way, both now filtered out on
principled grounds (not just "these points look wrong"):

- **A 3-sample glitch right at the motor-out→presail transition**
  (SOG swinging 6→22kn in 2 seconds, `dev_deg` to −133°) — now handled by
  excluding a 30s buffer around every segment transition, which is good
  practice generally (transitions are physically messy) and happens to
  remove this too.
- **A GPS instrumentation bug, found by cross-checking against LAT/LON:**
  471 of 8993 rows (5.2% of the whole session) have `COGt`/`SOG`
  bit-identical to the previous sample while `LAT`/`LON` keep updating
  normally — a real position fix with a stale COG/SOG output, worst during
  active turns (heading sweeping several degrees while `COGt` sits frozen),
  which fabricates large spurious deviation since heading keeps moving
  against a reference that doesn't. This is a genuine bug somewhere in the
  GPS→COG/SOG pipeline (NMEA source, Signal K derived-data calc, or the
  exporter), independent of anything else in this investigation — worth
  its own look at some point (see `TODO.md`).

**With both filtered out, the fit noticeably improved:** naive heading-only
R² went from 0.605 (10s export, unfiltered) to 0.745 (1Hz, filtered) — a
real improvement from cleaner input, not just more data.

**Clean on the auto-recal front:** zero calibration-acceptance events
during the whole session — nothing to rule out as a confound here.

**The sailing curve differs from the motoring curve, but less than first
thought.** With the cleaned data, the sailing curve's minimum (≈150°) lines
up closely with the motoring curve's minimum (≈150°) — same phase, smaller
amplitude (−19° vs. −20°, close). The maximum is in the same general
region (sailing ≈300°, motoring ≈300°) but with a bigger amplitude gap
(sailing ≈39°, motoring ≈50°). Consistent with the engine-position
hypothesis (same underlying shape, different amplitude, matching a shared
hard-iron source at different distances), but still just one session —
not confirmation.

**A real complication remains: TWA confound**, and it got *more* visible
with cleaner data, not less — r=−0.68 raw (vs. −0.58 with the noisier 10s
data). Adding TWA to the model only helps a little (R²=0.748 vs. 0.745
heading-only) — not because the confound is small, but because heading and
TWA are collinear in a single race course (each leg holds both roughly
constant together), so a heading-only fit can absorb TWA-driven variation
into its heading terms without leaving a trace in the residual. In short:
**this session, on its own, still cannot cleanly separate real magnetic
deviation from leeway.** That was anticipated in the original plan
(multiple sessions across different wind directions, specifically to break
this collinearity) — this is the first data point toward that, not a
shortcut around it.

**Coverage gap, different from last time:** 30–90° and 300–330° have no
steady-state samples this session (vs. 60–90° for the motoring data) —
race courses visit whatever headings the course and wind dictate, not a
full circle. (300–330° briefly looked populated in the unfiltered data,
but those 4 samples turned out to be the frozen-COG bug above — genuinely
zero coverage there.)

Full detail: `Morticia-eCompass/analysis/calibration/sailing_deviation_summary.md`
and `sailing_data_quality_summary.md`.

## Next steps

1. **Keep collecting sailing-mode sessions** — engine up/forward, across a
   range of wind directions, so the same compass heading gets sampled at
   different TWA/tack combinations over time. One session down
   (2026-08-12); the TWA confound above is exactly why more are needed,
   not optional polish. Leeway is expected close to zero except light-air
   upwind (foils need *some* angle of attack to produce lift), but not
   exactly zero.
2. **Separate real deviation from leeway across sessions** — once headings
   get revisited at different TWA, refit and check whether the residual
   still correlates with TWA. A single session can't show this (see
   above); multiple sessions should be able to.
3. **Compare the sailing-mode curve to the motoring curve** at matching
   headings — first pass done (2026-08-12 session), curves look different
   in shape and magnitude, consistent with the engine-position hypothesis
   but not confirming it on one session alone.
4. Try to get steady time in the 30-90° and 300-330° heading ranges during
   future sailing-mode collection — gaps in the data so far (60-90° for
   motoring, 30-90°/300-330° for the first sailing session).
5. **Engine down/running vs. up/off test** at ~130°/~300° — still not
   done (ran out of time on 2026-08-12), still worth doing when there's a
   spare few minutes on the water. Log `magfieldmagnitude`/`maginclination`
   alongside heading (see "Related work" above) as a direct, non-GPS-based
   test of the engine-position hypothesis, and check
   `lastcaleventfitdeltapct`/`lastcaleventheadingdeltadeg` before/after to
   rule out an unrelated auto-recalibration contaminating the result.


## Second sailing-mode session (2026-08-26)

**Methodology correction, important:** the 2026-08-12 pipeline evaluated `HDGt`
as "the eCompass heading," which was correct at the time — `HDGt` was
eCompass-derived. That stopped being true 2026-08-19
(`handoffs/fluxgate-heading-source-switch.md`): `navigation.headingMagnetic`
(and the derived `HDGt`) now resolves to the fluxgate. Running the old
pipeline unmodified against new data would have silently built a deviation
table for the *fluxgate*, not the eCompass. The new session's scripts
(`clean_sailing_data_20260826.py`, `fit_sailing_deviation_20260826.py`) use
`HDGmE` instead — the `signalk-path-mapper` duplicate of the eCompass's raw
heading, added in that same cutover specifically so the eCompass could keep
being evaluated off to the critical path. Anyone resuming this work on a
future session should check which column is actually eCompass-sourced before
reusing either script wholesale.

Input this time was Jeff's manually-tagged race-window export (Main/Headsail/Dagger/Tack-Gybe/PointOfSail added by hand, same pattern as the 2026-07-29 log) rather than a raw programmatic export — the file is sail-up 100% of rows, so no engine on/off segmentation was needed at all this session.

**Results, same shape as 2026-08-12:** naive heading-only fit R²=0.91. TWA confound is at least as strong as last time (r=0.734 raw vs. TWA, collapsing to r≈-0.01 after the heading-only fit — the same collinearity signature: the near-zero residual correlation is *not* evidence the confound is resolved, just that this session's course still can't separate heading from TWA). Coverage gaps this session are at 150-210° and 330-360° — different from 2026-08-12's 30-90°/300-330° gaps, so the two sessions are complementary but neither alone (nor the two stacked) yet cover all 12 headings cleanly. The resulting curve doesn't resemble either prior curve closely at the headings more than one session covers — with two confounded, coverage-gapped sessions in hand, this reads as inconclusive rather than as evidence against either prior curve.

**Bigger finding, independent of the above:** direct sensor-to-sensor comparison, `HDGmE` (eCompass raw) vs. `HDGmF` (fluxgate raw), no COGt/GPS/leeway involved at all — the two disagree by up to ~46°, and the gap varies with heading rather than sitting at a fixed offset. Since the fluxgate is now the trusted live source, this is new information about how far off the eCompass may be running in absolute terms right now, separate from anything the COGt-based deviation exercise is measuring. Worth a dedicated look — see `TODO.md` → new item under "Compass Deviation Correction Table".

**Also reconfirmed, not yet fixed:** the raw programmatic export for this session has `HDGmE`/`HDGmF` null on all but 1 of 3290 rows — the same exporter gap the fluxgate handoff flagged (commit `ca6891a`). Worth checking directly whether that commit has been pushed/pulled since, and whether it actually resolves this (per that handoff's "Outcome" section, item 3, the fix may need to read `sensors.ecompass.headingMagnetic` specifically rather than filter `navigation.headingMagnetic` by source).

**Post-hoc correction from Jeff, changes how to read the fit above:** the GPS malfunctioned during the race — Jeff power-cycled it mid-session with no improvement, and manually deleted a large amount of `COGt`/`SOG` before handoff (that's why the input file is called "cleaned"). The deletion is strongly tack-correlated: `COGt`/`SOG` missing on 82.0% of Port-tagged rows vs. 3.9% of Starboard-tagged rows. Jeff's read is a mechanical/electrical connection issue sensitive to heel direction or antenna geometry, not random noise — worth a physical inspection. Consequence: the 744-row steady-state fit set ended up 83.9% Starboard / 16.1% Port, so the curve above is close to a single-tack measurement, not a balanced-heading one — a sharper reason to distrust it than the TWA confound alone, since any tack-asymmetric leeway is now baked in with no way to separate it out this session. Wind sensor loss at 19:26 was checked separately and is clean (goes to `NaN`, not stale values) — already handled correctly by the existing TWA dropna step, no fix needed. VMG/waypoint fields (`VMG`/`VMC`/`TGTA`/`TGTS`/`TVMG`) are also flagged unreliable this session (waypoint advance wasn't working) — not used here, but worth remembering before any future performance/polar pass on this session.

Also noticed in passing: `MFIT` this session sat at ~7.2%, versus the ~3% achieved right after the ADR-013 relocation — not investigated further here, but worth keeping an eye on across future sessions.

Full detail: `Morticia-eCompass/analysis/calibration/sailing_data_quality_summary_20260826.md` and `sailing_deviation_summary_20260826.md`.

## References

- `Morticia-eCompass/analysis/calibration/` — pipeline, data, plots
- `Morticia-eCompass/analysis/calibration/data_quality_summary.md` — motoring session
- `Morticia-eCompass/analysis/calibration/deviation_summary.md` — motoring fit
- `Morticia-eCompass/analysis/calibration/sailing_data_quality_summary.md` — 2026-08-12 sailing session
- `Morticia-eCompass/analysis/calibration/sailing_deviation_summary.md` — sailing fit, TWA confound detail
- `Morticia-eCompass/analysis/calibration/sailing_data_quality_summary_20260826.md` — 2026-08-26 sailing session
- `Morticia-eCompass/analysis/calibration/sailing_deviation_summary_20260826.md` — 2026-08-26 fit, eCompass-vs-fluxgate finding
- `Morticia-eCompass/docs/magcal-heading-jump-2026-08-11-handoff.md` — related magnetic-calibration investigation; source of the `magfieldmagnitude`/`maginclination`/cal-event diagnostics referenced above
- ADR-013 (`DECISIONS.md`) — sensor relocation, original `magfit` calibration
- `TODO.md` → "Compass Deviation Correction Table" and "Related: Magnetic Calibration Auto-Recalibration"
- `handoffs/fluxgate-heading-source-switch.md` — the cutover that changed what `HDGt` means, and the source of the `HDGmE`/`HDGmF` columns used in the 2026-08-26 analysis
