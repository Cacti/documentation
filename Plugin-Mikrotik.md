# MikroTik

The MikroTik plugin adds support for MikroTik RouterOS devices to Cacti. It
discovers Cacti devices that are MikroTik routers or switches, collects data
from them with SNMP and the RouterOS API, and shows the results as tables and
graphs: devices, users, queues, interfaces, DHCP leases, DNS cache entries,
address lists, wireless access points and registrations, and health sensors.
It is for administrators who run MikroTik equipment and want more than plain
interface traffic graphs. It does not replace MikroTik's own management
interface.

Use this page to install the plugin, enter the RouterOS credentials, and find
the cause when a device shows no data. It describes plugin version 3.7.

## Requirements

- Cacti 1.2.29 or later, as declared in `INFO`.
- The plugin does not require other plugins.
- MikroTik devices configured in Cacti with SNMP enabled. The plugin reads the
  MikroTik MIB, which ships with the plugin as `mikrotik-6.mib` and
  `mikrotik-7.mib`.
- For RouterOS API polling, a read-only RouterOS user on each device. The plugin
  includes its own RouterOS API client and opens the connection with PHP stream
  sockets. API polling can be turned off with a setting.
- The Cacti poller. The plugin starts its own collector at the end of every
  polling cycle, using the PHP binary configured in Cacti (`path_php_binary`).
- The `INFO` file declares no support for remote data collectors
  (`remote_collect:0`).

## Installation

1. Place the plugin in the `plugins` folder of Cacti, in a directory named
   `mikrotik`. Replace the path if
   Cacti is elsewhere:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --branch v3.7 --depth 1 \
     https://github.com/Cacti/plugin_mikrotik.git mikrotik
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. The web server does not need
   to write to them.

2. Install and enable **MikroTik** in **Console > Configuration > Plugins**.
3. Import the device template package from the plugin's `templates` directory.
   The directory holds `MikroTik_Device.xml.gz` and
   `MikroTik_Switch_SWOS.xml.gz`. It also holds
   `MikroTik_Interfaces_Traffic_bits.xml`, an optional graph template for
   interface traffic in bits per second. Import with **Console >
   Import/Export > Import Packages** or from the command line:

   ```console
   php cli/import_package.php --filename=plugins/mikrotik/templates/MikroTik_Device.xml.gz
   ```

4. Open **Console > Configuration > Settings** and select the **MikroTik** tab.
   The poller is enabled by default. Review the collection frequencies.
5. Edit each MikroTik device in Cacti and fill in the **MikroTik Credentials**
   section described below.

To verify the installation, wait for one polling cycle after you enter the
credentials. The **MikroTik** tab opens on the **Fleet Dashboard** and counts
the device.

If you use a different device template for your MikroTik devices, consider
changing them to the MikroTik device template from the package.

### Device Credentials

Each device's edit page has a **MikroTik Credentials** section:

| Field | Purpose |
| --- | --- |
| **API Port** | The TCP port of the RouterOS API. 0 (the default) uses 8728, or 8729 with SSL. |
| **Read Only User** | A read-only RouterOS user name. Do not use an account that can change the device. |
| **Password** | The user's password. Leave it blank to keep the stored password. |
| **SSL** | Connects to the API over SSL (api-ssl, port 8729). **Without SSL, the RouterOS API sends the password unencrypted.** A device without stored credentials defaults to SSL when its api-ssl service answers. Enable the service under **IP > Services** on the device first. |
| **Connection Result** | Shows whether Cacti can connect to the API port. |

The plugin removes a device's stored credentials when the device is deleted in
Cacti.

<a id="upgrade-and-uninstall"></a>
## Upgrading

Replace the plugin files. When the version in `INFO` differs from the stored
version, the plugin adds missing database columns and tables the next time you
open **Console > Configuration > Plugins** or the **MikroTik** tab. Version 3.7
ships new copies of both device packages. Importing them does not replace core
files with older copies.

## Uninstall

Select **Uninstall** in **Console > Configuration > Plugins**. The plugin drops
all its `plugin_mikrotik_` tables, which deletes the collected data and the
stored credentials. Back up first if you need them. It does not delete the
Cacti devices, graphs, or the imported templates.

## Permissions

| Realm | Pages |
| --- | --- |
| **MikroTik Viewer** | `mikrotik.php`, the MikroTik tab and all its pages |
| **MikroTik Admin** | `mikrotik_users.php`, the MikroTik Users management page |

