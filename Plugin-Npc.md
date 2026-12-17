# Nagios Plugin for Cacti

The Nagios Plugin for Cacti (NPC) shows Nagios status and history inside the
Cacti interface. It adds an **NPC** tab with host and service status,
comments, scheduled downtime, the Nagios event log, and process information.
It can also send a set of commands to Nagios. Administrators who run Nagios
or Naemon next to Cacti use it to view status and graphs in one place.

This guide describes NPC 4.0.2, which declares Cacti 1.2.29 and PHP 8.2 in its
`INFO` file. The plugin is a port of an older plugin. The plugin README
advises using it first in a non-production setup, because the community has
tested the migration only lightly.

## Requirements

- Cacti 1.2.29 or later.
- PHP 8.2 or later. NPC refuses to install or enable on an older PHP and logs
  the reason.
- MySQL or MariaDB, as Cacti requires.
- Nagios 4 or Naemon with the Livestatus broker module, or, as the legacy
  path, Nagios 3.x with NDOUtils 1.4b7 (`ndomod` and `ndo2db`).
- No extra PHP extension beyond those that Cacti needs.

The default PHP `memory_limit` may be too small for NPC. Raise it in
`php.ini` if NPC runs out of memory.

<a id="installation"></a>
<a id="configure-nagios"></a>
<a id="configure-ndo2db"></a>
## Install and enable

Follow [Plugin Management](Plugins.md) for the common steps. Place the plugin
in `<path_cacti>/plugins/npc`. The directory must be named `npc`. The plugin
appears as **Nagios Plugin for Cacti**.

Installing creates 62 tables with the prefix `npc_` in the Cacti database,
adds a column to the Cacti `host` table, and registers three realms. Without a
Livestatus address or `ndo2db` feeding the tables, the NPC screens are empty.

### Configure Livestatus

1. Load the Livestatus broker module in Nagios 4 or Naemon. With the Naemon
   `naemon-livestatus` package, the file
   `/etc/naemon/module-conf.d/livestatus.cfg` holds the line. Use a Unix socket:

   ```ini
   broker_module=/usr/lib/naemon/naemon-livestatus/livestatus.so /var/cache/naemon/live
   ```

   or a TCP listener:

   ```ini
   broker_module=/usr/lib/naemon/naemon-livestatus/livestatus.so inet_addr=0.0.0.0:6557
   ```

2. For a Unix socket, give the web server user read and write access to the
   socket, for example through membership in the `naemon` group.
3. Select **Console > Configuration > Settings**, then the **NPC** tab. Set
   **Data Source** to **Livestatus** and enter the **Livestatus Address**.

Livestatus over TCP has no authentication or encryption, and it carries
commands in clear text. Anyone who can reach the port can read status and
send commands. Let only the Cacti server reach the port, or use the Unix
socket.

With Livestatus, these parts still read the NDOUtils tables and show nothing
without them: the **Nagios Host Mapping** list on the device page,
`perfdata.php`, `cli.php`, and the check performance, notification, and state
history data.

### Configure NDOUtils (legacy)

Use this path only if you do not use Livestatus.

1. In `nagios.cfg`, enable external commands and the event broker. Adjust the
   paths to your installation:

   ```ini
   check_external_commands=1
   command_check_interval=-1
   event_broker_options=-1
   broker_module=/usr/local/nagios/bin/ndomod.o
   config_file=/usr/local/nagios/etc/ndomod.cfg
   process_performance_data=1
   ```

   Set `process_performance_data=1` only if you want to graph Nagios
   performance data in Cacti. In `ndomod.cfg`, `config_output_options` must be
   `2`.

2. Install NDOUtils by following its own README, but skip its database
   initialization. NPC creates the tables.
3. In `ndo2db.cfg`, point `ndo2db` at the Cacti database with the `npc_`
   prefix:

   ```ini
   db_servertype=mysql
   db_host=localhost
   db_port=3306
   db_name=cacti
   db_prefix=npc_
   db_user=<database user>
   db_pass=<database password>
   ```

   The database account needs select, insert, update, and delete on the `npc_`
   tables. The socket type and port must match in `ndo2db.cfg` and
   `ndomod.cfg`.

