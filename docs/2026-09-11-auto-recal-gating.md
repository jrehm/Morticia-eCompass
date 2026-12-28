> Moved from `morticia-project/handoffs/` on 2026-12-27. Paths below may refer to that repo.

# 2026-09-11 — Auto-recalibration gating written (Phase 2b deferred)

**State:** patch written and building clean on `shesp32_ota`. **Not committed, not
flashed.** No firmware commit exists yet beyond `f365077`.

Scope: per `morticia-project/handoffs/2026-09-11-analysis-and-architecture.md` §8,
this is auto-recal gating **only**. Phase 2b (thermal correction moved inside the
Kalman loop) is explicitly deferred — §8 found the fusion path's dominant error is
the −15° mounting offset, not missing thermal correction, so Phase 2b's original
premise doesn't hold as scoped. That decision needs two sessions of data and is
out of scope here.

## Deadline context

`magfit` (incumbent fit error, aging ~0.9%/day) reaches the library's 8.0% hard
cap around **2026-09-15**. That is the real deadline for this patch, not tomorrow's
(09-12) sail — a reboot resets `magfit` to ~2.88-2.96, which is a zero-code
substitute for gating on that specific session (see §8's "Mitigation for 09-12").
This patch does not need to land before 09-12.

## The problem, verified against source (not the handoffs' description of it)

`docs/magcal-heading-jump-2026-08-11-handoff.md` (item 3) proposed two candidate
approaches but never named the library's own existing field-strength check.
Reading `OrientationSensorFusion-ESP/src/fusion/magnetic.c` directly:
`fRunMagCalibration()`'s promotion block already gates on field magnitude —

```c
#define MINBFITUT 10.0F   // magnetic.h
#define MAXBFITUT 90.0F
...
if ((pthisMagCal->ftrB >= MINBFITUT) && (pthisMagCal->ftrB <= MAXBFITUT) &&
    (pthisMagCal->ftrFitErrorpc <= 15.0F))
```

— but the code comment above it ("earth is 22uT to 67uT") does **not** match the
compiled constants (10–90 uT). The real range is wide enough that this boat's
demonstrated failure mode sails through it: trial fits at |B| = 17.1–18.2 uT
(vs. a trusted ~48.092 uT) pass both the 10–90 uT floor/ceiling *and* frequently
post a fit error competitive with the aging incumbent. This is the near-miss from
09-03/09-04 (|B| = 17.3–17.5 µT) and the live one caught at the dock 09-11
(`magfieldmagnitudetrial` = 17.113, `magfit`/`magfittrial` = 4.608/18.171).

## The fix

Additive, not a replacement for the stock check. Once a calibration is trusted
(`iValidMagCal != 0`), a candidate must *also* fall within 15% of the **current
incumbent's own field magnitude** before the existing accept/reject logic even
runs:

```c
bool bAutoRecalAgreesWithIncumbent = true;
if (pthisMagCal->iValidMagCal) {
    const float kAutoRecalBTolFrac = 0.15F;  // provisional -- widen only with cause
    float fAutoRecalBLo = pthisMagCal->fB * (1.0F - kAutoRecalBTolFrac);
    float fAutoRecalBHi = pthisMagCal->fB * (1.0F + kAutoRecalBTolFrac);
    bAutoRecalAgreesWithIncumbent =
        (pthisMagCal->ftrB >= fAutoRecalBLo) && (pthisMagCal->ftrB <= fAutoRecalBHi);
}
if (bAutoRecalAgreesWithIncumbent) {
    /* ...unmodified stock accept/reject block, including the existing
       "presumed corrupted, clear buffer, restart" path on rejection... */
}
```

Why relative to the incumbent rather than a hardcoded ~48 µT: `fB` is a fixed
calibration parameter (confirmed holding 48.0920 to four decimals across 1607
samples in the 09-11 analysis — it only moves on promotion), so it's a stable,
self-updating reference that doesn't need a firmware redeploy if the boat's
environment ever legitimately changes. A first-ever calibration
(`iValidMagCal == 0`, nothing trusted yet) is exempt and falls through to the
unmodified stock check, so initial commissioning is unaffected.

Why 15%: the observed failures are ~63–65% off. Wide margin either way; noted as
provisional in the source comment rather than tuned tightly, consistent with how
this repo treats other thresholds pending more data.

**Rejected alternative:** the 08-11 handoff's other candidate — disable the
periodic 5-min re-solve entirely once trusted, requiring an explicit re-trigger.
Bigger patch, and it forecloses legitimate recalibration silently rather than
just raising the bar. Went with the additive field-consistency gate instead.

**Not done:** no new Signal K diagnostic. `magfieldmagnitudetrial` already
reports the trial's raw computed value regardless of promotion (this patch
doesn't touch `ftrB` itself, only gates on it), so whether gating is working is
already observable — watch `magfieldmagnitude` (in-use) stay pinned at 48.092
while `magfieldmagnitudetrial` reports garbage. No `main.cpp` changes needed.

## Verification performed

- `python3 scripts/apply_patches.py` — applied cleanly to both `shesp32` and
  `shesp32_ota` libdeps trees, idempotent on rerun (`0 applied, 6 already
  present` third time).
- Read the patched source back and confirmed brace balance manually — the wrap
  nests the *entire* original if/else-if (including the "presumed corrupted"
  branch) one level deeper; `iNewCalibrationAvailable = 0` reset and the
  fit-error aging below it are both outside the wrap and fire unconditionally
  either way, so rejection doesn't leave stale state.
- **`shesp32_ota` build: SUCCESS.** Flash 90.8% → 90.8% (1,784,474 → 1,784,522
  bytes, **+48 bytes**), RAM unchanged at 16.9% (55,216 bytes) — both stack
  locals, no globals added. This is the env actually used to flash the boat
  (`espota.py`); the 91.6% figure quoted in earlier handoffs was this same env
  under a slightly different toolchain version, current baseline reads 90.8%.
- **`shesp32` (USB) build: FAILED — pre-existing, unrelated.** Linker error is
  duplicate symbols from `driver_lsm6dsox.c` vs. a stray `driver_lsm6dsox 2.c`
  in that env's libdeps. Found ~1,308 stray `"<name> 2.<ext>"` files across
  `shesp32`'s `OrientationSensorFusion-ESP` tree, all dated **2026-07-06**
  (`magnetic 2.h` among them) — predates this session by two months and is
  unrelated to this patch (confirmed: the failure names only `driver_lsm6dsox`
  symbols, and `magnetic.c`'s own mtime is today, matching only this edit).
  Did not touch it — out of scope for this task. Worth its own cleanup
  (likely resolved by clearing and letting PlatformIO redownload that env's
  libdeps) since it currently blocks USB/serial builds.

## Changed / added

- `Morticia-eCompass/scripts/apply_patches.py` — two new `PATCHES` entries
  (`magnetic.c`, open+close guard, each independently idempotent via distinct
  markers).
- `Morticia-eCompass/CHANGELOG.md` — `[Unreleased]` entry.
- `Morticia-eCompass/README.md` — "Local Library Patches" list, item 3.
- This handoff.

## Not done — next steps

1. **Review the patch** (`scripts/apply_patches.py`, `magnetic.c` diff) before
   committing.
2. **Commit** — not done; left for you per the repo's usual practice of leaving
   version-bump/commit timing as a deliberate decision, not something to do
   automatically.
3. **Flash** — do **before ~09-15**, not urgently. Calm flash, not a rushed
   pre-sail one, per §8. OTA: `espota.py -i 192.168.8.214 -f <bin> -a morticia`
   from `halos` (only `halos` can reach the device).
4. **Verify post-flash** the same way the 08-12 and 09-04 fixes were verified:
   raw `ws` delta stream, confirm `magfieldmagnitude` stays pinned through at
   least one dockside 5-minute cycle where `magfittrial` is known to be active.
5. Separately, consider cleaning the `shesp32` env's stray-duplicate libdeps
   (unrelated to this patch, but currently blocks USB builds).
6. Phase 2b vs. smoothed `heading_tc` — separate decision, after 09-12, with
   two sessions of data. Not this patch.
