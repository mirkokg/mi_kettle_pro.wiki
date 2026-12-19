# Entities

All entities belong to one device. The entity IDs below assume the default device name **Mi Kettle Pro** and an English Home Assistant. With another device name, replace `mi_kettle_pro`; see [Configuration](Configuration#entity-ids).

All entities are **unavailable while the kettle is disconnected**, except the three events, **Connected** and **Signal strength**.

The device page groups them into Controls, Sensors, Events and Diagnostic:

![Device page](images/device-page.png)

## Main entities

### Status
`sensor.mi_kettle_pro_status`

| State | Meaning |
|---|---|
| `idle` | Not heating |
| `heating` | Heating |
| `boiling` | Heating, near or at boiling |
| `keeping_warm` | Keeping the water at the active preset temperature |
| `cooling_down` | Cooling down to the keep-warm temperature after a boil |
| `sensor_fault` | The kettle reports a sensor problem |

Attribute `raw_code`: the number the kettle sent (0 to 5, in the order above).

### Current temperature
`sensor.mi_kettle_pro_current_temperature`: water temperature in °C, in whole degrees.

### Keep-warm elapsed
`sensor.mi_kettle_pro_keep_warm_elapsed`: minutes spent keeping warm. Only meaningful while the status is `keeping_warm`.

### Fault (diagnostic)
`sensor.mi_kettle_pro_fault`

| State | Meaning |
|---|---|
| `none` | No fault |
| `heating` | Heating fault |
| `sensor` | Temperature sensor fault |
| `dry_boil` | Dry-boil protection: no or too little water |
| `unknown` | A code the integration doesn't know; see `raw_code` |

## Presets
The kettle stores five keep-warm presets. Each has a temperature and a duration.

| Entity | Range | Step |
|---|---|---|
| `number.mi_kettle_pro_preset_1_temperature` … `preset_5_temperature` | 40–90 °C | 1 °C |
| `number.mi_kettle_pro_preset_1_keep_warm_time` … `preset_5_keep_warm_time` | 1–24 h (v13–v16: 1–12 h) | 0.5 h |
| `select.mi_kettle_pro_active_preset` | `1`–`5` | |

Changing a preset rewrites only that preset; the other four are kept. See [Kettle settings](Kettle-settings) for how the kettle uses them.

## Switches
| Entity | Xiaomi Home name | Effect |
|---|---|---|
| `switch.mi_kettle_pro_automatic_heat_preservation_after_boiling` | Automatic heat preservation after boiling | After a boil, cool down to and keep the active preset temperature. |
| `switch.mi_kettle_pro_remember_keep_warm_temperature_after_lifting_kettle` | Remember keep warm temperature after lifting kettle | Resume keeping warm after the kettle is lifted and put back. |
| `switch.mi_kettle_pro_re_boil_before_keep_warm` | | No confirmed effect on the kettle. Its state may not follow changes. |

## Boil and Keep warm buttons (patched firmware, 0.10.0)
The stock firmware has no Bluetooth command that starts heating. A Mi Smart Kettle Pro (v12) running the patched firmware (`4.1.0_P004`) gets two buttons. They are created only once the kettle reports that firmware; kettles on stock firmware never get them.

| Entity | Status when pressed | Result |
|---|---|---|
| `button.mi_kettle_pro_boil` | idle | boils |
| | boiling | stops |
| | in keep warm | switches to boiling |
| `button.mi_kettle_pro_keep_warm` | idle | keeps warm at the active preset |
| | in keep warm | keep warm off |
| | boiling | switches to keep warm |

A switch stops the kettle first, then starts the other mode (about 1–2 s, two beeps). On `4.1.0_P003` only Boil works, and only to start. Details: [doc/patched-firmware-buttons.md](https://github.com/mirkokg/mi_kettle_pro/blob/main/doc/patched-firmware-buttons.md).

## Mi Smart Kettle and Viomi kettles (v1–v7, 0.9.0)
These kettles have one keep-warm setting instead of five presets, so they get other controls. They have no presets, active preset or reboil switch.

| Entity | Xiaomi Home name | Range / values |
|---|---|---|
| `number.<name>_keep_warm_temperature` | Water temperature | 40–90 °C |
| `number.<name>_keep_warm_time` | Keep warm time | 1–12 h, 0.5 h steps |
| `select.<name>_keep_warm_mode` | Keep-warm mode | `boil_then_cool` (boil, then cool down to the temperature), `heat_up` (warm up without boiling) |
| `switch.<name>_do_not_boil_again` | Do not boil again | on/off |
| `switch.<name>_remember_keep_warm_temperature_after_lifting_kettle` | Extended warm up | on/off |

Status, current temperature, keep-warm elapsed, fault and the events work as for the Pro.

The 2022 Mi Smart Kettle Pro (v13–v16) has the same entities as v9–v12, without the reboil switch.

## Events
| Entity | Event types |
|---|---|
| `event.mi_kettle_pro_heating_cycle` | `heating_started`, `boil_finished`, `target_reached`, `stopped` |
| `event.mi_kettle_pro_connection` | `connected`, `disconnected` |
| `event.mi_kettle_pro_fault_event` | `fault`, `fault_cleared` |

Details and examples: [Events and automations](Events-and-automations).

## Connected (diagnostic)
`binary_sensor.mi_kettle_pro_connected`: on while the Bluetooth link is up **and** the login succeeded. It's always available, so its history shows every disconnect.

## Diagnostic sensors
Raw values from the kettle, mostly useful for troubleshooting.

| Entity | Value |
|---|---|
| `sensor.mi_kettle_pro_active_preset` | Active preset, 1–5, as reported by the kettle |
| `sensor.mi_kettle_pro_warm_mode_raw` | Raw byte behind the after-boil switch. `0` off, `1` on. Attribute `interpretation`. |
| `sensor.mi_kettle_pro_memory` | `on` or `off`, the remember-after-lifting setting |
| `sensor.mi_kettle_pro_cycle_complete` | `yes` or `no`, a flag the kettle reports |
| `sensor.mi_kettle_pro_firmware_version` | Firmware version, for example `4.1.0_0003` |
| `sensor.mi_kettle_pro_signal_strength` | Signal strength in dBm. **Disabled by default**: enable it on the entity's settings page. |

## Device information
The device page shows the manufacturer, model, firmware and, if the kettle reports them, hardware version and serial number. They're read from the kettle when it connects.