## Permissions

Grant the realms on the **Permissions** tab of each user under **Console >
Configuration > Users**.

| Realm | Allows |
| --- | --- |
| **NPC** | The NPC tab and all of its screens (`npc.php`). |
| **NPC Global Commands** | Sending the commands of the command dialog: acknowledgements, comments, downtime, checks, and host or service notifications. The **NPC** realm alone is not enough. |
| **NPC Program Commands** | Every other Nagios external command, such as shutting down or restarting Nagios, submitting passive check results, changing check commands, and disabling notifications for all of Nagios. No screen sends these commands. Grant it only to administrators of the monitoring server. |

These realms also apply:

- The **Import** screen needs the **Devices** realm in addition to **NPC**.
- Creating a performance data input method needs the **Data Input Methods**
  realm.
- Changing the graph that is mapped to a host or service needs the
  **Devices** realm, and the graph must be one the user may view.

The author of a comment, acknowledgement, or downtime is always the Cacti user
who sends it.

## First use

1. Grant yourself the **NPC** realm and enable the plugin.
2. Select **Console > Configuration > Settings**, then the **NPC** tab.
3. Set **Data Source** and the Livestatus address, or leave NDOUtils and
   check that `ndo2db` fills the `npc_` tables. Save.
4. Select the **NPC** tab in the Cacti header. The **Dashboard** shows host
   and service counts and the problem lists.