The plugin also adds the Viewer realm to Cacti's **Normal User** role and the
Admin realm to the **General Administration** role when the role helper exists.
A user sees only the devices that the user's device and graph permissions allow
in every list, export, dashboard, and Intropage panel.

## Settings

Settings are in **Console > Configuration > Settings**, on the **MikroTik** tab.
A frequency drop-down offers **Disabled**, 1, 5, 10, or 20 minutes, 1, 2, 4, or
12 hours, or 1 day.

### General Settings

| Setting | Default | Purpose |
| --- | --- | --- |
| **Poller Enabled** | on | Turns MikroTik polling on. When off, the poller does not run. |
| **API Polling Enabled** | on | Polls settings through the RouterOS API. Turn it off when you have no access to the API. |
| **Allow Unverified API TLS Certificates** | off | Skips certificate and hostname verification for API connections. The setting's description advises leaving it off and installing trusted device certificates. |
| **Automatically Discover Cacti Devices** | on | Scans the Cacti device table for devices that support the MikroTik MIB. |
| **Automatically Purge Devices** | on | Removes MikroTik data for devices that were removed from Cacti. |
| **Maximum Concurrent Collectors** | 10 | Maximum collector processes run at one time (1 to 5, 10, 20, 30, 40, or 50). |

### Auto Discovery Settings

| Setting | Default | Purpose |
| --- | --- | --- |
| **Auto Discovery Frequency** | 5 Minutes | How often to look for new Cacti devices. |

### Data Retention

Each retention setting offers **Indefinite**, 1, 2, or 3 days, 1, 2, or 4
weeks, 2 or 6 months, or 1 year.

| Setting | Default | Purpose |
| --- | --- | --- |
| **DHCP Retention** | 4 Weeks | How long to keep DHCP IP registration history. |
| **DNS Retention** | 4 Weeks | How long to keep DNS cache history. |
| **Address List Retention** | 4 Weeks | How long to keep address list history. |
| **Wireless Registration Retention** | 4 Weeks | How long to keep wireless registrations that are no longer seen. **When a registration expires, its graphs and data sources are removed too, and their history is lost.** |

### Device Graph Automation

| Setting | Default | Purpose |
| --- | --- | --- |
| **Automatically Add New Graphs** | Never | How often to check for new objects to graph. Choices: Never, 10, 20, or 30 Minutes, 1 or 12 Hours, 1 or 2 Days. |
| **Exclude Users RegEx** | `(^T-$)` | User names that match this expression are not graphed automatically. |
| **Exclude Users Time to Live** | 1 Hour | How long an excluded user's data is kept after the user disconnects (30 Minutes, 1, 2, or 4 Hours, or 1 Day). |

### Collection Frequencies

| Setting | Default | Purpose |
| --- | --- | --- |
| **HotSpot Users Collection Method** | SNMP | **SNMP** or **RouterOS API**. The API returns every active user in one request, which is lighter on routers with many users. It needs **API Polling Enabled** and credentials on each device. A device without working API access is collected with SNMP. |

All collection frequencies default to 5 Minutes and offer the frequency list.
For the queue, tree, and wireless items, the setting's description says that
**Disabled** removes the feature.

| Section | Settings |
| --- | --- |
| **MikroTik Device Collection Frequencies** | **Storage Frequency**, **Processor Frequency**, **Interfaces Frequency**, **DNS/DHCP/List Frequency** |
| **MikroTik Queue/Tree Collection Frequencies** | **Simple Queue/PPPoe Frequency**, **Queue Trees Frequency** |
| **MikroTik Wireless Collection Frequencies** | **HotSpot Users Frequency**, **Access Point Frequency**, **Registrations Frequency**, **Stations Frequency** |

## Using MikroTik

The **MikroTik** tab appears in Cacti's top tabs for users who have the
**MikroTik Viewer** realm. It opens on the **Fleet Dashboard**. The other pages
appear in the tab bar only when the plugin has collected data for them. The
status tiles on the dashboards open the matching list, filtered to the rows
that the tile counts.

| Page | What it shows |
| --- | --- |
| **Fleet Dashboard** | Counts of devices, interfaces, queues, wireless access points and clients, users, and DHCP leases across your devices. |
| **Device Dashboard** | The same counts for one device. It appears after you choose a device. |
| **Devices** | One row per device with status, firmware and license versions, uptime, users, CPU, memory, and disk use. |
| **Users** | Hotspot and PPPoe users with address, connect time, current and average rates, and last seen time. |
| **Queues** | Simple queues. |
| **Queue Trees** | Queue trees. |
| **Interfaces** | Interfaces, each with a link to its graphs. |
| **DHCP** | DHCP IP registrations. |
| **DNS Cache** | DNS cache entries, with an export. |
| **Address Lists** | Address list entries, with an export. |
| **Wireless Aps** | Wireless access points. |
| **Wireless Registrations** | Wireless client registrations. |
| **Health** | Health sensor data such as temperature and voltage. |
| **Graphs** | Graphs of the MikroTik devices. |

