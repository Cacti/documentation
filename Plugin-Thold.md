# Thold

The Thresholds plugin (`thold`) is a fault management system driven by the
data in Cacti graphs. After each poll it checks data sources against
thresholds, raises alerts and warnings, and sends notifications by email,
syslog, and SNMP trap or inform. It can also notify people when a device
changes status. Use this page if you administer Cacti and want to be told
when a measured value or a device goes out of range.

This page describes plugin version 2.1, the latest release.

## Requirements

- Cacti 1.2.29 or later and PHP 8.1 or later. On PHP 8.0 the plugin refuses to
  install or enable and logs why. On PHP 7.4, which Cacti 1.2.29 through
  1.2.31 still accept, the plugin cannot load and Cacti pages fail, so
  upgrade PHP before you upgrade Thold.
- No other plugins.
- Working email in Cacti, configured under **Console > Configuration >
  Settings > Mail/Reporting/DNS**, for email notifications.
- The PHP binary set in Cacti. The poller uses it to start `poller_thold.php`
  and `thold_notify.php` in the background, and the Threshold Daemon uses it
  to start its child processes.
- The Cacti SNMP Agent plugin, for SNMP notifications.
- systemd, only if you run the optional Threshold Daemon as a service. The
  plugin ships a unit file.

<a id="installation"></a>
## Install and enable

Install the plugin in `plugins/thold`. The directory name must be `thold`, not
`plugin_thold`. Then follow [Plugin Management](Plugins.md) to install and
enable it.

After you enable it:

1. Send a test email under **Console > Configuration > Settings >
   Mail/Reporting/DNS** to confirm that Cacti can send mail.
2. Open **Console > Configuration > Settings** and review the
   **Alerting/Thold** tab, which holds the global defaults.
3. Grant the realms below to your users.

## Permissions

| Realm | Allows |
| --- | --- |
| **Configure Thresholds** | Create, edit, and delete thresholds on **Console > Management > Thresholds** (`thold.php`), and use the bulk threshold actions. |
| **Configure Threshold Templates** | Create, edit, import, and export threshold templates on **Console > Templates > Threshold** (`thold_templates.php`). |
| **Manage Notification Lists** | Edit notification lists and the notification queue (`notify_lists.php`, `notify_queue.php`). |
| **View Thresholds** | See the **Thold** tab with the **Dashboard**, **Thresholds**, **Log**, and **Device Status** pages (`thold_graph.php`). |

When Cacti provides role augmentation, the plugin adds **View Thresholds** to
the **Normal User** role, **Configure Threshold Templates** to the **Template
Editor** role, and the threshold and notification list pages to the **General
Administration** role.

Users see only the devices, thresholds, and graphs they may view under Cacti's
permissions. A user can save High, Low, and Normal trigger commands, which run
programs on the Cacti server, only when **Enable Command Execution** is on and
the user also holds the **Settings** realm. Other users keep the stored
commands and do not see the command fields.

`cli/apply_realms.php` grants **View Thresholds** to every Cacti user at once.
Run it only if you want that.

## First use

1. Create a notification list. Open **Console > Management > Notification
   Lists** and select **Add**. On the **General** tab, enter a **Name**, enter
   **To Email Addresses**, leave **Enabled** checked, and select **Create**.
   The list appears in **Notification Lists**.
2. Open **Console > Management > Thresholds** and select **Add**. Under
   **Threshold Creation Criteria**, set **Create Type** to **Non Templated**.
   Select the **Device**, the graph, and the data source in turn, then select
   **Create**. The threshold edit page opens.
3. In the threshold, choose your list in **Alert Notification List**. Set the
   **High Threshold** and **Low Threshold** under **Alert - High / Low
   Settings**, and select **Save**.
4. Open the **Thold** tab, then **Thresholds**. The threshold is listed with a
   status color. Selecting a threshold name opens it for editing.
5. To test it, set a limit that the current value already breaches. After the
   value has stayed in breach for the **Breach Duration**, the status turns to
   **Alert** and the list receives an email. Restore the limit afterward. The
   **Log** page shows the alert and the restoral.

<a id="using-thold"></a>
<a id="threshold-types-and-data-manipulation"></a>
<a id="create-a-notification-list"></a>
<a id="notification-queue"></a>
## Daily tasks

### Watch the Thold tab

The **Thold** tab opens on the **Dashboard**, a set of cards for threshold
health, breaches, alerts, device status, run statistics, and the notification
queue. Filter the cards by site and timespan, and reorder, remove, expand, or
refresh them. The layout is saved for each user. The **Run Statistics** card
needs **Configure Thresholds**, and the **Notification Queue** card needs
**Manage Notification Lists**. With the Intropage plugin, every card also
appears as an Intropage panel. The **Thresholds**, **Log**, and **Device
Status** pages list thresholds, the threshold log, and device state.

