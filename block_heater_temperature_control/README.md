# Temperature-Controlled Block Heater for Home Assistant

A reusable Home Assistant blueprint and compact dashboard card for controlling one or more block-heater outlets using outdoor temperature. It evaluates hourly, on Home Assistant startup, and when an unavailable sensor recovers. Timed cycles turn off automatically; extreme cold enables continuous heating.

> **Safety:** Use an outdoor-rated smart plug and electrical installation suitable for your heater's current and power draw. This automation is not a safety cutoff.

## Features

- Celsius (°C) or Fahrenheit (°F) threshold configuration, with automatic sensor-unit conversion
- Four adjustable thresholds and three heating durations (1–60 minutes)
- Multiple outlets, one shared timer, and a heating-mode Dropdown helper
- Hourly, startup, and sensor-recovery checks; automatic timer-based shutoff
- Compact dashboard card using built-in Home Assistant cards (no HACS required)

## Default heating schedule

| Celsius | Fahrenheit | Outlet | Duration | Mode |
|---|---|---|---|---|
| Above -10°C | Above 14°F | Off | None | Off |
| -10°C to above -20°C | 14°F to above -4°F | On | 10 min | Short Heating |
| -20°C to above -30°C | -4°F to above -22°F | On | 25 min | Medium Heating |
| -30°C to above -40°C | -22°F to above -40°F | On | 40 min | Extended Heating |
| -40°C or colder | -40°F or colder | On | Continuous | Continuous Heating |

Exact threshold values enter the colder band. When a timed cycle finishes, the outlets turn off and the mode becomes `Off` until the next evaluation.

## Requirements

- Home Assistant with automation blueprints
- A numeric temperature `sensor` with `device_class: temperature` and `unit_of_measurement` of `°C` or `°F`
- One or more `switch` entities
- A dedicated Timer helper and Dropdown (`input_select`) helper per automation instance

## Installation

### 1. Create helpers

Under **Settings → Devices & services → Helpers**:

1. Create a **Timer**, e.g. **Block Heater Timer** (`timer.blockheater`). An initial `00:10:00` duration is fine; the blueprint sets durations when starting cycles. **Restore** is optional.
2. Create a **Dropdown**, e.g. **Block Heater Mode** (`input_select.block_heater_mode`), with these exact options:

   ```text
   Off
   Short Heating
   Medium Heating
   Extended Heating
   Continuous Heating
   ```

### 2. Install and configure the blueprint

Copy `blueprints/automation/temperature_controlled_outlets.yaml` to:

```text
/config/blueprints/automation/temperature_controlled_outlets.yaml
```

Go to **Settings → Automations & scenes → Blueprints**, reload automations if needed, and create an automation from **Temperature Controlled Outlets (Celsius/Fahrenheit)**.

Select your temperature sensor, outlet(s), Timer helper, and Dropdown helper. Set **Threshold Unit** to **Celsius** (default) or **Fahrenheit**, then adjust the corresponding four thresholds and three durations.

**Important:** Both sets of threshold inputs appear, but only the selected unit's set is used. The selected thresholds must be strictly descending (`-10 > -20 > -30 > -40` in Celsius; `14 > -4 > -22 > -40` in Fahrenheit). Changing units does not convert customized input values.

The blueprint reads the sensor's unit independently and converts both sensor readings and active thresholds to Celsius for comparison. Thus, a Celsius sensor works with Fahrenheit thresholds and vice versa. An unsupported or missing sensor unit skips temperature actions.

**Updating an existing installation:** Edit the automation that uses this blueprint rather than creating a second automation controlling the same outlet and timer.

### 3. Add the standalone dashboard card

![Block Heater dashboard card](block_heater.png)

1. Open your dashboard and select **Edit dashboard → Add card → Manual**.
2. Paste `dashboard/block_heater_card.yaml`.
3. Replace **every occurrence** of these generic entity IDs:

   | Example | Your entity |
   |---|---|
   | `sensor.outdoor_temperature` | Temperature sensor |
   | `switch.block_heater_outlet` | Outlet switch |
   | `timer.block_heater` | Timer helper |
   | `input_select.block_heater_mode` | Dropdown helper |

4. Save the card.

The card shows temperature in the sensor's reported unit, outlet state, last selected heating mode, and timer status/finish time. It includes an outlet toggle and timer tile. The sample card displays one outlet; add more tiles if needed.

## Testing

1. In **Developer Tools → States**, verify the sensor has a numeric value and `unit_of_measurement` of `°C` or `°F`.
2. Test the Dropdown/card connection under **Developer Tools → Actions**:

   ```yaml
   action: input_select.select_option
   target:
     entity_id: input_select.block_heater_mode
   data:
     option: "Medium Heating"
   ```

3. Wait for the next hourly run, then open the automation's **Traces**. Confirm the selected temperature branch, timer duration, outlet state, and helper update.
4. Let a timed cycle finish. The outlet and helper should return to `Off`.

With default thresholds, **-25°C** and **-13°F** should both select **Medium Heating (25 minutes)**, regardless of the selected threshold unit.

**Manual testing:** `automation.trigger` does not supply the blueprint's normal trigger IDs, even with `skip_condition: false`. If temporarily changing the hourly schedule to `minutes: "/1"`, restore `minutes: "0"` afterward: every minute would otherwise restart an active timer. Avoid running two automations against the same physical outlet.

## Troubleshooting

| Symptom | Check |
|---|---|
| Wrong heating mode or duration | Selected Threshold Unit and its active thresholds |
| Temperature actions skipped | Numeric sensor value, `°C`/`°F` unit, descending thresholds |
| Card says **Mode Unknown** | Dropdown entity ID and exact five options |
| Card shows wrong temperature unit | Sensor's `unit_of_measurement` in Developer Tools → States |
| No hourly action | Automation enabled; inspect Traces |
| Timer ends but outlet remains on | `timer.finished` event and configured timer entity |
| Timer never finishes during testing | Restore the hourly trigger; avoid repeated timer restarts |

## Behavior and limitations

- Ordinary temperature changes are evaluated hourly, not immediately. Startup and recovery from `unknown`/`unavailable` also trigger evaluation.
- Invalid readings, unsupported units, or misordered thresholds skip temperature-based actions; an already-on outlet is **not** automatically turned off.
- An active timer restarts with the full selected duration on a new temperature evaluation.
- Timer expirations while Home Assistant is offline do not replay a `timer.finished` event. Startup evaluation may begin a new full cycle.
- At or below the coldest threshold, the timer is cancelled and outlets stay on until a later evaluation changes the mode.
- Manual outlet toggles do not start timers or update the mode helper. The helper records automation-selected mode, not measured electrical power.
- Multiple outlets share the same timer and receive the same commands. Use separate timers and mode helpers for independent installations.

## Sharing

Suggested repository layout:

```text
home-assistant-block-heater/
├── README.md
├── block_heater.png
├── blueprints/
│   └── automation/
│       └── temperature_controlled_outlets.yaml
└── dashboard/
    └── block_heater_card.yaml
```

Include the blueprint, card, and screenshot before publishing. Validate both Celsius and Fahrenheit threshold configurations in Home Assistant before tagging a release.
