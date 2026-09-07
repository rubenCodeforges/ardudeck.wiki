# Custom Frame Physics

ArduPilot's built-in SITL physics is generic: a well-tested stock quad that knows nothing about your actual aircraft. A **custom frame description** hands ArduDeck's own physics engine the real numbers for your build, so the simulator flies like the aircraft you are going to fly, not a placeholder. It matters most for non-quad frames (hexa, octa, octaquad) and for heavy-lift copters, where mass, prop area, and battery behavior are wildly different from a stock quad.

This page covers what the frame file is, why it matters, how to create or import one, which fields to get right, and how to confirm it worked. For the rest of the 3D world (payloads, failures, obstacles, FlightGear), see [[Simulator]].

## What a custom frame is

A custom frame is a small JSON definition of your airframe's physical and electrical properties: mass, motor-to-motor size, number of motors, total propeller disc area, and a battery block. ArduDeck saves these for you and loads one into SITL at launch (via `--model`). It feeds two things:

- **ArduPilot SITL** picks the motor mixer and layout from the motor count (quad, hexa, octa).
- **The ArduDeck engine**, ArduDeck's own physics model, reads the full set of numbers to compute lift, hover throttle, drag, and battery behavior for your specific build.

## Why it matters: two physics engines

The **Physics engine** toggle in the **Physics & Frame** card (copter only) switches what computes the flight:

- **Built-in** runs ArduPilot's own SITL model, the standard physics every ArduPilot developer relies on. It ignores the custom frame's electrical detail.
- **ArduDeck engine** starts from a faithful port of ArduPilot's own motor and frame math, so it flies the same, then adds what the built-in model does not simulate at all: battery **voltage sag** under load, **thrust fade** as voltage sags, a correct **hover throttle** from your mass and disc area, **momentum drag**, realistic **endurance**, plus heavy-lift extras (swinging slung payload, live motor and sensor failures, ground effect, terrain, wind).

The catch: the ArduDeck engine needs a frame to describe the aircraft. Run it with **no matching custom frame** and it falls back to a hardcoded 4-motor quad. On a real quad that is merely inaccurate; on a hexa or octa the 4-motor mixer fights the airframe and the aircraft oscillates in the 3D world. ArduDeck now **auto-generates a motor-count-matched default** from your selected Frame/Model (scaling mass, disc area, battery, and current proportionally so hover throttle stays balanced), but that is still a scaled guess. A real custom frame with your true numbers is far more accurate, and it is the only way to get correct sag, fade, and endurance for your pack.

## Creating or importing a frame

Everything is in the **SITL Simulator** tab, in the **Physics & Frame** card.

1. Expand **Custom Frame Physics**. The header shows how many frames you have saved, plus an **ACTIVE** badge once one is in use.
2. Start a frame one of two ways:
   - **+ New from template...** opens a dropdown of starting points:
     - **Small Quad (default)** for a light quad.
     - **Hexa (medium cinema)** for a mid-size six-motor rig.
     - **Heavy-lift Octa (Callisto class)** for a ~32 kg industrial octo, ready to fly with a slung load.
     - **Heavy Industrial Octa 14S** for a 60 kg, 14S-class lifter, also ready to fly.
   - **Import JSON** loads a frame file you already have.
3. Name the frame, edit the fields for your build, and click **Save**.
4. In the saved list, click **Use**. A toast confirms it is active and notes that the **Frame/Model** dropdown was auto-set to match the motor count (quad, hexa, octa), so ArduPilot's mixer parameters line up with your physics. **Stop using** clears it.
5. Under **Physics engine**, tick **ArduDeck engine**.
6. Click **Start SITL & Open 3D World**.

The active frame loads via SITL's `--model` argument **on the next start**. If SITL is already running, stop and restart it to apply a change. Each saved-frame row also has **Edit**, **Export JSON** (for sharing or backup), and **Delete**.

## The fields that matter

The editor exposes every field, grouped into Physical, Battery, Reference, and Motors. A handful drive the physics you actually feel.

### Physical

| Field | Unit | What it does |
|-------|------|--------------|
| `mass` | kg | All-up weight (include battery and payload). Drives thrust-to-weight and hover throttle. |
| `diagonal_size` | m, motor-to-motor | Distance between opposite motors. Sets arm span and the moment of inertia. |
| `num_motors` | 4 / 6 / 8 | Match your frame class. Picks the SITL mixer and keeps parameters consistent. |
| `disc_area` | m^2, **total** prop disc | Combined swept area of **all** props. The biggest lever on lift and hover throttle. |

