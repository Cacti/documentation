# Poller Settings

Use this reference to set how often Cacti collects data, how many processes it
uses, and how long background tasks may run. The settings are in three tabs of
**Console > Configuration > Settings**: **Poller**, **Queue**, and
**Scheduler**.

## Poller tab: General

![Settings Poller General](images/settings-poller-general.png)

| Setting | Default | What it changes |
| --- | --- | --- |
| **Data Collection Enabled** | On | Clear it to stop all data collection on every Data Collector. Use it to put Cacti in maintenance mode. |
| **Poller Type** | `cmd.php` | Selects `cmd.php` or `spine`. The `spine` choice appears only when the path in the **Paths** tab points to an executable `spine` binary. The change takes effect at the next polling interval. |
| **Poller Interval** | Every 5 Minutes | How often Cacti checks and updates RRD files. Choices: every 10, 15, 20, or 30 seconds, every minute, or every 5 minutes. |
| **Cron/Daemon Interval** | Every 5 Minutes | How often the system crontab, a scheduled task on Windows, or the `cactid` service starts the Data Collector. Choices: every minute or every 5 minutes. |
| **Balance Process Load** | On | Distributes poller items equally across the polling processes. When off, Cacti orders devices by their device ID. |
| **Debug Output Width** | Off | Warns when the output of a script is longer than Cacti can store in the poller tables. The check slows polling, so enable it only for diagnosis. |
| **Remote Agent Timeout** | 5 Seconds | How long the main server waits for a Remote Data Collector to return device information, such as `ping` latency, before it abandons the request. Choices: 5, 10, 15, 20, 30, or 60 seconds. |
| **Refresh Poller Table Per Cycle** | Off | Rebuilds the poller output table on every polling cycle. Use it only on a system with a single Data Collector and a large database whose memory table swaps. |

> **Warning**: If you change **Poller Interval**, repopulate the poller cache.
> If you do not, you can lose data. Cacti shows this warning beside the
> setting.

Set **Poller Interval** to match the shortest polling interval of the
**Data Source Profiles** that you use. If every data source uses the
`1 Minute` profile, set **Poller Interval** to `Every Minute`.

The same **Remote Agent Timeout** value also appears as **Timeout** under
**Settings > General > Remote Agent**. Both fields change one stored value.

The SNMP Agent Support, `Max OID Limit`, `Bulkwalk Fetch Size`, and
`Disable increasing OID Check` settings are on the
[Device Defaults](Settings-Device-Defaults.md) tab.

### Data Collector replication

| Setting | Default | What it changes |
| --- | --- | --- |
| **Poller Sync Interval** | Every 2 Hours | The default `Full Sync` interval for a new Data Collector. Choices: Disabled/Manual, every 30 minutes, every hour, and up to every day. A `Full Sync` copies local authentication and authorization data to Remote Data Collectors. |
| **Disable Resource Cache Replication** | Off | The main Data Collector caches the web site and plugins in a Resource Cache, and Remote Data Collectors update themselves from it. Select this to upgrade the main system before the remote ones. |
| **Disable Automatic Full Sync on Upgrade** | Off | An upgrade of the main system normally runs a `Full Sync` to all Data Collectors, which can take a long time. If you select this, force the `Full Sync` from the **Data Collectors** page after the upgrade. |

### Additional Data Collector settings

![Additional Data Collector Settings](images/settings-poller-spine.png)

| Setting | Default | What it changes |
| --- | --- | --- |
| **Invalid Data Logging** | None | How Spine logs invalid output. **None** logs no error counts, **Summary** logs the number of errors for each device, and **Detailed** logs every error. |
| **Number of PHP Script Servers** | 1 | The number of memory-resident PHP script server processes for each Spine process. Values from 1 to 15 are accepted. Only Spine uses it. |
| **Script and Script Server Timeout Value** | 25 | The seconds a script may run before the Data Collector stops waiting for it and logs a message. It applies to `cmd.php` and Spine. |

The `Processes` and `Threads` settings are not global. You set them on each
Data Collector, because collectors differ in size. Threads apply only to
Spine.

