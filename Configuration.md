# Configuration

Everything is set up in the Home Assistant UI. There is no YAML configuration.

## Setup form
> **New in 0.8.0 (in testing, [PR #6](https://github.com/mirkokg/mi_kettle_pro/pull/6)):** setup starts with a menu (Xiaomi account, QR code, without Xiaomi account, manual), see [Setup options](Setup). The manual form then has only MAC, token and device name, accepts the MAC in any format and keeps your input after an error. The table below is for 0.7.0.

Shown when you add the integration.

![Setup form](images/setup-2-form-empty.png)

| Field | Required | Default | Used | Description |
|---|---|---|---|---|
| MAC Address | yes | | yes | The kettle's Bluetooth address, **uppercase with colons**: `A4:C1:38:12:34:56`. See [Getting the token and MAC](Getting-the-token-and-MAC). |
| Device Token | yes | | yes | 24 hexadecimal characters. |
| Device Name | yes | `Mi Kettle Pro` | yes | Name of the device in Home Assistant. **All entity IDs are built from it**; see [Entity IDs](#entity-ids). |
| Heating Temperature | yes | 90 | **no** | Left over from removed Heat/Warm buttons. Ignored. |
| Keep Warm Temperature | yes | 20 | **no** | Left over from removed Heat/Warm buttons. Ignored. Use the [preset entities](Entities#presets) instead. |
| Poll Interval (seconds) | no | 30 | **no** | Ignored. Status arrives as live notifications from the kettle, so there is nothing to poll. |

Errors the form can show:
| Message | Cause |
|---|---|
| Invalid MAC address format | The MAC doesn't have 12 hexadecimal characters. |
| Invalid device token format | The token isn't exactly 24 hexadecimal characters. |
| Device is already configured | An entry for this MAC already exists. |

![Token format error](images/setup-3-token-error.png)

After an error the form is shown again **empty**: enter the MAC and token again, not only the field that was wrong.

The entry is listed as **Kettle #1**, **Kettle #2** and so on. You can rename it in the entry's menu; this doesn't change entity IDs.

![Integration page with the entry](images/config-1-integration-page.png)

## Options
Open **Settings > Devices & services > Mi Smart Kettle Pro** and click the **gear icon** (Configure) on the entry.

![Options form](images/config-3-options.png)

| Field | Description |
|---|---|
| Device Token | Change the token. |
| Poll Interval (seconds) | Ignored; see above. Must be between 10 and 300. |

### Changing the token
1. Enter the new token in **Configure** and submit.
2. **Reload** the entry (three-dot menu > **Reload**). The new token is only used after a reload.

![Entry menu with Reload, Rename and Delete](images/config-2-entry-menu.png)

### Changing the MAC address
The MAC can't be edited. Delete the entry and add it again.

## Entity IDs
Entity IDs are created once, from the **device name** and the entity name, for example:

| Device name | Example entity ID | Card `prefix` |
|---|---|---|
| `Mi Kettle Pro` (default) | `sensor.mi_kettle_pro_current_temperature` | `mi_kettle_pro` |
| `Kitchen Mi Kettle Pro` | `sensor.kitchen_mi_kettle_pro_current_temperature` | `kitchen_mi_kettle_pro` |

- Renaming the device later doesn't rename existing entity IDs, unless you choose to when Home Assistant asks.
- Entity names come from the language Home Assistant uses when the entities are created. The tables in this wiki assume English.
- To check yours, open **Developer Tools > States** and filter by `current_temperature`:

![Developer Tools filtered by current_temperature](images/devtools-states-prefix.png)

- **Settings > Devices & services > Entities** lists all of them with their IDs:

![Entity list](images/entities-list.png)

## Multiple kettles
Add the integration once for each kettle, each with its own MAC, token and a different device name. Each kettle needs its own Bluetooth connection slot; see [Bluetooth setup](Bluetooth-setup).

## Not configurable
- **Reconnect timing.** After a lost connection it waits 5, 10, 20, then 30 seconds between attempts. It also reconnects as soon as the kettle advertises again.
- **Temperature unit.** Values are sent in °C. Home Assistant converts them to your unit system.
