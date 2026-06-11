# PID Tuning

The PID Tuning tab lets you adjust proportional, integral, derivative, and feedforward gains for each axis. ArduDeck auto-detects your PID parameter scheme based on firmware version and shows the correct parameters.

## Layout

Three columns: **Roll**, **Pitch**, and **Yaw**. Each column has sliders for the available gains. At the top, **Quick Presets** (Beginner, Freestyle, Racing, Cinematic, Stock) apply a tuning style instantly. You can also save and load your own profiles under **My Presets**.

![PID Tuning tab with Quick Presets and Roll, Pitch, Yaw gain sliders](screenshots/msp_pid_tuning.png)

## Gain Types

Each slider shows a friendly label and a hint describing its effect:

| Gain | Label | What It Does |
|------|-------|--------------|
| P (Proportional) | P - Response | Controls response speed. Higher = snappier response |
| I (Integral) | I - Stability | Keeps the aircraft on target. Higher = more stable hover/hold |
| D (Derivative) | D - Smoothness | Dampens oscillation. Higher = smoother stops |
| FF (Feedforward) | -- | Anticipates stick commands. Available on modern firmware only |

## PID Schemes

ArduDeck detects the correct parameter scheme automatically:

| Firmware | Parameters | Feedforward |
|----------|-----------|-------------|
| ArduCopter 3.5+ | `ATC_RAT_RLL_P/I/D/FF` | Yes |
| ArduCopter < 3.5 | `RATE_RLL_P/I/D` | No |
| ArduPlane | `RLL2SRV_P/I/D` | No |
| QuadPlane VTOL | `Q_A_RAT_RLL_P/I/D/FF` | Yes |

If the scheme can't be detected, a warning is shown with the option to fetch parameters manually.

## QuadPlane: VTOL and fixed-wing controllers

A QuadPlane runs two control-law sets on one autopilot: the multicopter rate controller used in hover and VTOL (`Q_A_RAT_*`), and the fixed-wing controller used in forward flight (`RLL_RATE_*` on modern ArduPlane, `RLL2SRV_*` on older firmware). They are tuned separately.

When ArduDeck detects both sets on the board, the PID tab shows a **VTOL / Fixed-wing** switch. Pick which controller you want to tune and the sliders, presets, and saved profiles all follow your choice, so you can tune both without leaving the page. On any other vehicle the switch is hidden, since only one controller set exists.

The switch defaults to VTOL. The subheader shows which parameter family is currently live.

## Quick Presets

Click **Quick Presets** to apply a tuning style instantly. Each preset adjusts all PID gains across all axes to a known-good starting point.

## Custom Profiles

Click **My Profiles** to save your current PID values as a named profile. You can load saved profiles later to quickly switch between tuning configurations.

## Tips

- **Start conservative** -- Begin with lower P values and increase until the vehicle responds well without oscillation
- **Use AutoTune** -- For most users, the AutoTune flight mode is the best way to get a good PID tune. Fly in AutoTune mode and the flight controller tunes itself in the air
- **Reset to Defaults** -- The reset button restores factory PID values if you need a clean starting point