### Manage thresholds

**Console > Management > Thresholds** opens **Threshold Management**. The
filters are **Search**, **Site**, **Device**, **Template**, **Data Template**,
**Status**, and **Thresholds**. The color legend covers Alert, Baseline Alert,
Warning, Notice, Ok, Acknowledgment, and Disabled. Select thresholds and use
an action: **Acknowledge**, **Suspend Notifications**, **Resume
Notifications**, **Delete**, **Enable**, **Disable**, **Reapply Suggested
Names**, or **Propagate Template**.

![Six synthetic thresholds in the list](images/plugin-thold-thresholds.png)

Each threshold has a **Threshold Type**:

- **High / Low** alerts when the value is above the high value or below the
  low value for the **Breach Duration**.
- **Time Based** alerts when the value breaches the high or low value
  **Breach Count** times within the **Breach Window**.
- **Baseline Deviation** compares the value with a floating window of past
  data and alerts when the change goes up or down by more than the
  **Deviation UP** or **Deviation DOWN** value.

High / Low and Time Based thresholds have a warning section and an alert
section. **Re-Alert Cycle** sets how often to notify again while the
threshold has not cleared. **Data Type** chooses how the value is calculated:
**Exact Value**, **CDEF**, **Percentage** (with a **Percent Data Source** as
the denominator), **RPN Expression**, or **Upper + Lower bytes**. An RPN
expression can use other data sources of the same graph and follows RRDtool
RPN logic.

### Create thresholds from templates

Create a threshold template on **Console > Templates > Threshold** for a data
template, then apply it in one of these ways:

1. Add the template to a device template, or to one device under
   **Associated Threshold Templates**. Thresholds are created for each device
   made from that device template when **Auto Create Thresholds** is on or
   when automation runs.
2. On **Console > Management > Graphs**, select graphs, choose the action
   **Create Threshold from Template**, choose a template, and continue. The
   same action exists for data sources.
