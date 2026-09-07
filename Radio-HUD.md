# Radio HUD

The Radio HUD is an ArduDeck widget for EdgeTX radios: it puts a live HUD on the transmitter's own screen, drawn in ArduDeck's visual language from the telemetry the radio already receives. Armed state, flight mode, attitude, battery, GPS, link quality, and the vehicle's status messages, readable from the radio in your hands with no laptop in the loop.

**Location:** left sidebar > **Radio HUD**.

## What the widget shows

The top bar (armed state, flight mode, TX battery, link quality) and the message ticker at the bottom (the vehicle's INFO/WARN status texts) are fixed. Everything between them is yours to arrange out of tiles:

![The Radio HUD preview on a TX15 screen model: map tile, compass, and home distance](screenshots/radio-hud-preview.jpg)

Attitude ball, Speed, Alt / Vspd, GPS, Wind, Battery, Home (distance and bearing), Compass, Flight Timer, Signal, TX Battery, Throttle, IMU Temp, Rangefinder, Position, Map, and Mission WP.

## Pages and layout editing

The HUD is organized as **pages** you flip through on the radio: for example a map page for the flight out and an instruments page for the work overhead. In the Radio HUD tab:

![Editing a page: drag and resize tiles on the grid, add tiles from the list](screenshots/radio-hud-editing.jpg)

1. Pick your radio model in the preview dropdown (for example **TX15 (480x320)**). The preview models that radio's actual screen, so what you see is what the radio renders.
2. Use the numbered tabs to switch pages, **+** to add one, **x** to remove one.
3. Click **Edit layout**, then add tiles from the tile list, drag to move, and resize with the corner handle. Positions snap to an 8 px grid.
4. A **Preset** dropdown offers ready-made page layouts as starting points.
5. The preview can play a **Sample flight** so every tile shows moving values while you design.

The widget renders in a **Dark** or **Light** theme. Color screens get the full treatment; transflective black-and-white screens (the sunlight-readable kind) get their own high-contrast rendering, and different screen geometries are handled by the same tile layout.

## Widget config

| Setting | Notes |
|---------|-------|
| **Vehicle name** | Shown in the ticker corner. **Load from vehicle** fills it from the connected aircraft. |
| **Cells (S)** / **Capacity (mAh)** | Leave on `auto` to detect from telemetry, or pin them for a specific pack. |
| **Low (V/cell)** / **Critical (V/cell)** | Per-cell voltage thresholds for the battery tile's warning colors. |
| **Demo mode on the radio** | The widget plays a canned flight on the radio itself, for testing a layout with the aircraft off. |

![A second page with attitude ball, signal, and battery tiles](screenshots/radio-hud-page2.jpg)

## Field maps

The Map tile can draw a real satellite map on the radio. The **Field maps** card generates the map images for your flying site: search a place or click **Use vehicle position**, then **Generate**. The circle shows the area covered (about 1000 m across at the default zoom).

## Installing on the radio

1. Connect the radio via USB and choose **USB Storage (SD)** on the radio's prompt.
2. The status bar at the bottom of the Radio HUD tab detects the card; until then it reads "No radio detected - plug in via USB, choose USB Storage (SD)".
3. Writing the layout puts the widget, your pages, and any generated field maps on the SD card. **Load from radio** pulls the current setup back into the editor, **Rescan** re-detects the card, and **Eject** unmounts it safely.
4. On the radio, add the ArduDeck widget to a screen. On touch EdgeTX UIs (TX15 and similar) widget arrangement lives under **App layout**, not the classic Screens > Layout path.

## Voice

The widget shares its voice with the app: the same voice that announces mode changes, warnings, and events in ArduDeck speaks them from the radio too, so bench and field sound the same. The app-side announcements have a mute toggle in the ArduDeck header.

## See also

- [[Receiver]] for RC protocol setup and live channel view
- [[OSD Tool]] for on-video OSDs rather than the radio screen
