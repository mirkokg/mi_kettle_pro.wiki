# Kettle settings

What each setting does on the kettle itself. The integration changes the same settings as the Xiaomi Home app; the kettle stores them and keeps them without Home Assistant.

## Presets
The kettle has **five keep-warm presets**. Each is a temperature (40–90 °C) and a duration (1–24 hours on v9–v12, where the Xiaomi Home app stops at 12; 1–12 hours on v13–v16). The **active preset** is the one the kettle uses.

```mermaid
flowchart TB
    subgraph Presets
        P1["Preset 1<br/>e.g. 40 °C, 12 h"]
        P2["Preset 2<br/>e.g. 50 °C, 8 h"]
        P3["Preset 3<br/>e.g. 70 °C, 6 h"]
        P4["Preset 4<br/>e.g. 90 °C, 4 h"]
        P5["Preset 5<br/>e.g. 90 °C, 2 h"]
    end
    S["Active preset<br/>select"] --> P3
    P3 --> K["Kettle keeps water at<br/>70 °C for up to 6 h"]
```

- Pick the active preset with `select.<prefix>_active_preset`, or by tapping a circle on the [dashboard card](Dashboard-card).
- Change a preset with its `number` entities. Each change is written to the kettle immediately.
- The Xiaomi Home app shows the same five presets (as "gears"). It uses 5 °C steps; the integration allows 1 °C.

## Boil and keep warm
With **Automatic heat preservation after boiling** on, pressing the boil button gives:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> idle
    idle --> heating: boil button
    heating --> boiling
    boiling --> cooling_down: boiled
    cooling_down --> keeping_warm: reached preset temperature
    keeping_warm --> idle: duration over,<br/>or button
    boiling --> idle: switch off
```

With it off, the kettle returns to `idle` after boiling.

## Remember after lifting
With **Remember keep warm temperature after lifting kettle** on, keeping warm continues when you lift the kettle (for example to pour) and put it back. With it off, keeping warm stops when the kettle is lifted.

The kettle's Bluetooth also stops while it's lifted, because the control board is powered by the base. Home Assistant reconnects when it's back on the base.

## Re-boil before keep warm
The integration writes this setting, but no effect on the kettle has been confirmed, and the kettle doesn't reliably report it back. It's safe to leave alone.

## What only the kettle can do
- **Start heating.** Only with the button. The stock firmware has no Bluetooth command for it.
- **Stop heating.** Only with the button, or by lifting the kettle.
- **Turn off the beeps.** The firmware has no setting for it.
- **Safety:** the boil cut-off and dry-boil protection work in the kettle itself, independent of Home Assistant.
