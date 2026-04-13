# Offline Parameter Editing

ArduDeck can open, edit, and save `.param` files without connecting to a flight controller. This is useful for preparing configurations at your desk, comparing parameter sets, or reviewing someone else's setup.

## Opening a File

When no flight controller is connected, the Configuration screen shows an **Open Parameter File** button.

![Offline landing page with Open Parameter File button](screenshots/offline_params_landing.png)

Click it to load any `.param` file from disk. ArduDeck parses the file and displays all parameters in the same table used for live configuration, with full search, group filtering, and metadata support.

You can also open a file while already viewing parameters (offline or connected) using the **Open** button in the toolbar.

## Offline Toolbar

When a file is loaded, the toolbar shows offline-specific controls:

| Button | Description |
|--------|-------------|
| Save | Save changes back to the current file |
| Save As | Save to a new file |
| Open | Load a different parameter file |
| Compare | Compare against another `.param` file |

An unsaved change indicator (yellow asterisk) appears next to the filename when you have edits that have not been saved.

![1146 parameters loaded from .param file with toolbar, group filters, and offline indicator](screenshots/offline_params_list.png)

## Vehicle Type Selector

A dropdown in the offline banner lets you select the vehicle type (e.g., Copter, Plane, Rover, Sub). This determines which parameter metadata is loaded, giving you:

- Parameter descriptions
- Min/max validation ranges
- Group categorization (Arming, Battery, Failsafe, etc.)
- Bitmask flag names for bitmask parameters

If the `.param` file contains a vehicle type header comment, ArduDeck auto-selects the matching type.

## Editing

Editing works the same as with a connected flight controller:

- Click a value to edit inline
- Validation enforces min/max bounds from metadata
- Bitmask parameters open the checkbox modal
- Modified parameters are highlighted with a revert button
- Group tabs filter by category

The only difference is that changes stay local - there is no flight controller to write to.

## Comparing Files

Click **Compare** to load a second `.param` file and see a side-by-side diff. The compare dialog shows:

- Parameters that differ between the two files
- Current value and compare value columns
- Checkboxes to select which values to apply
- Vehicle type mismatch warning if the files are for different vehicle types

Applying selected values updates the in-memory parameter set. Save to persist.

## Switching Between Offline and Connected

- When you connect to a flight controller, the offline session ends and parameters are replaced with the live FC values
- When you disconnect, you can open a file again to continue offline work
- Offline and connected modes are separate - there is no automatic merge
