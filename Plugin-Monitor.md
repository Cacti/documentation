# Monitor

Monitor shows the status of your Cacti devices on one page, so that you can see
at a glance which ones are up, down, recovering, or have breached thresholds.
It can play an alarm sound in the browser when a device goes down. It can also
send email when a device exceeds a ping latency threshold or reboots. Use it
if you watch a Cacti installation from a status board, for example in a
network operations center.

This page describes plugin version 3.1.2, the latest release. Its `INFO` file
declares Cacti 1.2.29 as the minimum version. The development branch has the
same code as the release.

## Requirements

- Cacti 1.2.29 or later.
- The Thold plugin 1.2.1 or later. `INFO` declares `requires = thold:1.2.1`,
  so install and enable [Thold](Plugin-Thold.md) before you enable Monitor.
  The ping latency email also uses Thold's notification settings, as
  [Send email](#send-email) explains.
- Working mail settings in Cacti, to send email. The plugin uses Cacti's mailer
  and the settings on the **Mail/Reporting/DNS/Proxy** tab of **Console >
  Configuration > Settings**.
- A valid **PHP Binary Path** in the Cacti path settings, because the poller
  starts the plugin's script with it. If the setting is empty, the plugin runs
  `php`.
- No extra PHP extension and no external program.

The board also shows Thold, Servcheck, and Syslog information when those
plugins are enabled and the user has access to them. They are optional.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md), with these additions. The directory
name must be `monitor`, not `plugin_monitor`.

