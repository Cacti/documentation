# FlowView

FlowView collects network flow data (NetFlow v5, NetFlow v9, and IPFIX)
inside Cacti and reports on it. A collector service receives the flow
packets on UDP listeners and stores them in partitioned database tables.
You then define saved filters, view the results as a table or as charts, and
send scheduled reports by e-mail. Network and operations teams use it to see
which devices, ports, protocols, interfaces, applications, and autonomous
systems use their bandwidth.

This guide describes FlowView 5.1.2, which declares Cacti 1.2.29 as its
minimum version in its `INFO` file.

## Requirements

- Cacti 1.2.29 or later.
- PHP 8.2 or later. FlowView refuses to install or enable on an older PHP
  and logs the reason.
- MariaDB 10.5 or later, or MySQL 8.0 or later. MariaDB scans flow data
  faster because only MariaDB offers the Aria storage engine.
- The PHP `sockets` extension, which the collector uses for its UDP sockets.
  The collector also uses `pcntl` and `posix` functions when they exist.
- The `ss` command, which Cacti uses to check that a listener port is open.
- A service on the Cacti server that runs the collector. The `service`
  directory of the plugin contains the files for it.
- Optional: the `whois` program (see **Whois Binary Path**) and `wget` for
  the daily Internet Route Registry download.
- Optional: the Thold plugin, for the **Notification List** option of a
  schedule.
- Optional: the Intropage plugin. FlowView then registers its dashboard cards
  as Intropage panels.

Grant the FlowView database account the `PROCESS` privilege, for example
`GRANT PROCESS ON *.* TO 'cacti'@'localhost';` with your own account and host.
Without it, FlowView cannot see an `ALTER TABLE` that another tool started on
a flow partition, and it logs a warning once a day.

## Installation

Follow [Plugin Management](Plugins.md) for the common steps, and add these:

1. Copy the plugin directory to `plugins/flowview` in the Cacti directory.
   The directory name must be `flowview`, not `plugin_flowview`.
2. Copy `config.php.dist` to `config.php`. To use a separate database, set
   `$flowview_use_cacti_db` to `false` and fill in the `$flowviewdb_*`
   values. The default uses the Cacti database. A `config_local.php` file, if
   present, replaces `config.php`.
3. Install and enable FlowView. Without a configuration file, the
   installation stops and asks you to create one.
4. Set partitioning and retention under **Console > Configuration >
   Settings** on the **Flowview** tab, before flows arrive.
