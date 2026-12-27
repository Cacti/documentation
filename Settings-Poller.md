# Poller Settings

Open **Console > Configuration > Settings > Poller** to set collection
intervals and timeouts. Record the current settings and the schedule on
each collector before making changes.

## General Settings

![Collection switch, poller type and intervals](images/settings-poller-general.png)

- **Data Collection Enabled** controls whether a poller continues past its
  collection check. Clearing it does not stop every writer or cancel work
  already running. For a backup, [stop all writers](Upgrading-Cacti.md#stop-writers-before-backing-up).

- **Poller Type** - This is where you define either Cacti's built-in poller
  `cmd.php`, or use the more robust poller `spine`.  You will not see the
  `spine` drop-down option unless it has first been installed, and the
  `spine` binary path defined from
  `Console > Configuration > Settings > Paths` settings sub-tab.

- **Poller Sync Interval** - When creating a Cacti **Data Collector**
  this is the default `Full Sync` interval it will use.  In the current
  Cacti design, a `Full Sync` should only be required when attempting
  to replicate local authentication or authorization data to
  **Remote Data Collectors**, or if you have made changes that would
  otherwise impact the behavior of a **Remote Data Collector** when it
  was offline.

- **Poller Interval** must match the shortest interval among the data
  source profiles in use. For example, choose one minute if some sources
  need one-minute samples and others need five-minute samples.
- **Cron/Daemon Interval** must match how often cron, Task Scheduler or
  `cactid.php` launches the poller on each collector.

After changing **Poller Interval**, [rebuild the poller cache](System-Utilities.md#rebuild-poller-cache)
to avoid losing samples. Verify the next update on a data source for each
active profile. A schedule change leaves the step of existing RRD files
unchanged.

- **Balance Process Load** - This setting will sort the devices such that
  each concurrent Cacti process is polling the same number of **Data Sources**.
  Otherwise, Cacti will simply order the hosts by their `device ids`.

- **Debug Output Width** - This is a diagnostic setting that you would only
  enable from time to time if you wish to check if the output from your
  **Data Collector** scripts exceeded the output width in the various
  Poller tables.  Since checking this has a very negative impact on
  polling performance, it's disabled by default.

- **Remote Agent Timeout** - When Cacti either needs information from
  a **Data Collector**, like `ping` latency from the collector to one
  of the **Devices** it's monitoring, or when a **Remote Data Collector**
  needs information from the main Cacti server, this is the timeout
  for receiving a handshake from that server.  It's used to keep the
  Website from locking up in the case a **Data Collector** is not
  responding due to being down.

- **Refresh Poller Table Per Cycle** - This setting is for single poller
  systems only.  It rebuilds the poller output table on each polling cycle to
  prevent the memory table from swapping on very large systems with large
  databases that could use swap.  It is disabled by default.

- **Disable Resource Cache Replication** - By default Cacti will
  continually replicate its Website content with its
  **Remote Data Collectors**.  So, essentially, they are self
  upgradable.  However, there are some cases where customers wish
  to upgrade the Central system before allowing the remotes
  to self upgrade.  In those cases, you would enable this feature.

## SNMP Behavior

The **SNMP Behavior** settings control how Cacti handles SNMP.  They are in
their own section of the Poller sub-tab, below the **General Settings**.

Those settings include:

- **SNMP Agent Support Enabled** - The SNMP Agent has a measurable amount
  of overhead on larger systems.  Therefore, if you are not using it, you
  should disable it.  However, the SNMP Agent is a marvelous addition to
  any Cacti system that's participating in a multi-level Operations
  Framework.

- **Enable MD5 and DES for SNMPv3** - The MD5 authentication and DES privacy
  algorithms are legacy, weak, and unavailable on hardened (FIPS) PHP and
  Net-SNMP builds.  When this is disabled, the default, MD5 and DES are removed
  from the SNMPv3 Authentication and Privacy Protocol drop-downs shown when
  editing a **Device** and in the Automation SNMP Options, leaving only the
  stronger SHA and AES algorithms.

- **Enable Credential Cache** - Pre-harden and cache SNMPv3 credential
  arguments once per credential change so that each poller process reuses them
  instead of rebuilding them on every request.  This is disabled by default.
  It yields a marginal savings when collecting with SNMPv3 credentials through
  the Net-SNMP binaries.

- **SNMP Get OID Limit** - The default maximum number of SNMP Get
  OIDs to issue per `snmpget` request.  For **Devices**, this setting
  is controlled at the **Device** level.  You should only use this
  setting when using Cacti's SNMP API natively in your scripts
  and Plugins.

- **SNMP Bulkwalk Fetch Size** - This controls how many OIDs are
  returned per UDP turn when obtaining `snmpwalk` data from an
  SNMP enabled **Device**.

> **NOTE**: This only works with SNMP v2 and v3.  It is not supported
> on older SNMP v1 **Devices**.

- **Disable increasing OID Check** - This setting is for performing
  **Data Query** `Re-index` activities for tables whose OIDs are not
  structured in an orderly way where the suffix for the OID increases
  in a known way.  Though, in most cases enabling this setting will
  be harmless.  There may be some cases where it would slow the
  `Re-index` process.

## Periodic All Device Re-Index

- **Re-Index All Device Schedule** - At what frequency do you wish to Re-Index
  all **Devices**. This Re-Index will occur at midnight at the frequency that
  you select. The options are `Disabled`, `Daily`, `Weekly on Sunday` and
  `Monthly on Sunday`, and the default is `Disabled`.

## Background Timeout Settings

The settings below limit how long Cacti background processes will be
allowed to run before timing out and being killed by the system and
notifying the Cacti administrator.  These background timeouts are
required to keep Cacti performing at peak performance by not allowing
certain tasks to re-spawn while they are still running causing
system overload.  Below is the image of those settings.

![Background Timeout Settings](images/settings-poller-background.png)

Those settings include:

- **Report Generation Timeout** - Some reports can take several minutes
  to complete.  Adjust accordingly based upon your system size and
  the number of reports across all users.

- **Data Source Statistics Timeout** - Depending on the size of your
  Cacti system, some **Data Source Statistics** tasks can take quite
  a bit of time.  This setting is for the periodic collection and
  not the Daily process.

- **RRDChecker Timeout** - The maximum amount of time Cacti's RRDfile
  check script can run without generating a timeout error and being killed.

- **Poller Commands Timeout** - Cacti will schedule some commands
  to be run offline during normal operations.  This timeout affects
  those commands.  Some activities include some aspects of re-indexing,
  removing old RRDfiles, etc.

- **Poller Command Concurrent Processes** - The number of concurrent Poller
  Command processes.  There will be at most one concurrent command per host
  within the Poller Command pool.

- **Maintenance Background Generation Timeout** - Cacti performs daily
  maintenance at midnight every day.  This maintenance can include:
  rotating logs, purging old logs, calculating **Data Source**
  statistics, etc.  This setting controls its maximum allowed runtime.

- **Spikekill Background Generation Timeout** - If you are using Cacti's
  prophylactic spike-killer process on your Data Queries, this will control
  its maximum allowed run-time.

## Data Collector Defaults

Cacti's **Data Collectors** include both concurrent process and thread
settings.  They are maintained at the **Data Collector** level due to the
fact that not all **Data Collectors** are created equally.  You may have
one **Data Collector** that's collecting data from 1,000 hosts, and another
that is collecting from 10.  Maybe one is a Raspberry Pi and the other
a two-socket EPYC chip.  You would not want the same settings for each.

These settings are only the defaults when you first create a
**Data Collector**; once you save them, the setting stays with the
individual **Data Collector**.  Below, you can see an image of those
settings.

![Data Collector Defaults](images/settings-poller-data-collector.png)

Those settings include:

- **Data Collector Processes** - The default number of concurrent
  processes the **Data Collector** will spawn every cron or daemon
  cycle.

- **Threads per Process** - The default number of `spine` threads
  per Concurrent Poller Process above.

> **NOTE**: The Thread setting only applies if you are using the
> `spine` poller.  It does not apply to the `cmd.php` poller.

## Additional Data Collector Settings

These settings are Global Spine poller settings.  They apply to all
**Data Collectors**.  An image of these settings can be seen below:

![Additional Data Collector Settings](images/settings-poller-spine.png)

Those settings include:

- **Invalid Data Logging** - By default, the setting is `None` and no
  error counts are logged.  You can change this setting to `Summary`,
  which logs the number of output errors per **Device**, or `Detailed`,
  which logs every error.

- **Number of PHP Script Servers** - Another level of Spine parallelism
  is its ability to create a pool of memory resident PHP
  interpreters for running PHP scripts, making spine very powerful.
  Every concurrent process will have this many memory resident
  PHP interpreters pooled for running scripts.

- **Script and Script Server Timeout Value** - This is the timeout
  to stop run-on scripts from blocking poller performance.  If a script
  exceeds this timeout, it will generate a log message.

---
Copyright (c) 2004-2026 The Cacti Group
