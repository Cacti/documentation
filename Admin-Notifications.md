# Admin Notifications

Cacti emails the Primary Admin account when something needs attention, for
example when a Data Collector falls into Heartbeat Mode, the Poller Output
Table is not empty at the end of a polling cycle, or a Plugin is disabled
because of an error. Plugins can send these administrative notifications too.

**Admin Notifications**, under `Console > Configuration > Admin Notifications`,
lists every administrative notification Cacti and its Plugins can send. From
it you can:

- Enable or disable each notification.
- Set how long each notification is suppressed after it is sent, its
  **Debounce Interval**.
- See how often each notification was raised and sent, and when it can next be
  sent.
- Reset the notifications, so the next occurrence of each is sent immediately.

The page requires the **Settings/Utilities** permission.

> **Note:** Admin Notifications only decides whether a notification is sent.
> It is sent to the account selected as the **Primary Admin** under
> `Console > Configuration > Settings > Authentication`, and only when
> **Notify Primary Admin of Issues** is checked under
> `Console > Configuration > Settings > Mail/Reporting/DNS`. If either is not
> set, notifications are counted here but no email is sent.

## The Admin Notifications List

![Admin Notifications](images/admin-notifications.png)

The filter bar has the standard **Search** and **Rows** controls, and the
**Edit Filter** (pencil), **Refresh** and **Clear** (eraser) buttons, plus:

- **Source**, in the **Edit Filter** dialog: show only the notifications Cacti
  raises (**Core**), or those a particular Plugin raises.
