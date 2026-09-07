# ArduDeck

ArduDeck is a cross-platform ground control station for ArduPilot, PX4 (experimental), Betaflight, and iNav flight controllers. It replaces the legacy Mission Planner (C#/.NET WinForms) with a modern Electron + React desktop app. Connect via USB serial, TCP, or UDP, configure your vehicle, plan missions, flash firmware, and monitor telemetry in real time.

## Supported Firmware

| Firmware | Protocol | Support Level |
|----------|----------|---------------|
| ArduPilot (Copter, Plane, VTOL, Rover, Boat, Sub) | MAVLink v1/v2 | Full configuration, mission planning, telemetry |
| PX4 (experimental) | MAVLink v2 | Flight modes, configuration tabs, parameters, missions, ULog analysis, in-app SITL (see [[PX4 Support]]) |
| iNav | MSP v1/v2 | PID/Rates/Modes, servo mixer, OSD, firmware flash |
| Betaflight | MSP v1/v2 | PID/Rates/Modes, firmware flash |
| Legacy boards (iNav < 2.1, Betaflight < 4.0, Cleanflight) | CLI over MSP | CLI-powered GUI |

## Quick Links

| Topic | Description |
|-------|-------------|
| [[Getting Started]] | Download, install, connect your flight controller |
| [[Mission Planning]] | Grouped waypoints, survey grids, corridor surveys, GIS import, terrain-aware altitudes |
| [[Area Editor]] | Full-window map for drawing survey areas and corridors, with a live briefing and send to mission |
| [[Multi-Vehicle]] | Fly a fleet: the multi-vehicle engine, fleet view, group commands, survey split |
| [[Simulator]] | Fly SITL in a live 3D world, with a heavy-lift physics engine, payload swing, live failures, and a FlightGear viewer |
| [[RTK and NTRIP]] | Built-in NTRIP client for centimeter RTK corrections, fleet-wide in multi-vehicle mode |
| [[Hangar and Cargo]] | Optional cargo loaded straight into the app: browse, activate, and update from the built-in Hangar |
| [[Weather Briefing]] | Pre-flight go or no-go: launch gates, geomagnetic Kp forecast, and declination for a map-picked site |
| [[PX4 Support]] | Experimental PX4 support: modes, configuration tabs, parameters, ULog analysis, in-app PX4 SITL |
| [[Radio HUD]] | The ArduDeck HUD widget on an EdgeTX radio screen, built from tile pages in the Radio tab |
| [[Configuration]] | Overview of all configuration tabs and how routing works |
| [[PID Tuning]] | Tune P/I/D/FF gains per axis |
| [[Rates]] | Configure rate curves and expo |
| [[Flight Modes]] | Assign flight modes to switch positions |
| [[Receiver]] | Select RC protocol, view live channels |
| [[Serial Ports]] | Assign protocols to serial ports |
| [[Safety and Failsafe]] | Failsafe actions, arming checks, geofence |
| [[Battery]] | Battery monitor setup, voltage thresholds, calibration |
| [[Tuning Presets]] | One-click skill level and mission type presets |
| [[All Parameters]] | Expert parameter table with search, compare, file ops |
| [[Firmware Flash]] | Flash ArduPilot, Betaflight, iNav, or custom firmware |
| [[Flight Log Analysis]] | Parse .bin logs, health diagnostics, explorer, AI analysis |
| [[AI Setup]] | Configure Claude, OpenAI, or Gemini for AI-powered features |
| [[Map Overlays]] | Weather radar, airspace zones, aviation charts, terrain elevation |
| [[Companion Board]] | ESP32 flashing, DroneBridge, companion computer management |
| [[OSD Tool]] | Read/edit/upload flight-controller OSDs, build a ground-rendered HUD, and author RubyFPV OSD layouts |
| [[RubyFPV OSD]] | Design the OSD RubyFPV draws on its ground unit, from inside ArduDeck |
| [[Lua Graph Editor]] | Visual scripting for ArduPilot Lua scripts |
| [[Lua Node Reference]] | Complete node catalog and API reference |
| [[Lua Examples]] | Worked examples with generated Lua code |
