# Mission Planning

The Mission Planner is where you build, edit, and upload autonomous missions. It covers manual waypoints, area and corridor surveys, terrain-aware altitude planning, and multi-format export. Every mission is organized into groups, so a large plan stays readable instead of becoming one flat list of hundreds of waypoints.

![Mission planner with a survey grid on satellite imagery, the survey panel, and the altitude profile](screenshots/mission-planning-overview.png)

For laying out survey areas and corridors on a dedicated full-window map, see the [[Area Editor|Area Editor]]. Drawing there and choosing **Send to mission** drops the result into this planner as survey groups.

## Groups

Every waypoint belongs to a group. A group is either a manual group (waypoints you place by hand) or a survey group (waypoints generated from a polygon or centerline). Groups give each part of a mission its own identity.

Each group header shows:

- A colored swatch. Click it to recolor the group on the map and in the list.
- The group name. Double-click to rename.
- A visibility checkbox to show or hide that group on the map without removing it.
- Per-block stats: total distance, estimated flight time, and ground sample distance for survey groups.
- A per-group action to upload only that group to the flight controller, or save only that group to a file.
- An Edit button on survey groups that reopens the group in the Survey panel for live editing.

ArduPilot holds a single flat mission, so on upload all visible groups are flattened into one contiguous waypoint list. Downloading a mission from the vehicle brings it back as one imported group.

![Two colored survey groups in the waypoint list, each showing distance, time, and GSD](screenshots/mission-groups.png)

### Undo, redo, and autosave

The planner keeps a full edit history. Use the undo and redo buttons in the toolbar, or Cmd/Ctrl+Z and Cmd/Ctrl+Shift+Z. The working mission is also autosaved continuously, so if the app closes mid-plan it is recovered on the next launch.

## Manual waypoints

Use the Survey button's neighbours on the map toolbar to place waypoints by hand. For air vehicles the first waypoint also prepends a takeoff command so the mission is immediately uploadable. Ground and surface vehicles skip the takeoff.

## Area surveys

Click the Survey button on the map toolbar, then draw a polygon. ArduDeck fills the polygon with a flight pattern and computes the camera coverage.

Patterns:

- **Grid**: parallel back-and-forth scan lines.
- **Crosshatch**: two perpendicular grid passes for higher photo density and better 3D reconstruction.
- **Circular**: concentric rings around the centroid.
- **Spiral** and **Perimeter + Fill**: ground-vehicle patterns for rovers and mowers.

### Plan by altitude or GSD

Surveyors think in ground sample distance, not altitude. Switch Plan by to **GSD** and type a target in cm per pixel. ArduDeck back-solves the altitude from your camera and keeps it in sync. Switch back to **Altitude** to drive the height directly.

The survey panel shows live job numbers as you tune: photo count, line count, flight distance and time, covered area, estimated number of batteries, and an approximate captured-data size.

![Survey panel set to plan by GSD, with camera, overlap, pattern, and the live stats block](screenshots/survey-gsd-planning.png)

### Overlap, angle, and altitude reference

Front and side overlap, grid angle, and overshoot live under Advanced. Altitude Reference selects the frame the waypoints fly in:

- **Relative**: height above the home position.
- **Terrain**: height above the terrain at each point.
- **ASL**: height above mean sea level.

### Crosshatch at two heights

For photogrammetry it helps to fly the two crosshatch directions at two different altitudes. With the crosshatch pattern selected, set the second-pass altitude offset as a percentage of the relative height. The perpendicular pass then flies higher, which improves 3D reconstruction.

### Terrain follow

Separately from the altitude reference, the survey panel has a **Terrain follow** checkbox. ArduDeck samples a DEM at every survey waypoint and bakes ground elevation plus your AGL height into absolute altitudes, so the aircraft holds its height above terrain across a slope **without needing a terrain database on the flight controller**. The Terrain altitude reference, by contrast, relies on the FC's own terrain data.

### Battery auto-split

When a survey is longer than one battery, the panel offers to split it into one battery-sized flight per sortie. Each flight becomes its own group with its own takeoff and return, independently uploadable from the list.

