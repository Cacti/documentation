# Graph Export

The Graph Export plugin (`gexport`) exports Cacti graphs, graph trees, and
sites as static pages and image files. Each export definition has a schedule, a
destination, and a Cacti user whose permissions decide which graphs are
included. It replaces the Graph Export feature that was removed from Cacti
core, and it suits administrators who publish graphs to a web server outside
Cacti.

Use this page to install the plugin, create an export, and choose a transfer
method. It describes plugin version 3.0.2.

## Requirements

- Cacti 1.2.29 or later, as declared in `INFO`.
- No other plugins are required.
- The poller runs exports, so the **PHP Binary Path** setting in Cacti must
  point at a working PHP binary.

Requirements by export method:

| Export method | Requirement |
| --- | --- |
| Local | None beyond a directory that the poller user can write. |
| FTP | PHP FTP functions (`ftp_connect`). Sends the password and the files in clear text. |
| FTPS (FTP over TLS) | PHP `ftp_ssl_connect()`, which needs PHP built with OpenSSL. The method is not SSH SFTP. |
| FTP NC | The `ncftpput` program. Not available on Windows. |
| RSYNC | The `rsync` program, reachable from the poller's path. |
| SCP | The `scp` program, reachable from the poller's path. |

## Installation

1. Place the plugin in the `plugins` folder of Cacti, in a directory named
   `gexport`. Replace the path if
   Cacti is elsewhere:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --branch v3.0.2 --depth 1 \
     https://github.com/Cacti/plugin_gexport.git gexport
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. The web server does not need
   to write to them.

2. Install and enable **Graph Export** in **Console > Configuration >
   Plugins**. Installing creates the `graph_exports` and `graph_exports_tasks`
   tables.
