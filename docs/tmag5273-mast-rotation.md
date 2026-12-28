> Moved from `morticia-project/handoffs/` on 2026-12-27. Paths below may refer to that repo.

# TMAG5273 Mast Rotation Sensor — Planning & Implementation

**Status:** Planning  
**Date:** 2026-04-13  
**ADR:** ADR-009

## Goal

Replace the B&G RF25 mechanical mast rotation sensor with a contactless hall-effect solution using the TI TMAG5273 3D magnetometer and a small Nd magnet on the mast leading edge. Eliminates mechanical linkage hysteresis, backlash, and wear.

## Hardware

| Component | Part | Source | Notes |
|-----------|------|--------|-------|
| Sensor | TMAG5273 A1 breakout | Adafruit #6489 or SparkFun Qwiic | ±40mT/±80mT range, STEMMA QT, $5.95 |
| Magnet | 6×3mm N52 Nd disc | Various | Magnetized axially (N/S on flat faces) |
| I2C cable | STEMMA QT to DuPont | Adafruit | Or direct solder to ESP32 I2C header |

### I2C Address

TMAG5273 default address depends on variant. The four factory options are 0x35, 0x22, 0x78, 0x44. Verify the specific variant ordered does not conflict with:

| Address | Device | Existing? |
|---------|--------|-----------|
| 0x1E | FXOS8700CQ (accel/mag) | Yes |
| 0x20 | FXAS21002C (gyro) | Yes |
| 0x40 | INA226 (solar) | Yes |
| 0x41 | INA228 (battery) | Yes |
| 0x35 | TMAG5273 (default, variant-dependent) | **New** |

No conflicts anticipated with any TMAG5273 variant.

## Mounting Geometry

**Top-down view — sensor mounted on the fixed mast step, magnet on the rotating mast.**

```
                    ← Bow
                        
         ┌─────────────────────┐  Mast step (fixed)
         │                     │
         │    ┌───────────┐    │
         │    │           │    │
         │    │   Mast    │[M] │ ← Nd magnet on leading edge
         │    │  (r≈50mm) │[S] │   N pole faces outward (radial)
         │    │           │    │
         │    └───────────┘    │
         │                 [PCB]│ ← TMAG5273 on mast step
         └─────────────────────┘   PCB face toward mast
```

**Magnet orientation:** Magnetized radially — N/S axis points outward from the mast center through the leading edge. As the mast rotates, the field vector at the sensor sweeps in the horizontal plane.

**Sensor axis mapping (PCB mounted vertically, face toward mast):**
- **Z axis** → radial (through PCB, toward/away from mast center)
- **X axis** → tangential (along PCB, horizontal)  
- **Y axis** → vertical (along mast axis — ignored)

**CORDIC configuration:** Use **X and Z** axes for angle calculation. Y carries negligible rotation information.

**Air gap:** 5–10mm between magnet and sensor chip. A 6×3mm N52 disc produces ~5–15mT at this distance — well within the ±40mT range and far above the noise floor.

## Drift Analysis — Datasheet Specs (TMAG5273 SLYS045B)

| Parameter | Spec | Impact |
|-----------|------|--------|
| Sensitivity error at 25°C | ±5% typ, ±20% max | Gain cal at boot handles this |
| Sensitivity drift from 25°C | ±5% per axis | Both axes drift similarly → angle mostly unaffected |
| **Sensitivity mismatch drift X-Z** | **±15%** | **Primary concern:** differential drift between CORDIC axes distorts angle |
| Sensitivity mismatch drift X-Y | ±5% | N/A — not using X-Y |
| Offset at 25°C | ±300µT typ, ±1000µT max | Negligible vs. mT-level magnet signal |
| Offset drift | ±3 µT/°C typ, ±10 µT/°C max | ~200µT over 20°C swing — <1% of signal |
| Angle error X-Z at 25°C | ±1.0° (32x avg) | Excellent baseline |
| Noise X/Y (32x avg) | 22 µT RMS | Negligible |
| Noise Z (32x avg) | 11 µT RMS | Negligible |

A 15% amplitude mismatch between X and Z channels produces ~±4–5° error at diagonal positions (45°/135°/225°/315°). Over a realistic Lake Huron temperature swing (15–30°C), expect ±2–3° of thermally-induced wander on top of the ±1° baseline. See **Drift Management** section below for the three-layer mitigation strategy.

## Drift Management — Three-Layer Strategy

Drift is the primary accuracy concern with the TMAG5273 in this application. There are three layers of correction, working from the chip outward.

### Layer 1 — On-Chip (TMAG5273 Hardware)

The chip handles two corrections via volatile I2C registers (must be written by the ESP32 on every boot):