- **Reset**: see [Resetting Admin Notifications](#resetting-admin-notifications).

Each row is one notification:

| Column | Description |
| --- | --- |
| Name | What the notification reports. Click it to edit the notification. |
| Notification Pattern | The notification ids the row applies to. See [Notification Patterns](#notification-patterns). |
| Source | **Core** for notifications Cacti raises, otherwise the name of the Plugin that raises it. |
| Status | **Enabled** notifications are sent. **Disabled** notifications are still counted, but never sent. |
| Debounce Interval | After the notification is sent, how long the same notification is suppressed. **Always Notify** sends every occurrence. |
| Instances | How many different ids the pattern has matched. Each one is debounced separately. |
| Last Sent | When any Instance of the notification was last sent, or **Never**. |
| Total Logged | How many times the notification was raised, including the times it was suppressed or disabled. |
| Total Sent | How many times the notification was sent. |
| Next Send | When the Instance sent most recently can be sent again: **Immediately**, a date and time, or **Disabled**. Other Instances are debounced separately, so one of them may already be able to send while this shows a later time. |

### Notification Patterns

Many notifications are raised separately for each Data Collector, page or
Plugin they concern. For example, Data Collector 2 entering Heartbeat Mode
raises the id `poller_heartbeat_2`, and Data Collector 3 raises
`poller_heartbeat_3`.

A **Notification Pattern** ending in `*` matches every id that begins with the
text before the `*`. The pattern `poller_heartbeat_*` therefore covers the
Heartbeat Mode notification of every Data Collector. A pattern without a `*`
matches one id exactly, for example `db_offline`.

Each id a pattern matches is an **Instance**. The pattern's **Status** and
**Debounce Interval** apply to all of its Instances, but each Instance is
debounced on its own. Data Collector 2 entering Heartbeat Mode does not
suppress the same notification for Data Collector 3.

When an id matches both an exact pattern and a `*` pattern, the exact pattern
is used. Otherwise the longest matching `*` pattern is used.

### Actions

Select one or more notifications with their check boxes, then choose an action:

- **Enable**: send the notifications.
- **Disable**: stop sending the notifications. They are still counted.
- **Change Debounce Interval**: set the same Debounce Interval on all of them.
  The intervals are Always Notify, 10, 20 and 30 Minutes, 1, 2, 4, 8 and 12
  Hours, 1 Day and 1 Week.
- **Delete**: remove notifications a Plugin registered or that were
  discovered. The notifications Cacti registers can not be deleted, and are
  skipped. A deleted notification is registered again the next time it is
  raised.

## Editing an Admin Notification

Click a notification's **Name** to edit it.

![Admin Notification edit](images/admin-notifications-edit.png)

| Field | Description |
| --- | --- |
| Name | The name shown in the list. Fixed for the notifications Cacti registers. |
| Notification Pattern | The ids the notification applies to. Fixed for the notifications Cacti registers. Two notifications can not use the same pattern. |
| Source | Core, or the Plugin that raises the notification. |
| Enabled | Whether the notification is sent. |
| Debounce Interval | How long the notification is suppressed after it is sent. |

The Name and Notification Pattern of a Plugin's notification, and of any
**Discovered Debounce**, including one Cacti itself raised, can be changed.
For example, when a Plugin raises a separate id for each Device, such as
`thold_breach:42` and `thold_breach:43`, change one of them to
`thold_breach:*` and delete the others, so that a single row controls them all.

When a Plugin registers its notifications again, for example when it is
upgraded, the Name, Debounce Interval and Status you set on its patterns are
kept. If you changed a pattern itself, the Plugin's original pattern no longer
exists, so registering it again creates the original as a new row with the
Plugin's defaults. An exact pattern is used before a `*` pattern even when it is
disabled, so delete the recreated row if you want your own pattern to apply.
Disabling it instead stops the notifications it matches.

A Plugin can not register a pattern that Cacti or another Plugin already uses,
or one that covers an id Cacti raises. It can only take over a **Discovered
Debounce** you have not changed.

## Resetting Admin Notifications

The **Reset** button, to the right of the **Clear** (eraser) button, makes
Cacti forget when the notifications were last sent. Before it does anything it asks you to confirm:

![Reset Admin Notifications](images/admin-notifications-reset.png)

When you click **Reset** in the dialog:

- Only the notifications the current filter shows are reset. Use **Search**
  and **Source** first to reset only some of them; with no filter, every
  notification is reset.
- The **Last Sent** time of each notification, and of every Instance its
  pattern matched, is cleared. **Last Sent** shows **Never** and **Next Send**
  shows **Immediately**.
- The next occurrence of each enabled notification is sent immediately, even
  if its Debounce Interval has not passed, and the Debounce Interval starts
  again from that send. Disabled notifications stay disabled, and their
  **Next Send** still shows **Disabled**.
- Reset does not affect the once a day and once an hour checks that some
  notifications make before they are raised, listed under
  [Notifications Cacti Raises](#notifications-cacti-raises).
- **Total Logged**, **Total Sent**, **Instances**, the **Status** and the
  **Debounce Interval** are not changed. Reset does not send anything itself.

Use Reset after fixing a problem, so that you are notified right away if it
happens again, or to confirm that email delivery works.

Click **Cancel** to close the dialog without changing anything.

## Remote Data Collectors

A Remote Data Collector that is connected to the main Cacti server uses the
main server's Admin Notifications, so their Status, Debounce Interval, totals
and Reset apply to it too. While it is offline it uses its own database, with
the default settings, until it reconnects.

## Notifications Cacti Raises

| Name | Notification Pattern | Default Debounce Interval |
| --- | --- | --- |
| Boost Enabled Automatically for Multiple Data Collectors | `boost_auto_enabled` | Always Notify |
| Boost Poller Overrun Detected | `boost_overrun` | Always Notify |
| Cacti Daemon Started | `cactid_started:*` | Always Notify |
| Cacti Daemon Terminated | `cactid_terminated:*` | Always Notify |
| Cacti Page Generated a Fatal Error | `page_error_*` | 2 Hours |
| Data Collector 24 Hour Average Run Time Threshold Breached | `poller_runtime_average:*` | Always Notify |
| Data Collector CPU Cores Changed | `poller_cores_changed:*` | Always Notify |
| Data Collector Hostname Not Resolvable | `poller_down:*` | 2 Hours |
| Data Collector Hourly Run Time Threshold Breached | `poller_runtime_threshold:*` | Always Notify |
| Data Collector in Heartbeat Mode | `poller_heartbeat_*` | 30 Minutes |
| Data Collector Maximum Runtime Exceeded | `poller_max_runtime:*` | Always Notify |
| Data Collector Out of Sync with the Poller Interval | `poller_out_of_sync:*` | Always Notify |
| Data Collector Poller Output Table Not Empty | `poller_output_not_empty:*` | 1 Hour |
| Data Collector Polling Cycle Exceeded the Poller Interval | `poller_cycle_exceeded:*` | 1 Hour |
| Data Collector Processes Overrunning the Polling Cycle | `poller_overrun_processes:*` | Always Notify |
| Data Collector Processes Too High | `poller_processes_too_high:*` | Always Notify |
| Data Collector Spine Path Invalid | `poller_spine_path_invalid:*` | Always Notify |
| Data Collector Using Default Processes | `poller_default_processes:*` | Always Notify |
| Data Collector Using Default Processes and Threads | `poller_default_threads:*` | Always Notify |
| Data Source Step Lower than the Poller Interval | `poller_interval_mismatch` | Always Notify |
| Key Cacti Include File Missing | `missing:*` | 2 Hours |
| LDAP Search Account Rejected or Not Configured | `ldap_search_account` | 1 Hour |
| Main Cacti Database Offline or in Recovery | `db_offline` | 2 Hours |
| Plugin Disabled Due to an Error | `plugin_disabled:*` | Always Notify |
| Plugin Hook Function Missing | `mpf_*` | 2 Hours |
| Remote Data Collector Agent Unreachable | `poller_connect_down:*` | 2 Hours |
| RRDtool Process Crashed and Restarted | `rrdtool_command_crash` | 2 Hours |

Some notifications also have their own built-in limits, which apply before the
Debounce Interval. The four Data Collector processes and CPU core
notifications are checked at most once a day, and the 24 Hour and Hourly Run
Time Threshold notifications once a day and once an hour.

## Notifications From Plugins

A notification a Plugin raises appears in the list the first time it is raised,
with the Plugin's name as its **Source**, the name **Discovered Debounce**, and
the interval the Plugin asked for. You can then rename it, change its pattern
or interval, disable it, or delete it.

A Plugin can also register its notifications when it is installed, so that they
are listed with a proper name before they are first raised. When a Plugin is
uninstalled, its notifications are removed.

### For Plugin Developers

Wrap each `admin_email()` call in `debounce_run_notification()`, giving an id
that identifies what the notification is about:

```php
if (debounce_run_notification('myplugin_breach:' . $host_id, 3600)) {
	admin_email(__('Threshold Breached', 'myplugin'), $message);
}
```

The second argument is the Debounce Interval, in seconds, used when the id is
first registered. An administrator's setting replaces it after that.

Register the notification's pattern from the Plugin's install function, and
remove it from its uninstall function:

```php
function plugin_myplugin_install() : void {
	api_plugin_register_notification('myplugin', 'myplugin_breach:*', 'Threshold Breached', 3600);
}

function plugin_myplugin_uninstall() : void {
	api_plugin_unregister_notification('myplugin');
}
```

`api_plugin_register_notification(string $plugin, string $pattern, string $name, int $frequency = 0, bool $enabled = true) : bool`
keeps any change an administrator made to the name, interval or status when it
is called again. `api_plugin_unregister_notification(string $plugin, string $pattern = '') : void`
removes one pattern, or all of the Plugin's patterns when no pattern is given.

## Upgrading

Before 1.3.0 Cacti kept the time each notification was last sent in the
settings table. The upgrade to 1.3.0 moves those times to Admin Notifications
and removes them from the settings table, so notifications that were recently
sent stay suppressed.

The **Poller Output Not Empty Debouncing** option under `Console >
Configuration > Settings` and the Polling Cycle Exceeded interval are replaced
by the Debounce Interval of the **Data Collector Poller Output Table Not
Empty** and **Data Collector Polling Cycle Exceeded the Poller Interval**
notifications. The upgrade copies their values there. Both notifications are
now debounced separately for each Data Collector.

If the expected message does not arrive, [test the delivery path](Test-Alert-Delivery.md).

---

Copyright (c) 2004-2026 The Cacti Group
