# Path Settings

Open **Console > Configuration > Settings > Paths** to locate the programs
and files Cacti uses. Paths are local to each [data collector](Data-Collectors.md).
Check the path on the affected collector using the account that runs the
program. A successful command in your own shell may use a different path
or different permissions.
Set log rotation and retention on the [Logging tab](Settings-Logging.md).

## Required Tools Paths

The image below shows Cacti's **Required Tool Paths** settings.

![Required Tools Paths](images/settings-paths-required.png)

Those settings include:

**snmpwalk Binary Path** - This is the path to the `snmpwalk` binary.

**snmpget Binary Path** - This is the path to the `snmpget` binary.

**snmpbulkwalk Binary Path** - This is the path to the `snmpbulkwalk` binary.
This binary
path is essential if you use SNMPv2 or SNMPv3 versions where **Data Queries**
perform
bulkwalks by default to increase performance.

**snmpgetnext Binary Path** - This is the path to the `snmpgetnext` binary.

**snmptrap Binary Path** - This is the path to the `snmptrap` binary.  This
binary
is important for SNMP Notification and Trap generation.

**RRDtool Binary Path** - The location of the RRDtool binary that matches your
RRDtool version.

**PHP Binary Path** - The full path to the PHP CLI binary used by the poller,
for example `/usr/bin/php`. Verify its version and extensions separately from
the PHP runtime used by the web server.

**Composer Binary Path** - The path to the `composer` binary.  Composer is
required when installing or upgrading a Cacti instance whose `include/vendor`
directory is not pre-packaged, for example a Git checkout.

**FPing Binary Path** - The path to the FPing binary file, which provides a
more precise ping command.

## Logging

The next set of settings define where Cacti's Standard Output, Standard
Error and Boost log files are to be placed.  You can see those settings from
the image below.

![Logfile Settings](images/settings-paths-logging.png)

Those settings include:

**Cacti Log Path** - The location of Cacti's Standard Output (stdout) log file.

**Poller Standard Error Log Path** - For Cacti's **Data Collector** functions
only,
the location of the Standard Error (stderr) log file.

**Boost Debug Log** - The log file where Boost writes its information.  It
must be located in the same directory as the Cacti Log file.

Log rotation settings (`Rotate the Cacti Log`, `Rotation Frequency` and
`Log Retention`) are on the **Logging** tab.

> **NOTE**: Some package maintainers control log rotation and therefore the log
> rotation settings may be missing from certain versions of Cacti if you install
> through a packaging tool such as `apt-get`, `yum` or `dnf`.

## Alternate Poller Path

This subsection holds information on how to configure Cacti's `spine` binary
path.
Since `spine` is written in C, it is compiled by the Cacti Administrator to
match
the system's environment. The primary benefit of `spine` is that it is
multi-threaded and highly scalable, capable of polling tens of thousands of data
sources per minute. The image below shows this subsection.

![Alternate Poller Path](images/settings-paths-alternate.png)

Those settings include:

- **Spine Binary File Location** - The path to the spine binary.

- **Spine Config File Path** - This setting is optional.  If blank, Cacti will
   search the following locations for a `spine.conf` file.

   - **pwd** - The same directory as spine
   - **../etc/** - One sibling `etc` directory of the `spine` binary directory.
   - **/etc/** - The system's /etc/ directory.

## RRD Cleaner

Review these settings before removing data sources. With **RRDfile Auto
Clean** disabled, review unmatched files in the [RRDfile Cleaner](System-Utilities.md#rrd-cleaner).
With it enabled, deleting a data source can queue a file action.

![Automatic cleanup and archive directory settings](images/settings-paths-rrd-cleaner.png)

Choose **Archive** to keep the file in the configured **Archive directory**.
Verify that the maintenance account can write there and that sufficient
space is available. **Delete** permanently removes the file when maintenance
processes the queue. Check your retention policy and backup before using it.

---

Copyright (c) 2004-2026 The Cacti Group