### Split across the fleet

With two or more vehicles connected in [[Multi-Vehicle|multi-vehicle]] mode, a survey can be split across the fleet instead: each vehicle gets its own contiguous slice, with an optional altitude step between vehicles.

### Watching the survey fly

Once the mission is running, the map tints the plan as it is flown: the flown path is highlighted and a summary chip shows percent complete and a live ETA. Survey groups whose generator exposes its coverage cells additionally tint each cell as untouched, in progress, or completed, and get a **Replay** button that animates how the plan was built, from area decomposition through routing to the final tracks.

## Corridor surveys

Corridors are linear surveys that follow a path rather than fill an area: roads, railways, power lines, pipelines, and motorways. Open the Survey button's type menu, choose **Corridor survey**, then click **Draw Centerline** and trace the path. ArduDeck lays parallel flight strips along it. A corridor can also fork: **Add branch** draws a branch centerline off the main one, so a junction or a side road becomes part of the same survey.

Corridor settings:

- **Mode**: Plane or Copter. Plane adds end overshoot and racetrack turn waypoints at sharp bends, so a fixed wing has room to turn without cutting the corner. Copter turns on the spot, so it skips both.
- **Width** and **Strips**: the swath width, and the number of parallel strips. An odd strip count rides the centerline, an even count straddles it.
- **Side offset**: shift the whole strip bundle to one side of the centerline.
- **Max turn angle**: bends sharper than this get the racetrack turn waypoints in Plane mode.
- **Flip legs** and **Invert path**: reverse the strip order or the travel direction.

![Corridor survey following a road, with parallel strips and a racetrack turn at a bend](screenshots/corridor-survey.png)

## Panorama capture

Panorama capture is for subjects that are lines rather than areas: a shoreline, a dam face, a row of buildings. You draw the **subject** itself, and ArduDeck computes a flight path beside it that keeps the camera on it the whole way.

![A shoreline subject drawn as a spline with tangent handles, the computed flight path beside it with camera sight lines](screenshots/panorama-capture.jpg)

Open the Survey button's type menu and choose **Panorama capture**, then click along the subject. The line is a spline:

- **Click a point to select it** - its tangent arms appear. Drag the square arm handles to shape the curve through that point; right-click an arm to reset it.
- **Drag a point** to move it, right-click to delete it, and click a faint midpoint dot or the dashed line to add a point.
- Edits update the computed plan live.

From the subject, ArduDeck derives everything else:

- The **flight path**, offset to your chosen side (**Fly on** left or right) at the **Standoff** distance.
- **Camera headings** at every waypoint, aiming at the nearest point of the subject. Dashed sight lines on the map show what each waypoint looks at.
- **Photo spacing** from your camera, the standoff and altitude (slant range), and the front overlap.
- **Yaw commands** whose turn rate is spread across each leg, so the camera pans smoothly along the subject instead of stepping at each waypoint.

On Copter, set `WP_YAW_BEHAVIOR` to 0 so the mission's yaw commands control the camera heading; the panel reminds you when it applies. Panorama is line-based, so area-only settings (patterns, grid angle) do not apply to it.

## Import an area from a GIS file

Instead of tracing a boundary by hand, import it. ArduDeck reads **KML**, **KMZ**, **GeoJSON**, and **Shapefile** files (a bare `.shp` or a zipped `.shp` + `.prj` bundle, reprojected automatically) and creates one survey group per polygon, with inner rings kept as no-fly holes. The map fits to the imported area so you can start tuning immediately.

## Surveyed points

Sites are often measured before they are flown: someone walks the ground with an RTK pole and hands over a list of coordinates. The planner takes that list as pasted text.

![The Surveyed points dialog with a pasted list and 8 points recognized](screenshots/surveyed-points.jpg)

Open the **Guides** button on the mission toolbar and choose **Points...**. Paste the measurements, one point per line, latitude first. The parser is deliberately tolerant:

- Optional labels before or between the numbers (`P1; 48,66430; 10,69520` or `corner_ne 48.66505 10.69570`).
- Decimal commas as well as decimal points.
- Semicolon or tab separated CSV columns, or free-form spacing.
- Trailing columns such as altitude or fix quality are ignored.
- Comment lines (`#`) and headers are skipped and reported by line number.