3. Assign the realm in [Permissions](#permissions) to administrators only.
4. On Cacti releases before 1.2.31, **Cancel** buttons on forms need a
   JavaScript function in `include/layout.js`. The plugin README has it.

To verify the installation, create an export as described in [Use Graph
Export](#using-graph-export), select **Export Now**, and check that **Status**
returns to **Idle** and **Graphs** shows a number.

## Upgrading

Replace the plugin files and keep your export definitions. The plugin updates
its tables when the version in `INFO` differs from the stored version. Check
each remote export after an upgrade, because 3.0 and 3.0.1 tightened what is
accepted (see [Settings](#settings)). The plugin checks each definition before
it runs. A definition that it refuses shows its problem as the last error, and
the other exports still run.

Before 3.0, an export labelled SFTP connected with plain FTP. From 3.0 it
connects with FTPS (FTP over TLS), so a plain FTP server now fails. Reconfigure
such an export for a server that offers FTPS, or switch to SCP or RSYNC.

## Permissions

| Realm | Pages |
| --- | --- |
| **Export Cacti Graphs Settings** | `gexport.php` |

**Treat this realm as administrator access.** A user who has it can export the
graphs of any Cacti user, write the export into any directory that the poller
user can write to, empty that directory with **Clear Directory**, and send the
export to any remote host. Grant it only to Cacti administrators.

Assign the realm to users or groups in **Console > Configuration > Users** or
**User Groups**. When the Cacti version provides role augmentation, the realm is
also added to the **General Administration** role.

## Settings

The plugin adds no page to **Console > Configuration > Settings**. All
configuration is stored per export definition and is edited on the export's
edit form, reached from **Console > Utilities > Graph Exports**. The form has
the sections below.

### General

| Setting | Default | Purpose |
| --- | --- | --- |
| **Export Name** | New Graph Export | The name of the export definition. |
| **Enabled** | on | Whether the definition runs. |
| **Export Method** | disabled | Local, FTP, **FTPS (FTP over TLS)**, FTP NC, SCP, or RSYNC. |
| **Export Command Arguments** | -zav | Arguments for RSYNC and SCP. Only the offered values are accepted: `rsync -zav`, `rsync -avpro`, `rsync -avpro --delete-excluded`, or `scp -rp`. Any other saved value is refused. The `--delete-excluded` choice can delete files on the destination. |
| **Theme** | modern | The Cacti theme used to skin the exported pages. |
| **Presentation Method** | disabled | **Site** keeps all graphs in one page. **Tree** keeps the graph tree structure in the static pages. |

### Export Timing

| Setting | Default | Purpose |
| --- | --- | --- |
| **Timing Method** | Hourly | **Periodic**, **Hourly**, or **Daily**. |
| **Periodic Export Cycle** | none | Run every 1 to 12 polling cycles. |
| **Hourly at specified minutes** | 00 | Minute of the hour for hourly exports. The value is rounded to the poller's run time. |
| **Daily at specified time** | 00:00 | Time of day for daily exports, in `HH:MM`. |
| **Use x Threads** | 0 | Number of background threads. 0 runs the export in the poller process. |

### Graph Selection & Settings

| Setting | Default | Purpose |
| --- | --- | --- |
| **Effective User** | 0 (N/A) | The Cacti user whose permissions limit which graphs and trees are exported. N/A applies no permission checks. |
| **Tree** | 0 (All Trees) | The trees to export. |
| **Expand Devices/Sites** | off | When on, each device gets a subfolder with its graph templates or data query items. |
| **Site** | 0 (All Sites) | The sites to export. |
| **Graph Thumbnail Width** | 300 | Thumbnail width in pixels. |
| **Graph Thumbnail Height** | 100 | Thumbnail height in pixels. |
| **Default View Thumbnails** | unset | Show thumbnails by default in the exported view. |
| **Default Graph Columns** | 2 | Columns used to display graphs. |
| **Graphs Per Page** | 20 | Graphs per page in the exported view. |
| **Maximum Graphs to Export** | 2000 | After this number an error is generated but exporting continues. 0 means no limit. |

### Export Location Information

| Setting | Default | Purpose |
| --- | --- | --- |
| **Export Thumbnails** | unset | Export thumbnail mode. |
| **Clear Directory** | unset | **Deletes the files in the checked export directory** before the export populates it. Point it only at a directory that holds nothing else. |
| **Export Directory** | none | The directory, local or remote, that receives the exported data. The plugin refuses directories inside Cacti or system directories, parents of them, shared top-level directories such as `/home` and `/tmp`, whole drives, and the home directory of the user that runs the export. It checks the resolved path before it writes anything. |
| **Local Scratch Directory** | the system temporary directory | Where output is staged before transfer by a remote method. Its contents are deleted after the transfer. |

### Remote Options

| Setting | Default | Purpose |
| --- | --- | --- |
| **Sanitize remote directory** | unset | **Deletes files in the remote directory.** With FTP and FTPS, the export deletes everything in the directory before it uploads. With RSYNC, it adds `--delete-delay --prune-empty-dirs` and deletes files that the export does not contain. Point it only at a directory that holds nothing else. |
| **Remote Host** | none | Host that receives the export. The plugin refuses a **Remote Host**, **User**, **Export Directory**, or **Local Scratch Directory** that starts with `-` or contains control characters. |
| **Remote Port** | none | Port for a non-standard setup. Empty uses the default. |
| **Use passive mode** | unset | Connect to the FTP server in passive mode. |
| **User** | none | Account on the remote server. |
| **Password** | none | Password for the remote account. The edit form does not show the stored password. Leave the field blank to keep it. For NcFTP, the plugin passes the password in a private login file, not on the command line. |
| **Private Key Path** | none | Private key for SCP and RSYNC, when required. |

**Choose the transfer method with care.**

- **FTP** sends credentials and files in clear text.
- **FTPS (FTP over TLS)** encrypts the connection, but PHP's FTP extension does
  not verify the certificate or the host name of the server. It protects
  against passive eavesdropping only. Where an attacker on the network path is
  a concern, use SCP or RSYNC with a known host key.
- Do not store credentials anywhere except these fields. Use a dedicated
  account on the remote host that can write only to the export directory.

## Using Graph Export

Open **Console > Utilities > Graph Exports**. The list is titled **Graph Export
Definitions** and has a search box, a rows selector, and a refresh selector.

The following example uses synthetic data.

![Graph Export Definitions list with three synthetic exports][gexport-img]

The columns are **Export Name**, **ID**, **Schedule**, **Next Start**,
**Enabled**, **Status** (Idle, Running, or Error), **Exporting (Sites/Trees)**,
**Effective User**, **Last Runtime**, **Graphs** (exported on the last run),
**Last Started**, and **Last Errored**.

To create an export:

1. Open **Console > Utilities > Graph Exports** and select the **+** button.
2. Enter an **Export Name** and choose an **Export Method**.
3. Choose the timing under **Export Timing**.
4. Under **Graph Selection & Settings**, choose an **Effective User** and the
   **Tree** or **Site** entries to export.
5. Set the **Export Directory** and, for remote methods, the **Remote
   Options**.
6. Select **Save**.

To act on several definitions, select them and choose an action: **Delete**,
**Enable**, **Disable**, or **Export Now**.

## Background Processing

The plugin registers a `poller_bottom` hook. At the end of each polling cycle,
on the main poller (poller ID 1) only, it checks for enabled definitions and, if
there are any, starts `poller_export.php` in the background with the PHP binary
from the **PHP Binary Path** setting.

For each enabled definition, the script compares the stored next start time with
the current time and runs the export when it is due. It then records the next
start time. A definition whose previous run is still alive is not started again.
Results are written to the Cacti log with the `EXPORT` tag, including a
`MASTER STATS` line with the time, the number of definitions checked, and the
number started.

When **Use x Threads** is greater than 0, the export spawns background tasks
that are tracked in the `graph_exports_tasks` table. An export refuses to run
when its export path is inside a Cacti system directory, the Cacti web root, a
parent of the web root, or a protected system path.

## Command-Line Tools

Run `poller_export.php` from the Cacti directory as the poller user:

```console
php plugins/gexport/poller_export.php [--id=N] [--force] [--debug]
```

| Option | Effect |
| --- | --- |
| `--id=N` | Export only the definition with this ID. |
| `-f`, `--force` | Run the export now, regardless of its schedule. |
| `-d`, `--debug` | Display verbose output during execution. |
| `-V`, `-v`, `--version` | Print the version. |
| `-H`, `-h`, `--help` | Print usage. |

The `--thread` option is used internally when the poller starts a background
task. Do not pass it by hand.

## Troubleshooting

- **Nothing exports:** exports run only from the main poller. Check that the
  definition is **Enabled** and that **Next Start** is set. Use **Export Now**
  or `--force` to run it immediately.
- **Status shows Error:** read the Cacti log and filter for `EXPORT`. The export
  functions write each step there.
- **Export path refused:** the export stops with a message that the path is
  within a Cacti system path, a system path, the Cacti web root, or a parent of
  the web root. Choose a different **Export Directory**.
- **A definition is refused before it runs:** the last error names the field.
  Use only the offered **Export Command Arguments**, and do not start a host,
  user, or directory with `-`.
- **Secure FTP Function does not exist:** FTPS needs PHP `ftp_ssl_connect()`.
  Install an OpenSSL-enabled PHP FTP extension.
- **ncftpput only available in unix environment:** FTP NC cannot run on
  Windows.
- **Previous run ended in an unclean state, or is still running:** the export
  logs a warning and does not start a second run while the earlier process is
  alive.
- **Graph limit reached:** when **Maximum Graphs to Export** is reached an
  error is logged and the export continues.

## Uninstall

Select **Uninstall** in **Console > Configuration > Plugins**. The plugin drops
the `graph_exports` and `graph_exports_tasks` tables, which deletes every
export definition. It does not delete files that exports already wrote to local
or remote directories. Remove them yourself.

## More Information

- [Plugin repository](https://github.com/Cacti/plugin_gexport)
- [Plugin README][readme]
- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)

[gexport-img]: images/plugin-gexport-exports.png
[readme]: https://github.com/Cacti/plugin_gexport/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