1. Download the release into the plugins folder. This example assumes Cacti is
   in `/var/www/html/cacti`:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --depth 1 --branch v3.1.2 \
     https://github.com/Cacti/plugin_monitor.git monitor
   ```

2. Give the web server account ownership of the plugin files. Use `apache` on
   Enterprise Linux, or `www-data` on Debian and Ubuntu:

   ```sh
   sudo chown -R apache:apache /var/www/html/cacti/plugins/monitor
   ```

3. Open **Console > Configuration > Plugins**, then install and enable
   **Device Monitoring**.
4. Grant the **View Monitoring Dashboard** realm to the users who should see
   the **Monitor** tab.
5. Review the settings in [Settings](#settings).

Installation adds the `monitor`, `monitor_text`, `monitor_criticality`,
`monitor_warn`, `monitor_alert`, and `monitor_icon` columns to the Cacti
`host` table. The `monitor` column defaults to on, so every existing device
is monitored after installation. **Enable on new devices** applies only to
devices that you add later.

Installation also creates the `plugin_monitor_notify_history`,
`plugin_monitor_reboot_history`, `plugin_monitor_uptime`, and
`plugin_monitor_dashboards` tables.

## Upgrade

1. Back up the Cacti database.
2. Disable the plugin under **Console > Configuration > Plugins**. Do not
   uninstall it, because uninstalling drops history tables.
3. Replace the files in `plugins/monitor` with the new release and check the
   ownership.
4. Enable the plugin and open the **Monitor** tab. The plugin updates its
   tables when its version changes.

When you upgrade from a release before 3.1, saved dashboards move to a new
format automatically, and the plugin drops the old `url` column.

## Permissions

| Realm | Allows |
| --- | --- |
| **View Monitoring Dashboard** | The page `monitor.php`, which is the **Monitor** tab. |

Users see only the devices that Cacti permits them to see. When Cacti supports
role augmentation, the plugin adds the realm to the **Normal User** role.
Saving, removing, muting, and reordering cards need a POST request with the
Cacti security token, and only the owner of a dashboard can save over it.

## Use Monitor

Select the **Monitor** tab in the Cacti header. The filter bar at the top has
these controls:

- **Layout**: a saved dashboard, or **Unsaved**.
- **Show**: **All Monitored Devices**, **All Devices**, **Devices not
  Monitored**, or **Devices without Thresholds**. **Devices without Service
  Checks** appears when Servcheck is enabled and you may use it.
- **View**: **Default**, **List**, **Tiles**, or **Tiles & Time**.
- **Grouping**: **Default**, **Tree**, **Site**, or **Device Template**. Each
  grouping adds its own selector, such as **Tree**, **Sites**, or **Template**.
- **Search**, **Events**, **Criticality**, **Size**, **Trim**, and
  **Refresh**: narrow and size the display and set the refresh time. **Rows**
  appears in the **List** view only.
- **Refresh**, **Clear**, **Save**, and **New**: apply, reset, or save the
  filter, or save it as a new dashboard. **Rename** and **Delete** appear for a
  saved dashboard that you own.
- A sound button. It reads **Mute** or **Un-Mute** when an alarm sound is
  selected and the file exists. Otherwise it reads **Acknowledge** or
  **Reset**.
- **Devices**: opens the Devices management page, if you may use it.

The screenshot shows the board with monitored devices. A card takes the color
of its state.

![Monitor board with monitored devices][board-image]

The **Events** filter selects any of **Down**, **Recovering**, **Triggered**,
**Down (M/A)**, **Triggered (M/A)**, **Warn Ping**, and **Alert Ping**, plus
**Failed Svc** when Servcheck is available to you. M/A means muted or
acknowledged. The **List** view adds an **Events** column with one pill per
active event, and an **Actions** column that opens a detail dialog for the
device.

### Start monitoring a device

1. Open **Console > Management > Devices** and edit the device.
2. In **Device Monitoring Settings**, check **Monitor Device**.
3. Set **Device Criticality**, and optionally the ping thresholds.
4. Save. The device appears on the **Monitor** tab.

To change many devices, select them in the device list and choose **Change
Monitoring Options**, **Enable Monitoring**, or **Disable Monitoring**.

<a id="sound-alerts"></a>
### Play an alarm sound

The browser plays the sound when a device goes down. The default **Alarm
Sound** value is `attn-noc.wav`, but the plugin ships the file as `Attention
NOC.wav`. With the defaults, no sound plays and the button reads
**Acknowledge**.

1. Open **Console > Configuration > Settings** and select the **Monitor** tab.
2. Choose a file in **Alarm Sound**. The list shows the `.wav` and `.mp3` files
   in `plugins/monitor/sounds`. To add your own sound, copy a file there.
3. Select **Save**.
4. Open the **Monitor** tab. The button now reads **Mute**.

Each user can choose a personal sound under [User settings](#user-settings).
Browsers can block sound until the user interacts with the page. When that
happens, Monitor shows a notice and starts the sound on the next click or key
press.

<a id="send-email"></a>
### Send email

Monitor sends two kinds of email. Both use the Cacti mailer. The sender is
**From Address** and **From Name** on the **Monitor** settings tab. When they
are empty, the plugin uses **From Email Address** and **From Name** from the
Cacti mail settings, and then `Cacti@cacti.net` and `Cacti Reporting`. If the
Thold setting **Send Alerts as Text** is on, the plugin sends plain text.

**Ping latency email.** Follow these steps:

1. Set **Ping Warning Threshold** or **Ping Alert Threshold** on the devices.
2. Set **Warning Latency Notification** or **Alert Latency Notification** to a
   criticality level on the **Monitor** settings tab.
3. On each device, set **Threshold Up/Down Email Notification** in Thold's
   **Device Up/Down Notification Settings**. A device with this field set to
   **Disabled** sends nothing. The default is **Global List**. **List Below**
   uses the device's **Notification List**.
4. For **Global List**, set **Global Notification Email** in the Thold
   settings. If it is empty, the Cacti log shows `WARNING: No Global
   Notification List defined.  Please set under Settings -> Thresholds`.

The plugin sends email for a device that is monitored, up, has a criticality
at or above the level you chose, and has a ping time above the threshold.

**Reboot email.** The plugin detects a reboot when the SNMP uptime of a
monitored device drops below the last value that it stored. This works only
for devices that use SNMP. A monitored device that has no stored uptime yet
counts as rebooted once, so you can receive one notice for each device after
you enable monitoring. Recipients are the **Notification List** setting, and,
when **Include Threshold Alert Lists** is on, the Thold notification settings
of the device.

## Settings

Monitor has three places for settings.

### Console settings

The administrator settings are on the **Monitor** tab of **Console >
Configuration > Settings**.

#### Monitor Settings

| Setting | Default | What it changes |
| --- | --- | --- |
| **Enable on new devices** | Off | Turns on **Monitor Device** for devices that you add. |
| **Notification/Reboot Log Retention** | 1 Month | How long the plugin keeps notification and reboot history. The choices are 1, 2, 3, 4, or 6 months, 1 year, and **Indefinitely**. In 3.1.2, **Indefinitely** deletes all notification and reboot history each time the Monitor poller runs, because the purge treats its value, -1, as a negative number of days. Choose a number of days or months instead. |
| **Alarm Sound** | `attn-noc.wav` | The sound for a device that goes down. See [Play an alarm sound](#sound-alerts). |
| **Loop Alarm Sound** | Off | Repeats the sound until muted. |
| **Refresh Interval** | 60 | Seconds between page refreshes. |
| **Show Icon Legend** | Off | Shows the status legend under the board. |
| **Grouping** | Default | How devices are grouped: **Default**, **Default with permissions**, **Tree**, or **Device Template**. |
| **View** | Default | How devices are drawn: **Default**, **List**, **Names only**, **Tiles**, or **Tiles & Downtime**. |

The board's own **View** list offers **Default**, **List**, **Tiles**, and
**Tiles & Time**, and its **Grouping** list also offers **Site**.

#### Notification Report Format

| Setting | Default | What it changes |
| --- | --- | --- |
| **Format File to Use** | `default.format` | The HTML and CSS wrapper for email. A file that holds more than CSS needs a `<REPORT>` tag, which the plugin replaces with the report. |

#### Ping Threshold Notifications

| Setting | Default | What it changes |
| --- | --- | --- |
| **Warning Latency Notification** | Disabled | Sends email when a device's ping time is above its warning threshold and its criticality is at or above this level. |
| **Alert Latency Notification** | Disabled | The same for the alert threshold. |
| **How Often to Resend Emails** | Every Occurrence | The interval between repeat emails for a device that stays above a threshold. The choices run from every occurrence to every 4 hours. |

The criticality levels are **Disabled**, **Low**, **Medium**, **High**, and
**Mission Critical**.

#### Reboot Notifications

| Setting | Default | What it changes |
| --- | --- | --- |
| **Send Reboot Notifications** | On | Sends reboot email. |
| **Send one Email to all addresses** | On | Sends one message to all recipients, not one each. |
| **Include Threshold Alert Lists** | On | Adds the Thold notification settings of each device to the recipients. |
| **Subject** | Cacti Device Reboot Notification | The subject of the reboot email, up to 60 characters. |
| **Email Body** | A short HTML message with a `<DETAILS>` tag | The body. `<DETAILS>` is the only replacement tag. |

#### Notification Email Addresses

| Setting | Default | What it changes |
| --- | --- | --- |
| **From Name** | Empty | The sender name. |
| **From Address** | Empty | The sender address. |
| **Notification List** | None | A Thold notification list that receives reboot email. |
| **Email Addresses** | Empty | Shown on the page, but the plugin code does not read it. Use **Notification List**. |

### Device settings

Each device has a **Device Monitoring Settings** section on **Console >
Management > Devices**, in the device edit form:

| Field | Default | What it changes |
| --- | --- | --- |
| **Monitor Device** | Follows **Enable on new devices** | Shows the device on the **Monitor** tab. |
| **Device Criticality** | Disabled | The level that email thresholds compare against. |
| **Ping Warning Threshold** | Empty | Ping time in milliseconds above which a warning applies. 0 disables it. |
| **Ping Alert Threshold** | Empty | The same for an alert. |
| **Re-Baseline Warning** | Do not Change | Sets the warning threshold to a percentage above the current average ping time. |
| **Re-Baseline Alert** | Do not Change | The same for the alert threshold. |
| **Down Device Message** | Empty | Text shown while the device is down or recovering. |
| **Device icon** | 0 | The icon that represents the device. |

<a id="user-settings"></a>
### User settings

Each user can set personal options on the **Monitor Settings** tab of the
Graph Settings page: **Alarm Sound**, **Loop Alarm Sound**, **Show Icon
Legend**, **Show Uptime**, **Zoom to Errors**, **Zoom Background**, and **Zoom
Fontsize**. The defaults are the console values; **Zoom Fontsize** is 50px.

## How Monitor collects data

Monitor does not poll devices. It reads the device status that Cacti's poller
already records. On the main Data Collector (poller ID 1), the plugin starts
`poller_monitor.php` in the background at the end of each polling cycle. The
script checks uptime for reboots, sends reboot email, sends ping threshold
email, and purges old history.

The script writes a log line that starts with `MONITOR STATS`. It shows the
elapsed time, reboots, down devices, notifications, and purges. The plugin
keeps notification history, reboot history, and uptime in its own tables, and
purges history older than **Notification/Reboot Log Retention**. If that
setting is empty, the plugin purges after 120 days.

## Command-line tools

The poller starts `poller_monitor.php`. To test it, run it from the plugin
directory as the web server account:

```console
usage: poller_monitor.php [--debug]

  --debug       - debug execution, e.g. for testing
