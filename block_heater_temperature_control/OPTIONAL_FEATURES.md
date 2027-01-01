# Optional Features and Troubleshooting

[← Back to README and basic installation](README.md)

The Block Heater blueprint uses five **unnumbered, collapsible** configuration sections:

| Blueprint section | Initial display | Purpose |
|---|---|---|
| **Required Setup** | Expanded | Core devices and helpers |
| **Heating Configuration** | Expanded | Thresholds, units and heating durations |
| **Backup Temperature (Optional)** | Collapsed | Backup source, offset and recovery validation |
| **Timed Overrides (Optional)** | Collapsed | Temporary Force On and Force Off |
| **Outlet Verification & Notifications (Optional)** | Collapsed | State confirmation, retries and alerts |

For a basic installation, start with **Required Setup** and **Heating Configuration**. Expand only the optional sections you need. Note that **Verify outlet state** is enabled by default, even though its settings are in an optional section.

## Backup Temperature (Optional)

Expand **Backup Temperature (Optional)** to configure a secondary temperature source when the primary becomes unavailable.

- **Backup temperature source (optional):** Select a temperature sensor or a weather entity that provides a current temperature attribute.
- **Temperature Source Dropdown (optional):** An `input_select` with the exact options `Primary`, `Backup`, `Unavailable`. It can be used to show the selected source on a dashboard and is required if recovery validation is enabled.
- **Backup activation delay (minutes):** Default **5**. Prevents brief primary outages from immediately switching sources.
- **Backup temperature adjustment (Celsius):** Default **0°C**, adjustable from -15°C to +15°C. The adjustment is applied after converting the backup reading to Celsius. A negative offset makes the adjusted reading colder.
- **Both sources unavailable:** Choose whether to keep the current outlet/timer state (default), turn outlets off and cancel the timer, or turn outlets on continuously and cancel the timer.

### Primary recovery validation

**Validate primary temperature on recovery (optional)** is disabled by default. To enable it, configure both a backup temperature source and the **Temperature Source Dropdown**.

| Setting | Default |
|---|---:|
| Validate primary temperature on recovery | Off |
| Maximum recovery difference (Celsius) | **5°C** |
| Recovery settling period (minutes) | **10** |

When the primary sensor returns:

1. Compare its valid reading with the **offset-adjusted backup** reading.
2. If the absolute difference is **5°C or less**, return to primary immediately without an alert.
3. If the difference exceeds **5°C**, keep using the backup while the primary settles for **10 minutes**.
4. At the end of settling, compare the latest readings again. If they are now within tolerance, switch to primary silently. If they still differ by more than the threshold, switch to primary and issue a discrepancy notification through the configured mobile notification action.
5. If the backup becomes unavailable during settling, use the valid primary rather than waiting for an impossible comparison.

The settling countdown may restart if Home Assistant restarts during this interval. No additional Date/Time helper is required. A Force On or Force Off override continues to take precedence over temperature control.

This feature is especially useful when a battery-powered outdoor sensor reports a temporarily inaccurate reading after batteries are replaced. The backup weather source may legitimately differ from the local sensor, so set the threshold for your installation.

## Timed Overrides (Optional)

Expand **Timed Overrides (Optional)** to enable temporary manual control. Create and select all three helpers:

| Blueprint field | Helper type | Example entity ID |
|---|---|---|
| Override Mode Dropdown (optional) | Dropdown (`input_select`) | `input_select.block_heater_override` |
| Override Duration Number (optional) | Number (`input_number`) | `input_number.block_heater_override_hours` |
| Override Expiration Date/Time (optional) | Date and Time (`input_datetime`) | `input_datetime.block_heater_override_until` |

The mode dropdown must contain exactly `Automatic`, `Force On`, and `Force Off`. The Date and Time helper must have **both date and time enabled**. Configure the Number helper for the duration in hours (for example, `0.5` for 30 minutes).

- **Force On:** Requests ON until expiration.
- **Force Off:** Requests OFF until expiration.
- **Automatic:** Cancels the override and resumes temperature-based control.
- **Expiration:** Returns to Automatic after the deadline; the periodic check can make expiration appear up to about a minute later than the displayed minute.
- **Restart:** The absolute expiration timestamp is preserved across Home Assistant restarts, rather than restarting the full override duration.

