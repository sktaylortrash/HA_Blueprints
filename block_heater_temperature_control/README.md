# Temperature-Controlled Block Heater for Home Assistant

A reusable Home Assistant blueprint that controls one or more block-heater outlets according to outdoor temperature. It supports **Celsius or Fahrenheit thresholds**, an **optional backup temperature source**, and a compact dashboard card with source monitoring.

> **Safety:** Use an outdoor-rated smart plug and electrical installation suitable for the heater's power draw. This automation is not an electrical safety cutoff.

## Features

- Four configurable temperature thresholds and three heating durations (1–60 minutes)
- Celsius/Fahrenheit sensor conversion and threshold selection
- Hourly, Home Assistant startup, and primary-sensor recovery checks
- Optional backup temperature sensor or weather entity with failover delay and adjustment
- Configurable fallback if both temperature sources are unavailable
- Automatic timer-based shutoff or continuous heating in extreme cold
- Heating Mode helper, plus optional Temperature Source helper
- Compact built-in dashboard card, **no HACS required**

## Default heating schedule

| Celsius | Fahrenheit | Outlet | Duration | Mode |
|---|---|---|---|---|
| Above -10°C | Above 14°F | Off | None | Off |
| -10°C to above -20°C | 14°F to above -4°F | On | 10 min | Short Heating |
| -20°C to above -30°C | -4°F to above -22°F | On | 25 min | Medium Heating |
| -30°C to above -40°C | -22°F to above -40°F | On | 40 min | Extended Heating |
| -40°C or colder | -40°F or colder | On | Continuous | Continuous Heating |

Threshold values belong to the colder band. When a timed cycle finishes, outlets turn off and the mode returns to `Off` until the next evaluation.

## Requirements

- Home Assistant with automation blueprint support
- Primary temperature `sensor` with numeric state, `device_class: temperature`, and `unit_of_measurement` of `°C` or `°F`
- One or more `switch` entities
- A dedicated Timer helper and Heating Mode Dropdown helper
- **Optional:** Backup temperature `sensor` or `weather` entity, and Temperature Source Dropdown helper

## Installation

### 1. Create helpers

Under **Settings → Devices & services → Helpers**:

1. Create a **Timer**, e.g. `timer.block_heater`. Its initial duration is overridden by the blueprint. **Restore** is optional.
2. Create a **Dropdown**, e.g. `input_select.block_heater_mode`, with these exact options:

   ```text
   Off
   Short Heating
   Medium Heating
   Extended Heating
   Continuous Heating
   ```

3. **Optional, only if using backup source monitoring:** Create a second Dropdown, e.g. `input_select.block_heater_temperature_source`, with these exact options:

   ```text
   Primary
   Backup
   Unavailable
   ```

A backup source does **not** require the second Dropdown. Leave the Temperature Source helper input empty if you don't want the source indicator.

### 2. Install the blueprint

Copy `temperature_controlled_outlets.yaml` to:

```text
/config/blueprints/automation/temperature_controlled_outlets.yaml
```

Go to **Settings → Automations & scenes → Blueprints**, reload automations if necessary, and create or edit your automation. Do not run two automations against the same outlet and timer.

Select the primary sensor, outlet(s), Timer, and Heating Mode helper. Choose **Threshold Unit** (Celsius by default) and configure the corresponding thresholds and durations. Both unit sets remain visible, but only the selected set is used. Thresholds must be strictly descending.

The sensor's unit is detected independently. For example, a Fahrenheit sensor works with Celsius thresholds and vice versa.

### 3. Configure the optional backup

| Blueprint input | Default | Behavior |
|---|---|---|
| Backup Temperature Source | None | Optional `sensor.*` or `weather.*` entity |
| Backup Activation Delay | 5 minutes | Wait after primary becomes unavailable |
| Backup Temperature Adjustment | 0°C | Added to backup reading after conversion to Celsius |
| Both Sources Unavailable | Keep Current State | Alternative: turn outlets off or on continuously |
| Temperature Source Dropdown | None | Optional source monitoring (`Primary`, `Backup`, `Unavailable`) |

**Source selection:**

1. Use the primary sensor whenever its reading is valid.
2. If the primary becomes unavailable, preserve existing outlet/timer behavior during the configured delay.
3. After the delay, use a valid backup reading, including the adjustment. If neither source is usable, apply the selected fallback.
4. Return to the primary immediately when it recovers to a valid reading.

The backup may be a weather integration's temperature **sensor** (e.g. `sensor.regina_temperature`) or a `weather.*` entity. For a sensor, the reading comes from its state and `unit_of_measurement`; for a weather entity, it comes from its current `temperature` and `temperature_unit` attributes. **Forecast highs/lows are not used.**