5. Add at least one listener. See [First use](#first-use).
6. Install the collector service from the `service` directory and start it.
   The `service/README.md` file describes the steps.

The `service` directory has an init script, a systemd unit, and FreeBSD files.
Edit the file for your system so that the Cacti path and the account match
your installation.

Uninstalling the plugin drops every table whose name starts with
`plugin_flowview` or `parallel_database`, which deletes all collected flow
data, and removes the Intropage panels. It keeps the FlowView settings and
`config.php`. Back up the flow tables first if you need the data.

## Permissions

Grant realms in the **Plugin Permissions** section of the **Permissions** tab
of a user or group.

| Realm | Allows |
| --- | --- |
| **NetFlow User** | Viewing flow reports and the dashboard (`flowview.php`). |
| **NetFlow Admin** | Managing listeners, filters, schedules, and databases. Saving, renaming, or deleting a filter on the report page also needs it. |

FlowView shows every user with **NetFlow User** the same flows. It has no
permissions for single devices, and those users also see interface names and
aliases.

When roles are available, FlowView adds `flowview.php` to the **Normal User**
role. It adds the listeners, schedules, and filters pages to the **System
Administration** role.

## First use

This procedure starts the collector and shows your first flows.

1. Select **Console > FlowView > Listeners**, then select the plus sign.
2. Enter a **Listener Name**.
3. Enter the **Port** that your exporters send to. The default is 2055.
4. In **Allowed Host Range**, enter the exporter address or a network in
   CIDR form. A comma-separated list is allowed. Leave `0.0.0.0` to accept
   every exporter.
5. Select **Enabled**, then save the listener.
6. Configure your router or switch to export flows to the Cacti server and
   the port from step 3.
7. Restart the collector service. Restart it whenever you add, change, or
   remove a listener.
8. Wait a few minutes, then select **Console > FlowView > Listeners**.
   The **Status** column shows the listener as running, and **Streams**
   shows the exporter.
9. Select the **FlowView** tab. The **Dashboard** shows the listener and the
   exporter with their flow rates.

FlowView detects NetFlow v5, v9, and IPFIX by itself, so one port can receive
several versions.

<a id="using-flowview"></a>
<a id="listeners"></a>
<a id="filters"></a>
<a id="flow-viewer"></a>
<a id="schedules"></a>
<a id="databases"></a>
<a id="graph-buttons"></a>
## Daily tasks

### Report on flows

1. Select the **FlowView** tab, then select **Flow Reports**.
2. Select a **Filter**, or select **New** to build one.
3. Set the timespan and any overrides.
4. Select **Go**.

The page shows a table and the **Bytes**, **Packets**, and **Flows** charts.
Select **Save** to keep your changes or **Save As** to store a copy. The other
buttons are **Clear**, **Edit**, **Rename**, **Delete**, and **Export**, which
exports the raw data.

You can override the sort field, the number of lines, the timespan (including
a custom **From** and **To**), the graph type (**Bar**, **Pie**, or
**Treemap**), and the height. **Use NAT Data** switches between the values
before and after network address translation (NAT).

### Use the dashboard

The **FlowView** tab opens on the **Dashboard**, the first of the section
tabs **Dashboard**, **Flow Reports**, and **Application Usage**. The
**Application Usage** tab appears only after FlowView has stored flows with an
application.

The dashboard is a grid of cards for listeners, exporters, data rates, raw
partitions, table sizes, database storage, filters, templates, and exporter
options. You can reorder, remove, expand, and refresh them, and FlowView keeps
the layout for each user. A listener that is enabled but received no data for
15 minutes shows as down. A listener whose collector is not running, or that
has decode errors above 1% of its records, shows as degraded. An exporter
silent for 15 minutes is stale. The dashboard also warns about gaps in the
flows, such as a time when the collector was stopped. The **Raw Partitions**
card lists them.

### Manage listeners

**Console > FlowView > Listeners** lists the listeners with their address,
port, protocol, status, streams, and last update. Select listeners, then
choose **Delete**, **Enable**, or **Disable**.

![FlowView Listeners with three synthetic listeners][listeners]

The edit page lists the inbound streams and the templates that the listener
detected. In the **Cacti Device** column of the streams table, you can match
an exporter to a Cacti device so that reports show interface names from that
device. A stream that sends nothing for a day disappears from the table,
unless you matched it to a Cacti device.

### Manage filters

A filter is a saved report definition. **Console > FlowView > Filters** lists
the filters and their **Materialization** state. The actions are **Delete**,
**Disable**, **Enable**, **Materialize**, and **Cancel Materialization**.

![FlowView Filters list with three synthetic filters][filters]

The filter editor has the groups **General Filters**, **Detailed Filter
Criteria**, **Charting Options**, and **Protocol Filters**. Every
comma-separated field (addresses, ports, interfaces, AS numbers, TOS, and TCP
flags) accepts a leading dash to exclude an entry. For example,
`192.168.1.0/24,-192.168.1.10` matches the network without one device. To
exclude protocols, select **Exclude Protocols**.

The **Report** selector is disabled once a filter has a report. To change
the report, edit the filter, then materialize it again.

### Schedule reports

**Console > FlowView > Schedules** lists the scheduled reports with their
filter, interval, and next send time. The actions are **Send Now**,
**Delete**, **Disable**, and **Enable**.

### Maintain the databases

**Console > FlowView > Databases** has tabs for the **DNS Cache**,
**CIDR/Routes**, and the Internet Route Registry tables. On the **DNS Cache**
tab, you can delete selected entries or purge the cache. It refills as
flows arrive.

### Open FlowView from a graph

On graph pages, a **NetFlow** icon appears for devices that FlowView can match
to an exporter. It opens the filter set in **Default Search Filter for Graph
Drilldowns**.

## Settings

Most settings are on the **Flowview** tab of **Console > Configuration >
Settings**. Two related groups are on other tabs.

### Name Resolution

| Setting | Default | Effect |
| --- | --- | --- |
| **Hostname Resolution** | Use Local Server | Choose the local server, the DNS servers set under **Mail/Reporting/DNS**, or no resolution. |
| **Download the Internet Registry Daily** | Off | Once a day, downloads Internet Route Registry data. The database grows by more than 3 GB. |
| **Local Domain Name** | mydomain.net | The suffix added to local IPv4 addresses that do not resolve. |
| **Local IP Range** | 192.168.1.0/24 | Your local network, which maps to the local domain. |
| **Use Arin to find Domains and AS Numbers** | On | Looks up unresolved addresses through ARIN. |
| **Whois Provider Host** | whois.radb.net | The host for whois calls. When set, the `whois` program must be in the path. |
| **Whois Binary Path** | /usr/bin/whois | The path of the `whois` program. |

### AS Number and Country Enrichment

Many exporters send AS number 0. FlowView can fill in AS numbers and show the
country of an address from files that you supply. It looks up nothing on the
Internet for this.

| Setting | Default | Effect |
| --- | --- | --- |
| **Fill in Missing AS Numbers** | Off | When an exporter sends AS 0, the collector looks up the address and stores the AS number it finds. It never changes flows already stored. |
| **Show the Country of Addresses** | Off | Reports that list addresses show the country code of each address. |
| **AS Database File** | empty | The full path of an AS CSV file. The poller loads it again when the file changes. |
| **Country Database File** | empty | The full path of a country CSV file. The poller loads it again when the file changes. |

The files can be the free IP2Location LITE ASN and DB1 CSV files, whose
license requires attribution, or your own CSV file with one network in CIDR
form per line: `network/length,asn,as_name` or
`network/length,country_code[,country_name]`. To load a file at once, run
`cli/geo_import.php`.

### Graph Drilldown Settings

| Setting | Default | Effect |
| --- | --- | --- |
| **Default Search Filter for Graph Drilldowns** | none | The filter that the **NetFlow** icon on graph pages opens. |

### Data Retention and Report Generation

| Setting | Default | Effect |
| --- | --- | --- |
| **Format File to Use** | default.format | The HTML wrapper and CSS for report e-mail. A format file with more than CSS must contain a `<REPORT>` tag. |
| **Data Retention Policy** | 1 month (30 days) | How long FlowView keeps the partitioned flow tables. |
| **Cisco Apps (NBAR) History Retention** | 7 Days | How long FlowView keeps application history: 1, 3, 7, 14, or 30 days. A shorter value deletes older history at the next cleanup, and a longer value cannot restore deleted history. |
| **Database Partitioning Scheme** | Hourly | **Daily** or **Hourly** raw tables. Use hourly tables for high flow rates. |
| **Storage Engine for Raw Tables** | Aria (MariaDB) | The live raw table always uses InnoDB. Older partitions convert to this engine. |

### Parallel Queries

| Setting | Default | Effect |
| --- | --- | --- |
| **Parallel Query Backend** | Legacy PHP Runner | **Legacy PHP Runner** starts `flowview_runner.php` for each query and shard. **FlowView Query Service** uses the Go service in `service/flowview-query`. |
| **Query Service URL** | empty | The base URL of the query service. When empty, FlowView reads the address from the port file. |
| **Query Service Port File** | /var/run/flowview/flowview-query.port | The file in which the service writes its address. |
| **Query Service Token** | empty | A shared secret that Cacti sends to the service as a bearer token. Set it when the service is reachable by anyone other than the Cacti server, and set the same value in the service `auth_token` option or the `FLOWVIEW_QUERY_TOKEN` environment variable. Cacti stores and shows it as plain text. |
| **Max Concurrent Threads** | 4 Threads | The threads for a query, at most one per partition. **Disabled** turns parallel queries off. |
| **Maximum Run Time** | 5 Minutes | A parallel query stops after this time. |
| **Cached Data Time to Live** | 6 Hours | How long FlowView holds cached query results. |

### MaxScale Sharding

| Setting | Default | Effect |
| --- | --- | --- |
| **Leverage MaxScale to Distribute Query Shards** | Off | Spreads parallel queries over several MariaDB back ends through MaxScale. |
| **MaxScale Read-Write Split Port** | 3307 | The port of the `readwrite` service. |

### Settings on other tabs

| Tab | Setting | Default | Effect |
| --- | --- | --- | --- |
| **Poller** | **Report Concurrent Processes (FlowView Only)** | 1 Process | The most scheduled-report processes that run at once. |
| **Mail/Reporting/DNS** | **Internet Proxy Address**, **Internet Proxy User**, **Internet Proxy Password** | empty | The proxy for services that need Internet access, in the form `IP:PORT`. |

After you change partitioning, DNS, e-mail, ARIN, domain, or IP range
settings, FlowView sends the running collector a SIGHUP signal so it reloads
them.

<a id="background-processing"></a>
## How FlowView works

The collector (`flow_collector.php`, one process for each listener) receives
the flows, resolves names, and writes the raw flow tables. Each stream
refreshes its status every 5 minutes.

After each cycle, the Cacti poller starts a background process that queues
due scheduled reports, converts rotated partitions to the configured storage
engine, removes expired query results, and materializes partitions that went
cold since the last cycle. After midnight, it drops raw tables older than the
retention.

### Materialization

Materialization computes the results of a filter for each flow partition so
that reports on older data open quickly. FlowView never caches the partition
that still receives flows.

Select filters on the **Filters** page, then choose **Materialize**. They run
in the background and write the result to the Cacti log. The
**Materialization** column shows **Queued**, **Running**, **Restarting**,
**Cancelling**, **Up to date**, **Failed**, or **Required**. Saving a filter in
a way that changes its cached data first shows a warning, and then queues the
filter again.

FlowView materializes new partitions automatically. The first poller cycle
only records the starting point, so run `cli/materialize_queries.php` once to
build the existing partitions. The **Prune** button removes cached results
that match no filter, after you confirm.

### Application visibility

Many exporters classify the application of each flow, and FlowView stores it
so you can report and filter by application. Applications without a name show
as the vendor and key until a name arrives. FlowView includes no vendor
catalogs. For Juniper, which exports no names, import a catalog that you
produce from your own devices with `cli/applications.php`. The **Application
Usage** tab shows the top applications, conversations, and connections.
Creating a listener does not enable application export on the router.

<a id="command-line-tools"></a>
## Command-line scripts

Run these as the poller user, from any directory. Write each value as
`--option=value`.

| Script | Options and purpose |
| --- | --- |
| `cli/materialize_queries.php` | `[--query-id=ID[,ID...]] [--nat=on\|off] [--dry-run] [--status] [--force]`. Materializes filters. `--status` shows the queue, and `--force` stops a running filter and queues it again. |
| `cli/applications.php` | `--list`, `--import --format=cisco\|juniper\|ndpi\|csv --file=PATH`, `--profile=EXPORTER=PROFILE --listener-id=N`, `--add-column`, `--backfill-from-nbar`, `--drop-legacy`, `--rebuild-summaries`. Manages application names and data. |
| `cli/geo_import.php` | `--type=asn\|country --file=FILE` or `--reload`. Loads the AS number or country files. |
| `cli/bulkarin.php` | `--proceed [--ips] [--origins]`. Resolves unverified ARIN details in bulk. |
| `cli/upgrade_nat_columns.php` | `[--dry-run]`. Adds the post-NAT columns to older raw partitions. |
| `cli/import_flows.php` | Imports flow data from older releases. |

The collector, the schedule runner, and the schema upgrade (`cli/upgrade.php`)
start themselves. Do not run `cli/repair_tables.php`, `cli/fixprivate.php`,
`cli/cleanup.php`, or `cli/drop_raw_tables.php` unless a plugin maintainer asks you to.

> **Warning:** `cli/cleanup.php` and `cli/drop_raw_tables.php` delete data.
> `cli/repair_tables.php` alters every raw flow table without asking, changes
> the character set, and can narrow columns. On large tables it runs for a long
> time. Back up the database before you run any of them, and never run them on
> a production system.

## Upgrade notes

- After you copy new plugin files, restart the collector service so that it
  runs the new code. For example, run `sudo systemctl restart flow-capture`.
- FlowView upgrades its own tables in the background on the next console page
  load.
- To import flows from a release that used `flow-tools`, run
  `cli/import_flows.php`. Check first that the database has room for the data.
- The first Cisco Apps (NBAR) reports kept a second copy of application flows.
  The upgrade moves the data and drops the old tables after the NBAR
  retention. To copy the applications onto older raw flows first, run
  `cli/applications.php --backfill-from-nbar --add-column` before they
  expire. The `--drop-legacy` option drops the old tables at once and loses
  applications not yet copied.

## Troubleshooting

| Symptom | Cause and action |
| --- | --- |
| The installation asks for a configuration file. | Copy `config.php.dist` to `config.php` and set the database values first. |
| FlowView will not enable and the log says it requires PHP 8.2. | Upgrade PHP. |
| No flows arrive. | Check that a listener exists and is enabled, that the collector runs, and that you restarted it after the last listener change. Check **Status**, **Observed Listen**, and **Streams** on the listeners page. |
| `FATAL: Process already running.  Shutting down` | A collector for that listener already runs. Stop it before you start another. |
| `Whois binary path not provided or no whois provider specified` | Set **Whois Provider Host** and **Whois Binary Path**, then run `cli/bulkarin.php` again. |
| Addresses stay unresolved. | The server cannot reach ARIN. Allow the access or accept the result. |
| A filter does not materialize. | A filter that is already queued or running is not queued twice. Check the Cacti log. |
| **Prune** does nothing. | It stops when it cannot work out the cache keys of a filter that has a report. Check that each filter has a valid report. |
| Post-NAT data is missing for old partitions. | Run `cli/upgrade_nat_columns.php`. |
| Queries on older data are slow. | Run `cli/materialize_queries.php` and set **Max Concurrent Threads** to 2 or more. |
| Reports show AS 0. | Turn on **Fill in Missing AS Numbers** and load an AS file. It does not change flows already stored. |

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin README][readme]

[listeners]: images/plugin-flowview-listeners.png
[filters]: images/plugin-flowview-filters.png

[readme]: https://github.com/Cacti/plugin_flowview/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
