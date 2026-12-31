# Temperature-Controlled Block Heater for Home Assistant

A reusable Home Assistant automation blueprint and compact Lovelace dashboard card for controlling vehicle block heaters (or other outdoor loads) using an outdoor temperature sensor.

The automation checks temperature hourly, at Home Assistant startup, and when a previously unavailable sensor recovers. It runs timed heating cycles at moderate cold temperatures and keeps the outlet on continuously at extreme cold temperatures.

> **Safety:** Use a properly rated, outdoor-suitable smart plug and electrical installation for the connected heater. Confirm the plug's current and power ratings against the heater's nameplate. This automation is not a safety cutoff or a substitute for electrical protection.

## Features

- Four configurable Celsius temperature thresholds
- Three configurable heating durations (1–60 minutes)
- One or more switch entities controlled together
- Hourly evaluation on the hour
- Startup evaluation and recovery from `unknown` / `unavailable` sensor readings
- Timer-based shutoff in one automation
- Continuous-on mode below the coldest threshold
- Dropdown helper reporting the automation's last selected operating mode
- Compact dashboard card using built-in Home Assistant cards; no HACS dependency

## Default heating schedule

| Outdoor temperature | Outlet | Timer | Mode helper |
| --- | --- | --- | --- |
| Above -10 °C | Off | Cancelled | Off |
| -10 °C to above -20 °C | On | 10 minutes | Short Heating |
| -20 °C to above -30 °C | On | 25 minutes | Medium Heating |
| -30 °C to above -40 °C | On | 40 minutes | Extended Heating |
| -40 °C or colder | On | Cancelled | Continuous Heating |

Exact boundary values belong to the colder band. For example, -20 °C starts medium heating, and -40 °C selects continuous heating.

After a timed cycle expires, the outlet turns off and the mode helper returns to `Off`. A new cycle starts at the next hourly check, unless startup or sensor recovery causes an earlier evaluation.


## Requirements

- Home Assistant with automation blueprints enabled
- Temperature sensor exposed as a `sensor` entity and reporting **degrees Celsius**
- One or more controllable `switch` entities
- One dedicated Timer helper
- One dedicated Dropdown (`input_select`) helper

The blueprint expects thresholds in strictly descending order: `threshold_1 > threshold_2 > threshold_3 > threshold_4`.

## Installation

### 1. Create the Timer helper

1. Open **Settings → Devices & services → Helpers**.
2. Select **Create helper → Timer**.
3. Name it **Block Heater Timer**.
4. Set an initial duration such as `00:10:00`. The blueprint overrides this duration for each timed cycle.
5. Optionally enable **Restore** so an active timer can recover after a Home Assistant restart.
6. Save and note the entity ID (for example, `timer.blockheater`).

### 2. Create the heating mode Dropdown helper

1. Open **Settings → Devices & services → Helpers**.
2. Select **Create helper → Dropdown**.
3. Name it **Block Heater Mode**.
4. Add these **exact** options, including capitalization:

```text
Off
Short Heating
Medium Heating
Extended Heating
Continuous Heating
```

5. Save and note the entity ID (for example, `input_select.block_heater_mode`).

The automation calls `input_select.select_option` with these exact strings. If the helper has different options, those actions will fail.

### 3. Install the blueprint

Copy `blueprints/automation/temperature_controlled_outlets.yaml` into your Home Assistant configuration directory at:

```text
/config/blueprints/automation/temperature_controlled_outlets.yaml
```

Then open **Settings → Automations & scenes → Blueprints** and reload automations/blueprints if necessary. Create an automation using **Temperature Controlled Outlets**.

If you already have an automation created from an earlier version of this blueprint, **edit that automation instead of creating a second one**. Two automations controlling the same outlet and timer can conflict.

### Optional timed overrides (survive restarts)

The override feature is **disabled unless all three helpers are selected** in the blueprint. Users who do not need overrides can skip this section entirely.

Under **Settings → Devices & services → Helpers**, create:

1. **Dropdown**, e.g. `input_select.block_heater_override`, with exact options `Automatic`, `Force Off`, `Force On`. Set the initial option to **Automatic**.
2. **Number**, e.g. `input_number.block_heater_override_hours`, for the duration in **hours**. Suggested minimum `0.5`, maximum `336` (14 days), step `0.5`, default `3`.
3. **Date and/or time**, e.g. `input_datetime.block_heater_override_until`, with **both date and time** enabled. The automation writes the expiration; you do not need to set it manually.

Select these three helpers in the blueprint's **Override Mode Dropdown**, **Override Duration Number**, and **Override Expiration Date/Time** fields.

To use an override:

1. Set the Number helper to the desired hours (e.g. `72` for three days away, or `3` for extended heating).
2. Change the Dropdown from **Automatic** to **Force Off** or **Force On**.
3. The automation immediately cancels the normal heating timer and enforces the selected outlet state. The expiration is stored as an absolute date/time, so restarts do not extend it.
4. When it expires (checked each minute), the Dropdown returns to **Automatic** and temperature control resumes. Selecting **Automatic** manually also resumes control immediately.

**Note:** To start another override with the same mode, switch to **Automatic** first, then select the desired mode again. Changing the duration Number alone does not restart or extend an active override.