**Offset example:** If the backup reports -27°C and your adjustment is -3°C, the automation evaluates -30°C. The adjustment input is always in Celsius, even if the backup reports Fahrenheit.

**Source helper behavior:** If configured alongside a backup, the automation updates the helper to `Primary`, `Backup`, or `Unavailable` during temperature evaluations. Without a backup or helper, heating continues normally and no source update is attempted.

### 4. Add the dashboard card

![Block Heater dashboard card](block_heater.png)

1. Open a dashboard and choose **Edit dashboard → Add card → Manual**.
2. Paste `dashboard/block_heater_card.yaml`.
3. Set the example entity IDs in the Markdown template and outlet/timer tiles:

   | Example | Replace with |
   |---|---|
   | `sensor.outdoor_temperature` | Primary sensor |
   | `switch.block_heater_outlet` | Outlet switch |
   | `timer.block_heater` | Timer helper |
   | `input_select.block_heater_mode` | Heating Mode helper |

4. If using backup monitoring, also set `backup_entity`, `source_helper`, and `backup_offset_c` in the Markdown template. **The card offset must match the blueprint offset.** Otherwise leave the optional values empty.
5. Save the card.

The card shows the current primary temperature or, when `Backup` is selected, the **current adjusted backup temperature**. It displays the source indicator only when configured. The card uses a single HTML `<div>` with `<strong>` and `<br>` tags to preserve compact spacing in light and dark themes. Do not replace this with separate Markdown paragraphs.

The card shows **current** temperature, not necessarily the reading used at the last hourly evaluation. The Heating Mode helper reports the automation's last selected operating mode.

## Testing

1. In **Developer Tools → States**, verify the primary and optional backup have numeric readings and the appropriate `°C`/`°F` unit attributes.
2. Test the Heating Mode Dropdown via **Developer Tools → Actions**:

   ```yaml
   action: input_select.select_option
   target:
     entity_id: input_select.block_heater_mode
   data:
     option: "Medium Heating"
   ```

3. At the next hourly run, inspect **Settings → Automations & scenes → [your automation] → Traces**. Confirm the outlet, timer, heating mode, and source helper.
4. For failover testing, make the primary sensor unavailable in a **safe test setup** and allow the backup delay to elapse. Verify `Backup` and the adjusted reading, then restore the primary.
5. Allow a timed cycle to finish and verify the outlet and Heating Mode return to `Off`.

With default thresholds, -25°C and -13°F both select **Medium Heating (25 minutes)**. `automation.trigger` does not simulate the blueprint's trigger IDs, even with `skip_condition: false`.

## Troubleshooting

| Symptom | Check |
|---|---|
| Heating branch skipped | Numeric reading, valid unit, descending active thresholds |
| Wrong heating duration | Selected Threshold Unit and corresponding values |
| Backup not selected | Primary still valid, backup delay, backup state/unit |
| Missing `temperature` / `temperature_unit` attributes | A `sensor.*` backup uses its **state** and `unit_of_measurement`, not weather attributes |
| Source indicator missing | Source Dropdown selected in automation and entity ID configured in card |
| Card says **Mode Unknown** | Heating Mode helper and its five exact options |
| Card displays wrong backup temperature | Offset in card matches blueprint; sensor's displayed unit |
| Timer never finishes | Ensure testing hasn't changed the hourly trigger to every minute |

## Behavior and limitations

- Normal temperature changes are evaluated hourly. Primary recovery and delayed primary-offline events can trigger earlier evaluations.
- If the backup becomes available while the primary is still offline, it may not be evaluated until the next hourly check.
- The blueprint checks whether the backup reading is numeric, **not how recently it was updated**. A stale weather reading may still be accepted.
- Invalid temperature readings or unsupported units skip temperature-based actions; an already-on outlet is not automatically turned off unless the configured fallback is applied.
- An hourly evaluation during an active timed cycle restarts the full selected duration.
- Timer expirations while Home Assistant is offline do not replay a `timer.finished` event. Startup evaluation may start a new cycle.
- Continuous heating cancels the timer and keeps outlets on until a later evaluation changes the mode.
- Manual outlet toggles do not update the mode helper or start the timer. Switch state is not proof of actual power consumption.
- Independent automation instances should use separate timers and helpers.

## Repository layout

```text
block_heater_temperature_control/
├── README.md
├── block_heater.png
├── blueprint/
│   └── temperature_controlled_outlets.yaml
└── dashboard/
    └── block_heater_card.yaml
```

Test both Celsius/Fahrenheit configurations and backup failover in Home Assistant before publishing a release.
