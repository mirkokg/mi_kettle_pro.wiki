# Configuration

Everything is set up in the Home Assistant UI. There is no YAML configuration.

## Setup
Setup starts with a menu to choose how to get the token: Xiaomi account, QR code, Bluetooth binding without an account, or manual entry. See [Setup options](Setup) for each.

All options end with these fields:

| Field | Required | Default | Description |
|---|---|---|---|
| MAC address | yes | from the account, the discovered kettle or typed | The kettle's Bluetooth address. Any format is accepted (`a4c138123456`, `a4-c1-…`); it's saved as `A4:C1:38:12:34:56`. Only asked in manual entry. |
| Device token | yes | from the account, from binding, or typed | 24 hexadecimal characters. Only asked in manual entry. |
| Device name | yes | `Mi Kettle Pro` | Name of the device in Home Assistant. **All entity IDs are built from it**; see [Entity IDs](#entity-ids). |

Errors in manual entry are shown under the field, and what you typed is kept:

| Message | Cause |
|---|---|
| Not a MAC address | The MAC doesn't have 12 hexadecimal characters. |
| The token must be exactly 24 hexadecimal characters | The token is too short, too long or has other characters. |
| This kettle is already added | An entry for this MAC already exists. |

![Manual entry with an error](images/setup-manual-error.png)

Up to 0.7.0, setup was a single form that also asked for heating temperature, keep-warm temperature and poll interval. Those fields were never used and are gone in 0.8.0.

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
