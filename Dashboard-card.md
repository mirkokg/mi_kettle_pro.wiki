# Dashboard card

The integration includes a card styled after the kettle's screen in the Xiaomi Home app. It's installed and registered automatically, so you don't copy files or add a dashboard resource.

![Card overview](images/card-overview.png)

> **Since 0.9.0:** the card finds the kettle's entities itself, so `prefix` is no longer needed (it still works). With several kettles, pick one with `entity: sensor.<name>_status` (any entity of the kettle). It also shows the screen of your kettle model; see [Layouts per model](#layouts-per-model).

## Add the card
1. Open a dashboard and click the **pencil icon** (Edit dashboard).
2. Click **+** (Add card) in a section, open the **By card** tab and search for `kettle`. Choose **Mi Kettle Pro Card**. If it isn't listed, choose **Manual**.

   ![Card picker](images/card-picker.png)

3. The card has no visual editor; it opens in the YAML editor. Add the `prefix` line, check the preview and click **Save**:

```yaml
type: custom:mi-kettle-pro-card
prefix: mi_kettle_pro
```

![Card editor with prefix](images/card-editor.png)

Here is the card next to a standard entities card:

![Dashboard with the card](images/dashboard-card.png)

> **Always set `prefix`.** The card's built-in default is `mi_smart_kettle_pro`, but with the default device name the entity IDs start with `mi_kettle_pro`. Without the right prefix the card shows **Not connected**, as here with only the `type` line:
>
> ![Card without prefix](images/card-editor-no-prefix.png)

### Finding your prefix
Open **Developer Tools > States** and search for `current_temperature`. The prefix is the part between `sensor.` and `_current_temperature`:

![Developer Tools filtered by current_temperature](images/devtools-states-prefix.png)

| Entity ID | `prefix` |
|---|---|
| `sensor.mi_kettle_pro_current_temperature` | `mi_kettle_pro` |
| `sensor.kitchen_mi_kettle_pro_current_temperature` | `kitchen_mi_kettle_pro` |

## Options
| Option | Required | Default | Description |
|---|---|---|---|
| `type` | yes | | `custom:mi-kettle-pro-card` |
| `prefix` | yes in practice | `mi_smart_kettle_pro` | The common part of your kettle's entity IDs. |
| `name` | no | `Mi Smart Kettle Pro` | Title at the top of the card. |
| `current_temperature` | no | `sensor.<prefix>_current_temperature` | Override one entity ID. |
| `status` | no | `sensor.<prefix>_status` | Override one entity ID. |
| `fault` | no | `sensor.<prefix>_fault` | Override one entity ID. |
| `active_preset` | no | `select.<prefix>_active_preset` | Override one entity ID. |

The preset entities can't be overridden; they're always `number.<prefix>_preset_N_temperature` and `number.<prefix>_preset_N_keep_warm_time`.

Full example:
```yaml
type: custom:mi-kettle-pro-card
prefix: kitchen_mi_kettle_pro
name: Kitchen kettle
```

![Card with a custom name](images/card-custom-name.png)

## Layouts per model
From 0.9.0 the card shows the screen the Xiaomi Home app uses for the kettle model. The layout is picked from the model; set `layout: pro`, `classic` or `viomi` to force one.

| Option (0.9.0) | Description |
|---|---|
| `entity` | Any entity of the kettle to show; the first kettle by default. |
| `device_id` | The kettle's device ID, instead of `entity`. |
| `layout` | `pro`, `classic` or `viomi`; from the model by default. |

**Mi Smart Kettle Pro** (v9–v16): the layout above. v13–v16 show it without the waves, as in their app.

**Mi Smart Kettle** (v1–v5): coloured header with the temperature (the colour follows the water temperature), keep-warm time, water temperature with preset buttons, keep-warm mode with "Do not boil again", and "Extended warm up". Light and dark theme:

![Mi Smart Kettle layout](images/card-classic.png)

**Viomi Smart Kettle** (v6/v7): white screen with the coloured temperature; Mode, Keep warm time and Water temperature open a picker; shortcut settings below:

![Viomi Smart Kettle layout](images/card-viomi.png)

## Using the card
- **Tap a circle** to make that preset active. The circles show each preset's temperature.
- **Drag the Temperature slider** to change the active preset's temperature (40–90 °C).
- **Drag the Duration slider** to change how long it keeps warm (1–24 h; 1–12 h on v13–v16).
- **Boil** and **Keep warm** (Mi Smart Kettle Pro with the patched firmware only): shown above the keep-warm settings when the [buttons](Entities#boil-and-keep-warm-buttons-patched-firmware-0100) exist. A button lights up while boiling or keeping warm, and pulses after a press until the press has finished.

Changes are sent to the kettle when you release the slider.

## Colors and states
The background follows the water temperature, like in the Xiaomi Home app.

| | | |
|---|---|---|
| ![Cold](images/card-cold.png) | ![Warm](images/card-warm.png) | ![Hot](images/card-hot.png) |
| **Blue:** 40 °C or below | **Orange:** 41–80 °C | **Red:** above 80 °C |
| ![Keeping warm](images/card-keeping-warm.png) | ![Fault](images/card-fault.png) | ![Not connected](images/card-disconnected.png) |
| **Keeping warm** at 70 °C | **Fault:** always blue | **Not connected:** dark blue, no animation |

The status line shows `Idling…`, `Heating…`, `Boiling…`, `Keeping warm…`, `Cooling down…`, `Sensor fault` or `Not connected`.

## Dark mode
The card follows the dark mode of your Home Assistant theme: the settings panel turns black.

![Dark mode](images/card-dark.png)

## If the card doesn't appear
| Problem | Fix |
|---|---|
| `Custom element doesn't exist: mi-kettle-pro-card` | Restart Home Assistant, then hard-refresh the browser (Ctrl+Shift+R, or Cmd+Shift+R on Mac). In the Home Assistant app, clear the frontend cache in the app settings. |
| Still missing after a restart | Add the resource yourself: **Settings > Dashboards > three-dot menu > Resources > Add resource**, URL `/mi_kettle_pro/mi-kettle-pro-card.js`, type **JavaScript module**. |
| Card shows **Not connected**, but the entities have values | The `prefix` is wrong. See [Finding your prefix](#finding-your-prefix). |
| Old design after an update | Hard-refresh the browser. |