3. Run `cli/thresholds.php`, described under
   [Command-line scripts](#command-line-scripts).

To move templates between systems, use **Export** on the template list and
the **Import** button on the same page, or `cli/import.php`.

### Manage notification lists

A notification list is a named group of recipients.

1. Open **Console > Management > Notification Lists** and select **Add**.
2. On the **General** tab, enter a **Name** and **Description**, leave
   **Enabled** checked, and enter **To Email Addresses** and optionally
   **BCC Email Addresses**. Select **Create**.
3. Use the **Devices**, **Thresholds**, and **Templates** tabs and the
   **Associate** action to link items to the list.

You can duplicate or delete lists from the list page. Choose a list in the
**Alert Notification List** and **Warning Notification List** fields of a
threshold or template. For device up and down events, set **Threshold Up/Down
Email Notification**, **Notification List**, and **Host Failure Count** under
**Device Up/Down Notification Settings** on the device page.

### Acknowledge a breached threshold

On the **Thresholds** page, each breached threshold has icons to acknowledge
it, to suspend notifications until it clears, and to resume notifications.
The same actions exist in bulk on **Threshold Management**.

### Review the notification queue

When **Enable Notification Queue** is on, **Console > Management >
Notification Queue** shows **Event Notifications**, with the columns
**Attempts** and **Next Attempt**. Filter by **Topic** and **Processed**. The
**Suspend** and **Resume** buttons pause and restart sending, and the page
title shows who suspended it and how long ago.

A failed email is tried up to five times, waiting 1, 2, 4, and 8 minutes
between attempts. After the fifth failure the entry stays as an error and is
not retried.

> **Warning:** **Purge** removes every pending notification from the queue.

## Settings

Settings are on **Console > Configuration > Settings** under the
**Alerting/Thold** tab. Some defaults are presets that fill new thresholds and
templates. The setting descriptions in the interface give more detail.

### General

| Setting | Default | Effect |
| --- | --- | --- |
| **Disable All Thresholds** | Off | Stops alerting on all thresholds, for example during network maintenance. |
| **Auto Create Thresholds** | Off | Creates all thresholds of the device template when a device is created or saved, or when automation runs. |
| **Consider Unknown Data as Zero** | Off | Treats unknown data (`U`) as zero in threshold checks. |
| **Default Management Status** | Any | Status filter that **Threshold Management** opens with. |
| **Recent Time** | 30 Minutes | How long a restored threshold stays marked **Recovered**. Choices run from 10 Minutes to 8 Hours. |
| **Empty ifHighSpeed Default** | 10000 | Value used for expression thresholds when `ifHighSpeed` and `ifSpeed` are both zero. |

### Notification Preferences

| Setting | Default | Effect |
| --- | --- | --- |
| **Disable Legacy Notifications** | Off | Disables email alerts that are not tied to a notification list. |
| **Threshold Notification Templated** | Off | A new threshold template owns its notification settings by default. |
| **Enable Command Execution** | Off | Allows commands to run on threshold breach and restoral. |
| **Enable Per Thold Notification** | Off | Allows custom email bodies on individual thresholds. |
| **Enable Notification Queue** | Off | Sends notifications out of band instead of inline. |
| **Enable Sending Alert Emails to Warning Notification Lists** | Off | Recipients of the warning list also receive alert emails. |

### Threshold Daemon

| Setting | Default | Effect |
| --- | --- | --- |
| **Enable Threshold Daemon** | Off | Checks thresholds in a dedicated daemon, to improve performance or to move monitoring to another server. |
| **Force Threshold Daemon Debug** | Off | Turns on daemon debug output for systemd or command-line runs, from the next loop. |
| **Daemon Down Notification Frequency** | Every 2 Hours | How often to email when the daemon is down. Choices run from Disabled to Every 2 Hours. |
| **Daemon Threads** | The Cacti **concurrent_processes** value | Number of threads the daemon uses, 1 to 10. |

### Logging

**Log Threshold Breaches**, **Show Data Source in Log**, **Log Threshold
Changes**, **Debug Log**, and **Log action Consider Unknown Data as Zero** are
off by default and add detail to the Cacti log. **Alert Log Retention**
(default 1 Month) sets how long threshold log entries are kept: 1, 2, 3, 4, or
6 months, 1 year, or Indefinitely.

### Syslog Settings

**Syslog Enabled**, **Default Priority/Level**, and **Default Facility** are
presets for new thresholds.

### Alert Presets and Baseline Presets

| Setting | Default | Effect |
| --- | --- | --- |
| **Weekend exemptions** | Off | Thold does not run on weekends. |
| **Default Trigger Count** | 1 | Consecutive breaches needed to raise an alert. |
| **Re-Alerting** | 12 | Repeats the alert after this many poller cycles. |
| **Baseline Time Range Default** | 86400 | Default time range for baseline thresholds. |
| **Baseline Trigger Count** | 2 | Consecutive breaches of the baseline needed to raise an alert. |
| **Baseline Deviation Percentage** | 20 | Default deviation for baseline thresholds. |

### SNMP Notification Options

| Setting | Default | Effect |
| --- | --- | --- |
| **SNMP Notifications** | Off | Sends threshold status messages (informs or traps) to SNMP receivers. Needs the Cacti SNMP Agent plugin. |
| **Disable Warning Notifications** | Off | Sends no notification for warning breaches. |
| **Disable Restoration Notifications** | Off | Sends no notification when a threshold returns to normal. |

### Emailing Options

**Send Emails with Urgent Priority**, **Send Alerts as Text**, and **Send
Email separately for each address** are off by default. Without **Send Alerts
as Text**, alerts are HTML with the graph embedded. **From Email Address** and
**From Name** default to the Cacti mail settings.

### Device Notification Options

**Enable Notifications** (on) turns on dead and recovering device
notifications. **Single Email Notification** (on) sends one email per cycle
for all down devices. **Global Notification Email** is the recipient when a
device uses the global list. **Down Subject**, **Down Message**, **Recovering
Subject**, and **Recovering Message** set the email text and support tags such
as `<HOSTNAME>` and `<DESCRIPTION>`. **Status Change Command** runs a program
without arguments when a device changes state.

### Alert/Warning Message Defaults

**Threshold Alert Message**, **Threshold Warning Message**, and **Threshold
Restoral Message** hold the text at the top of each notification. Each allows
up to 1024 characters and may contain HTML, which is removed from text-only
emails.

## Background processing

After each polling cycle, the poller starts `poller_thold.php` in the
background. If the previous run is still active, the new one logs `Thold
poller N skipped a launch` and exits. One run checks all thresholds, updates
device status, sends device up and down notifications, deletes threshold log
entries older than **Alert Log Retention**, and writes a `THOLD STATS` line to
the Cacti log. When **Enable Notification Queue** is on, each run also sends
queued notifications.

When **Enable Threshold Daemon** is on, `thold_daemon.php` runs the checks
instead. The poller script then only checks that the daemon is alive, and it
emails administrators if the daemon stopped, at the interval in **Daemon Down
Notification Frequency**.

To run the daemon as a systemd service:

1. Copy `plugins/thold/service/systemd/thold_daemon.service` to
   `/etc/systemd/system`.
2. Edit the copy. Replace `<CACTIDIR>` with your Cacti base path. Change
   `mariadb.service` to `mysql.service` if you use MySQL. Change `User=apache`
   to the user that runs your poller, for example `www-data` on Debian and
   Ubuntu.
3. Load and start the service:

   ```console
   systemctl daemon-reload
   systemctl enable --now thold_daemon
   ```

4. Check `systemctl status thold_daemon`, then check **Enable Threshold
   Daemon** on the **Alerting/Thold** tab.

If you enable the daemon in Cacti but do not run the service, nothing checks
thresholds.

For counter, derive, and absolute data sources, a gap of more than two
sampling intervals leaves the threshold state unchanged and starts a new
baseline.

<a id="command-line-tools"></a>
## Command-line scripts

Run these from the Cacti directory as the user that runs the poller. They need
a working Cacti installation. Write each value after an equals sign, as in
`--host-ids='3 4'`.

`cli/thresholds.php` creates thresholds from threshold templates:

| Option | Meaning |
| --- | --- |
| `--auto-create=N` | Create all thresholds from the templates of the device template of device `N`, then stop. |
| `--host-ids='N1 N2 ...'` | Device IDs to create thresholds for. |
| `--graph-template=N` | Graph template ID to create thresholds for. |
| `--thold-template=N` | Threshold template ID to use. |
| `--graph-ids='N1 N2 ...'` | Graph IDs to create thresholds for. |

Without `--auto-create`, give at least one of the device, graph template,
threshold template, or graph options. For example, to create thresholds from
threshold template 5 for devices 3 and 4:

```sh
php plugins/thold/cli/thresholds.php --host-ids='3 4' --thold-template=5
```

`cli/import.php --filename=FILE` imports a threshold template that you
exported from the plugin. `cli/upgrade.php` forces the database upgrade.
`cli/upgrade_legacy.php [--dry-run]` upgrades an install older than 1.5, as
described in the upgrade notes. `cli/apply_realms.php` grants **View
Thresholds** to every user.

## Uninstall

Uninstalling removes the SNMP agent cache entries, the Intropage panels, and
every row of the Cacti settings table whose name contains `thold`. The global
defaults are lost. The thresholds, templates, notification lists, and logs stay
in the database. Back up the settings before you uninstall.

## Upgrade notes

- Restart the `thold_daemon` service after you upgrade the plugin so the
  long-running process loads the new code. The upgrade also removes bundled
  development files, such as the `tests/` directory, from the plugin
  directory.
- The plugin upgrades itself automatically from version 1.5 or later. An
  older install is left untouched, and Thold writes an error to the Cacti log
  until you run the legacy upgrade from the Cacti directory:

  ```sh
  php plugins/thold/cli/upgrade_legacy.php --dry-run
  php plugins/thold/cli/upgrade_legacy.php
  ```

  Installs older than 1.0 are not supported. Uninstall Thold and install the
  current release. Uninstalling does not remove thresholds or templates; it
  removes only the settings. See [Uninstall](#uninstall).
- Version 2.0 moved the command-line scripts. `cli_thresholds.php` is now
  `cli/thresholds.php`, `cli_import.php` is `cli/import.php`, and the scripts
  in `extras/` are in `cli/`. The upgrade deletes the old files, so update any
  cron entry or script that calls them.

## Troubleshooting

| Symptom or message | Cause | Action |
| --- | --- | --- |
| No thresholds are checked after you enable **Enable Threshold Daemon**. | The `thold_daemon` service is not running. | Install and start the service. |
| `Thold Daemon Child[...] Died!` | A daemon child process stopped. | Check the daemon and the Cacti log around that time. |
| `Thold poller N skipped a launch` | The previous run still owns the slot. | Check `THOLD STATS` run times. Reduce the number of thresholds or enable the daemon. |
| `Thold N must be upgraded with cli/upgrade_legacy.php` | The install is older than 1.5. | Run the legacy upgrade. |
| Emails do not arrive. | Cacti mail is not working, or the queue holds them. | Test the Cacti mail settings. If **Enable Notification Queue** is on, check **Event Notifications**. |
| No alerts at all. | **Disable All Thresholds** is on, or the threshold or its template is disabled. | Clear the setting and enable the threshold. |
| Thold does not alert at weekends. | **Weekend exemptions** is on. | Clear it or set the exemption per threshold. |

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin repository](https://github.com/Cacti/plugin_thold) and its
  [README](https://github.com/Cacti/plugin_thold/blob/develop/README.md)

---

Copyright (c) 2004-2026 The Cacti Group
