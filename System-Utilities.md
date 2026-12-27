# System Utilities

Open **Console > Utilities > System Utilities** on the main collector.
Choose a read-only check before clearing a cache or deleting data.

| Symptom | First check |
| --- | --- |
| A graph has gaps | Compare [poller instructions](#viewing-the-poller-cache) with the [RRDfile Checker](#rrdfile-checker) results. |
| An interface name is wrong | Check the data query cache for the device and index. |
| A remote collector has different files | Check the [resource cache](#rebuild-resource-cache). |
| Disk usage grew after retiring devices | Review [unmatched RRD files](#rrd-cleaner). |
| A user cannot sign in | Filter the [login history](#view-user-login-history) by user and time. |

![System Utilities grouped by administrative task](images/system-utilities.png)

## Rebuild poller cache

The poller cache tells each collector what to read. If only one device has
stale instructions, save that device again and inspect **View Poller Cache**.
For a system-wide **Poller Interval** change, rebuild the whole cache after
saving the new interval. Skipping this step can cause gaps in collection.

1. On a small system, choose **Rebuild Poller Cache**. On a large system,
   plan a maintenance window and use the command line. From the Cacti
   directory, run `php -q cli/rebuild_poller_cache.php --help` as the poller
   account to review the available options. The help command makes no changes.
2. Wait for the rebuild to finish. Check **View Poller Cache** for a known
   device and confirm that the expected commands or OIDs appear.
3. After the next scheduled collection, verify that the timestamp advances
   in the [data source](Data-Debug.md). If it does not, check the
   [poller log](Cacti-Log.md) before repeating the rebuild.

## Technical support

Open **Technical Support** to compare the last poll duration and process
count with the polling interval. A run that repeatedly exceeds the interval
can leave gaps. Check [collector capacity](Size-a-Collector.md) before
increasing concurrency.

![Poller timing and process counts](images/system-utilities-poller.png)

Review PHP memory and database connection limits alongside the recommendations
for this server. Recheck after a hardware change. Remove private hostnames,
paths and account details before sharing diagnostic output.

![Database variables and suggested values](images/system-utilities-db.png)

## Rebuild resource cache

Use **Rebuild Resource Cache** when remote collectors need to check core and
plugin files again. Cacti clears the local inventory and rebuilds it at the
next scheduled poll. Check that each remote collector reconnects and finishes
its file check.

## Purge Data Source Statistics

**Purge Data Source Statistics** clears the active statistics tables and
their caches. It leaves RRD files intact. Save any current statistics you need
before purging. If collection remains enabled, Cacti starts collecting new
statistics on the next pass.

## SNMP Agent utilities

Enable [SNMP Agent support](SNMP-Agent.md) to see these tools.

- **View SNMP Agent Cache** lists the objects the agent handles.
- **Rebuild SNMP Agent Cache** clears the cache. Allow another polling
  cycle before checking the complete list.
- **View SNMP Agent Notification Log** shows events for registered receivers.
- **SNMP Notification Receivers** manages the destinations for notifications.

## RRD cleaner

Open **Console > Utilities > System Utilities > RRDfile Cleaner** on the main
collector. A file without a matching Cacti data source may still contain
history you need. Verify the storage path and backups before scheduling work.

> **Bulk actions ignore the filters.** Both **Delete All** and **Archive All**
> operate on every unmatched file in the inventory, including other pages.
> Use the row checkboxes to act on a subset.

1. Check for pending work. Wait for maintenance to process existing actions
   before choosing **Rescan**. A successful scan replaces the inventory
   and clears the pending action queue.
2. Select **Rescan** and check **Last Scan**. Cacti compares the RRD files
   with known data sources and skips the archive directory inside the RRA
   directory.
3. Filter by **Search** and **Time Since Update**. Check the file path,
   modification time and device history. A recently retired device can
   still have a recent update.
4. Select the individual files. Choose **Archive** to move them to the
   configured archive directory or **Delete** to remove them permanently.
5. Wait for maintenance to run. Verify the archived files at their
   destination or confirm removal before scanning again.

![Unmatched RRD files and their last modification times](images/system-utilities-rrdcleaner.png)

Check **Console > Configuration > Settings > Paths** before retiring data
sources. If **RRDfile Auto Clean** is enabled, removing a data source can
queue the configured **RRDfile Auto Clean Method** automatically.

![Automatic cleanup method and archive path](images/rrd-autoclean.png)

## RRDfile Checker

Open **Console > Utilities > System Utilities > RRDfile Checker** on the
main collector to investigate missing files, stale values, write errors
and differences between the file and its data source definition.
Use **Number of RRDfile Check Processes** to control concurrency. Check
runtime and disk load before increasing it.

The entry is only shown on the main **Data Collector**. The checks only run
when **Enable RRDfile Check** is checked in the
[Data](Settings-Data.md#rrdfile-check) settings, which is not the default.
While it is disabled, the page shows the message `RRD check is disabled,
please enable in Configuration -> Settings -> Data`.

The main **Data Collector** starts `poller_rrdcheck.php` in the background at
the end of a poller run. The checks themselves run when the **Check
Frequency** has elapsed. It defaults to `4 Hours`. If **Enable On-demand RRD
Updating** is checked in the [Performance](Settings-Performance.md) settings,
the checks run at the end of a Boost run that updated RRDfiles instead. The
runtime is limited by the **RRDChecker Timeout** in the
[Poller](Settings-Poller.md) settings.

The page lists the problems that were found with the **Host Description**,
**Data Source**, **Local Data ID**, **Message** and **Date**. The **Age**
filter defaults to `< 2 hours`, which shows the problems found during the
last two hours. Select `> 4 hours` up to `> 5 days` to see older ones. The
`Purge` button removes all recorded problems. After each run of the checks,
problems that are older than seven days are removed.

A check can also be started from the command line:

```console
shell>php -q poller_rrdcheck.php [--force] [--debug]
```

- `--force` - Force the execution of an update process, even when the check
  is disabled or the **Check Frequency** has not elapsed. The checks are
  still left to Boost when Boost is enabled.

- `--debug` - Display verbose output during execution.

## Viewing Change log from system utilities

Open **Technical Support** to read the changelog shipped with this
installation. Compare its version with the [release notes](Version-Specific-Release-Notes.md)
before planning an upgrade.

![Changes included in the installed version](images/change-log-sysutils.png)

## View user login history

Open **View User Log** with the **Settings/Utilities** permission.

![Login results by user, time and source address](images/system-utilities-viewulog.png)

Each row shows the **User**, **Full
Name**, **Authentication Realm**, **Date**, **Result** and **IP Address** of
one login attempt. The **Result** is one of `Success - Password`, `Success -
Token`, `Success - Password Change` or `Failed`. A password change that a
**User** makes on the `Change Password` page, see
[User Profile](User-Profile.md#changing-your-password), is recorded as
`Success - Password Change`.

The filter offers the following options:

- **User** - `All`, a single user, or `Deleted/Invalid` for entries whose
  user name does not match an existing account.

- **Result** - `Any` or one of the results listed above.

- **Search** - Matches the user name, the date, the full name and the IP
  address.

The `Purge` button does not empty the log completely. For every existing
account it keeps the most recent `Success - Password` entry and the most
recent `Success - Token` entry, and removes the older ones together with all
`Failed` entries. Entries of accounts that no longer exist are removed
entirely.

## View boost update status and stats

Open **View Boost Status**. Compare the last start time, run duration and
average record size with the [Boost settings](Settings-Performance.md).
If writes fall behind, check whether each run finishes before the next
scheduled update.

![Current Boost status](images/system-utilities-boost1.png)

![Timing and record statistics from previous runs](images/system-utilities-boost2.png)

## Viewing the Data Query Cache

Choose **View Data Query Cache** to compare the indexed fields returned by a
[data query](Data-Queries.md) with the label on a graph. For example, a stale
interface description can affect a legend even when traffic values are current.

![Cached data query fields by device and index](images/system-utilities-viewdqcache.png)

## Viewing the Poller Cache

Choose **View Poller Cache** to check which command or OID the collector
will use. Match the device and data source before testing the command.
Treat the output as sensitive when sharing a screenshot.

![Collection instructions for individual data sources](images/system-utilities-viewpcache.png)

## Viewing the Cacti log via Log Administration

Open **Log Administration** to inspect the raw [Cacti log](Cacti-Log.md).
Search for the device ID and the time of the failed poll. The raw log
can show numeric IDs where the formatted log displays device names.

![Raw log entries with timestamps and device IDs](images/system-utilities-viewclog.png)

---

Copyright (c) 2004-2026 The Cacti Group