`disc_area` is the **total** disc area across every motor, in square meters, not one prop and never a survey area unit like hectares. For one propeller the disc area is `pi * r^2` (`r` = prop radius = half the diameter); multiply by the motor count for the total.

### Battery

| Field | Unit | What it does |
|-------|------|--------------|
| `maxVoltage` | V, full charge | Pack voltage at 100%. A 6S Li-ion is 25.2 V; a 14S is ~58.8 V. Critical for high-voltage builds. |
| `battCapacityAh` | Ah | Pack capacity. Drives endurance. A 4000 mAh pack is 4.0 Ah. |
| `refBatRes` | ohms, internal | Battery internal resistance. Larger means more voltage sag under load. |

### Motors and Reference (tuning)

The **Motors** group (`hoverThrOut`, `pwmMin`/`pwmMax`, `spin_min`/`spin_max`, `slew_max`, `propExpo`, `mdrag_coef`) and the **Reference** group (`refSpd`, `refAngle`, `refVoltage`, `refCurrent`, `refAlt`, `refTempC`, `refRotRate`) fine-tune the model. The one to sanity-check is `hoverThrOut` (0 to 1): a well-matched mass and disc area should put it roughly between 0.35 and 0.55. Pinned near 0.1 or 0.9 means your mass or disc area is off. `propExpo` is about 0.5 for typical multirotor props, and `mdrag_coef` (momentum drag) is fine at the default 0.10 for most frames.

## Worked example: a 7-inch long-range quad

Start from **Small Quad (default)** and change:

- `num_motors`: **4**
- `mass`: **0.7** kg (all-up, with the pack)
- `diagonal_size`: **0.3** m (a 7-inch frame is about a 300 mm wheelbase)
- `disc_area`: **0.10** m^2. A 7-inch prop is 0.178 m across, so `r` = 0.089 m and one disc is `pi * 0.089^2` = 0.025 m^2. Four of them is about **0.10** m^2.
- `maxVoltage`: **25.2** V (6S, 6 x 4.2 V)
- `battCapacityAh`: **4.0** (a 4000 mAh Li-ion pack)
- `refBatRes`: **0.03** ohms

Save, click **Use**, tick **ArduDeck engine**, and launch. A hard punch-out will now sag the pack and fade thrust, and endurance tracks a real 6S Li-ion instead of a stock 3S quad.

For heavy builds, the **Heavy-lift Octa (Callisto class)** (32.5 kg, 1.82 m^2 disc) and **Heavy Industrial Octa 14S** (60 kg, 2.5 m^2 disc) templates already carry realistic numbers, both with a slung load, so they are a fast way to see the engine's heavy-lift behavior.

## Verifying it worked

Open the 3D world and check three things:

1. **The airframe matches your numbers.** The 3D model is built procedurally from the frame geometry: `num_motors` sets the arm count, `diagonal_size` sets the arm span, and `disc_area` sets the prop size. Eight arms with big props means your octa loaded; four small ones on an octa build means the wrong frame is active.
2. **The scale reads true.** The labelled range rings are drawn to real scale, so a 1.6 m octa genuinely dwarfs a 0.3 m quad.
3. **The battery behaves.** Pull hard on the throttle and watch the voltage sag, then recover. Toggle **X-ray** (top right of the 3D world) to see the force budget (thrust per motor, weight, drag, net force) and confirm the aircraft has the authority your numbers imply.

## Tips and pitfalls

- **Match `num_motors` to your frame class.** The top cause of a wobbling non-quad. Activating a frame auto-syncs the Frame/Model dropdown, so let it.
- **Get `mass` and `disc_area` right first.** Together they set hover throttle and available thrust.
- **`disc_area` is total, in m^2.** Sum every prop's disc; it is not one prop and not hectares.
- **`diagonal_size` is motor-to-motor, in meters.** Not the frame's size in inches.
- **The battery block drives sag and endurance.** Raise `refBatRes` for a tired or high-C-rate pack.
- **Restart SITL after changing the active frame.** It loads on the next start.
- **Copter only, for now.** Planes and rovers still fly on the built-in model.
