# MAVLink Signing

MAVLink signing prevents unauthorized access to your vehicle by cryptographically signing all packets between the GCS and flight controller.

**Location:** Parameters > Safety > MAVLink Signing (bottom of the page)

![MAVLink signing panel with passphrase entry, saved keys, and send-to-FC activation](screenshots/mavlink-signing.png)

## Setup

1. **Connect via USB serial** to your flight controller
2. **Set signing passphrase** - Enter a passphrase shared between ArduDeck and the flight controller. The passphrase is hashed with SHA-256 to produce a 32-byte key. Use the same passphrase in Mission Planner or any other GCS.
3. **Activate on flight controller** - Click "Send to FC" to send the key to the FC and enable signing. Both sides must share the same key.

Once configured, use the toggle to pause/resume packet signing without removing the key.

## Using with mavproxy or UDP proxy

When connecting through a proxy (mavproxy, UDPproxy), the proxy may set its own signing key on the FC. ArduDeck must use the **same passphrase** as the proxy, otherwise you'll see a key mismatch error.

### Install mavproxy

**macOS:**

```bash
pip3 install mavproxy gnureadline
```

**Linux:**

```bash
pip3 install mavproxy
```

**Windows:**

```bash
pip install mavproxy
```

### TCP connection through mavproxy

Start mavproxy as a TCP bridge:

```bash
mavproxy.py --master=/dev/tty.usbmodemXXXXX --baudrate=115200 --out=tcpin:0.0.0.0:5760
```

Replace `/dev/tty.usbmodemXXXXX` with your actual serial port (e.g. `COM3` on Windows).

Connect ArduDeck via TCP to `127.0.0.1` port `5760`.

### UDP connection through mavproxy

```bash
mavproxy.py --master=/dev/tty.usbmodemXXXXX --baudrate=115200 --out=udpout:127.0.0.1:14550
```

Connect ArduDeck via UDP, port `14550`, mode "Listen".

### Signing with a proxy

If mavproxy has its own signing configured:

```
# In mavproxy console
signing setup mypassword
```

Then in ArduDeck, set the **same** passphrase (`mypassword`) in the MAVLink Signing section. Both the proxy and ArduDeck must use matching keys.

**Recommended approach:** Set up signing via direct USB serial first, then use the same passphrase in mavproxy.

## Compliance and audit trail

The signing panel keeps a **Compliance & audit** log of signing events (key changes, activation, pauses, mismatches). Entries are hash-chained, so any tampering with the history is detectable, and the chain can be verified in place.

**Export** produces a secure-link evidence pack: a JSON export of the audit chain plus a Markdown posture report, ready to hand to a security or procurement reviewer.

## Key compatibility

The signing key (Base64) displayed in ArduDeck is in the same format as Mission Planner. You can copy it and use it in Mission Planner or any other GCS that supports MAVLink signing.

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Red "key mismatch" banner | ArduDeck passphrase differs from FC/proxy | Use the same passphrase as mavproxy's `signing setup` command |
| "SETUP_SIGNING may not have reached the FC" | Key sent over unreliable network | Retry, or set up signing via direct USB serial first |
| Signing shows "Paused" after reconnect | Key verified but signing toggle was off | Enable the packet signing toggle |
| "Waiting for signed packets from vehicle..." | FC doesn't have a signing key set | Click "Send to FC" or configure via mavproxy |
| Blue info banner about TCP/UDP | Normal when connected over network | Informational only, no action needed |
