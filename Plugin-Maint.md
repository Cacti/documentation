# Maintenance

The Maintenance Scheduler plugin (`maint`) lets you define maintenance windows
so that other plugins skip checks or alerts for devices while planned work is
in progress. A window can be a single period or repeat every day or every
week. Use this page if you administer Cacti and want planned work to stay
quiet.

This page describes plugin version 2.0.1, the latest release. Its `INFO` file
declares Cacti 1.2.29 as the minimum version. The development branch has the
same code as the release.

## What a schedule affects

The plugin suppresses nothing by itself. It keeps the schedules and answers a
question from other code: is this device, WebSeer URL, or Servcheck test in
maintenance now? Only the code listed here asks. An item in the first column
is affected while a matching schedule is active, enabled, and associated with
that item.

| Honored by | What happens during a window |
| --- | --- |
| Thold 2.1 | Thold still evaluates and logs the device's thresholds. Their breach counters do not advance and Thold sends no notification. |
| WebSeer | The URL is not checked in that poller run. |
| Servcheck | The test is not run in that poller run. |
| Thold 2.1, device status | Thold sends no device-down or device-recovering email for the device. It only writes a log line. |
| The Cacti SNMP agent, in Cacti core | The agent sends no failed-poll, device-down, or device-recovering notification for the device. It still updates its status tables. |

The SNMP agent asks through the `is_device_in_maintenance` hook, which this
plugin implements for devices. Any plugin can use that hook. The Intropage
plugin reads the schedule tables to list current and upcoming windows on a
dashboard panel; it does not suppress anything.

Cacti core calls the hook only in the SNMP agent. Separately, the Devices page
in Cacti develop uses the schedules for its **Status** filter: the maintenance
choice (status -5) lists the devices that are in a window now. Cacti's own
device status handling, such as marking a device down, does not check
schedules, and neither does a plugin that calls neither the hook nor this
plugin's check functions.
WebSeer and Servcheck check schedules only while this plugin is enabled.

## Requirements

- Cacti 1.2.29 or later, and PHP 8.0 or later. The plugin refuses to install,
  upgrade, or enable on an older PHP version and writes the reason to the
  Cacti log.
- No required plugins and no external programs.
- The tabs that associate items with a schedule appear only when the matching
  plugin is enabled: **Thold Devices** needs Thold, **WebSeer** needs WebSeer,
  and **Servcheck** needs Servcheck. WebSeer is deprecated, and Servcheck
  replaces it.
- On Cacti older than 1.2.31, add a short snippet to `applySkin()` in
  `include/layout.js` so the **Cancel** buttons on forms work. The plugin
  README gives the exact code.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md), with these additions. The directory
name must be `maint`, not `plugin_maint`.

