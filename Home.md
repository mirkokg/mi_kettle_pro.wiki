# Mi Smart Kettle Pro for Home Assistant

A Home Assistant integration that connects directly to the **Xiaomi Mi Smart Kettle Pro** over Bluetooth Low Energy. It works locally: no Xiaomi cloud is needed after setup.

> **Beta (0.9.0-beta.1):** older and newer Xiaomi Bluetooth kettles (`yunmi.kettle.v1`–`v3`, `v5`, `v7`, `v13`–`v16`) are supported in the [v0.9.0-beta.1 pre-release](https://github.com/mirkokg/mi_kettle_pro/releases/tag/v0.9.0-beta.1). In HACS, turn on **Show beta versions** for this integration to install it. They aren't tested on real kettles yet; please [report](https://github.com/mirkokg/mi_kettle_pro/issues) what works.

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
| [Setup options](Setup) | Sign in with Xiaomi account, QR code, setup without Xiaomi account, discovery |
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
- The kettle's **token** and **MAC address**. Setup gets them for you; see [Setup options](Setup).

## Supported models
Developed and tested on `yunmi.kettle.v12` (label MJHWSH02YM).

Xiaomi sold three generations of Bluetooth kettles, each with its own protocol. The stable release (0.8.1) supports the Mi Smart Kettle Pro v9–v12; the [0.9.0-beta.1 pre-release](https://github.com/mirkokg/mi_kettle_pro/releases/tag/v0.9.0-beta.1) adds the other two. The kettles of one family look the same, so check the **model ID**:

| Protocol | Model IDs | Product | Works |
|---|---|---|---|
| **Bluetooth, Standard Auth + `AA0x` service** | `yunmi.kettle.v12` | Mi Smart Kettle Pro, global (MJHWSH02YM) | **Yes**, tested |
| | `yunmi.kettle.v9` | Mi Smart Kettle Pro, China | **Yes**: same firmware family and identical Mi Home plugin |
| | `yunmi.kettle.v10` | Mi Smart Kettle Pro, Hong Kong | **Yes**: same firmware (4.1.0_0003) and identical Mi Home plugin |
| | `yunmi.kettle.v11` | Mi Smart Kettle Pro, Korea | **Yes**: same firmware (4.1.0_0003) and identical Mi Home plugin |
| **Bluetooth, Standard Auth + MIoT spec** | `yunmi.kettle.v13`, `v14`, `v15`, `v16` | Mi Smart Kettle Pro, 2022 and later (Telink 8251 chip) | **Beta** (0.9.0-beta.1), not tested on a real kettle yet |
| **Bluetooth, legacy Mi login** | `yunmi.kettle.v1`, `v2`, `v3`, `v5`, `v7` | Mi Smart Kettle (not Pro, YM-K1501), Viomi Smart Kettle | **Beta** (0.9.0-beta.1), not tested on a real kettle yet |
| | `yunmi.kettle.v4`, `v6` | Mi Smart Kettle, Viomi Smart Kettle | **Not yet**: product ID unknown, please open an issue if you have one |
| **Wi-Fi (miIO / MIoT spec)** | `yunmi.kettle.v19`, `xiaomi.kettle.v20`, `v21` | Mi / Xiaomi Smart Kettle 2 Pro | **No** |
| | `xiaomi.kettle.ym3pro` | Mijia kettle 3 Pro | **No** |
| | `xiaomi.kettle.mek*`, `yunmi.kettle.r*`, other brands | hot water dispensers, tea bars | **No** |

To find your model ID: **Sign in with Xiaomi account** in setup shows it for every kettle, and from 0.9.0-beta.1 Bluetooth discovery recognises the model from the product ID in the kettle's advertisement. Over Bluetooth, v9–v12 advertise as `MiKetv9` to `MiKetv12`; the 2022 kettles (v13–v16) all as `MiKetv13`. The firmware version in Xiaomi Home is `4.1.0_…` on v9–v12 and `2.1.0_…` on v13–v16.

The beta builds on projects that tested these kettles on real hardware: [perseus177/ha-xiaomi-kettle-ble](https://github.com/perseus177/ha-xiaomi-kettle-ble) (v1), and [kasiom/hass-yunmi-kettle-ble](https://github.com/kasiom/hass-yunmi-kettle-ble) and [opravdin/hass-yunmi-kettle-ble](https://github.com/opravdin/hass-yunmi-kettle-ble) (v14).

Every kettle in the Xiaomi Home app, how to tell them apart and the protocol of each family: [Kettle models](Kettle-models).

This was checked by downloading the Mi Home plugin and the latest firmware of every `yunmi.kettle` model from Xiaomi's servers: v9 to v12 share byte-identical plugin code, and their firmware has the `AA01`–`AA05` service. The v13 and v14 firmware doesn't; they use MIoT spec properties instead.

## About the screenshots
Screenshots in this wiki come from a test Home Assistant (2026.12) with example values, such as the MAC `A4:C1:38:12:34:56`. Your values and some labels may differ.

## Links
- [Releases](https://github.com/mirkokg/mi_kettle_pro/releases) and [changelog](https://github.com/mirkokg/mi_kettle_pro/blob/main/CHANGELOG.md)
- [Report a problem](https://github.com/mirkokg/mi_kettle_pro/issues)
