# Development

## Code layout
```
custom_components/mi_kettle_pro/
├── __init__.py            Setup, platform loading, card registration
├── manifest.json          Version and requirements
├── config_flow.py         Setup and options forms
├── coordinator.py         Connection loop, reconnects, shared state
├── mi_kettle_pro_ble.py   Bluetooth protocol: login, status, writes
├── const.py               UUIDs, value maps, limits
├── entity.py              Base entity and device info
├── sensor.py, binary_sensor.py, number.py, select.py, switch.py, event.py
├── button.py              Retired, not loaded
├── strings.json, translations/   UI text (en, zh-Hans)
├── frontend/mi-kettle-pro-card.js   Dashboard card
└── brand/                 Integration icon
doc/                       events.md, uuids.md
pictures/                  Images for the README
```

```mermaid
flowchart TB
    CF["config_flow.py"] -->|config entry| INIT["__init__.py"]
    INIT --> CO["coordinator.py<br/>connection loop"]
    INIT --> CARD["frontend card<br/>served at /mi_kettle_pro/"]
    CO --> BLE["mi_kettle_pro_ble.py<br/>login, status, writes"]
    BLE <-->|bleak / HA Bluetooth| K["Kettle"]
    CO --> ENT["Entities<br/>sensor, number, select,<br/>switch, event, binary_sensor"]
    ENT -->|set_preset, set_gear,<br/>set_warm_mode, set_memory| BLE
```

## Running it
Copy or symlink `custom_components/mi_kettle_pro` into a test Home Assistant's `config/custom_components/`, restart, and enable debug logging (see [Troubleshooting](Troubleshooting#debug-logging)).

A kettle and Bluetooth are needed for anything beyond the setup form.

## Contributing
1. Fork the repository and create a branch.
2. Keep changes focused; describe how you tested in the pull request, including the kettle model and firmware.
3. Open a pull request against `main`.

## Releasing
1. Update `version` in `manifest.json`.
2. Add a section to `CHANGELOG.md`.
3. Push to `main`, then create a GitHub release with tag `vX.Y.Z`. HACS offers releases as updates.

The card is loaded with `?v=<version>`, so a version bump makes browsers fetch the new card.
