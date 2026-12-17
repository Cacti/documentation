# Troubleshoot Missing or Incorrect Graphs

Use this guide when a graph is empty, stops updating, shows gaps or unknown
values (`NaN`), or shows unexpected zeros. It first narrows down where the
problem is, then follows a sample through each stage: device or script,
collector, database buffering, RRD storage, and graph rendering. The commands
and menu labels follow Cacti development (1.3).

For checks that Cacti runs for you, start with
[Data Source Debugging](Data-Debug.md). Use this guide when those checks pass
and the graph is still wrong, or when many graphs are affected.

## Find the Scope

Start with the first missing interval. Record the graph, data source, and
device IDs, the expected interval, the assigned collector, the time zone, and
the last successful sample. Compare another graph on the same device, one on
the same collector, and one on a different collector before anyone changes
polling settings.

| Pattern | First comparison | Where to look next |
| --- | --- | --- |
| One interface graph is stale | Is another interface on the same router current? | Interface identity, SNMP view, poller cache item and the individual RRD. |
| Every graph at one site is stale | Is the local collector completing polls, and is another site current? | Local scheduler, site management network, remote database and synchronization path. |
| Graphs at every site are stale | Do the latest local RRD values advance anywhere? | Shared scheduler, central storage or database, time synchronization and graph rendering. |

A device that is down or a counter that is idle can legitimately produce a
different result from a failed collector.

