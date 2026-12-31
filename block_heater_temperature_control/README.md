# Temperature-Controlled Outlets (Block Heater)

A reusable Home Assistant automation blueprint for controlling one or more smart outlets based on outdoor temperature. Designed for block heaters, with Celsius/Fahrenheit thresholds, timed heating, and optional reliability features.

## Quick installation

**Recommended: one-click import**

[![Import Blueprint into Home Assistant](blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fsktaylortrash%2FHA_Blueprints%2Frefs%2Fheads%2Fmain%2Fblock_heater_temperature_control%2Fblueprint%2Ftemperature_controlled_outlets.yaml)

**Alternative: import from GitHub**

1. In Home Assistant, go to **Settings → Automations & Scenes → Blueprints → Import Blueprint**.
2. Paste this [blueprint GitHub URL](https://github.com/sktaylortrash/HA_Blueprints/blob/main/block_heater_temperature_control/blueprint/temperature_controlled_outlets.yaml).
3. Import it, then create an automation from the blueprint.

**Last resort: manual installation**

Download [`temperature_controlled_outlets.yaml`](blueprint/temperature_controlled_outlets.yaml) and save it under `<config>/blueprints/automation/<your_folder>/temperature_controlled_outlets.yaml`. Reload automations, then create an automation from the blueprint. Prefer importing so updates are easier to manage.

## Blueprint configuration layout

The automation editor organizes settings into **five collapsible sections**. For a basic installation, complete the first two; the other three are clearly marked **Optional** and can remain collapsed.

| Section in blueprint editor | What to configure | Initial display |
| --- | --- | --- |
| **1. Required Setup** | Temperature sensor, outlet switches, Timer helper, Heating Mode Dropdown | Expanded |
| **2. Heating Configuration** | Celsius/Fahrenheit threshold unit, four thresholds for each unit, and short/medium/extended heating durations | Expanded |
| **3. Backup Temperature (Optional)** | Backup sensor or weather entity, source helper, activation delay, offset, unavailable behavior | Collapsed |
| **4. Timed Overrides (Optional)** | Override mode, duration, and expiration helpers | Collapsed |
| **5. Outlet Verification & Notifications (Optional)** | Verification toggle, timeout, retries, delay, persistent and mobile alerts | Collapsed |

**Note:** Outlet verification is enabled by default even though its settings are in an optional section. Expand Section 5 to disable it if you do not want verification. All other advanced features can be left unconfigured.

See [Optional Features and Troubleshooting](OPTIONAL_FEATURES.md) for Sections 3–5.

## Required setup

You need:

- An outdoor temperature **sensor** reporting °C or °F.
- One or more **switch** entities controlling the outlets.
- A Home Assistant **Timer helper** for timed heating cycles.
- A Home Assistant **Dropdown helper** for heating mode, with these exact options:

  ```text
  Off
  Short Heating
  Medium Heating
  Extended Heating
  Continuous Heating
  ```

Create helpers under **Settings → Devices & services → Helpers → Create helper**. In the blueprint editor, expand **1. Required Setup** and select the temperature sensor, outlets, Timer helper, and Heating Mode Dropdown helper. Then review **2. Heating Configuration** and adjust thresholds and durations as needed.

### Basic operation

The blueprint evaluates temperature hourly and at Home Assistant startup, with additional recovery handling. Heating thresholds and cycle durations are configurable. Defaults in the blueprint are:

| Outdoor temperature (°C) | Behavior |
| --- | --- |
| Above -10 | Heating off |
| -10 through above -20 | Short heating, 10 minutes |
| -20 through above -30 | Medium heating, 25 minutes |
| -30 through above -40 | Extended heating, 40 minutes |
| -40 or colder | Continuous heating |

Thresholds can instead be configured in Fahrenheit. Review your heater's requirements and choose appropriate thresholds and durations; these are examples, not manufacturer specifications.

## Optional features

Sections **3–5** are documented in **[Optional Features and Troubleshooting](OPTIONAL_FEATURES.md)**:

- Weather or secondary physical temperature sensor as backup
- Temperature source indicator and backup adjustment
- Timed **Force On / Force Off** overrides that survive restarts
- Outlet state verification, retries, and failure alerts
- Mobile push notifications or notification groups
- Compact dashboard status card and optional controls
- Troubleshooting and safe testing

None of these features requires an additional mandatory helper for basic operation.

## Updating

Back up the working blueprint and automation configuration before upgrading. Update the blueprint file or re-import the source, reload automations, and reopen the automation to review new inputs. Do not delete and recreate a working automation unless necessary. Test outlet ON/OFF, timer completion, and any enabled optional features after an update.

## Safety and limitations

- A reported switch state of `on` does **not** prove the block heater is drawing power.
- Use appropriately rated outlets, cords, and heaters; follow equipment instructions.
- Home Assistant, sensor, network, or outlet failures can prevent intended switching. Never treat this blueprint as a safety-rated controller.
- If an override or outlet verification feature is enabled, test it with the outlet supervised before relying on it while away.