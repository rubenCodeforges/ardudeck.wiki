# Hangar and Cargo

Not every pilot needs every feature, so ArduDeck keeps optional features out of the core app as **cargo**: add-ons that load straight into the app. The base app stays small, fast, and stable, and you load only the cargo that fits how you fly. Add it, remove it, switch it on or off.

The **Hangar** is where cargo lives, and it is right inside the app.

**Location:** left sidebar > **Cargo Bay** (the cube icon). A floating **Cargo** button with the count of what's on board also sits in the bottom-right corner of most screens.

## Browsing and installing

The Cargo Bay has two tabs:

![The Cargo Bay: available cargo cards with Active toggles](screenshots/cargo-bay.jpg)

- **Browse** lists the cargo available in the Hangar, with a category filter (AI, Fleet, Mission, Safety), a short description, the current version, and a download count. Click a card to install.
- **On board** lists what is already installed.

Each installed cargo has:

| Control | What it does |
|---------|--------------|
| **Active** toggle | Switches the cargo on or off without removing it. An inactive cargo keeps its data and settings. |
| Trash button | Removes the cargo from the app entirely. |
| **Refresh** | Re-checks the Hangar for updates. Installed cargo also updates itself when a new version is published. |

Links on the web can point straight at cargo: an `ardudeck://` link opens the matching page inside the app, with a confirmation before anything installs.

## The cargo

Four cargos are available in the Hangar today.

### Pre-Flight Weather Briefing

Turns the scattered checks every pilot runs before a flight into one clear verdict: launch gates for wind, gusts, and precipitation, plus geomagnetic activity and magnetic declination for your field site. It gets its own page: [[Weather Briefing]].

### Fleet Vault

Version-controlled memory for your fleet. Parameter snapshots, missions, and survey areas are saved with full history, so you can diff a parameter set against last month's known-good one and restore it, or bring back the plan that worked. Snapshots can be taken manually or automatically after parameter writes, and the vault can optionally sync to an online backup.

![Fleet Vault: parameter snapshot history for a vehicle](screenshots/fleet-vault.jpg)

### Mission Library

A personal library for mission plans. Save whole plans with their waypoint groups and surveys intact, browse them with map previews, load them back into the planner, and attach flight logs to the missions they flew.

### Claude Advisor

Read-only Claude for ArduDeck, running on your own Anthropic API key. It reads the connected vehicle's current parameters and telemetry and answers questions about them in plain language. It is advisory by design: it never writes a parameter or sends a command, every change still goes through your hands, and its answers should be verified like any advice. Configure the API key in the panel after installing; see also [[AI Setup]].

![Claude Advisor open beside the tuning screen](screenshots/claude-advisor.jpg)

## See also

- [[Weather Briefing]] for the full briefing cargo reference
- [[AI Setup]] for the AI providers used elsewhere in the app
