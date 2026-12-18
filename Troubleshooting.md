# Troubleshooting

Start here:
1. Is the kettle **on its base**? It has no power, and no Bluetooth, when lifted.
2. Is the **Xiaomi Home app** closed? It takes the only connection.
3. Are you on the **latest release**? Several reconnect problems were fixed in 0.6.3 and 0.7.0.
4. Turn on **debug logging** and look at the log (see below).

## Debug logging
Quickest: **Settings > Devices & services > Mi Smart Kettle Pro**, three-dot menu > **Enable debug logging**. Reproduce the problem, then **Disable debug logging**; the log file downloads.

![Enable debug logging menu](images/troubleshooting-debug-logging.png)

Or permanently, in `configuration.yaml`:
```yaml
logger:
  default: warning
  logs:
    custom_components.mi_kettle_pro: debug
    # Add these for Bluetooth-level problems:
    bleak_retry_connector: debug
    bleak.backends.bluezdbus.manager: debug
```
Restart Home Assistant, then check **Settings > System > Logs** (show raw logs).

Every login message is logged as `auth TX` (sent) or `auth RX` (received). Remove your token before posting a log; it doesn't appear in the log, but check anything else you paste.

## Problems

### Entities stay unavailable after setup
| Check | How |
|---|---|
| MAC address format | (Up to 0.7.0.) It must be **uppercase with colons**, like `A4:C1:38:12:34:56`. Lowercase or no colons is accepted by the form but never matches. Delete the entry and add it again. With debug logging, a wrong MAC shows `Device … not advertising, waiting for it to appear...` repeatedly. |
| Device page | **Settings > Devices & services > Mi Smart Kettle Pro**, open the device. The Bluetooth MAC under *Device info* must be your kettle's. |
| The kettle is seen | **Settings > Devices & services > Bluetooth**, open your adapter and look for the kettle's MAC in the advertisement list. If it isn't there, see [Bluetooth setup](Bluetooth-setup). |
| Token | See *Wrong token* below. |

### Wrong token
The log shows:
```
Connection/auth failed (1): Device signature verification failed
```
The token doesn't belong to this kettle. This happens after the kettle was paired again in Xiaomi Home. Get the current token ([Getting the token and MAC](Getting-the-token-and-MAC)), enter it under **Configure**, and reload the entry.

### Login fails after the kettle is lifted and put back
The log shows:
```
Connection/auth failed (1): Expected response 00000100 not received at step 'app random: frame'
```
or `Failed to receive valid device random number`, often with beeps from the kettle. Every Bluetooth message was arriving twice after a reconnect. **Update to 0.7.0 or newer.**

### Frequent disconnects
`Disconnected from A4:C1:…` in the log.
- Each lift from the base disconnects. That's normal.
- Otherwise it's usually range: move the adapter or a proxy closer. See [Bluetooth setup](Bluetooth-setup#range-and-placement).
- With an ESPHome proxy, check it has `active: true` and a free connection slot.

### Changing a setting fails
An error such as `Not authenticated`, or one mentioning `NoneType`, means the kettle wasn't connected and logged in at that moment. Put it on the base, wait for **Connected** to turn on, and try again.

### The Xiaomi Home app can't connect
Home Assistant holds the connection. Disable the device in Home Assistant while you use the app. See [Bluetooth setup](Bluetooth-setup#the-kettle-only-accepts-one-connection).

### `BLE client cleanup failed` in the log
Logged when closing a connection that was already gone, for example when a proxy went offline. Harmless.

### `No reply to the login request on 0010 within 2.5 s; continuing anyway`
A slow or missed first reply. The login usually still succeeds; if it doesn't, the integration retries.

### `Could not register Mi Kettle Pro card`
The card couldn't be registered automatically. Add it as a dashboard resource yourself; see [Dashboard card](Dashboard-card#if-the-card-doesnt-appear).

### The card shows Not connected
Either the kettle really isn't connected (check **Connected**), or the card's `prefix` is wrong. See [Dashboard card](Dashboard-card#finding-your-prefix).

## Setup problems
| Problem | What to do |
|---|---|
| *Wrong account or password* | Use the account the kettle is paired with in Xiaomi Home. Accounts created with Google, Apple or Facebook have no password: use the QR code. |
| *Unsupported verification method* | Xiaomi asked for a check other than an email or SMS code. Use **Sign in with a QR code**. |
| *The account only has kettles this integration can't control* | The kettles on the account are other models, for example the 2022 Mi Smart Kettle Pro (`yunmi.kettle.v13` to `v16`). See [Supported models](Home#supported-models). |
| *No Mi Smart Kettle on this account* | The kettle is paired with another account, or not at all. Use **Set up without Xiaomi account**. |
| *Home Assistant doesn't hear any Mi Smart Kettle* | Put the kettle on its base, close to the adapter or proxy. Check it appears under **Settings > Devices & services > Bluetooth > Advertisement monitor**. |
| Binding fails | The message names the step. Close the Xiaomi Home app (it holds the connection), move the kettle closer, click **Submit** to retry. Post the debug log (lines with `register TX` / `register RX`) in an issue. |
| The kettle isn't discovered | Discovery only works with an adapter or proxy in range. Start the setup yourself. |

## Report a problem
Open an [issue](https://github.com/mirkokg/mi_kettle_pro/issues) with:
- integration version, Home Assistant version and kettle model (`yunmi.kettle.v…`)
- adapter or proxy you use
- the firmware version (`sensor.…_firmware_version`)
- a debug log of the problem, without your token
