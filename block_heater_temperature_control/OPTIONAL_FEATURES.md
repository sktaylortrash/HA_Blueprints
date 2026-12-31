# Optional Features and Troubleshooting

[← Back to the main README](README.md)

These features live in three **collapsed, clearly labelled optional sections** of the blueprint editor. Complete **1. Required Setup** and **2. Heating Configuration** as described in the [main README](README.md#blueprint-configuration-layout) first. The Timer and Heating Mode Dropdown helpers remain required by the current blueprint.

| Blueprint section | Details below | What happens if left alone |
| --- | --- | --- |
| **3. Backup Temperature (Optional)** | [Backup source](#1-backup-temperature-source) | Primary sensor only; no backup helper required |
| **4. Timed Overrides (Optional)** | [Overrides](#2-timed-overrides) | Normal automatic control; no override helpers required |
| **5. Outlet Verification & Notifications (Optional)** | [Verification](#3-outlet-verification-and-retry) and [mobile alerts](#4-mobile-failure-notifications) | Verification uses its enabled default; notifications remain disabled |

Expand only the section you want to configure. All original input IDs and defaults are preserved in the grouped blueprint.

## 1. Backup temperature source

Expand **3. Backup Temperature (Optional)**. Choose a second temperature **sensor** or a `weather.*` entity as the backup. A sensor from a weather integration, such as `sensor.regina_temperature`, is treated as a sensor: its **state** contains the temperature, and `unit_of_measurement` contains °C or °F. A `weather.*` entity typically uses `temperature` and `temperature_unit` attributes.

Configure:

- **Backup temperature source**: optional sensor or weather entity.
- **Backup activation delay**: default 5 minutes after the primary becomes unavailable.
- **Backup temperature adjustment (Celsius)**: default 0°C, added after conversion to Celsius. Use a negative offset to treat the backup as colder.
- **Both sources unavailable**: keep current state/timer (default), turn outlets off, or turn outlets on continuously.
- **Temperature Source Dropdown** (optional): a Dropdown helper with the exact options `Primary`, `Backup`, `Unavailable`.

A valid numeric reading does not necessarily guarantee freshness. The blueprint does not impose a universal staleness threshold, because weather integrations and physical sensors publish timestamps differently.

## 2. Timed overrides

Expand **4. Timed Overrides (Optional)**. Create **all three** helpers only if you want timed overrides:

| Helper | Type | Configuration |
| --- | --- | --- |
| Override Mode | Dropdown | Exact options: `Automatic`, `Force Off`, `Force On` |
| Override Duration | Number | Hours; for example 0.5 to 336 in 0.5-hour steps |
| Override Expiration | Date and Time | Enable both date **and** time |

Select these helpers in the blueprint inputs. Set the duration first, then select `Force Off` or `Force On`. The automation stores an **absolute expiration timestamp**, cancels the normal heating timer, and enforces the selected outlet state. `Automatic` cancels the override and resumes temperature control. Changing duration alone does not restart an existing override; return to `Automatic` and select the override again.

The blueprint checks expiration every minute, so expiration may be enforced up to approximately one minute after the exact timestamp. Restart recovery preserves the original expiration rather than restarting the full duration. An override can still be interrupted by a Home Assistant outage, so verify the actual outlet state when service returns.

## 3. Outlet verification and retry

Expand **5. Outlet Verification & Notifications (Optional)** to configure outlet verification. It requires **no additional helpers**. **Verification is enabled by default**, despite being located in an optional section; disable the toggle if you do not want this behavior.

| Blueprint input | Default |
| --- | --- |
| Verify outlet state | Enabled |
| Verification timeout | 5 seconds |
| Additional retry attempts | 2 |
| Delay before retry | 2 seconds |
| Persistent notification on verification failure | Disabled |

The automation sends the requested ON/OFF command, checks the reported state of each configured outlet independently, and retries outlets that do not confirm the state. With two additional retries there are up to **three commands per outlet**. An unresponsive outlet should not block verification of other outlets indefinitely.

Verification checks **Home Assistant's reported switch state**, not actual current draw. If an outlet reports ON but a heater is unplugged, this verification will not detect it. A failed OFF command is particularly important to investigate promptly.

## 4. Mobile failure notifications

In **5. Outlet Verification & Notifications (Optional)**, the **Mobile notification action (optional)** input accepts an action name such as:

```text
notify.mobile_app_my_phone
```

Find the real action name in **Tools → Actions**, searching for `notify.mobile_app_`. Leave the input empty to disable mobile alerts. The Home Assistant Companion App must be configured on the target device with notification permission enabled.

### Notify multiple phones

Home Assistant supports a manually maintained notification group. Add an example like this to `configuration.yaml`, replacing the phone names with your actual notification actions:

```yaml
notify:
  - platform: group
    name: All Mobile Devices
    services:
      - action: mobile_app_phone_one
      - action: mobile_app_phone_two
```

Restart Home Assistant after updating the configuration. In the blueprint's mobile notification input, use `notify.all_mobile_devices`. New phones are **not** automatically added to this group.

### Safe notification delivery test

In **Tools → Actions**, use YAML mode:

```yaml
action: notify.all_mobile_devices
data:
  title: "Block Heater - Test Notification"
  message: "This is a test of the Block Heater outlet verification notification system."
```

Replace the action with an individual `notify.mobile_app_*` action if you are not using a group. This tests notification delivery **without changing the outlet or simulating a failure**. It does not prove the blueprint's failure-detection branch runs correctly.

**Note:** Repeated verification failures may generate repeated push or persistent notifications. The current blueprint does not deduplicate them. Persistent notifications appear in Home Assistant's notification panel, which may be hidden on kiosk dashboards.

## 5. Compact dashboard card

The optional dashboard card can display temperature, outlet state, active Primary/Backup source, heating mode, timer, and override status. Outlet, timer, Override, and Hours controls can use native Home Assistant tiles with more-info popups.

**Preserve the compact formatting:** use a single HTML `<div style="line-height:1.35">` containing `<strong>` and explicit `<br>` tags. Avoid Markdown paragraphs between lines, which reintroduce unwanted spacing in light and dark themes. Set entity IDs to match the installation. No Decluttering Card or HACS dependency is required.

## 6. Troubleshooting

| Symptom | Check |
| --- | --- |
| Backup temperature shows unavailable | Sensor state or weather attributes, unit, and configured backup delay |
| Card does not show Primary/Backup | Temperature Source Dropdown exists and has exact options; card references its entity ID |
| Override shows expired immediately | Date-and-Time helper contains a future timestamp and all three override helpers are selected |
| Override doesn't switch outlet | Automation traces and **Settings → System → Logs** for variable-rendering errors |
| `Invalid entity ID 'get.__call__'` | Use a corrected blueprint; `states.get()` is not supported in Home Assistant templates |
| `two or more values in the same group of exclusion 'repeat'` | Install the corrected verification blueprint; each `repeat` block must use only one repetition method |
| No mobile notification | Verify the `notify.mobile_app_*` action or notification group with a manual test; check Companion App permissions |
| Repeated alerts | Current implementation has no failure deduplication; disable notifications while troubleshooting |

## 7. Recommended testing sequence

1. Confirm normal automatic heating and timer completion with a supervised outlet.
2. Test Force On, Force Off, manual return to Automatic, expiration, and Home Assistant restart recovery if overrides are configured.
3. Confirm outlet verification with the default 5-second timeout and two retries. Do not intentionally interrupt a heater's power during an unsupervised test.
4. Test notification delivery independently through Tools before enabling failure alerts.
5. Review logs and traces after upgrades.

[← Back to the main README](README.md)
