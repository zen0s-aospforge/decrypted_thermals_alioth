This document summarizes the decrypted thermal configuration profiles extracted from the Mi 11X / Poco F3 (alioth). Each section below is titled after the original configuration file and captures the intent of its policies, the throttle points they define, and the knobs they twist on surrounding components.

## thermal-camera.conf.txt
- **Scenario**: Global camera profile tuned to keep image capture responsive while protecting the SoC and display backlight during sustained viewfinder or recording use.
- **CPU scaling**:
  - `cpu4` big core cluster steps down as the aggregated virtual sensor rises from 37 °C to 48 °C, moving through 2.25 GHz → 1.77 GHz → 1.48 GHz → 1.29 GHz → 1.06 GHz → 0.71 GHz (clear thresholds trail by 2 °C).
  - `cpu7` follows a similar six-step ladder from 2.46 GHz down to 0.84 GHz, keeping a tighter clear/trig pair to avoid oscillation.
- **Thermal monitors**:
  - Battery current targets climb from ~0.5 A at 37 °C to ~1.5 A at 60 °C, encouraging the PMIC to limit charging and camera-powered peripherals.
  - `temp_state` advances through MIUI’s 0x990000 → 0x990004 → 0xBC0001 triplet, used by system UI for warnings.
  - `hotplug_cpu4+5+6+7` drops big cores one-by-one at 50 °C, providing a hard fail-safe for runaway heat.
  - `boost_limit`, `thermal_hbm_disabled`, `backlight-clone`, and GPU level (0/1/2) provide secondary levers: the panel brightness curve is aggressively pulled back beginning at 37 °C, while GPU DVFS is nudged down between 41 °C and 45 °C.
  - Modem uplink/downlink boost is halted at 48 °C to reduce RF heating.
- **Other notes**: Mirrors the per-camera variant; the difference is that this profile is invoked from the regional/non-performance thermal maps while `thermal-per-camera` handles the high-performance SKU list.

## thermal-per-camera.conf.txt
- **Scenario**: Performance SKU camera profile; identical logic to `thermal-camera.conf.txt` but applied when the device is in performance mode.
- **CPU scaling**: Matches the camera ladder (37–48 °C) for both clusters.
- **Thermal monitors**: Same battery, CCC, boost limit, BCL, GPU, HBM, backlight, and modem policies.
- **Other notes**: Differentiation happens in the thermal map rather than within the file itself.

## thermal-navigation.conf.txt
- **Scenario**: Navigation/Maps usage with screen-on and GNSS/RF activity.
- **CPU scaling**: Same 37–48 °C ladder as the camera profile for both clusters, preserving UI responsiveness.
- **Thermal monitors**:
  - Battery targets slightly higher (0.5 A baseline) acknowledging continual charging while driving.
  - GPU throttling retains three-step behaviour; backlight reductions mirror camera settings to protect the panel under sunlight.
  - Modem throttles at 48 °C to temper LTE power draw during navigation.
- **Other notes**: The per-navigation profile reuses these thresholds but shifts trigger points (see below).

## thermal-per-navigation.conf.txt
- **Scenario**: Performance SKU navigation policy.
- **CPU scaling**: Starts throttling later than the standard navigation config—triggers begin at 37 °C but clear values are higher (35 °C+) to reduce oscillation.
- **Thermal monitors**: Same as `thermal-navigation.conf.txt`, keeping the 0.5 A battery base and gradual backlight dimming.
- **Other notes**: Essentially a copy of the non-per variant, indicating Xiaomi prioritised identical behaviour even in performance mode.

## thermal-per-video.conf.txt
- **Scenario**: Performance video playback/recording.
- **CPU scaling**: Reuses the 37–48 °C ladder (like per-camera) for both clusters.
- **Thermal monitors**:
  - Battery targets start lower (~0.2 A) than the global video profile to keep SoC cool while maintaining high sustained clocks.
  - GPU, CCC, boost limit, BCL, HBM, backlight, and modem policies match the standard video configuration.
- **Other notes**: Differences from `thermal-video.conf.txt` are limited to the battery current curve.

## thermal-video.conf.txt
- **Scenario**: Global video capture/playback.
- **CPU scaling**: Identical to the normal profile for both clusters, giving a wide thermal envelope from 15 °C onward.
- **Thermal monitors**:
  - Battery current slope (0.2 A→1.5 A) is tuned for continuous recording—less aggressive than camera but stricter than navigation.
  - Maintains the full set of CCC, boost limit, BCL, GPU, HBM, backlight, and modem controls.
- **Other notes**: Pairs with `thermal-per-video.conf.txt` for performance mode in the thermal maps.

## thermal-class0.conf.txt
- **Scenario**: Benchmark / synthetic load (“class0”) mode where the device initially allows maximum clocks but still backs off quickly once true thermal load appears.
- **CPU scaling**:
  - Adds an early 15 °C stage letting `cpu4` sit at 2.25 GHz until 39 °C before cascading like the camera profile.
  - `cpu7` starts at 2.75 GHz, then trims through 2.46 GHz → 1.86 GHz → 1.40 GHz → 1.31 GHz → 1.08 GHz → 0.84 GHz.
