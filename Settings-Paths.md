# Path Settings

Open **Console > Configuration > Settings > Paths** to locate the programs
and files Cacti uses. Paths are local to each [data collector](Data-Collectors.md).
Check the path on the affected collector using the account that runs the
program. A successful command in your own shell may use a different path
or different permissions.
Review log rotation and retention under [Logging](#logging).

## Required Tool Paths

The image below shows Cacti's **Required Tool Paths** settings.

![Required Tools Paths](images/settings-paths-required.png)

Those settings include:

**snmpwalk Binary Path** - This is the path to the `snmpwalk` binary.

**snmpget Binary Path** - This is the path to the `snmpget` binary.

**snmpbulkwalk Binary Path** - This is the path to the `snmpbulkwalk` binary.
Bulk requests are available with SNMPv2c and SNMPv3. Configure this separately
from `snmpwalk`; the two commands use different request types.

**snmpgetnext Binary Path** - This is the path to the `snmpgetnext` binary.

**snmptrap Binary Path** - This is the path to the `snmptrap` binary.  This binary
is important for SNMP Notification and Trap generation.

**RRDtool Binary Path** - The location of the RRDtool binary that matches your
RRDtool version.

**PHP Binary Path** - The absolute path to the PHP CLI executable used by the
poller and background commands, for example `/usr/bin/php`. Use the actual
installation path and verify its version and extensions as the service user.
The web server may use a different PHP installation or configuration.

## Logging

The next set of settings define where Cacti's Standard Output and Standard
Error files are to be placed, and how they should be rotated, and for how
long they should be retained.  You can see those settings from the image below.

![Logfile Settings](images/settings-paths-logging.png)

Those settings include:

**Cacti Log Path** - The location of Cacti's Standard Output (stdout) log file.

**Poller Standard Error Log Path** - For Cacti's **Data Collector** functions only,
the location of the Standard Error (stderr) log file.

**Rotate the Cacti Log**  - Determines if Cacti or the package maintainer rotates
the Cacti log.

**Rotation Frequency** - Should the Log files be rotated `Daily` or `Weekly`
or `Monthly`

**Log Retention** - How many generations of Log files should be maintained.
Older files will be removed automatically.

> **NOTE**: Some package maintainers control log rotation and therefore the log
> rotation settings may be missing from certain versions of Cacti if you install
> through a packaging tool such as `apt-get`, `yum` or `dnf`

## Alternate Poller Path

This sub-section identifies the separately installed Spine binary and its
configuration. Install a compatible package or build it as described in
[Spine](Spine.md). Spine uses multiple threads; size its process and thread
counts for the available CPU, database connections and polling workload.
Device capacity depends on those resources and the metrics being collected.
The image below shows this sub-section.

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
