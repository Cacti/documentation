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
their caches. It leaves RRD files intact. It also leaves historical
statistics partitions intact. Save any current statistics you need
before purging. If collection remains enabled, Cacti starts collecting new
statistics on the next pass.

## SNMP Agent utilities

Enable [SNMP Agent support](SNMP-Agent.md) to see these tools.

- **View SNMP Agent Cache** lists the objects the agent handles.
- **Rebuild SNMP Agent Cache** clears the cache. Allow another polling
  cycle before checking the complete list.
- **View SNMP Agent Notification Log** shows events for registered receivers.

## RRD cleaner

Open **Console > Utilities > RRDfile Cleaner** on the main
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
   directory. With proxy storage, Cacti uses the proxy file list.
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

Open **Console > Troubleshooting > RRDfile Checker** on the
main collector to investigate missing files, stale values, write errors
and differences between the file and its data source definition.
Use **Number of RRDfile Check Processes** to control concurrency. Check
runtime and disk load before increasing it.

Select **Enable RRDfile Check** under [Data/Statistics](Settings-Data.md#rrdfile-checker).
The check is off by default. Both RRD utilities require **Settings/Utilities**.

When enabled, the main **Data Collector** starts `poller_rrdcheck.php` in the
background at the end of each polling cycle, and the check runs when the
**Check Frequency** has elapsed.  When **Boost** on-demand RRD updates are
enabled, the check runs when the Boost poller finishes instead.  The run is
limited by the **RRDChecker Timeout** on the
[Scheduler](Settings-Scheduler.md) tab.

Each finding is listed with the **Host Description**, **Data Source**,
**Local Data ID**, **Message** and **Date**.  The messages cover:

- An RRDfile that does not exist or is not writable
- An RRDfile whose modify time or last update is older than one hour
- An RRDfile step or minimal heartbeat that does not match the
  **Data Source Profile**
- Data Sources that the database and the RRDfile do not have in common
- No data returned, stale values, or more than 50% NaN values in the last hour
  or the last 24 hours

Use **Search** and **Age** to filter the list.  **Purge** removes all findings
from the database.  Cacti's daily maintenance removes findings older than the
**Result Retention** set in
[Data Settings](Settings-Data.md#rrdfile-checker), which defaults to 1 week.

## Viewing Change log from system utilities

Open **Technical Support** to read the changelog shipped with this
installation. Compare its version with the [release notes](Version-Specific-Release-Notes.md)
before planning an upgrade.

![Changes included in the installed version](images/change-log-sysutils.png)

## View user login history

Open **View User Log** with the **Settings/Utilities** permission.
On the main collector you can also use **Console > Utilities > User Log**.

![Login results by user, time and source address](images/system-utilities-viewulog.png)

Each row shows the **User**,
**Full Name**, **Authentication Realm**, **Date**, **Result** and
**IP Address** of one login attempt.  The **Result** is one of:

- **Success - Password** - A login with a password.
- **Success - Token** - A login with an authentication cookie, or a verified
  two-factor authentication token.
- **Success - Password Change**
- **Failed**

Filter the list with **Search**, **User** and **Result**.  The **User** filter
also offers **Deleted/Invalid**, for attempts whose account no longer exists.

**Purge** asks for confirmation and then removes the failed attempts, all but
the most recent successful password login and token login of each existing
user, and every entry for a user that no longer exists.  If logging is set to
both Cacti and Syslog, the log information remains in Syslog.

Cacti's daily maintenance also removes entries older than the **User Log
Retention** set in [Authentication Settings](Settings-Auth.md#overview), which
defaults to 1 year.

## View boost update status and stats

Open **View Boost Status**. Compare the last start time, run duration and
average record size with the [Boost settings](Settings-Performance.md).
If writes fall behind, check whether each run finishes before the next
scheduled update.

![Current Boost status](images/system-utilities-boost1.png)

![Timing and record statistics from previous runs](images/system-utilities-boost2.png)

## Viewing the Data Source Query Cache

Choose **View Data Query Cache** to compare the indexed fields returned by a
[data query](Data-Queries.md) with the label on a graph. For example, a stale
interface description can affect a legend even when traffic values are current.

![Cached data query fields by device and index](images/system-utilities-viewdqcache.png)

## Viewing the Poller Cache

Choose **View Poller Cache** to check which command or OID the collector
will use. Match the device and data source before testing the command.
Treat the output as sensitive when sharing a screenshot.

![Collection instructions for individual data sources](images/system-utilities-viewpcache.png)

## Viewing System log via System Utilities

Open **Log Administration** to inspect the raw [Cacti log](Cacti-Log.md).
Search for the device ID and the time of the failed poll. The raw log
can show numeric IDs where the formatted log displays device names.

![Raw log entries with timestamps and device IDs](images/system-utilities-viewclog.png)

---

Copyright (c) 2004-2026 The Cacti Group
