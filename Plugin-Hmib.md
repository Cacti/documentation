# Host MIB

The Host MIB plugin collects SNMP data from Cacti devices that implement the
Host Resources MIB (HOST-RESOURCES-MIB) and stores it in the Cacti database.
It records CPU load, running processes with their CPU and memory use, memory
and swap use, storage volumes, hardware devices, and installed software. It
presents the result as dashboards, summaries, and per-device pages. Use this
page if you administer server or workstation fleets and want to see what runs
on your devices without polling each one on demand.

This page describes plugin version 4.0.3, the latest release.

## Requirements

- Cacti 1.2.25 or later.
- No other plugins. If you install Intropage, the plugin shares its Fleet
  Dashboard cards as Intropage panels.
- The Cacti poller. The plugin starts its own collector at the end of every
  polling cycle, using the PHP binary from **Settings > Paths > PHP Binary
  Path**.
- SNMP enabled on each device in Cacti, with an SNMP agent that answers for the
  Host Resources MIB. The plugin uses each device's own SNMP settings.
- The plugin does not support remote data collectors.

For graphing, the plugin uses data queries and graph templates from Cacti's
Net-SNMP device package, not from this plugin.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md) to install and enable the plugin. The
directory must be named `hmib`. Then do these plugin-specific steps:

1. Open **Console > Configuration > Settings**, select the **Host MIB** tab,
   check **Host MIB Poller Enabled**, and save. The poller is off by default.
   Until you check it, the plugin's poller scripts exit with `WARNING: The Host
   Mib Collection is Down!  Exiting`.
2. Import the two packages in the plugin's `templates` directory with
   **Console > Import/Export > Import Templates**, or from the Cacti directory:

   ```console
   php cli/import_package.php --filename=plugins/hmib/templates/Host_Mib_Summary_Device.xml.gz
   php cli/import_package.php --filename=plugins/hmib/templates/Host_Mib_Device_Level_Application_Stats.xml.gz
   ```

3. Grant the realms below to your users. Installation grants both realms to the
   Cacti `admin` user.

Import `Host_Mib_Summary_Device.xml.gz` first. It supplies the
`Host Mib Summary Device` device template, the data queries
`Host MIB - Summary Application Stats` and `Host MIB - Host Type Graphs`, and
the roll-up graph templates. The second package supplies the
`Host Mib - Device Level Application Stats` data query, which tracks
application CPU and memory for each device. Add that data query to the device
template of your Host MIB devices, or to single devices, and create its graphs
by hand or with an automation rule.

Until the data queries and graph templates that the **Summary** tab links to
exist, the tab shows `NOTE: Import the Host MIB Device Package to view
Graphs.`

Uninstalling the plugin drops its twelve data tables and its Intropage panels.
It keeps the saved settings and the templates and scripts that the packages
imported. Back up the database first if you want the collected data.

## Permissions

| Realm | Allows |
| --- | --- |
| **Host MIB Viewer** | Opens `hmib.php`: the **Host MIB** tab and all its pages. |
| **Host MIB Admin** | Opens `hmib_types.php`, the **OS Types** page, and starts **Poll Now** on the device dashboard. |

The plugin also adds **Host MIB Viewer** to Cacti's **Normal User** role and
**Host MIB Admin** to the **General Administration** role when role
augmentation is available. Every Host MIB page shows only the devices that
Cacti's per-device permissions allow the user to see.

## First use

1. Wait for one polling cycle after you enable the poller. If you do not want
   to wait, run `php plugins/hmib/poller_hmib.php -M -f` from the Cacti
   directory as the user that runs the poller.
2. Open the **Host MIB** tab. The **Fleet Dashboard** opens first. Its
   **Fleet Overview** card counts the devices that answered.
3. Open the **Devices** tab. Each device with Host MIB data has a row with its
   status, uptime, CPU, processes, memory, and swap. A device that does not
   answer for the Host Resources MIB is skipped.
4. Assign OS types, as described under
   [Operating system types](#operating-system-types), so that the **Summary**
   views group your devices.
5. To create graphs automatically, set **Automatically Add New Graphs** to a
   value other than **Never**.

<a id="using-host-mib"></a>
## Daily tasks

### Use the Host MIB tab

The **Host MIB** tab appears in Cacti's top tabs for users who hold **Host MIB
Viewer**. It opens on the **Fleet Dashboard**.

| Page | What it shows |
| --- | --- |
| **Fleet Dashboard** | Cards for all devices or for one OS type: **Fleet Overview**, **Resource Utilization**, **Device Status**, **Storage Utilization**, **Uptime Distribution**, **OS Type Distribution**, **Top Processes by CPU**, and **Top Processes by Memory**. |
| **Summary** | Statistics by OS type and by process name. |
| **Devices** | One row per device with status, uptime, users, CPU, processes, memory, and swap, and action icons that open the other pages of the device. |
| **Dashboard** | Cards for one device. The tab appears after you open a device from the **Devices** tab. |
| **Storage** | Storage volumes. |
| **Hardware** | Hardware devices. |
| **Processes** | Running processes. |
| **Use History** | For each device and process name, when the process was last seen and how long it has been seen running. |
| **Inventory** | Installed software. |
| **Graphs** | Graphs of the Host MIB devices. |

![Fleet Dashboard with two cards for three synthetic devices][hmib-fleet]

On the **Fleet Dashboard**, **Scope** limits the cards to one OS type, and
**Sites** limits them to the devices of the chosen Cacti sites, including **No
Site**. The site choice is remembered for each user. **Add a card** adds back a
card you removed, and **Refresh** sets an automatic refresh of **No Refresh**,
**30 Seconds**, **1 Minute**, or **5 Minutes**. Each card has tools to refresh
or remove it. The status tiles of **Fleet Overview** open the matching
**Devices** list for the same scope.

The **Devices** tab filters by **Site**, **OS Type**, **Process**,
**Search**, **Status**, and the number of **Devices** shown.

![Devices tab listing three synthetic Host MIB devices][hmib-devices]

The icons in the **Actions** column open the dashboard, storage, hardware,
processes, software inventory, and graphs of a device. On the device
**Dashboard**, **Poll Now** collects that device immediately. It needs **Host
MIB Admin**, because it walks the whole Host Resources MIB of the device.

### Operating system types

Each device receives an OS type by comparing what it reports with the types
listed on **Console > Management > OS Types**. The page needs **Host MIB
Admin**. A type has a **Name**, a **Version**, a **System Description Match**,
and a **Vendor snmp Object ID**. A type matches a device when the device's
`sysDescr` contains the **System Description Match** and its `sysObjectID`
starts with the **Vendor snmp Object ID**. The installation adds default types
such as AIX, Linux, and Windows variants.

To classify devices:

1. Open **Console > Management > OS Types**.
2. Select **Rescan**. The plugin tests the stored types against devices that
   have no type. For devices that still have none, it adds a placeholder type
   named `New Type` with version `Unknown` for their `sysDescr` and
   `sysObjectID`. Rescan does not change a device that already has a type.
3. Edit each placeholder. Give it a real **Name** and **Version**, and a
   **System Description Match** that identifies the operating system.
4. After the next collection, or after you run `associate_os_type.php`, the
   devices carry their type and the **Summary** views group by it.

The page also offers the actions **Delete** and **Duplicate**, and the
buttons **Import** and **Export**. **Export** downloads
`cacti_host_type_xport.csv` with the columns `id`, `name`, `version`,
`sysDescrMatch`, and `sysObjectID`. **Import** reads a file in the same
format. The header line must contain `id`, `sysDescrMatch`, and `sysObjectID`.
The columns `name` and `version` are optional. A row that already exists is
skipped unless you check **Allow Existing Rows to be Updated?**.

### Automatic graphs

When **Automatically Add New Graphs** is not **Never**, the plugin creates a
device named `Summary Device` from the `Host Mib Summary Device` template and
its graphs. For each Host MIB device that is up and enabled, it also adds the
`Host MIB - Logged in Users` and `Host MIB - Processes` graphs, graphs for the
`SNMP - Get Processor Information` data query, and graphs for the filesystems
of the `SNMP - Get Mounted Partitions` data query that report a size greater
than zero. It skips objects whose template or query is missing.

## Settings

Settings are on **Console > Configuration > Settings**, on the **Host MIB**
tab. Each frequency list offers **Disabled**, 1 to 20 minutes, 1 to 12 hours,
or 1 day.

### Host MIB General Settings

| Setting | Default | Effect |
| --- | --- | --- |
| **Host MIB Poller Enabled** | Off | Turns Host MIB polling on. When it is off, the poller scripts exit. |
| **Automatically Discover Cacti Devices** | On | Scans the Cacti device table for devices that support the Host Resources MIB and adds them. |
| **Automatically Purge Devices** | On | Removes Host MIB data for devices that you removed from Cacti. |
| **Process History Retention** | Never Purge | How long **Use History** keeps a process after it was last seen running: Never Purge, 30, 90, or 180 days, 1 year, or 2 years. |
| **Maximum Concurrent Collectors** | 10 | Most collector processes that run at one time, from 1 to 50. |

### Host Auto Discovery Frequency

| Setting | Default | Effect |
| --- | --- | --- |
| **Auto Discovery Frequency** | 5 Minutes | How often the plugin looks for new Cacti devices. |

### Host Graph Automation

| Setting | Default | Effect |
| --- | --- | --- |
| **Automatically Add New Graphs** | Never | How often to check for new objects to graph: Never, 1 Hour, 12 Hours, 1 Day, or 2 Days. |

### Host MIB Table Collection Frequencies

| Setting | Default | Effect |
| --- | --- | --- |
| **Running Programs Frequency** | 5 Minutes | How often to scan running software. |
| **Running Programs CPU/Memory Frequency** | 5 Minutes | How often to scan running software for performance data. |
| **Installed Software Frequency** | 1 Day | How often to scan for installed software. |
| **Storage Frequency** | 1 Hour | How often to scan for storage data. |
| **Device Frequency** | 1 Hour | How often to scan for device data. |
| **Processor Frequency** | 5 Minutes | How often to scan for processor data. |

<a id="how-it-collects-data"></a>
## How collection works

At the end of each Cacti polling cycle, the plugin starts `poller_hmib.php -M`,
the master process, in the background. The master:

1. Exits when the poller is disabled, or when another master still runs.
2. Runs auto discovery when it is due. It adds enabled Cacti devices with SNMP
   that answer for the Host Resources system group.
3. Starts one child process per device, up to **Maximum Concurrent
   Collectors**, and waits for them. Discovery, launching, and waiting stop 10
   minutes after the master started.
4. Purges devices removed from Cacti when **Automatically Purge Devices** is
   on, and deletes **Use History** rows older than **Process History
   Retention**.
5. Updates the summary statistics, assigns OS types, and starts the graph
   script.

Each child runs only the collectors that are due according to the frequency
settings. They read the Host Resources MIB tables for running programs,
installed software, storage, devices, and processors, plus the system group.

<a id="command-line-tools"></a>
## Command-line scripts

Run the scripts from the Cacti directory as the user that runs the poller.
They need a working Cacti installation. Write each value after an equals sign,
as in `--host-id=12`.

| Command | Meaning |
| --- | --- |
| `php plugins/hmib/poller_hmib.php -M` | Master process. Cacti starts it after each poll. Add `-f` to run every collector regardless of its frequency. |
| `php plugins/hmib/poller_hmib.php --host-id=N` | Collect one device. Add `--manual` to also update the CPU, memory, and OS type figures, as **Poll Now** does. |
| `php plugins/hmib/poller_graphs.php` | Create the summary device and graphs. Add `--force` to run it when it is not due. |
| `php plugins/hmib/associate_os_type.php` | Assign OS types to all devices. |

## Upgrade notes

- **Automatically Add New Graphs** stores hours. Before version 4.0, the
  plugin applied the value as days, so **1 Hour** ran once a day and **1 Day**
  every 24 days. If you used this setting, graph automation now runs as often
  as the label says.
- When the plugin version differs from the stored version, the plugin updates
  its stored data the next time **Plugin Management** or the **Host MIB** tab
  opens.

## Troubleshooting

| Symptom or message | Cause | Action |
| --- | --- | --- |
| No data is collected. `WARNING: The Host Mib Collection is Down!  Exiting` | **Host MIB Poller Enabled** is off. | Check it on the **Host MIB** settings tab. |
| `WARNING: Another Host Mib Collector is still running!  Exiting` (printed in a manual run, not logged) | A master process holds the collector lock. | Wait. A new master exits until the running one finishes. |
| `WARNING: Stopped waiting on N Host MIB collectors after 600 seconds` | The master waits at most 10 minutes for child processes. | Lower the load, for example with a longer frequency for slow collectors. |
| `WARNING: Device[N] experienced N SNMP Errors ...` | One or more SNMP walks of the device failed. | Raise Cacti's logging level to HIGH. The plugin logs with the `HMIB` tag. |
| A device shows no data. `Device[N] returned no Host Resources MIB, skipping collection` | The agent does not answer for the Host Resources MIB, or SNMP is not in use for the device. | Check the SNMP agent and its view. |
| Devices have no OS type. | No stored type matches. | Run **Rescan** on **OS Types**, then edit the placeholder types. |
| Graph links are missing on **Summary**. | The packages are not imported. | Import both packages and install Cacti's Net-SNMP device package. |
| Graphs are not created automatically. | **Automatically Add New Graphs** is **Never**, or its interval has not passed. | Set a different value. The value counts hours. |

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Host MIB plugin repository](https://github.com/Cacti/plugin_hmib) and its
  [README][hmib-readme]

[hmib-fleet]: images/plugin-hmib-fleet.png
[hmib-devices]: images/plugin-hmib-devices.png
[hmib-readme]: https://github.com/Cacti/plugin_hmib/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