During Force On/Off, hourly checks and heating-timer completion cannot change the override state. On startup, an active override is re-enforced; an expired override is cleared. The Heating Mode helper displays `Off` for Force Off and `Continuous Heating` for Force On, so the Override Dropdown is the authoritative indicator that an override is active.

### 4. Configure the blueprint

Select the temperature sensor, outlet switch(es), timer helper, and mode helper, then adjust thresholds and durations if desired.

Example configuration from the original installation:

| Blueprint input | Example |
| --- | --- |
| Temperature Sensor | `sensor.backdoortemp_temperature` |
| Controlled Outlets | `switch.tofsmygga_plug_outdoor_switch_1` |
| Outlet Timer | `timer.blockheater` |
| Heating Mode Helper | `input_select.block_heater_mode` |
| Thresholds 1–4 | `-10`, `-20`, `-30`, `-40` °C |
| Durations 1–3 | `10`, `25`, `40` minutes |

Each independent blueprint instance should have its **own timer and mode helper**.

### 5. Add the standalone dashboard card

![Block Heater Card](block_heater.png "block heater card example")

1. Open the dashboard you want to use.
2. Choose **Edit dashboard → Add card → Manual**.
3. Paste the contents of `dashboard/block_heater_card.yaml`.
4. Replace **every occurrence** of these example entity IDs with your own:

| Example ID in card | Replace with |
| --- | --- |
| `sensor.outdoor_temperature` | Your Celsius temperature sensor |
| `switch.block_heater_outlet` | Your outlet switch |
| `timer.block_heater` | Your Timer helper |
| `input_select.block_heater_mode` | Your Dropdown helper |

5. Save the card.

The standalone card displays the temperature, actual outlet state, last automation-selected heating mode, timer state/finish time, and outlet/timer tiles. It uses Home Assistant's built-in Markdown, Tile, Horizontal Stack, and Vertical Stack cards.

> **Multiple outlets:** The blueprint supports multiple switches, but the sample dashboard card shows only one. Customize the card to show additional switches if needed.

## Testing

### Verify the Dropdown and dashboard

Open **Developer Tools → Actions**, select `input_select.select_option`, and test with your actual helper entity:

```yaml
action: input_select.select_option
target:
  entity_id: input_select.block_heater_mode
data:
  option: "Medium Heating"
```

The dashboard should display **Medium Heating**. This only tests the helper/card connection, not the temperature automation.

### Verify an actual temperature evaluation

The most straightforward test is to wait until the next top of the hour, then inspect **Settings → Automations & scenes → [your automation] → Traces**.

Check that:

1. The `temperature_check` trigger ran.
2. The temperature was a valid numeric Celsius reading.
3. The thresholds were in descending order.
4. The correct branch selected the outlet and timer actions.
5. The Dropdown helper updated to the corresponding mode.

**Manual-run caveat:** The blueprint branches on trigger IDs. Calling `automation.trigger` manually does **not** simulate the `temperature_check` trigger ID, even with `skip_condition: false`. To test a full branch, use a genuine scheduled trigger or a simulated trigger in the automation trace interface where supported.

For a short-lived schedule test, temporarily change the blueprint's `time_pattern` trigger from `minutes: "0"` to `minutes: "/1"`, reload automations, observe a run, and **restore `minutes: "0"` afterward**. Every one-minute run restarts an active heating timer, so do not leave this test schedule enabled.

### Verify timer completion

Allow a timed cycle to finish normally. The outlet should turn off and the Dropdown helper should change to `Off`.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Card says **Mode Unknown** | Verify the Dropdown helper exists, has the exact five options, and has been updated by the automation. |
| No action at the top of the hour | Confirm automation is enabled; inspect Traces and sensor numeric state. |
| Heating branch is skipped | Confirm sensor uses Celsius and thresholds are strictly descending. |
| Timer runs but outlet stays on | Check `timer.finished` event handling and whether the configured timer matches the event's entity ID. |
| Card shows `unavailable` | Verify entity IDs and integrations under Developer Tools → States. |
| Timer never finishes during testing | Make sure the temporary every-minute schedule has been reverted. |
| Card mode differs from temperature band | The helper shows the last **executed** mode; normal temperature changes are only evaluated hourly. |

## Behavior and limitations

- **Hourly operation:** Normal temperature changes do not immediately trigger a new heating cycle. Checks occur on the hour, at startup, or on sensor recovery.
- **Sensor recovery:** Only transitions from `unknown` or `unavailable` to a numeric state cause immediate reevaluation.
- **Invalid sensor readings:** Temperature-based actions are skipped. This does not automatically turn off an outlet already on.
- **Invalid thresholds:** Temperature-based actions are skipped when thresholds are not strictly descending.
- **Startup:** A valid temperature reading starts a new full cycle; it does not reconstruct time already elapsed before restart.
- **Offline timer expiry:** Home Assistant does not replay `timer.finished` events that expire while Home Assistant is offline. A restart evaluation may begin a new cycle instead.
- **Manual controls:** Manually toggling an outlet does not start a timer or update the mode helper. The helper is not a live electrical power sensor.
- **Continuous mode:** At or below the coldest threshold, the timer is cancelled and the outlet stays on until a later evaluation selects another mode.
- **Multiple outlets:** All configured outlets receive the same commands and share the selected timer.
- **Timer restart:** An hourly evaluation during an active timed cycle restarts the timer with the full selected duration.