1. Download the release into the plugins folder. This example assumes Cacti is
   in `/var/www/html/cacti`:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --depth 1 --branch v2.0.1 \
     https://github.com/Cacti/plugin_maint.git maint
   ```

2. Give the web server account ownership of the plugin files. Use `apache` on
   Enterprise Linux, or `www-data` on Debian and Ubuntu:

   ```sh
   sudo chown -R apache:apache /var/www/html/cacti/plugins/maint
   ```

3. Open **Console > Configuration > Plugins**, then install and enable
   **Maintenance Scheduler**.

Installation creates two tables, `plugin_maint_schedules` and
`plugin_maint_hosts`.

## Upgrade

1. Back up the Cacti database.
2. Disable the plugin under **Console > Configuration > Plugins**. Do not
   uninstall it.
3. Replace the plugin files with the new release in `plugins/maint` and check
   the ownership.
4. Enable the plugin and open **Console > Management > Maintenance
   Schedules**. The plugin updates its tables when its version changes, and
   then removes files that the new release no longer ships.

Plugin version 2.0 changed three behaviors that matter when you upgrade from
1.3:

- Saving a schedule and every bulk action need a POST request with the Cacti
  security token. A link that used GET changes nothing.
- The two device actions need the **Maintenance Schedules** realm, not only
  the Devices realm.
- The plugin refuses to associate item ID 0. That ID is a wildcard that puts
  every item of one type in maintenance. Rows with ID 0 that an earlier
  version saved still match when the plugin checks a device, and an upgrade
  does not remove them. A schedule with such a row puts every device in
  maintenance during its window. To look for them, run this query:

  ```sql
  SELECT * FROM plugin_maint_hosts WHERE host = 0;
  ```

  Each row it returns belongs to the schedule in its `schedule` column. Open
  that schedule on the **Maintenance Schedules** page and remove the
  association, or delete the schedule.

## Permissions

| Realm | Allows |
| --- | --- |
| **Maintenance Schedules** | The page `maint.php`, and the two maintenance actions on the **Devices** list and the device edit page. |

When Cacti supports role augmentation, the plugin adds the realm to the
**System Administration** role. Grant the realm to any other user who must
manage schedules. A user with only the Devices realm does not see the
maintenance actions, and the actions refuse that user.

## Settings

The plugin has no settings page. Each schedule holds its own settings.

| Field | Default | What it changes |
| --- | --- | --- |
| **Schedule Name** | New Maintenance Schedule | The name shown in lists. The plugin removes `<`, `>`, quotes, and backslashes. |
| **Enabled** | Checked | A schedule that is not enabled is never active. |
| **Schedule Type** | **One Time** | **One Time** is active once. **Recurring** repeats. |
| **Interval** | **Every Day** | Shown for **Recurring** only. Choose **Every Day** or **Every Week**. |
| **Start Time** | The time you open the form | When the window starts. The form accepts most date and time formats. |
| **End Time** | One hour after the form opens | When the window ends. It must be later than the start time. |

## Daily tasks

Open **Console > Management > Maintenance Schedules**. The list shows each
schedule with its name, whether it is active now, type, start, end, interval,
and enabled state. Use **Search** to filter. The search matches the schedule
name, and, when Thold is enabled, the hostname, description, location, and
site name of its devices. When Servcheck is enabled, it also matches the host
name and name of its tests.

The screenshot shows three synthetic schedules: a one-time schedule that is
active, a one-time schedule that is disabled, and a weekly recurring schedule.

![Three synthetic schedules in the list](images/plugin-maint-schedules.png)

### Create a schedule

1. Open **Console > Management > Maintenance Schedules** and select the plus
   icon.
2. On the **General** tab, enter a **Schedule Name** and leave **Enabled**
   checked.
3. Choose a **Schedule Type**. For **Recurring**, choose an **Interval**.
4. Set **Start Time** and **End Time**.
5. Select **Create**. If the end is not after the start, Cacti shows an error
   and does not save the schedule.

The saved schedule opens with the tabs for associating items.

### Associate items with a schedule

A schedule affects only the items that you associate with it.

1. Open the schedule and select the **Thold Devices**, **WebSeer**, or
   **Servcheck** tab. The tab shows a message until you save the schedule.
2. Filter the list if needed. The device tab filters by **Site**, **Data
   Collector**, **Location**, and **Template**, and can show only associated
   items.
3. Check the items, choose **Associate** from the actions list, and select
   **Go**, then **Continue**. Choose **Disassociate** to remove items.

The **Thold Devices** tab lists every Cacti device, not only devices with
thresholds. The **Associated Schedules** column shows the other schedules for
each item.

### Change or remove schedules

Check schedules in the list and choose an action:

- **Update Time (Now + 1 Hour)** sets each selected schedule to start at the
  current minute and end one hour later.
- **Delete** removes the schedules and their associations.

### Put a device in maintenance from the device list

The plugin adds two actions to **Console > Management > Devices**, and two
links at the top of the device edit page. You need the **Maintenance
Schedules** realm.

- **Enable maintenance for this device (now+1h)** creates a schedule that
  starts now and ends in one hour, and associates the selected devices with
  it. The confirmation page lets you set the **Schedule name** (the default is
  Quick Maintenance), the **Schedule Type**, and, for **Recurring**, **Every
  Day** or **Every Week**.
- **Add device(s) to existing maintenance schedule** associates the selected
  devices with a schedule that you choose.

Both actions say how many devices they changed.

### Verify that a window works

1. Create a schedule that covers the current time and associate one test
   device.
2. Confirm that the schedule list shows **Yes** in the **Active** column.
3. Wait for the next poller cycle. With debug logging on, WebSeer and
   Servcheck write `Maintenance schedule active, skipped` for the item.

## How the plugin decides

The plugin has no poller hook and no scheduled task. When another plugin asks,
the plugin finds the enabled schedules for that item and checks the time.

- A window is active from its start time up to, but not including, its end
  time.
- When a recurring window has ended, the next check moves its start and end
  forward by whole days until the window is current or in the future. The
  plugin saves the new times and logs an `INFO` message in the `MAINT` log
  category. The local hour stays the same across daylight saving changes.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| A recurring schedule never becomes active. | Look in the Cacti log for a `WARNING` from `MAINT` about an invalid recurring interval. Choose **Every Day** or **Every Week** and save again. |
| Alerts continue during a window. | Check that the schedule is **Enabled**, that it is associated with that item, and that the plugin in question is in the table above. |
| The **Thold Devices**, **WebSeer**, or **Servcheck** tab is missing. | Enable the matching plugin. |
| The device actions are missing. | The user lacks the **Maintenance Schedules** realm. |
| **Cancel** buttons do nothing on Cacti older than 1.2.31. | Apply the `applySkin()` change from the plugin README. |
| The plugin does not install and the Cacti log names a PHP version. | Upgrade to PHP 8.0 or later. |

## Uninstall

Uninstalling the plugin leaves the `plugin_maint_schedules` and
`plugin_maint_hosts` tables in the database.

## Related pages

- [Plugin Management](Plugins.md)
- [Thold](Plugin-Thold.md)
- [Plugin repository](https://github.com/Cacti/plugin_maint) and its
  [README](https://github.com/Cacti/plugin_maint/blob/develop/README.md)

---

Copyright (c) 2004-2026 The Cacti Group
