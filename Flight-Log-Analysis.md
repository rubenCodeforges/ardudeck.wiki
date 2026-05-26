# Flight Log Analysis

ArduDeck can parse ArduPilot DataFlash `.bin` log files, run automated health diagnostics, visualize flight data, and provide AI-powered analysis with actionable parameter recommendations.

**Location:** Flight Logs (in the left navigation rail)

![Health Report with battery, failsafe, vibration, GPS, flight modes, and compass diagnostics](screenshots/log-health-report.png)

## Opening a Log

There are two ways to load a flight log:

- **From the flight controller** - Connect to your FC, go to Flight Logs, and the log list shows all logs stored on the board. Click a log to download and parse it.
- **From a file** - Click "Open .bin File" to load a DataFlash log from your computer.

After parsing, ArduDeck automatically switches to the Health Report tab.

## Health Report

The Health Report runs automated checks against the flight data and displays results as color-coded cards:

| Status | Meaning |
|--------|---------|
| **Fail** (red) | A critical issue was detected that should be addressed before flying again |
| **Warning** (amber) | An issue that may affect flight performance or safety |
| **Pass** (green) | The check passed within normal parameters |
| **Skip** (gray) | Required data was not present in the log |

### Automated Checks

Each check analyzes a specific subsystem:

- **Vibration** - Peak accelerometer vibration levels (X/Y/Z axes) and clipping events
- **GPS Quality** - Satellite count, HDop, and 3D fix percentage
- **EKF Health** - Extended Kalman Filter variance and innovation levels
- **Battery** - Voltage sag, current draw, and capacity used
- **Compass** - Magnetic interference and compass offset drift
- **Failsafe Events** - Any failsafe triggers during the flight
- **Power** - Board voltage stability and brownout detection

Each card shows a summary, detailed values, and a recommendation. Cards with issues include:

- **View Data** - Jump to the Explorer tab with the relevant fields pre-selected for visualization
- **Analyze with AI** - Send the issue details to the AI for deeper analysis (requires [[AI Setup]])

### Flight Statistics

The header displays key flight metrics computed from the log:

- Max altitude and max speed
- Total distance traveled (Haversine calculation from GPS)
- Battery consumption (mAh)
- Flight duration and message type count

### AI Insight Cards

If you have an AI provider configured (see [[AI Setup]]), click **"Analyze log with AI"** in the report header. The AI analyzes the complete flight data and health check results, then generates 3-6 insight cards that appear above the automated checks. These focus on:

- Correlations between issues (e.g., vibration causing GPS degradation)
- Parameter tuning suggestions with specific values
- Flight efficiency and battery health assessment
- Predictive maintenance concerns
- Overall flight safety assessment

AI insight cards persist when you navigate away and are restored when you reopen the same log file.

## Explorer

The Explorer tab provides interactive visualization of any data recorded in the log.

![Log Explorer with 3D flight path, vibration chart, and field picker](screenshots/log-explorer-3d.png)

### Field Picker

The left panel lists all message types in the log (GPS, IMU, BATT, VIBE, etc.) as collapsible, color-coded groups. Expand a group and check individual fields to add them to the chart.

- **Search** - Filter message types and fields by name
- **Clear All** - Deselect all fields at once
- Color-coded groups make it easy to distinguish data sources on the chart

### Time-Series Chart

Selected fields are plotted on a shared time axis with automatic alignment across different message types (which may log at different rates). The chart legend shows active series with their colors.

### 3D Flight Path

The bottom panel renders the GPS track as a 3D flight path on a map. Controls:

- **Speed** - toggle trail color by ground speed
- **Altitude** - toggle trail color by altitude
- **Center** - fit the map to the flight path bounds
- Orbit and zoom with mouse/trackpad

## Side-by-Side Log Comparison

Open two logs simultaneously and the explorer overlays both onto the same charts. Useful for diffing a clean flight against a problematic one, or comparing tuning iterations.

- Open the first log normally, then click **Compare** in the toolbar and pick a second `.bin` file
- Both flights render on the shared time-series chart with distinct colors per log
- The field picker lists fields from both logs; missing fields in one log are flagged in the diff
- Both graphs share a **synchronized zoom** - panning or zooming one chart pans the other so the same flight phase lines up across runs
- Close the second log via the X next to its label in the chart legend

## AI Analysis

The AI Analysis tab is a conversational chat interface for asking questions about the flight. It requires an AI provider to be configured (see [[AI Setup]]).

### How It Works

When you send a message, ArduDeck includes the following context with every request:

- Vehicle type and firmware version
- Flight duration, max altitude, max speed, distance, battery usage
- Complete health check results
- Full conversation history (for follow-up questions)
- Parameter metadata including reboot-required flags

The AI is constrained to only answer questions about the flight log, ArduPilot configuration, and drone troubleshooting. Off-topic requests are refused.

### Suggested Questions

The empty state offers one-click suggestion chips:

- "Analyze this flight and highlight any issues"
- "Is my vibration level safe for auto missions?"
- "What parameters should I tune based on this flight?"
- "Explain the battery performance and estimate health"
- "Were there any GPS or compass anomalies?"

### Actionable Parameter Recommendations

When the AI recommends parameter changes, they render as interactive action cards below the response:

![AI Parameter Recommendations](screenshots/ai_analysis_params.png)

- Each parameter shows its **current value** (if connected) and the **suggested value**
- Parameters requiring a **reboot** are flagged with an amber badge
- A warning appears if any suggested parameter requires a flight controller reboot

**If the flight controller is connected:**
- **Apply** button per parameter writes the value directly to the FC via MAVLink
- **Apply All** button sets all suggested parameters at once
- Visual confirmation when each parameter is successfully applied

**If the flight controller is disconnected:**
- **Export .param file** button saves all suggestions as a `.param` file
- The file can be loaded later via the Parameters screen when connected

### Conversation Persistence

Conversations are automatically saved per log file path. When you reopen the same log, the previous conversation (and any AI insight cards on the Health Report) are restored. This means you can:

- Navigate between tabs without losing the conversation
- Close and reopen the app
- Analyze the same log days later and pick up where you left off

### Accessing from Health Report

Fail and warning cards on the Health Report have an **"Analyze with AI"** button. Clicking it:

1. Adds the card's full context (status, summary, details, recommendation) as a question
2. Switches to the AI Analysis tab
3. Automatically sends the question to the AI

AI-generated insight cards have an **"Ask AI"** button that works the same way, sending the card's content as context for a follow-up conversation.

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| "No log loaded" on Health Report | Haven't opened a log file yet | Open a .bin file or download from FC |
| Chart shows nothing with fields selected | Different message types with no overlapping timestamps | Select fields from the same message type, or check that the log contains data |
| AI tab not visible | No AI provider configured | Go to Settings > AI Flight Analysis |
| "Failed to parse AI response" on insight cards | AI returned malformed JSON | Click "Analyze log with AI" again |
| Parameter "Apply" button missing | FC not connected | Connect to FC first, or use "Export .param file" |
| Conversation not restored | Log opened from a different file path | Conversations are keyed by file path |