The dashboard may show an old expiration timestamp while the mode is Automatic; that timestamp is inactive in Automatic mode.

## Outlet Verification & Notifications (Optional)

Expand **Outlet Verification & Notifications (Optional)** to configure confirmation and alerts for outlet commands.

| Setting | Default | Meaning |
|---|---:|---|
| Verify outlet state | **On** | Check reported state after a command |
| Verification timeout (seconds) | **5** | Time to wait for state confirmation |
| Additional retry attempts | **2** | Up to three commands total, including initial attempt |
| Delay before retry (seconds) | **2** | Pause before another command |
| Persistent notification on verification failure | Off | Show an alert in Home Assistant notifications |
| Mobile notification action (optional) | Empty | Send push alerts via a `notify.*` action |

Each outlet is checked independently. A successful outlet does not need further retry commands. A failure means Home Assistant did not observe the requested reported switch state within the configured attempts; it does **not** prove that electrical power was absent or present.

### Mobile notifications

For a phone with the Home Assistant Companion App, enter its notification action in **Mobile notification action (optional)**, such as:

```text
notify.mobile_app_pauls_phone
```

Find the available action under **Tools → Actions**. Leave the field empty to disable mobile alerts. Persistent notifications are available in the normal Home Assistant notification interface, but kiosk-mode wall panels may hide that interface.

To notify multiple phones, configure a Home Assistant notification group in `configuration.yaml` using the actual registered mobile notification services:

```yaml
notify:
  - platform: group
    name: All Mobile Devices
    services:
      - action: mobile_app_pauls_phone
      - action: mobile_app_second_phone
```

After reloading the relevant configuration or restarting Home Assistant, set the blueprint's mobile notification action to:

```text
notify.all_mobile_devices
```

Group membership is maintained manually. Replace the example service names with the ones registered on your system.

### Test delivery without disconnecting an outlet

In **Tools → Actions**, use YAML mode to perform:

```yaml
action: notify.all_mobile_devices
data:
  title: "Block Heater - Test Notification"
  message: "This is a test of Block Heater notifications."
```

Replace `notify.all_mobile_devices` with an individual `notify.mobile_app_*` action if you have not created a group. This verifies notification delivery only; it does not exercise outlet failure detection or retry handling.

**Repeated verification failures may produce repeated notifications.** This version does not promise alert deduplication or recovery notifications.

## Dashboard display (optional)

A dashboard card is not required for the automation to operate. If you use the compact Block Heater Markdown card, preserve its single HTML `<div>` structure with `<strong>` and explicit `<br>` line breaks; this avoids unwanted blank lines in light and dark themes. The source dropdown can show `Primary`, `Backup`, or `Unavailable`, and the override helpers can show the selected mode and expiration.

Room-specific kiosk dashboards can use their own cards without changing the blueprint. Mobile alerts are preferable to relying exclusively on the hidden sidebar notification bell.

## Troubleshooting

- **No override response:** Confirm all three override helpers are selected in the blueprint and the mode dropdown has the exact options above. Change `Automatic` to `Force On` and inspect the automation trace.
- **Expiration stays unchanged:** In **Tools → Actions**, test `input_datetime.set_datetime` on the configured expiration helper. If manual updates work, inspect the automation trace and **Settings → System → Logs**.
- **Blank or immediately stopped traces:** Look for template rendering errors in **Settings → System → Logs**. Earlier versions encountered an `Invalid entity ID 'get.__call__'` error; use the corrected blueprint rather than the older version.
- **Backup not selected:** Verify the primary is genuinely unavailable, the activation delay has elapsed, and the backup has a valid temperature reading.
- **Recovery validation does not engage:** Verify both backup source and Temperature Source Dropdown are configured and validation is enabled.
- **Mobile alerts do not arrive:** First test the `notify.*` action directly under **Tools → Actions**; then verify the blueprint action name and phone notification permissions.
- **Outlet retries fail:** Check the switch entity state, device availability, network connectivity, and verification timeout. Reported switch state is not a power meter.

## Safety and updates

Test Force On, Force Off, return to Automatic, expiration, and outlet verification while supervising the connected equipment. Do not rely on an untested automation as a safety interlock. Keep a backup of the last known working blueprint before replacing it, then reload automations and review the saved configuration.

[← Return to README](README.md)