The debounce interval for `Poller Output Not Empty` emails is no longer a
setting on this tab. Set it as the **Debounce Interval** of that notification
under **Console > Configuration > Admin Notifications**. See
[Admin Notifications](Admin-Notifications.md).

### Periodic All Device Re-Index

**Re-Index All Device Schedule** re-indexes every device at midnight. The
choices are **Disabled** (the default), **Daily**, **Weekly on Sunday**, and
**Monthly on Sunday**.

### Runtime Variation and Deviance

These settings warn you when polling cycles run long. When a threshold is
breached, Cacti writes a warning to the Cacti log and sends an email to the
Primary Admin. Set a field to **Disabled** to turn off that check.

| Setting | Default | What it changes |
| --- | --- | --- |
| **One Hour Count Warning Threshold** | 3 Poller Cycles | Warn when the guarded ratio is breached more than this many times in one hour. Choices: Disabled, or 1 to 10 cycles. |
| **One Hour Guarded Poller Ratio average/max Runtime** | 70 Percent | The ratio of average to maximum runtime that counts as a breach in the last hour. Choices: Disabled, 50, 60, 70, 80, or 90 percent. |
| **24 Hour Guarded Poller Ratio average/max Runtime** | 60 Percent | The same ratio over 24 hours. The same choices apply. |

## Queue tab

The **Queue** tab sets the asynchronous message queue that Cacti uses for
background work.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Default Queue Transport** | `database` | The registered transport that a queue uses when no route names one. |
| **Queue Transport Routes** | `{}` | A JSON object that maps queue names to registered transport names. |
| **Queue Visibility Lease** | 1 Hour | How long a database message stays reserved to a worker. Choices run from 30 seconds to 1 day. |
| **Maximum Message Size** | 256 KBytes | The largest encoded message that Cacti queues or decodes. Choices run from 64 KBytes to 64 MBytes. |
| **Completed Message Retention** | 7 Days | How long Cacti keeps completed database messages. Choices run from 1 to 365 days. |
| **Dead Message Retention** | 90 Days | How long Cacti keeps dead-letter messages. Choices run from 1 to 730 days. |

## Scheduler tab

The **Scheduler** tab limits how long background tasks run and how many run
at once. The limits stop a task from starting again while it still runs,
which would overload the system.

<a id="scheduler-settings"></a>

| Setting | Default | What it changes |
| --- | --- | --- |
| **Max Running Tasks** | 2 Scheduled Tasks | The most scheduled tasks that run at the same time. Choices: 1 to 10. |
| **Default Maximum Task Runtime** | 5 Minutes | How long a scheduled task runs before Cacti logs a timeout error and kills it. |

These settings cover tasks that the Cacti scheduler does not manage:

| Setting | Default | What it changes |
| --- | --- | --- |
| **Data Source Statistics Timeout** | 5 Minutes | The longest the data source statistics script runs before Cacti kills it. |
| **RRDChecker Timeout** | 1 Hour | The longest the RRD file check script runs before Cacti kills it. |
| **Poller Commands Timeout** | 5 Minutes | The longest the background commands script runs before Cacti kills it. It re-indexes devices and prunes devices from Remote Data Collectors. |
| **Poller Command Concurrent Processes** | 1 Process | The number of concurrent Poller Command processes. Each device has at most one command running at a time. |
| **Maintenance Background Generation Timeout** | 5 Minutes | The longest the maintenance script runs before Cacti kills it. |
| **Spikekill Background Generation Timeout** | 1 Hour | The longest the spike removal script runs before Cacti kills it. |

## Verify

1. Select **Save** on each tab you changed.
2. Open **Console > Configuration > Settings** again and confirm that the
   tab shows the values you saved.
3. After the next polling interval, check the Cacti log and confirm that
   polling runs without new errors.

## Next steps

- [Device Defaults](Settings-Device-Defaults.md)
- [Admin Notifications](Admin-Notifications.md)
- [Boost settings](Settings-Performance.md)

---
Copyright (c) 2004-2026 The Cacti Group