- **Thermal monitors**:
  - Battery current targets start extremely low (~0.1 A) below 39 °C, ensuring charging is nearly halted while chasing benchmarks.
  - Otherwise matches the camera monitors, keeping CCC, boost limit, GPU throttling, and backlight control identical.
- **Other notes**: Used for performance-testing SKUs via the thermal map (`thermal-map.conf` entry 11 / 41).

## thermal-per-normal.conf.txt
- **Scenario**: Performance profile for general use.
- **CPU scaling**:
  - `cpu4` skips the 15 °C high-boost stage and only begins stepping at 39 °C, favouring sustained clocks (2.25 GHz) under moderate load.
  - `cpu7` likewise delays throttling until 39 °C, then follows the normal profile’s ladder.
- **Thermal monitors**: Identical to `thermal-normal.conf.txt`, including CCC, boost limit, GPU ladder, HBM, backlight, and modem controls.
- **Other notes**: The delayed entry point is the main difference, delivering a little extra burst performance before the same thermal ceilings kick in.

## thermal-normal.conf.txt
- **Scenario**: Global default profile with full sensor definitions (mirrors India normal apart from mid-frequency targets).
- **Sensor fusion**: Same `BAT_SOC` and `VIRTUAL-SENSOR0` equations as the India version, confirming the regional tweaks are primarily in thresholds rather than sensor math.
- **CPU scaling**:
  - `cpu4` triggers 15/41/43/45/48 °C with frequencies 2.25 GHz → 1.77 GHz → 1.48 GHz → 1.06 GHz → 0.71 GHz.
  - `cpu7` walks 2.75 GHz → 2.46 GHz → 1.86 GHz → 1.40 GHz → 1.08 GHz → 0.84 GHz (slightly higher than India midstep).
- **Thermal monitors**: Rich set identical to the camera profile, providing CCC, boost-limit, BCL, GPU ladder, HBM disablement, backlight restraint, and modem gating.
- **Other notes**: Serves as the base for `thermal-per-normal.conf` with shifted trip points.

## thermal-india-normal.conf.txt
- **Scenario**: Default day-to-day policy for India variants; includes sensor aggregation definitions.
- **Sensor fusion**:
  - `BAT_SOC` is simulated from `/sys/class/power_supply/battery/capacity` with 10 s polling to back the battery level limiter.
  - `VIRTUAL-SENSOR0` mixes seven thermistors with weighted contributions (quiet, CPU, battery, Wi-Fi, dual PA, charger). Weighting emphasises the PA (734) and cools via Wi-Fi/charger negatives, with a +2.169 °C compensation and 1 s polling.
- **CPU scaling**:
  - `cpu4` steps at 15/41/43/45/48 °C with corresponding frequencies 2.25 GHz → 1.77 GHz → 1.38 GHz → 1.06 GHz → 0.71 GHz.
  - `cpu7` starts at 2.75 GHz and settles through 2.46 GHz → 1.86 GHz → 1.31 GHz → 1.08 GHz → 0.84 GHz (slightly lower mid-step than the global profile).
- **Thermal monitors**:
  - Battery current targets span 0.4 A → 1.5 A with closer spacing (37/38/40/43/45/48/60 °C) to manage India’s warmer ambient assumptions.
  - Same CCC, boost limit (55 °C), GPU ladder, HBM disablement, backlight trims, and modem gating as the global normal profile.
- **Other notes**: This file seeds several other India-specific modes that omit the sensor definitions and simply reuse `VIRTUAL-SENSOR0`.

## thermal-india-video.conf.txt
- **Scenario**: Video capture/playback for India builds.
- **CPU scaling**: Identical step ladder to `thermal-india-normal.conf` for both clusters.
- **Thermal monitors**:
  - Battery targets trimmed (starting at 0.3 A) to prevent charging and playback heating simultaneously.
  - GPU retains gradual 0/1/2 throttling from 41 °C upward, ensuring smooth decoding but with safety.
  - Rest of the monitor set (CCC, boost limit, BCL, HBM, backlight, modem) aligns with India normal.
- **Other notes**: Balanced for sustained video recording in hot environments; battery slope differs from both normal and camera profiles.

## thermal-mgame.conf.txt
- **Scenario**: Global middle-game profile balancing performance and longevity for games.
- **CPU scaling**: Two-stage ladder identical to the India mgame file (1.77 GHz/1.86 GHz down to 0.71 GHz/0.84 GHz at 48 °C).
- **Thermal monitors**:
  - Battery current curve matches the India mgame file, implying hardware limits rather than region-specific regulation.
  - GPU capped to level 2 at 48 °C; other monitors track the standard set (CCC, BCL, HBM, backlight, modem).
- **Other notes**: Only deviation from the camera/normal templates is the simplified CPU ladder, showing Xiaomi expects quick thermal saturation while gaming.