Then check each stage below in order. When you know where the sample stops,
see [Resolve by Scope](#resolve-by-scope).

<a id="check-cacti-log-file"></a>

## Check the Log

Read the configured [Cacti log](Cacti-Log.md), including the affected remote
collector's log. The log path can be outside the application directory; the
FreeBSD package normally uses `/var/log/cacti`.

Look for timeouts, authentication failures, script errors, database errors and
poller overruns around the missing samples. Preserve the original log. Enable
additional logging only for the affected device where supported, or briefly
for a controlled polling cycle, then restore the previous logging level.
Redact credentials and sensitive device details before sharing diagnostics.

An SNMP timeout does not establish that bulk requests are the cause. Check
reachability, SNMP version, credentials, access controls and response time
first. If the agent fails larger requests, adjust that device's request limits
and retest rather than lowering global limits for every device.

<a id="check-basic-data-gathering"></a>

## Check the Data at Its Source

Run a data-input script as the actual poller account, using the configured
interpreter, arguments and environment. Compare its output with the expected
field names and numeric values in the
[Data Input Method](Data-Input-Methods.md). For a script-server input, use the
[PHP Script Server](PHP-Script-Server.md) procedure; executing a
function-based script directly is not an equivalent test.

For SNMP, query the exact OID with the same version, context and access
settings as Cacti. Configure secrets through the supported protected Net-SNMP
configuration rather than pasting real credentials into shared commands or
logs. Check both the device response and Cacti's configured timeout/retries.
A successful ping alone does not confirm that SNMP is available.

<a id="check-cactis-poller"></a>

## Check the Poller

Verify the responsible [Data Collector](Data-Collectors.md), its selected
polling engine, and **Data Collection Enabled**. Check the actual launcher and
**Cron/Daemon Interval** as well as **Poller Interval**. FreeBSD uses cron or
configured rc.d services; Linux systemd commands do not apply there.

If a manual collector test is needed, first pause the overlapping scheduled
work and wait for existing workers to finish. Restrict the test to the affected
device. The development PHP collector uses named ID arguments, as shown by its
[command help][cmd-help]:

```sh
php -q cmd.php --first=42 --last=42 --debug
```

Replace `42` with the device ID and run from the Cacti directory as the poller
account. This collects data; it is not a read-only inspection. Restore the
original schedule after the test. For Spine, use the installed binary's
`--help` and [Spine](Spine.md) instructions for its version and configuration.

### Trace One Interface

1. Open the device's interface query. Match the expected interface by
   name, alias and circuit inventory. A replacement device can reuse an
   interface index. Check what object the graph now represents before
   running a reindex or creating replacement graphs.
2. From the assigned collector, read the selected counter twice using
   the configured SNMP version and read-only monitoring account. Record
   timestamps and device uptime. An increasing counter on a busy port
   confirms that the agent is returning data. A constant counter can be
   valid on an idle port. A reset invalidates that comparison interval.
3. In the [poller cache](System-Utilities.md), find the device and data
   source. Check its collector, query index, OID or script, and RRD data
   source name. Compare the normal poller's log for that device and time
   with the two manual readings. A successful query from a laptop does
   not establish that the assigned collector can reach the device.

### Duplicate Poller Entries

Inspect Cacti-specific cron entries, service configuration and running workers
on the responsible collector. A package may have supplied a schedule in
addition to one added manually. Keep one intended launcher; do not disable the
system-wide cron service to stop a single Cacti job.

After resolving duplicate launches, verify a complete polling cycle and fresh
RRD samples. Preserve the original service and scheduling configuration for
rollback. See [Settings - Poller](Settings-Poller.md).

<a id="check-mysql-updating"></a>

## Check the Database and Buffered Samples

Check the collector log for failed database writes, connection errors or
replication problems. Inspect the [Poller Cache](System-Utilities.md) and
confirm that the affected data source is assigned to the expected collector.

Cacti can buffer samples for later processing. With [Boost](Boost.md) or an
RRD cache enabled, collection and disk updates can occur at different times.
Check the relevant worker and pending-data state before concluding that a
missing direct `rrdtool update` log entry means collection failed.

Do not replay captured SQL writes against the production database as a debug
step; they can duplicate or overwrite application state.

<a id="check-rrdfile-updating"></a>

## Check the RRD File

Use the RRD path shown by the data source and its configured collector. Do not
assume it is under the web application's `rra` directory. On a default FreeBSD
package installation, RRDs are under `/var/db/cacti/rra`.

Check the file's timestamps, data-source names and last update, using an
account that can read the file:

```sh
rrdtool info /path/to/device.rrd
rrdtool lastupdate /path/to/device.rrd
```

Use the configured RRDtool binary and, when applicable, the configured RRD
cache connection. Account for pending cache writes before comparing disk
timestamps. Do not issue manual production `rrdtool update` commands to fill a
gap.

<a id="check-rrdfile-ownership"></a>

### Ownership and Permissions

The poller or RRD-writing service must be able to traverse the parent
directories and write the RRD file. The graph-rendering process needs the
access required by the configured storage/cache arrangement. Check those actual
service identities rather than assuming they are the same user.

Inspect the affected file and its parent directories. Correct the specific
ownership or permissions that differ from the deployment's policy. Avoid
blanket ownership changes to application code, credentials, or every RRD file.
See the [FreeBSD installation guidance][freebsd] for package defaults.

<a id="check-rrdfile-numbers"></a>

### Stored Values

Read recent stored values and metadata. Choose a window that covers several
polls and a consolidation function that `rrdtool info` lists:

```sh
rrdtool info /path/to/device.rrd
rrdtool fetch /path/to/device.rrd AVERAGE --start end-1h --end now
```

A last-update time that advances does not prove that the selected series
contains finite values. In the fetched rows, distinguish zero from `NaN`
(unknown), and inspect completed intervals. See the
[RRDtool fetch reference][fetch] for time alignment and archive resolutions.

Check data-source type, minimum, maximum, step and heartbeat against the
[Data Source Template](Data-Source-Templates.md) and
[Data Profile](Data-Profiles.md). An out-of-range value, counter reset or gap
beyond the heartbeat can produce unknown data even when collection succeeds.
If updates arrive late, compare the heartbeat with the collection frequency.

Changing a template does not necessarily rewrite existing RRD definitions.
Plan any RRD repair or tuning against the actual files, preserve a consistent
backup, and verify the result before applying it to other data sources.
Increasing heartbeat can permit interpolation; it does not recover observed
measurements that were never collected.

<a id="not-nan-but-0-zero-values"></a>

### Zero Instead of Unknown

Distinguish a valid zero from a script failure converted to zero. Run the input
under the poller account, check its exit status and output, and verify external
command paths. A successful interactive command as root does not establish
that the collector has the same permissions or environment.

For tools that require elevated access, use a narrowly scoped mechanism
supported by that tool or its package. Do not make a script or general-purpose
interpreter setuid as a troubleshooting shortcut.

<a id="check-rrdtool-graph-statement"></a>

## Check the Graph

Open the affected graph under **Console > Management > Graphs** and select
**Turn On Graph Debug Mode**. Inspect the command and RRDtool response. Check
the `DEF` paths, data-source names, consolidation functions, requested time
range and graph permissions.

If reproducing the command as the web account, preserve its binary paths and
environment. Replace a `graph -` or `graphv -` output destination with a
writable temporary image path so binary image output does not obscure
diagnostics.

<a id="resolve-the-three-cases"></a>

## Resolve by Scope

- **One graph.** If SNMP succeeds but the cache points at the retired
  interface, correct the association using the device query workflow.
  Preserve the old graph's identity and history. If the RRD contains
  recent finite values, check the graph item's source, units, time range
  and view permissions.
- **One site.** Compare the collector's last completed cycle with the
  time of its last contact at the main server. A fresh local poll and
  stale central data direct attention to synchronization or buffered
  updates. A stale local poll directs attention to the site scheduler or
  its device path. Follow [Remote Poller Setup](How-To-Setup-Remote-Pollers.md)
  to check database connections in both directions.
- **Every site.** If independent local data is current, inspect the
  common graph server, RRD path, cache and database. If polling stopped
  everywhere, confirm the expected scheduler is running and inspect its
  last completed cycles. Check disk space and service-account write
  access before changing templates.

## Confirm the Recovery

Close the incident after two expected intervals show the right series
advancing on the graph and in the RRD file. Record the first missing and the
first recovered sample. A gap in the historical data can remain after recovery.

[cmd-help]:
  <https://github.com/Cacti/cacti/blob/ff31e051d/cmd.php#L1372-L1391>
[fetch]: <https://oss.oetiker.ch/rrdtool/doc/rrdfetch.en.html>
[freebsd]: General-Installing-Instructions.md#freebsd

---

Copyright (c) 2004-2026 The Cacti Group