```

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| The plugin cannot be enabled. | Install and enable Thold 1.2.1 or later first. |
| No **Monitor** tab. | The user lacks the **View Monitoring Dashboard** realm. |
| A device is missing from the board. | Check **Monitor Device** on the device and the **Show** filter. Users see only devices they may view. |
| No sound, and the button reads **Acknowledge**. | Choose an **Alarm Sound** whose file exists in `plugins/monitor/sounds`. |
| No ping latency email. | Check the four steps in [Send email](#send-email), and that the device is up and above its threshold. |
| Email fails. | Look in the Cacti log for `WARNING: Monitor had problems sending to ...`. A sent message logs `NOTICE: Email Notification Sent to ...`. Both use the `MONITOR` category. |
| A burst of reboot email after you enable monitoring. | Devices with no stored uptime count as rebooted once. |

## Uninstall

Uninstalling the plugin drops the `plugin_monitor_notify_history`,
`plugin_monitor_reboot_history`, and `plugin_monitor_uptime` tables. The
`plugin_monitor_dashboards` table and the six columns on the `host` table
stay in the database. Back up the database before you uninstall.

## Related pages

- [Plugin Management](Plugins.md)
- [Thold](Plugin-Thold.md)
- [Plugin repository](https://github.com/Cacti/plugin_monitor) and its
  [README][monitor-readme]

[board-image]: images/plugin-monitor-dashboard.png
[monitor-readme]: https://github.com/Cacti/plugin_monitor/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
