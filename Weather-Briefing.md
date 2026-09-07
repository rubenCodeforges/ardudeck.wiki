# Weather Briefing

The Pre-Flight Weather Briefing turns the scattered checks every pilot runs before a flight into one clear verdict. It briefs a specific site, your field, not your city, with launch gates for wind and precipitation, plus the two things most briefings skip: geomagnetic activity, because a Kp storm degrades RTK fixes and compasses, and the local magnetic declination.

![The briefing for a field site: NO GO verdict, launch gates, and the geomagnetic panel](screenshots/weather-briefing.jpg)

The briefing is a cargo: install **Pre-Flight Weather Briefing** from the Cargo Bay (see [[Hangar and Cargo]]), and the Weather view appears in the left sidebar.

It needs an internet connection: forecasts come from Open-Meteo, geomagnetic data from NOAA SWPC, and declination from the WMM2025 model.

## Picking the site

The header shows which site is being briefed:

- **Vehicle position** is used automatically when a connected vehicle has a fix.
- **Change location** opens a map picker: click to drop the point, drag the pin to refine, search a place, or type exact coordinates.

**Refresh** re-fetches the forecast for the current site.

## The verdict

The top card gives the answer first: current temperature and condition, and a **FLIGHT CONDITIONS** verdict of **GO** or **NO GO**. On a NO GO it says why in one line, for example "One or more parameters exceed safe limits. Do not launch."

## Launch gates

Each gate shows its current value on a colored band (green, amber, red) so you can see not just pass/fail but how much margin is left:

| Gate | What it checks |
|------|----------------|
| **Gusts** | Peak gust speed |
| **Wind** | Sustained wind speed |
| **Precip** | Precipitation amount |
| **Precip chance** | Probability of precipitation |
| **Visibility** | Horizontal visibility |

A wind rose next to the gates shows live direction and gust, with the compass heading spelled out ("Wind from S, 180 degrees").

## Context

Below the gates: temperature, cloud cover, and pressure, plus a daylight bar showing how much flyable light is left ("Ends ~08:30 if launched now, 11 h 17 min before sunset" style).

## Geomagnetic activity

RTK and compasses care about space weather, so the briefing includes it:

- **Geomagnetic activity** shows the current Kp index with its G-scale storm level and a plain label (Quiet, Active, Storm).
- **72h forecast peak** shows the highest Kp expected in the next three days and when it arrives, so a briefing can flag trouble scheduled for tomorrow's flight, not just right now.
- A **Forecast Kp (72h)** chart shows the full curve.

Why it matters: elevated Kp disturbs the ionosphere, which slows or breaks RTK convergence, and it deflects the magnetic field, which compasses feel directly. A red-line day for Kp is a bad day to trust a compass-critical or RTK-critical operation, even in perfect wind.

The briefing also reports the site's **magnetic declination** from the WMM2025 model.

## See also

- [[Hangar and Cargo]] for installing the briefing
- [[RTK and NTRIP]] for the corrections the geomagnetic panel is protecting
- [[Map Overlays]] for weather radar on the telemetry map itself
