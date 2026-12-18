# Mi Smart Kettle Pro for Home Assistant

A Home Assistant integration that connects directly to the **Xiaomi Mi Smart Kettle Pro** over Bluetooth Low Energy. It works locally: no Xiaomi cloud is needed after setup.

![Dashboard card](https://raw.githubusercontent.com/mirkokg/mi_kettle_pro/main/pictures/card.png)

## What it can do
- Show the water temperature, the kettle status (idle, heating, boiling, keeping warm, cooling down) and faults, live.
- Edit the five keep-warm presets (temperature and duration) and choose the active one.
- Switch the Xiaomi Home keep-warm options.
- Fire events for automations: heating started or finished, connection changes and faults.
- Show everything on a dashboard card styled after the Xiaomi Home app.

## What it can't do
- **Start or stop heating remotely.** The stock firmware has no Bluetooth command for it. Heating is started with the button on the kettle.
- **Share the kettle with the Xiaomi Home app at the same time.** The kettle accepts one Bluetooth connection.

## Pages
| Page | Contents |
|---|---|
| [Installation](Installation) | HACS, manual install, updating, removing |
| [Setup options](Setup) | **0.8.0:** sign in with Xiaomi account, QR code, setup without Xiaomi account, discovery |
| [Getting the token and MAC](Getting-the-token-and-MAC) | The two values the manual setup needs |
| [Configuration](Configuration) | Every field in the setup and options forms |
| [Bluetooth setup](Bluetooth-setup) | Adapters, ESPHome proxies, range, the single connection |
| [Entities](Entities) | Every entity, its values and entity ID |
| [Kettle settings](Kettle-settings) | What the presets and switches do on the kettle |
| [Dashboard card](Dashboard-card) | Adding and configuring the card |
| [Events and automations](Events-and-automations) | Event types and ready-to-use automations |
| [Troubleshooting](Troubleshooting) | Common problems, error messages, debug logging |
| [FAQ](FAQ) | Short answers |
| [BLE protocol](BLE-protocol) | Technical reference for developers |
| [Development](Development) | Code layout, testing, releases |

## Requirements
- Home Assistant 2025.5.3 or newer. The integration icon needs 2026.3 or newer.
- A Bluetooth adapter or an ESPHome Bluetooth proxy within range of the kettle.
- The kettle's **token** and **MAC address**. From 0.8.0 setup gets them for you; see [Setup options](Setup).

## Supported models
Developed and tested on `yunmi.kettle.v12` (label MJHWSH02YM). `yunmi.kettle.v9` was the original upstream test device. Other models from `yunmi.kettle.v10` to `yunmi.kettle.v16` share the Mi Smart Kettle Pro name and are likely to work, but are untested.

## About the screenshots
Screenshots in this wiki come from a test Home Assistant (2026.12) with example values, such as the MAC `A4:C1:38:12:34:56`. Your values and some labels may differ.

## Links
- [Releases](https://github.com/mirkokg/mi_kettle_pro/releases) and [changelog](https://github.com/mirkokg/mi_kettle_pro/blob/main/CHANGELOG.md)
- [Report a problem](https://github.com/mirkokg/mi_kettle_pro/issues)