The dialog shows how many points were recognized as you paste. Then choose:

- **Markers** - the points land on the mission map as numbered pins in the set's color. Click a pin for its label and full-precision coordinates.
- **Connected polygon** - the points become a boundary outline in measurement order, and the guides list offers **Plan** to load it straight into the survey panel.

Surveyed points are deliberate measurements, so unlike GIS file imports they are never simplified.

## Flight preview

Flight preview plays the planned mission on the map before anything is uploaded, so you can see what the aircraft and the camera will actually do. It is a kinematic playback of the mission's own commands, not a simulation.

![Flight preview playing a shoreline mission, camera cone on the map and the timeline below](screenshots/flight-preview.jpg)

Click **Preview** in the map toolbar. A preview panel docks next to the altitude profile:

- Pick a **waypoint group** to preview, or the entire mission.
- **Play/pause**, playback speed (1x, 4x, 10x), and a draggable timeline. Purple ticks mark where camera behavior changes.
- On the map, a drone gizmo flies the route with a camera cone showing where the camera points at every moment. Yaw commands slew the cone at their commanded rate, and ROI commands track their target, so a stepped or smooth camera pan in the preview reflects exactly what the mission will fly.

The preview opens paused at 0:00; nothing plays until you press play.

## Terrain and altitude

The Altitude Profile panel plots your route against the terrain underneath it, with the safe altitude buffer drawn in as a dashed line.

The profile is **altitude-frame aware**: relative, terrain, and ASL waypoints are each converted to true height above sea level before plotting, so a mission that mixes frames draws where it will actually fly. Segments through terrain-frame waypoints follow the ground's undulation rather than a straight line. The vertical axis reads as altitude above home, with an ASL scale alongside once terrain data is loaded, and every waypoint label includes its height above ground (AGL).

Working the profile:

- **Scroll to zoom** in on any part of the route (the zoom centers on your cursor), **drag to pan**, and **Reset zoom** to see the whole mission again.
- On normal missions, each waypoint is a draggable dot: **drag it vertically to change its altitude** (in the waypoint's own frame), or click it to select the waypoint in the table. Dots are colored by command type (takeoff, land, RTL, loiter, spline).
- On very large surveys the profile switches to a lighter line view: hover to inspect any point's altitude and AGL, click to select the nearest waypoint.

When the route dips below the safe altitude, ArduDeck flags a terrain collision and offers a one-click fix:

- The terrain collision indicator in the toolbar opens the Auto Adjust dialog.
- The upload confirmation also offers Fix Altitudes before you send an unsafe mission.

Auto Adjust raises waypoints to clear terrain, and where simply raising them is not enough to clear a ridgeline, it inserts intermediate waypoints to carve a safe corridor above the ground.

Terrain elevation comes from an online DEM (Copernicus data via Open-Meteo, no API key), sampled along the route and cached.

## Save, export, and upload

The Save menu in the toolbar covers every destination for a plan:

- **Save to Library**: keep the whole plan inside ArduDeck, groups and surveys intact and editable.
- **Waypoints file (.waypoints)**: QGC WPL format, compatible with ArduPilot and Mission Planner.
- **QGC Plan (.plan)**: QGroundControl plan format.

Use **Open** to load a mission from a file. Upload to the flight controller with the FC upload button, or upload a single group from its header. File operations use disk and folder icons, and flight controller transfers use up and down arrows, so the two are easy to tell apart.

### Upload gate

The planner tracks whether the mission on the vehicle matches what is on screen. After any edit the mission is marked **NOT UPLOADED**, and the Start action gates on it, offering **Upload & Start** in one step so the vehicle cannot fly a stale plan. Uploads also show a preview first: the flattened waypoint list, feasibility flags, and which groups are included, before anything is sent.

## Related

- [[Map Overlays]] for weather, airspace, and DIPUL geozones on the planning map.
- [[Safety and Failsafe]] for arming checks and geofence.
