# Slowlog

The Slowlog plugin (`slowlog`) imports a MySQL or MariaDB slow query log into
the Cacti database and lets you explore it. You can see which statements are
slow, which kinds of statement and which tables they touch, and how query time
and row counts are distributed. Use it if you tune the Cacti database or
another MySQL or MariaDB server.

This page describes plugin version 3.0.1, the latest release. It requires
Cacti 1.2.29 or later and PHP 8.2 or later.

## Requirements

- Cacti 1.2.29 or later, and PHP 8.2 or later.
- No other plugins.
- A MySQL or MariaDB Cacti database. On MariaDB, the three large per-query
  tables use the Aria engine. On MySQL, they use InnoDB.
- The PHP binary set in Cacti (`path_php_binary`, under **Console >
  Configuration > Settings > Paths**). A browser upload is queued and imported
  by a background `php` process started with that binary.
- The main Cacti server only. The plugin does not support remote Data
  Collectors.
- A MariaDB log, or a MySQL 5.7 or 8.0 log. The time of each entry comes from
  its `SET timestamp=` line, so keep the PHP and database time zones the same.

<a id="installation"></a>
<a id="settings"></a>
## Install

1. Download the release into the plugins folder under the directory name
   `slowlog`, not `plugin_slowlog`. Replace `<cacti-root>` with your Cacti
   directory:

   ```bash
   cd <cacti-root>/plugins
   sudo git clone --branch v3.0.1 --depth 1 \
     https://github.com/Cacti/plugin_slowlog.git slowlog
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. Do not make them writable by the
   web server.

2. Open **Console > Configuration > Plugins**, then install and enable
   **Slowlog**. See [Plugin Management](Plugins.md).
3. Grant the realms under [Permissions](#permissions).

Installation registers the two realms, adds a **SlowLog** tab, and creates
these tables. It also loads the SQL reserved word list from
`docs/keywords.txt`.

| Table | Holds |
| --- | --- |
| `plugin_slowlog` | One row per imported log, with its status. |
| `plugin_slowlog_details` | One row per slow query. |
| `plugin_slowlog_details_methods` | The statement kinds found in each query. |
| `plugin_slowlog_details_tables` | The tables found in each query. |
| `plugin_slowlog_methods` | The statement kind dictionary. |
| `plugin_slowlog_table_names` | Every table name seen, and whether it is a Cacti table. |
| `plugin_slowlog_reserved_words` | SQL reserved words used to detect tables. |
| `plugin_slowlog_stats` | Cached totals and distributions for the charts. |

The plugin has no settings of its own.

## Upgrade

1. Back up the Cacti database and the `plugins/slowlog` directory.
2. Replace the files with the new release, keeping the directory name
   `slowlog` and file permissions that the web server and poller can read.
3. Open **Console > Configuration > Plugins** or the **SlowLog** tab. The
   plugin updates its tables, records the new version, and removes files that
   the new release no longer ships.

When you upgrade from a release older than 3.0 (the published earlier release
is 2.1), the plugin grants the management realm once to every user and group
that holds the viewing realm, so nobody loses import and delete access. Narrow
those grants afterward if you want. If the table update fails, the plugin
keeps the old version recorded and tries again.

Do not uninstall the plugin as an upgrade step. Uninstalling deletes every
imported log.

## Permissions

| Realm | Allows |
| --- | --- |
| **Plugin -> MySQL Slow Log Viewer** | Opens the **SlowLog** tab: the list, charts, details, and query pages. |
| **Plugin -> MySQL Slow Log Management** | Importing, uploading, and deleting logs, in addition to the viewer realm. |

A user with only the viewer realm sees no **Import** link, no check boxes, and
no actions menu, and an import or delete request is refused with `ERROR: You do
not have permission to import or delete Slowlog files.`

Slow logs contain the text of your queries, which can include data values.
Grant the viewer realm only to people who may read them.

<a id="using-slowlog"></a>
## Use Slowlog

The **SlowLog** tab opens the list of imported logs, titled **MariaDB/MySQL
SlowLog File Filters**. The plugin has these pages:

- **Summary**: the imported logs, with a **Search** box. The columns are
  **Description**, **Import Status**, **Status String**, **ID**, **Imported**,
  **Lines**, **Duration**, **Start Date**, and **End Date**.
- **By Method**: charts grouped by kind of statement.
- **By Table**: charts grouped by table.
- **Details**: every query of a log, with sorting, paging, and filters.
- A query page with the original query text and its timings.

The screenshot shows **By Method** for an uploaded log: the chart filters, then
bar charts of the number of queries and of query seconds for each statement
kind.

![By Method charts for a slow log](images/plugin-slowlog-methods.png)

Each chart page has the filters **Select Method** (or **Select Table**),
**Top**, and **Include Max**. The top of each box-whisker box is the 95th
percentile unless **Include Max** is on. Percentiles can be estimated from
bounded samples. Counts, totals, minima, and maxima use all entries.

The **Details** page filters by **LogFile**, **Method**, **Tables**, **User**,
**Host**, a date range (**From** and **To**), and search text. It shows up to
1000 rows per page.

### Import a log from the browser

You need the management realm.

1. Open the **SlowLog** tab and select the import link in the title bar of the
   filter box. The page is **Import MariaDB/MySQL Slowlog**.
2. Choose the log file and enter a **LogFile Description**.
3. Choose **Max Query Length**: **All**, or the first 1024, 2048, 4096, 8192,
   or 16384 bytes of each query. The form labels them "Chars", but the
   cut is made in bytes and never splits a multibyte character.
4. Choose **Cacti Table Detection**:
   - **Detect all tables (no 'OTHER TABLES' grouping)** is the default.
   - **Use this Cacti Database; group other tables as 'OTHER TABLES'**
     compares tables with the Cacti database.
   - **Detect all tables; group tables not in the list below as 'OTHER
     TABLES'** uses the **Tables of Interest** list, separated by white space.
     This mode requires the list.
5. Submit the form. The message says that the log is queued for background
   import.

The form shows the **Max Upload Filesize**, **Max Post Size**, **Max Execution
Time**, and **Memory Limit** that apply. If your log is larger than the upload
or post limit, import it from the command line instead. Cacti stages the
upload in the system temporary directory with a random name that only the web
server user can read, and removes it after the import.

The list shows **Pre-Processing**, **Post-Processing**, **Complete**, or **Bad
File Format** for each log. A failed import is marked as failed with a status
text, such as a row insert error or a read error.

### Delete a log

You need the management realm.

1. On the log list, select one or more logs.
2. Choose the **Delete** action and select **Go**.
3. Confirm with **Yes**. **No** returns without deleting.

Deleting removes the log and all of its imported queries.

<a id="background-processing"></a>
<a id="command-line-tools"></a>
## Import from the command line

Run `import_log.php` from the Cacti directory as the poller user. It also
reprocesses logs that are already imported.

```bash
php plugins/slowlog/import_log.php --logfile=/var/log/mysql/slow.log \
  --description="db1 May"