## thermal-india-mgame.conf.txt
- **Scenario**: Region-specific “middle game” thermal policy for India, reflecting stricter regulatory or ambient expectations.
- **CPU scaling**:
  - Both `cpu4` and `cpu7` collapse from their mid-boost clocks (1.77 GHz / 1.86 GHz) straight to their floor (0.71 GHz / 0.84 GHz) once 48 °C is reached, trading performance for safety during long gaming sessions.
- **Thermal monitors**:
  - Battery current targets are higher than the global mgame profile (starting at ~0.6 A), implying regional firmware allows more draw at moderate temps but still caps at ~1.5 A by 60 °C.
  - GPU is pinned to level 2 only after 48 °C instead of gradual reduction, meaning the GPU can run freely until the hard trip.
  - CCC, BCL, HBM, backlight, and modem controls mirror the global mgame defaults.
- **Other notes**: Shares structure with `thermal-mgame.conf` but features slightly different numeric tuning for battery and GPU entries.

## thermal-tgame.conf.txt
- **Scenario**: Global turbo game limiter akin to the India tgame file.
- **CPU scaling**: Single 50 °C trip provides an emergency drop to 0.71 GHz / 0.84 GHz, clearing at 47 °C.
- **Thermal monitors**: Same mgame-style battery ramp, direct jump to `temp_state` 0xBC0001, GPU lock to level 2 at 48 °C, plus BCL/HBM/backlight/modem safeguards.
- **Other notes**: Serves as a catch-all for the most demanding 3D titles when other profiles can’t keep temps in check.

## thermal-india-tgame.conf.txt
- **Scenario**: India turbo/thermal game limiter; aggressive protection for extreme loads.
- **CPU scaling**: Single trigger at 50 °C forcing `cpu4`→0.71 GHz and `cpu7`→0.84 GHz until cleared at 47 °C.
- **Thermal monitors**:
  - Battery limits identical to mgame (0.6 A→1.5 A ramp).
  - `temp_state` jumps straight to 0xBC0001 at 52 °C, skipping intermediate warnings.
  - GPU locked to level 2 once 48 °C is hit, discouraging GPU turbo while CPU already clamped.
  - BCL, HBM, backlight, modem gating mirror the mgame logic.
- **Other notes**: Called repeatedly in `thermal-map-india.conf`, indicating many turbo game states fallback to this hard clamp.

## thermal-nolimits.conf.txt
- **Scenario**: Marketing/benchmark “No limits” mode that largely disables throttling until extremely high temps.
- **CPU scaling**: Single trigger at 51 °C (clear at 49 °C) pushing both clusters straight to their floor frequencies (0.71 GHz / 0.84 GHz) only as a last resort.
- **Thermal monitors**:
  - Battery current curve is more relaxed (~0.4 A → 1.5 A) but still present.
  - `temp_state` only signals at 55 °C, delaying UI warnings.
  - GPU is nudged down a single level at 48 °C; no CCC or backlight controls exist here, indicating the user manually opted into risk.
- **Other notes**: Should be used sparingly; lack of CCC means all big cores stay online even near 80 °C package temps.

## thermal-map.conf.txt
- **Scenario**: Global (non-India) thermal map.
- **Key observations**:
  - Baseline index 0 points to `thermal-normal.conf`; high/ extreme/ videochat profiles (1/2/4) reference configs missing from this set.
  - Performance/per- entries at 30+ mirror the global `per-*` configurations, with class0 and tgame reused frequently for stress scenarios.
  - Camera (12), mgame (20/50), navigation (19/49), and video (21/51) entries align with the configs provided here.
- **Other notes**: Comparing the two maps highlights how India firmware swaps in `thermal-india-*` counterparts for most multimedia scenes.

## thermal-map-india.conf.txt
- **Scenario**: Region-specific lookup table mapping thermal-engine scene IDs (0–51) to configuration files.
- **Key observations**:
  - Default (0) points to `thermal-india-normal.conf`; performance variants (30/38) use per-* files when present.
  - Multiple indices (9, 13, 16, 39, 43, 46) reuse `thermal-india-tgame.conf`, underscoring its role as the emergency cap for various high-stress states.
  - Several references (`thermal-phone.conf`, `thermal-youtube.conf`, `thermal-arvr.conf`, `thermal-4k.conf`, `thermal-8k.conf`) are not included in this dump, suggesting they either match global variants or were not extracted.
- **Other notes**: Useful for understanding when MIUI swaps between global and India-tuned profiles.

Overall, the configuration set reveals a layered thermal strategy: virtual sensor fusion feeds deterministic stepwise CPU governors (`algo_type ss`), while a family of monitor blocks moderates ancillary subsystems (battery charging, GPU DVFS, display brightness, modem activity). Regional India variants mostly reuse the global logic but tighten mid-frequency targets and adjust battery current slopes to cope with higher ambient temperatures or regulatory requirements. Performance (“per-”) and no-limits profiles primarily delay throttling thresholds rather than removing safeguards altogether, ensuring failsafes like CCC hotplug and BCL remain in place even when the user opts into less restrictive modes.