- **`MAG_TEMPCO`** — compensates for the Nd magnet's demagnetization with temperature. Set to `01b` (0.12%/°C) to match the N52 temperature coefficient (~−0.12%/°C). This adjusts the raw ADC readings so that magnet weakening at higher temperatures doesn't appear as a signal change.
- **`MAG_GAIN_CONFIG`** — a normalization factor that equalizes the amplitude between the two axes used for angle calculation. Corrects for initial sensitivity mismatch between X and Z at 25°C (spec'd at ±1.0%).

These are necessary but insufficient — they don't address the dominant error source (temperature-dependent mismatch drift).

### Layer 2 — ESP32 Firmware (Primary Correction)

This is where the real drift management happens. Instead of trusting the on-chip CORDIC angle output, we read raw X, Z, and temperature ADC values and compute the corrected angle in firmware. This gives full control over per-axis, per-temperature correction.

**Correction pipeline (executed every sample):**

```
1. Read raw X_adc, Z_adc, T from TMAG5273 via I2C
2. Apply per-axis temperature-dependent gain correction:
     X_corr = X_raw × gain_x × (1 + α_x × (T - T_cal))
     Z_corr = Z_raw × gain_z × (1 + α_z × (T - T_cal))
3. Apply per-axis offset correction (also temp-indexed):
     X_final = X_corr - offset_x(T)
     Z_final = Z_corr - offset_z(T)
4. Compute angle:
     angle_rad = atan2(X_final, Z_final)
5. Optional: apply per-angle nonlinearity LUT (mechanical mounting errors)
6. Publish to Signal K as navigation.mast.rotation (radians)
```

**What each correction step handles:**

| Drift source | Magnitude | Correction step |
|---|---|---|
| Magnet demagnetization vs. temp | ~0.12%/°C | Layer 1 (`MAG_TEMPCO`) |
| Sensor offset drift | ±3 µT/°C typ (negligible vs. mT-level signal) | Step 3 (offset correction) |
| X-Z sensitivity mismatch drift | **±15% over temp range** | **Step 2 (per-axis gain × temp)** |
| Initial sensitivity error at 25°C | ±5% per axis | Step 2 (initial gain cal) |
| Mechanical mounting imperfection | Fixed, per-angle | Step 5 (nonlinearity LUT) |
| Long-term magnet aging | ~1%/decade for N52 | Recalibrate seasonally |

The key insight is that by doing the angle math on the ESP32 rather than using the on-chip CORDIC, we can compensate for the dominant error source (X-Z mismatch drift) independently per axis, per temperature. The CORDIC can't do that — it takes whatever raw X and Z values it has and computes the angle without per-axis temperature correction.

All calibration coefficients (`gain_x`, `gain_z`, `alpha_x`, `alpha_z`, `offset_x`, `offset_z`, `T_cal`, `zero`) are stored in ESP32 NVS (non-volatile storage) and loaded at boot. An HTTP endpoint allows remote updates without physical access.

### Layer 3 — Calibration Procedure (Determines the Coefficients)

A dock-side procedure produces the coefficients used by Layer 2:

1. Set `CONV_AVG = 101b` (32x averaging) and `MAG_TEMPCO = 01b`
2. Slowly rotate mast through full 360° while logging raw X, Z, T via Signal K
3. From the sweep, compute:
   - Peak-to-peak amplitude of each axis → `gain_x`, `gain_z` (normalization)
   - DC offset center of each axis → `offset_x`, `offset_z`
   - Reference temperature → `T_cal`
   - Bow-forward reference angle → `zero`
4. Store coefficients in NVS via HTTP POST to the ESP32
5. Repeat at a different ambient temperature (e.g., spring vs. summer) to establish a two-point thermal model for `alpha_x` and `alpha_z`
6. Optionally cross-reference against RF25 data via Signal K during validation period

A Python calibration script on the Pi orchestrates the procedure: reads raw data from Signal K during the rotation, computes coefficients, and POSTs them to the ESP32's `/api/calibration/mast-rotation` endpoint.

### Expected Accuracy After Correction

| Condition | Uncorrected (CORDIC only) | With Layer 2 correction |
|---|---|---|
| At calibration temperature | ±1.0° | ±1.0° |
| Over 15°C temperature swing | ±3–5° (X-Z mismatch) | ±1–2° (residual) |
| Over full season | ±5° (mismatch + aging) | ±2° (recal once/season) |

## SensESP Integration Sketch

The TMAG5273 sensor class follows the same pattern as the existing INA226/INA228 integration in `main.cpp`. A TMAG5273 driver library handles I2C register access; the SensESP `RepeatSensor` polls it and publishes corrected angle to Signal K.

### Arduino/ESP32 Library

Use the Adafruit TMAG5273 Arduino library (`Adafruit_TMAG5273`). Add to `platformio.ini`:

```ini
lib_deps =
    ; ... existing deps ...
    adafruit/Adafruit TMAG5273 Library
```

### Code Sketch — main.cpp additions

```cpp
// ========== MAST ROTATION (TMAG5273) ==========
// TMAG5273 hall-effect sensor at mast step, Nd magnet on mast leading edge.
// Reads raw X, Z, temperature; computes corrected rotation angle on ESP32.
// See handoffs/tmag5273-mast-rotation.md and ADR-009.

#include "Adafruit_TMAG5273.h"
#include <Preferences.h>

// I2C address — verify against specific variant ordered
#define TMAG_I2C_ADDR (0x35)

// Reporting rate — mast rotation changes slowly, 2Hz is plenty
#define MAST_ROTATION_INTERVAL_MS (500)

// --- Initialization (inside setup()) ---

Adafruit_TMAG5273 tmag;
bool tmag_ok = tmag.begin(TMAG_I2C_ADDR, &Wire);
if (!tmag_ok) {
  ESP_LOGE("mast", "TMAG5273 (0x%02X) not found", TMAG_I2C_ADDR);
} else {
  // 32x averaging for ±1° baseline accuracy (825µs conversion)
  tmag.setConvAvg(TMAG5273_AVERAGE_32X);
  // ±40mT range — appropriate for 6x3 N52 at 5-10mm
  tmag.setMagRange(TMAG5273_RANGE_40MT);
  // Enable X and Z channels (Y unused in this geometry)
  tmag.setMagneticChannels(TMAG5273_XZ_ENABLE);
  // Temperature compensation for N52 Nd magnet (-0.12%/°C)
  tmag.setMagTempco(TMAG5273_TEMPCO_012);
  ESP_LOGI("mast", "TMAG5273 OK (0x%02X), 32x avg, ±40mT, XZ mode",
           TMAG_I2C_ADDR);
}

// Load calibration from NVS
Preferences mast_prefs;
mast_prefs.begin("mast_cal", true);  // read-only
float cal_t_ref  = mast_prefs.getFloat("t_ref",  25.0f);
float cal_x_gain = mast_prefs.getFloat("x_gain",  1.0f);
float cal_z_gain = mast_prefs.getFloat("z_gain",  1.0f);
float cal_x_off  = mast_prefs.getFloat("x_off",   0.0f);
float cal_z_off  = mast_prefs.getFloat("z_off",   0.0f);
float cal_alpha_x = mast_prefs.getFloat("alpha_x", 0.0f);  // %/°C
float cal_alpha_z = mast_prefs.getFloat("alpha_z", 0.0f);
float cal_zero   = mast_prefs.getFloat("zero",    0.0f);  // bow reference
mast_prefs.end();
ESP_LOGI("mast", "Calibration loaded: Tref=%.1f, Xgain=%.4f, Zgain=%.4f",
         cal_t_ref, cal_x_gain, cal_z_gain);

// --- RepeatSensor: corrected mast rotation angle ---

auto mast_angle = std::make_shared<RepeatSensor<float>>(
    MAST_ROTATION_INTERVAL_MS,
    [&tmag, tmag_ok,
     cal_t_ref, cal_x_gain, cal_z_gain,
     cal_x_off, cal_z_off,
     cal_alpha_x, cal_alpha_z, cal_zero]() -> float {
      if (!tmag_ok) return NAN;

      // Trigger conversion and read raw values
      tmag.getMagneticData();
      float x_raw = tmag.getX();
      float z_raw = tmag.getZ();
      float temp  = tmag.getTemp();

      // Temperature-dependent gain correction
      float dt = temp - cal_t_ref;
      float x_corr = x_raw * cal_x_gain * (1.0f + cal_alpha_x * dt);
      float z_corr = z_raw * cal_z_gain * (1.0f + cal_alpha_z * dt);

      // Offset correction
      x_corr -= cal_x_off;
      z_corr -= cal_z_off;

      // Compute angle (radians), subtract bow reference
      float angle = atan2f(x_corr, z_corr) - cal_zero;

      // Normalize to [-PI, PI]
      if (angle > M_PI) angle -= 2.0f * M_PI;
      if (angle < -M_PI) angle += 2.0f * M_PI;

      return angle;
    });

auto mast_angle_meta = std::make_shared<SKMetadata>();
mast_angle_meta->units_ = "rad";
mast_angle_meta->description_ = "Mast rotation angle (TMAG5273 hall-effect)";
mast_angle_meta->display_name_ = "Mast Rotation";
mast_angle_meta->short_name_ = "MastRot";

auto mast_angle_out = std::make_shared<SKOutput<float>>(
    "navigation.mast.rotation", "", mast_angle_meta);
mast_angle->connect_to(mast_angle_out);

// Also publish raw sensor temperature for diagnostics
auto mast_temp = std::make_shared<RepeatSensor<float>>(
    MAST_ROTATION_INTERVAL_MS * 4,  // 0.5 Hz is fine for temp
    [&tmag, tmag_ok]() -> float {
      if (!tmag_ok) return NAN;
      return tmag.getTemp() + 273.15f;  // Signal K uses Kelvin
    });
auto mast_temp_out = std::make_shared<SKOutput<float>>(
    "environment.inside.mast.temperature", "");
mast_temp->connect_to(mast_temp_out);
```

### HTTP Calibration Endpoint

Add a `POST /api/calibration/mast-rotation` endpoint (same pattern as the mag cal endpoint in ADR-007) that:

1. Accepts a JSON payload with calibration values from an external script
2. Writes them to NVS under the `mast_cal` namespace
3. Updates the live calibration variables

The calibration script itself runs on the Pi: reads raw X/Z/T from Signal K during a controlled mast rotation, computes gain/offset/alpha coefficients, and POSTs them to the ESP32.

## eCompass Interference Analysis

The Nd magnet on the mast is ~500mm from the SH-ESP32/9DOF box behind the mast step. At this distance, a 6×3mm N52 disc produces <0.3 µT at the FXOS8700CQ — well under 1% of Earth's field (~50 µT). No interference concern.

The stainless steel mast step (304/316 austenitic) is non-ferromagnetic and does not shield or distort the magnetic field. Distance alone provides sufficient isolation.

**Critical note:** The magnet *rotates* with the mast, so its interference at the eCompass is not a static hard-iron offset — it's a rotating vector. A static hard-iron calibration cannot remove it. This is why 500mm of distance is necessary rather than relying on calibration.

## Signal K Path

- **Primary output:** `navigation.mast.rotation` (radians, positive = rotation to starboard)
- **Diagnostics:** `environment.inside.mast.temperature` (Kelvin, TMAG5273 on-chip)
- **Source key:** `ws.SensESP.mast_rotation` (same clientId as eCompass)

This matches the path the `advancedwind` plugin uses from the RF25 via N2K. Once validated, the TMAG5273 source can replace the RF25 in the plugin configuration.

## References

- **Datasheet:** [TI TMAG5273 (SLYS045B, Rev. July 2024)](https://www.ti.com/lit/ds/symlink/tmag5273.pdf)
- **TI E2E Forum:** [Sensors Forum](https://e2e.ti.com/support/sensors-group/sensors/f/sensors-forum) — TI's official Q&A for sensor-related design questions, including TMAG5273 angle measurement, calibration, and drift topics
- **Adafruit product page:** [TMAG5273 A1 Breakout (#6489)](https://www.adafruit.com/product/6489)
- **Adafruit Arduino library:** [Adafruit_TMAG5273](https://github.com/adafruit/Adafruit_TMAG5273)
- **TI Angle Error Calculation Tool** — referenced in datasheet Section 8

## Open Questions

1. **Which TMAG5273 I2C address variant to order?** Need to verify Adafruit/SparkFun board's factory address. The Adafruit board may support address changes via solder jumpers.
2. **Adafruit vs SparkFun breakout?** Both use TMAG5273 A1. Adafruit has STEMMA QT; SparkFun has Qwiic (same connector). Either works.
3. **Magnet attachment method?** Epoxy (permanent) vs. mechanical clamp (removable). Needs to survive mast rotation and vibration.
4. **Sensor enclosure/mounting bracket?** The breakout PCB needs weather protection at the mast step. Small conformal-coated PCB in a minimal housing, or pot the board in marine epoxy?
5. **Calibration tooling:** Python script on Pi to orchestrate calibration rotation and compute coefficients — to be designed.
6. **Wire routing:** I2C cable from mast step to SH-ESP32 box in cabin. Length ~500mm, twisted pair, through deck fitting. Assess I2C signal integrity at this length (should be fine at 100kHz with 2kΩ pull-ups).

## Task Checklist

- [ ] Order TMAG5273 A1 breakout (Adafruit #6489 or SparkFun)
- [ ] Order 6×3mm N52 disc magnets (qty 5+ for experimentation)
- [ ] Bench test: verify I2C comms on ESP32, read raw X/Z/T values
- [ ] Bench test: rotate magnet past sensor, verify sinusoidal X/Z and CORDIC angle
- [ ] Design and 3D-print sensor mounting bracket for mast step
- [ ] Implement TMAG5273 sensor class in Morticia-eCompass firmware
- [ ] Implement NVS calibration storage and HTTP calibration endpoint
- [ ] Write Pi-side calibration script (read Signal K raw data → compute coefficients → POST to ESP32)
- [ ] Dock test: install sensor and magnet, run calibration, validate angle vs. RF25
- [ ] On-water validation: compare TMAG5273 vs. RF25 over a race
- [ ] If validated: configure advancedwind plugin to use TMAG5273 source, retire RF25
- [ ] Document final wiring and mounting in HARDWARE.md