The following screenshot shows the **Devices** page with one device.

![Devices page listing one MikroTik device][mt-devices]

The next screenshot shows the **Users** page with synthetic PPPoe users. Its
filter offers Search, Device, Type (Hotspot or PPPoe), Devices, and Active
Users.

![Users page listing three synthetic PPPoe users][mt-users]

### MikroTik Users Management

**Console > Management > MikroTik Users** lists the collected users with a
filter for Type, Status (Active or Inactive), and search text. It needs the
**MikroTik Admin** realm and offers a **Delete** action for selected users.

## How It Collects Data

The plugin registers the `poller_bottom` hook. At the end of each Cacti polling
cycle it starts `poller_mikrotik.php -M`, the master process, in the
background. The master:

1. Exits when the poller is disabled, or when another collector is still
   running.
2. Runs auto discovery when it is due.
3. Starts one collector process per device, up to **Maximum Concurrent
   Collectors**, and waits for them.
4. Purges devices removed from Cacti when **Automatically Purge Devices** is on.
5. Updates summary statistics and detects the device type.
6. Starts `poller_graphs.php`, which creates graphs when **Automatically Add New
   Graphs** is due.

Each collector runs the items that are due according to the frequency settings.
It reads the MikroTik MIB with SNMP and, when **API Polling Enabled**
is on and the device has credentials, reads further data through the RouterOS
API. DHCP, DNS cache, and address list rows older than their retention setting
are deleted by the collector. Users that match **Exclude Users RegEx** are kept
for **Exclude Users Time to Live** after they disconnect.

The plugin keeps its data in tables whose names start with `plugin_mikrotik_`.
Graphing uses script server scripts in the plugin's `scripts` directory and the
matching definitions in `resource/script_server`.

## Command-Line Tools

Run the scripts from any directory as the user Cacti runs as. Each accepts
`--version` and `--help`.

```console
php plugins/mikrotik/poller_mikrotik.php [-M] [-f] [-fd] [-d]
php plugins/mikrotik/poller_mikrotik.php --host-id=N [--seed=N] [-f] [-d]
```

The first form is the master process that Cacti starts after each poll. The
second form collects one device. `-f` or `--force` forces collection, and `-d`
or `--debug` prints more output.

```console
php plugins/mikrotik/poller_graphs.php [-f] [-d]
```

Creates graphs as described under [How It Collects
Data](#how-it-collects-data). `-f` forces the run and `-d` prints debug
output.

## Troubleshooting

- **No data is collected:** check that **Poller Enabled** is on and
  that the plugin is enabled. A disabled poller prints `The MikroTik Collection
  is Down!  Exiting`.
- **No API data:** check that **API Polling Enabled** is on and that
  the device's **MikroTik Credentials** are filled in. Without credentials the
  plugin does not open an API connection.
- **SSL shows Yes (currently unreachable):** the plugin could not open a TLS
  connection to the api-ssl port. You can still select SSL, for example
  together with a custom **API Port**. The poller never falls back to the plain
  API port 8728 for an SSL device, so polling fails until you enable and
  verify the api-ssl service under **IP > Services** on the device.
- **A RouterOS API reply is cut off:** the plugin caps a reply at 8 MiB per
  word, 64 MiB in total, and 300 seconds, so that a faulty router cannot
  exhaust a collector.
- **API polling fails after you enable TLS verification:** the device
  certificate is not trusted. Install a trusted certificate on the device.
  **Allow Unverified API TLS Certificates** skips certificate and host name
  checks, so an impersonated device could capture the API credentials. Leave it
  off.
- **A page is missing from the tab bar:** the tab appears only after the plugin
  has stored data for it.
- **Message `Another MikroTik Collector is still running!  Exiting`:** a master
  process is still active. A new one exits.

## More Information

- [MikroTik plugin repository](https://github.com/Cacti/plugin_mikrotik)
- [MikroTik README][mt-readme]
- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)

[mt-devices]: images/plugin-mikrotik-devices.png
[mt-users]: images/plugin-mikrotik-users.png
[mt-readme]: https://github.com/Cacti/plugin_mikrotik/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
