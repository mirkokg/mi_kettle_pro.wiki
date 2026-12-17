# Events and automations

The integration fires events you can use in automations, for example a silent phone notification instead of the kettle's beep. Events are worked out from the kettle's status updates, so they add no extra Bluetooth traffic.

| Entity | Event types |
|---|---|
| `event.mi_kettle_pro_heating_cycle` | `heating_started`, `boil_finished`, `target_reached`, `stopped` |
| `event.mi_kettle_pro_connection` | `connected`, `disconnected` |
| `event.mi_kettle_pro_fault_event` | `fault`, `fault_cleared` |

Replace `mi_kettle_pro` with your prefix; see [Configuration](Configuration#entity-ids).

## Heating cycle
```mermaid
stateDiagram-v2
    direction LR
    state "Not heating<br/>(idle, keeping warm,<br/>cooling down)" as N
    state "Heating<br/>(heating, boiling)" as H
    N --> H: heating_started
    H --> N: boil_finished<br/>peak at least 95 °C,<br/>or cooling down
    H --> N: target_reached<br/>below 95 °C,<br/>now keeping warm
    H --> N: stopped<br/>below 95 °C,<br/>not keeping warm
```

| Event type | Fires when | Attributes |
|---|---|---|
| `heating_started` | Heating starts | `temperature` |
| `boil_finished` | Heating ends after reaching at least 95 °C, or the kettle goes straight to cooling down | `temperature`, `peak_temperature` |
| `target_reached` | Heating ends below 95 °C and the kettle is now keeping warm | `temperature`, `peak_temperature` |
| `stopped` | Heating ends below 95 °C without keeping warm, for example cancelled with the button | `temperature`, `peak_temperature` |

`peak_temperature` is the highest temperature during that heating cycle.

| What happens | Events |
|---|---|
| Boil | `heating_started`, then `boil_finished` |
| Heat to 60 °C and keep warm | `heating_started`, then `target_reached` |
| Press boil, press again to cancel | `heating_started`, then `stopped` |
| Lift the kettle while heating | `heating_started` only |
| Home Assistant connects while the kettle is already keeping warm | none |

Rules:
- One heating cycle gives exactly one end event.
- A disconnect forgets the cycle, so lifting the kettle never causes a late `stopped`.
- Nothing fires for the first status after a (re)connect.

## Connection
| Event type | Fires when |
|---|---|
| `connected` | The link comes up and the login succeeds |
| `disconnected` | A working connection is lost |

It can't tell a lifted kettle from a power cut, poor range, or the Xiaomi Home app taking the connection. The **Connected** binary sensor holds the same information as a state; use it when you need `for:`.

## Fault
| Event type | Fires when | Attributes |
|---|---|---|
| `fault` | The kettle reports a new fault | `error` (`heating`, `sensor`, `dry_boil` or `unknown`), `raw_code`, `temperature` |
| `fault_cleared` | The fault goes away | same |

It only fires for changes during a connection. A fault already present when Home Assistant connects shows on the **Fault** sensor, but doesn't fire.

## How to trigger on an event
An event entity's state is the **time** of its last event. Trigger on any change of the entity and check `event_type`:

```yaml
triggers:
  - trigger: state
    entity_id: event.mi_kettle_pro_heating_cycle
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.attributes.event_type == 'boil_finished' }}"
```

Don't use `to: boil_finished`; that never matches.

## Examples
Replace `notify.mobile_app_your_phone` with your own notify action.

### Water has boiled
```yaml
alias: Kettle boiled
triggers:
  - trigger: state
    entity_id: event.mi_kettle_pro_heating_cycle
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.attributes.event_type == 'boil_finished' }}"
actions:
  - action: notify.mobile_app_your_phone
    data:
      message: "Water boiled ({{ trigger.to_state.attributes.peak_temperature }} °C)"
```

### Water is ready at the keep-warm temperature
```yaml
alias: Kettle ready
triggers:
  - trigger: state
    entity_id: event.mi_kettle_pro_heating_cycle
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.attributes.event_type == 'target_reached' }}"
actions:
  - action: notify.mobile_app_your_phone
    data:
      message: "Water is at {{ trigger.to_state.attributes.temperature }} °C"
```

### Fault alert
```yaml
alias: Kettle fault
triggers:
  - trigger: state
    entity_id: event.mi_kettle_pro_fault_event
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.attributes.event_type == 'fault' }}"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: Kettle fault
      message: "{{ trigger.to_state.attributes.error }} at {{ trigger.to_state.attributes.temperature }} °C"
```

### Kettle unreachable for 10 minutes
```yaml
alias: Kettle offline
triggers:
  - trigger: state
    entity_id: binary_sensor.mi_kettle_pro_connected
    to: "off"
    for: "00:10:00"
actions:
  - action: notify.mobile_app_your_phone
    data:
      message: Kettle has been disconnected for 10 minutes
```

### Switch the active preset in the morning
```yaml
alias: Kettle morning preset
triggers:
  - trigger: time
    at: "06:30:00"
actions:
  - action: select.select_option
    target:
      entity_id: select.mi_kettle_pro_active_preset
    data:
      option: "3"
```
The kettle must be on its base and connected at that time; otherwise the action fails.

### Change a preset temperature
```yaml
action: number.set_value
target:
  entity_id: number.mi_kettle_pro_preset_3_temperature
data:
  value: 80
```

### Turn keep-warm after boiling on
```yaml
action: switch.turn_on
target:
  entity_id: switch.mi_kettle_pro_automatic_heat_preservation_after_boiling
```

More detail: [doc/events.md](https://github.com/mirkokg/mi_kettle_pro/blob/main/doc/events.md) in the repository.