If the **Dashboard** is empty, the plugin reads no data. See
[Troubleshooting](#troubleshooting).

<a id="using-npc"></a>
<a id="background-processing"></a>
## Daily tasks

The screens are tabs on the NPC page:

- **Dashboard**: the host and service status counts and the host and service
  problems.
- **Hosts**: the hosts with address, state, output, and last check, and a state
  filter (**Any**, **Up**, **Down**, **Unreachable**, **Problems**).
- **Services**: the services by host, with a state filter (**Any**, **Ok**,
  **Warning**, **Critical**, **Unknown**, **Problems**).
- **Comments**: host and service comments.
- **Downtime**: host and service downtime.
- **Event Log**: the Nagios log entries.
- **Process Info**: Nagios process properties.
- **Import**: Nagios hosts that no Cacti device maps to. It appears for users
  who may add devices.

Unchecked hosts and services show as pending. The **Hosts** and **Services**
lists show up to 1000 rows. The other lists show 25 rows and have no paging.

![NPC Dashboard with synthetic summaries and problems][dashboard-image]

### Send a command

Commands need **Remote Commands** on, the **NPC Global Commands** realm, and,
for NDOUtils, a **Nagios Command File Path**.

1. Open **Hosts** or **Services**.
2. Select the host or service name to read its details.
3. Select the gear icon in the **Actions** column.
4. Choose **Acknowledge Problem**, **Add Comment**, **Schedule Downtime**,
   **Schedule Check**, **Enable Notifications**, or **Disable
   Notifications**.
5. Fill in the fields, then select **Submit**.

A message shows the result, or the reason the plugin refused the command. On
the **Comments** screen, the cross at the end of a host comment deletes it
after you confirm.

### Import Nagios hosts

1. Select **Import**.
2. Check the hosts to import and choose the **Device Template** for new
   devices. The default is the **Template** setting under **General Defaults**
   on the **Device Defaults** tab of **Console > Configuration > Settings**.
   Select **Continue**.
3. Read the plan. A new device is added, a host is mapped to the existing
   device with the same address, or the host is left out because its address
   matches more than one device.
4. Select **Continue** to import.

New devices take the host name as description, the Nagios address as
hostname, and the SNMP and availability defaults of Cacti. A message shows
the result for each host.

### Map a Cacti device to a Nagios host

On **Console > Management > Devices**, set **Nagios Host Mapping** on the
device to link it to a Nagios host. The host and service lists then link to
the graph that is mapped to them.

## Settings

Settings are on the **NPC** tab of **Console > Configuration > Settings**.

| Setting | Default | Effect |
| --- | --- | --- |
| **Data Source** | NDOUtils tables (legacy) | Where NPC reads Nagios status: **NDOUtils tables (legacy)** or **Livestatus**. |
| **Livestatus Address** | empty | The Livestatus Unix socket, as an absolute path such as `/var/cache/naemon/live`, or `host:port` of a TCP listener such as `192.0.2.10:6557`. |
| **Livestatus Timeout** | 10 | Seconds (1 to 60) to connect and to receive one answer. NPC refuses answers larger than 16 MB. |
| **Remote Commands** | Off | Allows the plugin to send commands. This applies to the whole system. |
| **Nagios Command File Path** | empty | NDOUtils only. The path of the Nagios command file, for example `/usr/local/nagios/var/rw/nagios.cmd`. The web server user must be able to read and write it. With Livestatus, commands use the socket. |
| **Date Format**, **Time Format** | Y-m-d, H:i | The date and time format of the **Process Info** screen. |
| **Portlet Refresh Rate** | 60 | Seconds between refreshes of **Hosts**, **Services**, and **Event Log**. Use 30 or more. |
| **Host/Service Config Type** | 1 | Selects host and service rows with this `config_type`, 0 or 1. If you see groups but no hosts or services, try the other value. |
| **Logging Level** | None | The detail written to the Cacti log with the component `NPC`: **None**, **ERROR**, **WARN**, **INFO**, or **DEBUG**. **DEBUG** fills the log quickly. |

<a id="command-line-tools"></a>
## Command-line scripts

`perfdata.php` and `cli.php` print Nagios performance data in the form that a
Cacti script data input method reads. Run them with `php`. Write each value as
`--option=value`. Both need the NDOUtils tables.

```shell
php /var/www/html/cacti/plugins/npc/perfdata.php --type=service --id=42
```

Select an object with `--type=host|service` and `--id=ID`, or by name with
`--host=NAME` and `--service=DESCRIPTION`. `--list-hosts`,
`--list-hostgroups`, and `--list-services` print the objects with their IDs.
The script prints the numeric values of the newest stored check as
`label:value` pairs and leaves out unknown values. `cli.php` also accepts
`--perf-history` with `--begin=DATE` and `--end=DATE`, which prints the checks
in that range. The usage text names `--datasource`, which the code does not
read.

## Upgrade notes

- When the version in `INFO` differs from the stored version, the next page
  load of a signed-in user runs the schema upgrade and registers new realms. It
  also resets the stored per-user NPC settings.
- Upgrading to 4.0 adds the **NPC Program Commands** realm and grants it only
  to the admin user. Grant it to anyone else who must send commands that the
  command dialog does not offer.
- Uninstalling drops all `npc_` tables, including the collected Nagios data,
  drops the column that NPC added to the `host` table, and removes the NPC
  realms and all settings whose names start with `npc_`. Back up the database
  first if you need the data.

## Troubleshooting

| Symptom | Cause and action |
| --- | --- |
| The NPC screens are empty. | NPC reads no data. For NDOUtils, check `ndomod.cfg`, `ndo2db.cfg`, and the database account. For Livestatus, check the address, the socket permissions, and the Cacti log. |
| Groups appear but hosts and services do not. | Change **Host/Service Config Type** to the other value. |
| `You do not have permission to execute this command.` | The user lacks **NPC Global Commands**, or **NPC Program Commands** for a program command. |
| `Remote Commands must be enabled under console->Settings->NPC` | Turn on **Remote Commands**. |
| The command file check fails, or a command or Livestatus call fails with a generic message. | The web server user must read and write the Nagios command file, and it must be reachable from the Cacti system. The plugin hides the detail from the browser. Set **Logging Level** and read the Cacti log. |
| The **Import** tab is missing. | The user lacks the **Devices** realm. |

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin README](https://github.com/Cacti/plugin_npc/blob/develop/README.md)

[dashboard-image]: images/plugin-npc-dashboard.png

---

Copyright (c) 2004-2026 The Cacti Group