```

| Option | What it does |
| --- | --- |
| `--logfile=S` | Imports the file as a new log. |
| `--description=S` | Sets the description. The default is `Imported using import_log.php`. |
| `--length=N` | Keeps the first N bytes of each query, without splitting a multibyte character. `-1` keeps all and is the default. |
| `--table-mode=cacti\|reference\|all` | Chooses how to tell Cacti tables from other tables. `all` is the default. |
| `--usecacti` | Same as `--table-mode=cacti`. |
| `--table-names="t1 t2"` | The reference table list. It is required with `--table-mode=reference`. |
| `--logid=N` | With `--logfile`, reuses an existing parent record. Alone, finishes processing that log. |
| `--reprocess=N\|all` | Redoes the method, table, and timeout classification for one log or all logs. It does not need the original file. |
| `--delete-after` | Deletes the source file after a successful import. |
| `--version`, `--help` | Shows the version or the usage. |

The `--help` text describes `--usecacti` with the wording of `--logid`. This
is a mistake in the script. The importer reads input in steps and writes
records in batches of 1000. Because `plugin_slowlog_details` grows with every
query, delete logs you no longer need.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| **Bad File Format** | The file is not a MariaDB or MySQL slow log. | Check the file and the server version. |
| An import never starts. | The background process could not start. | Check that `path_php_binary` names a working PHP binary. |
| A large upload fails. | The file exceeds the upload or post limit. | Compare the limits on the import form, or use `import_log.php`. |
| `ERROR: You do not have permission to import or delete Slowlog files.` | The user lacks the management realm. | Grant **Plugin -> MySQL Slow Log Management**. |
| `ERROR: 'Detect all tables; group ... as OTHER TABLES' requires a list of Tables of Interest.` | The reference mode has no list. | Enter the list. |
| Entry times are shifted. | The PHP and database time zones differ. | Make them the same. |

## Uninstall

Disable the plugin to keep its data. Uninstalling drops all the tables above,
together with every imported log. Export what you need first. Then delete the
`plugins/slowlog` directory.

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin repository](https://github.com/Cacti/plugin_slowlog) and its
  [README](https://github.com/Cacti/plugin_slowlog/blob/main/README.md)

---

Copyright (c) 2004-2026 The Cacti Group
