# Syslog

The Syslog plugin (`syslog`) stores log messages from your network devices and
servers inside Cacti. You search the messages in the Cacti interface, and alert,
removal, and report rules act on them. Alert rules send email, run commands, or
open tickets. Removal rules delete messages or move them to an archive table.
The plugin can also store SNMP traps that SNMPTT forwards as messages.

Use this page to install the plugin, send messages to it with rsyslog, set
retention, and write your first alert rule. It describes plugin version 5.1.

## Requirements

- Cacti 1.2.23 or later, and PHP 8.0 or later. Cacti's own PHP and database
  requirements also apply.
- MySQL or MariaDB. Only InnoDB and, on MariaDB, Aria are supported for the
  message tables. Any Remote Data Collector option requires InnoDB.
- A valid **PHP Binary Path** under **Console > Configuration > Settings >
  Paths**. The poller starts `syslog_process.php` with it.
- An rsyslog or syslog-ng service that writes into the `syslog_incoming`
  table. See [Send Messages to Syslog](#send-messages-to-syslog).
- Optional: the PHP `pcntl` and POSIX extensions. Without them, or on Windows,
  **Maximum Syslog Processing Processes** above 1 has no effect and processing
  runs in one process.
- Optional: Thold, for notification lists. Alarm Manager, to forward alarms.

## Before You Install

**Plan the database size before you enable the plugin.** The `syslog` table
grows with every message that your devices send, and busy networks send
millions of messages a day. For a large network, use a separate Syslog
database, as described in the installation steps, so that this growth does not
fill the Cacti database. The default **Syslog Retention** keeps 30 days of
messages and deletes older ones. See [Retention and Data
Loss](#retention-and-data-loss).

## Installation

1. Place the plugin in the `plugins` folder of Cacti, in a directory named
   `syslog`. Replace the path if
   Cacti is elsewhere:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --branch v5.1 --depth 1 \
     https://github.com/Cacti/plugin_syslog.git syslog
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. The web server does not need
   to write to them.

2. Copy `config.php.dist` to `config.php` in the plugin directory, and set the
   database values before you install. A collector with its own Syslog database
   uses `config_local.php.dist` as the template for `config_local.php`. If both
   files exist, `config_local.php` takes precedence.
3. Decide where messages are stored:
   - To use the Cacti database, leave `$use_cacti_db = true;`.
   - To use a separate database, create it and an account for it. Set
     `$use_cacti_db = false;` and the `$syslogdb_*` values below it. The
     shipped defaults are database `syslog` and user `cactiuser` on
     `localhost`. The Syslog account needs the privileges to create, change,
     and write tables. The Cacti database account also needs read access:

     ```sql
     GRANT SELECT ON syslog.* TO 'cactiuser'@'localhost';
     ```

     Replace `cactiuser` with the account in the Cacti `config.php`.
4. Open **Console > Configuration > Plugins**, then install and enable
   **Syslog**. The tables are created in the database that
   `$syslogdb_default` names.
5. Complete the setup advisor and choose the storage and retention settings.
   The advisor on MariaDB offers the Aria storage engine and the **Timestamp
   Precision** setting. MySQL offers neither. New installations always use
   partitioned tables.

   ![Syslog Install Advisor](images/syslog_install_advisor.png)

6. Assign the realms in [Permissions](#permissions) to your users.
7. [Send messages to Syslog](#send-messages-to-syslog), then check that
   messages appear on the **Syslog** tab within a few polling cycles.

For a command-line installation, run this from the Cacti directory. The
`--allperms` option grants every Syslog realm to the administrative accounts:

```sh
php cli/plugin_manage.php --plugin=syslog --install --enable --allperms
```

## Upgrading

Replacing the plugin files does not upgrade the plugin. Until you start the
upgrade, Plugin Management shows the old version, and pages that the new
version adds return **Permission Denied**.

1. Back up the Cacti database, any separate Syslog database, and the plugin
   configuration file (`config.php` or `config_local.php`).
2. Replace the plugin files and keep your configuration file.
3. Start the upgrade with one of these methods:
   - From the Cacti directory, as the poller user, run:

     ```sh
     php plugins/syslog/cli/syslog_schema.php --upgrade
     ```

     The output ends with `Syslog schema upgrade completed`. Run it as a
     user that can write to the Cacti log. If the log is not writable, the
     command can exit with status 0 before it upgrades anything.
   - Or open **Console > Configuration > Plugins**, disable Syslog, and enable
     it again. The **Syslog Upgrade Advisor** opens. Confirm the upgrade
     there. When the `syslog` or `syslog_removed` table holds more than 10,000
     records, the advisor runs the upgrade in the background. Select
     **Refresh** when it ends.
4. Open **Console > Configuration > Plugins**. The upgrade is complete when
   the new version shows. Do not use `--audit` to check this: it only checks
   that tables and indexes exist, so an installation that you did not
   upgrade can pass it.

While the plugin is disabled, new messages wait in `syslog_incoming` and are
processed when you enable it again. **Do not uninstall the plugin as an upgrade
step.** The uninstall choices can delete messages, rules, and devices.

Existing traditional (non-partitioned) tables keep working but are not
converted automatically. Read the plugin README before you convert tables, or
use `--repair`. Changing the timestamp precision is a separate maintenance
task. See [Rebuild the Message Tables](#rebuild-the-message-tables).

Plugin version 4 changed the Individual alert method. If you upgrade from an
earlier release and want one alert for each device, move those rules from the
**System** to the **Device** reporting level. A **System** level rule runs one
command for all matching messages.

<a id="note-retention-settings-can-be-changed-after-install-but-db-architecture-will-require-a-reinstall-of-the-plugin"></a>
<a id="cacti-configuration-for-rsyslog"></a>

## Send Messages to Syslog

Cacti does not receive messages itself. rsyslog or syslog-ng receives them from
your devices and writes each message into the `syslog_incoming` table. The
plugin then moves them to the `syslog` table.

### Configure rsyslog

1. Install the MySQL output module for rsyslog from your distribution.
2. Create `/etc/rsyslog.d/cacti.conf` with the content below. Replace
   `my_database`, `my_user`, and `my_password` with the database and account
   from your configuration:

   ```console
   $ModLoad imudp
   $UDPServerRun 514
   $ModLoad ommysql

   $template cacti_syslog,"INSERT INTO syslog_incoming(facility_id, priority_id, program, logtime, host, message) values (%syslogfacility%, %syslogpriority%, '%programname%', '%timegenerated:::date-mysql%', '%HOSTNAME%', TRIM('%msg%'))", SQL

   *.* >localhost,my_database,my_user,my_password;cacti_syslog
   ```

3. Protect the file, because it contains database credentials. Allow only
   `root` to read it:

   ```sh
   sudo chmod 600 /etc/rsyslog.d/cacti.conf
   ```

4. Check the configuration, then restart rsyslog:

   ```sh
   rsyslogd -N1
   systemctl restart rsyslog
   ```

The example uses the legacy rsyslog configuration syntax. Do not mix it with a
modern `ommysql` action: the default template of that action does not write to
`syslog_incoming`. Use the numeric facility and priority values as shown. Do
not load a listener or module twice if another file already loads it. For
queues and current module options, see the [rsyslog ommysql
documentation][rsyslog-mysql]. syslog-ng also works. For sub-second
timestamps, follow the plugin README.

Senders that have only an IPv6 address are supported. With **Enable Hostname
Resolution** on, the plugin accepts an IPv4 or IPv6 address as it is and
stores an IPv6 address in compressed lower-case form.

To forward messages from a network device, use its own documentation. For a
Cisco switch, a basic configuration looks like this. Replace the address with
that of your log collector:

```console
SW-3750#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
SW-3750(config)#logging host 192.0.2.10
SW-3750(config)#logging facility local7
SW-3750(config)#logging rate-limit 100
```

### Database SQL Mode

Do not copy the old `NO_AUTO_CREATE_USER` SQL mode into a current MySQL
configuration: [MySQL removed it in 8.0][m]. To diagnose a schema error,
inspect the actual modes:

```sql
SELECT @@GLOBAL.sql_mode, @@SESSION.sql_mode;
```

Do not change the SQL modes for every application on the server. Follow the
migration guidance for your database and plugin release.

### SNMP Traps

SNMPTT translates traps that snmptrapd receives into messages that Syslog can
store. Paths and service options depend on your distribution's packages.

1. Install the `snmptt` and `snmptrapd` packages.
2. Configure snmptrapd to print numeric OIDs with `-On`. For a package that
   reads `/etc/sysconfig/snmptrapd`, the option is:

   ```console
   OPTIONS="-On"
   ```

3. Configure trap authentication, and forward accepted traps to SNMPTT.
   Replace the community placeholder and restrict access to the senders you
   expect. This example uses a community-based sender. For SNMPv3 senders, use
   the matching authentication configuration:

   ```console
   authCommunity log,execute REPLACE_WITH_COMMUNITY
   traphandle default /usr/sbin/snmptthandler
   ```

4. Set daemon mode in `snmptt.ini`:

   ```ini
   mode = daemon
   ```

5. Configure `contrib/snmptt-syslog-connector.py` from the plugin directory so
   that the message keeps the address of the originating device. Use the
   instructions for your SNMPTT package.
6. Enable and restart the services, then send a test trap and check the
   device and message in Syslog:

   ```console
   systemctl enable snmptrapd snmptt
   systemctl restart snmptrapd snmptt
   ```

## Permissions

Assign these realms under **Console > Configuration > Users** or **User
Groups**, on the **Realm Permissions** tab.

| Realm | Pages covered |
| --- | --- |
| **Syslog User** | `syslog.php` (the **Syslog** tab) |
| **Rule Viewer** | `syslog_alerts.php`, `syslog_removal.php`, `syslog_reports.php` |
| **Rule Administrator** | `syslog_rule_administrator.php`, `syslog_device_rules.php` |
| **Syslog Administration** | `syslog_saved_searches.php`, `syslog_dashboards.php`, `syslog_recommendations.php` |
| **Share Saved Templates** | `syslog_saved_searches_share.php` |
| **Share Dashboards** | `syslog_dashboards_share.php` |

## Settings

Open **Console > Configuration > Settings** and select the **Syslog** tab. The
table lists the settings that you usually decide on. The interface describes
the others next to each field: the alert maintenance windows, and the batch
size and recovery pacing for remote collectors.

| Section | Setting | Default | What it changes |
| --- | --- | --- | --- |
| General Settings | **Syslog Enabled** | on | Moves messages from the incoming table to the main table, and runs alerts and reports. While off, messages still collect in the incoming table. |
| General Settings | **Forward alarms to Alarm Manager** | off | Lets rules that use the Alarm Manager destination forward alarms. |
| General Settings | **Strip Domains** | empty | Comma-delimited domains to remove from device names. |
| General Settings | **Refresh Interval** | 300 | Seconds before the Syslog page refreshes. |
| General Settings | **Skip Total Row Count** | off | Skips the count of all matches on the **System Logs** and **Alert Logs** tabs, which is costly on large installations. The page then shows **Previous** and **Next** links. |
| General Settings | **Max Report Records** | 100 | Most messages shown in one alert report or email. |
| General Settings | **Maximum Syslog Processing Processes** | 1 worker process | Parallel worker processes. The workers write at the same time only when the database server's `innodb_autoinc_lock_mode` is 2, the MySQL 8 default. MariaDB defaults to 1, where the workers take turns. |
| General Settings | **Command for Opening Tickets** | empty | Command that runs for rules with **Open Ticket** set. It receives `--alert-name`, `--severity`, `--hostlist`, and `--message`. |
| Host Discovery Options | **Enable Hostname Resolution** | off | Resolves incoming host names through DNS, then through the Cacti device table. A name that neither resolves gets the prefix `unresolved-`. |
| Host Discovery Options | **Skip DNS Resolution for incoming hosts** | off | Never uses DNS lookups. |
| HTML Notification Settings | **Enable HTML Based Email** | on | Sends email as HTML instead of plain text. |
| HTML Notification Settings | **Format File to Use** | `default.format` | HTML and CSS wrapper for reports. |
| Data Retention and Partitioning | **Syslog Retention** | 1 Month (30 days) | How long messages are kept. Older messages are deleted. **Indefinite** keeps them. |
| Data Retention and Partitioning | **Partitioning Level** | Daily | Size of each partition. A change takes effect only after `cli/upgrade_partitioning.php` rebuilds the tables. |
| Data Retention and Partitioning | **Partition Pre-create Window** | 3 Days | Days of future partitions to keep. Hourly partitioning keeps at least 2. |
| Data Retention and Partitioning | **Partition Recovery Limit** | 3 Partitions per run | Missing partitions created on each poller run. |
| Data Retention and Partitioning | **Collector Staleness Threshold** | 300 seconds | Delay before pipeline health alerts warn. The effective delay is at least three poller intervals and 300 seconds. |
| Data Retention and Partitioning | **Collector Backlog Threshold** | 10000 Messages | Unprocessed messages that cause a warning on the status page. |
| Pipeline Health Alerts | **Pipeline Health Notification List** | None | Thold notification list for health email. |
| Pipeline Health Alerts | **Pipeline Health Email Recipients** | empty | Recipients for health email. With no list and no recipient, no email is sent. |
| Pipeline Health Alerts | **Pipeline Health Reminder Interval** | 1 hour | How often an ongoing problem is repeated. |
| Pipeline Health Alerts | **Syslog Alert Retention** | 1 Month (30 days) | How long alert logs are kept. Older entries are deleted. |
| Alert Suppression and Maintenance | **Default Alert Cooldown** | 0 | Minutes to suppress repeat notifications for a rule. A rule's own value overrides it. 0 turns it off. |
| Alert Suppression and Maintenance | **Default Duplicate Suppression** | 0 | Minutes to suppress a notification with the same matched messages. A rule's own value overrides it. 0 turns it off. |
| Remote Message Processing | **Enable Remote Data Collector Message Processing** | off | Remote collectors process messages in their own Syslog database. Syslog tables are created on them as soon as you turn this on. |
| Remote Message Processing | **Remote Data Collector Rules Sync** | off | Sends the alert, removal, device, and report rules of the main poller to the remote collectors. |
| Remote Message Processing | **Store Records on Remote Collector** | off | Keeps processed messages on the remote collector after they reach the Main Collector. When off, the collector keeps them only while the Main Collector is unavailable, and deletes them after confirmed delivery. |

**Maximum Syslog Processing Processes** lists its choices as 1, 2, 4, 6, 8, and
16.

### Retention and Data Loss

Syslog deletes data on a schedule. Check these settings before you rely on the
history:

- **Syslog Retention** deletes messages in `syslog` and `syslog_removed` that
  are older than the number of days. A partition that spans the cutoff stays
  whole, so some older messages can remain until the whole partition expires.
  **Indefinite** deletes nothing, and the tables then grow without limit.
- **Syslog Alert Retention** deletes older alert logs.
- Retention also deletes the rows of the host, program, and host-facility
  tables (`syslog_hosts`, `syslog_programs`, `syslog_host_facilities`) that
  were not updated within the retention period. A device that stops sending
  messages disappears from those lists.
- Hourly partitioning requires a finite retention.
- Saving the settings fails when the retention, the pre-create window, and the
  partitioning level need more partitions than the database server allows.
  The limit is 8,192 partitions on MySQL 5.7 or later and MariaDB 10.0.4 or
  later, and 1,024 on older servers. Hourly with 183 days of retention needs
  4,489 partitions. Hourly with one year needs 8,857 and is refused.
- Without **Store Records on Remote Collector**, a remote collector deletes its
  local copy of a message after the Main Collector confirms it.

The `syslog` table and the incoming table grow with message volume. Size the
disk for your retention and your busiest day.

## Use Syslog

Users with the **Syslog User** realm see a **Syslog** tab in the Cacti header.
The rule pages are in the **Syslog Settings** group of the Console menu:
**Alert Rules**, **Device Alert Rules**, **Removal Rules**, **Report Rules**,
**Saved Search Templates**, **Dashboards**, and **Recommendations**. The
**Purge Syslog Devices** button, which removes devices that no longer report,
is in the **Syslog Utilities** section of **Console > Utilities > System
Utilities**.

The **Syslog** page has these tabs:

- **System Logs**: stored messages, with a filter, saved searches, and export.
- **Alert Logs**: messages that triggered alert rules.
- **Breached Thresholds**: active threshold breaches. It shows only when
  enabled threshold rules exist.
- **Dashboard**: charts built from saved searches.
- **Syslog Status**: collector and pipeline health, backlog, and partition
  state.

![System Logs tab with messages][messages-image]

To search the messages of one device from a graph:

1. Open a graph from the **Graphs** tab.
2. Select the **Display Syslog in Range** icon beside the graph. It appears
   only when Syslog knows the device by its description or host name.
3. The **System Logs** tab opens, filtered to that device and the time range
   of the graph.

### Alert Rules

An alert rule matches messages and sends email, runs commands, or opens a
ticket. You can also call a script that posts to a chat or ticket service. The
command can use the variable substitution that the rule form describes.

1. Open **Console > Syslog Settings > Alert Rules** and add a rule.
2. Set **Name**, **Severity**, **Reporting Level**, **Reporting Method**,
   **Match Type**, and **Message Match String**. **Reporting Level** is
   **System** or **Device**. **Reporting Method** is **Individual** or
   **Threshold**. Prefer **Filter Builder** as **Match Type**. **SQL
   Expression** stays for older rules, and runs SQL that you write.
3. Under the email options, set a **Notification List** or **Emails to
   Notify**. Optionally set an **Alert command**, a **Recovery command**, or
   **Open Ticket**.
4. Set **Enabled** and save.

![Alert Rules](images/syslog-alert-messeges.png)

Threshold rules count matching messages in a rolling window. A complete quiet
period (**Recover After Quiet Period**, 5 minutes by default) clears the
breach and rearms the rule. The first alert is sent once for each breach. The
**Re-Alert Cycle** controls later notifications. To quiet a message that
repeats often, such as a disk warning every 15 minutes, set a re-alert cycle.

Use **Default Duplicate Suppression** and **Default Alert Cooldown** to limit
repeat notifications. A notification that a window suppresses is not sent.
After the upgrade to 5.1, an alert that is inside its duplicate window can
notify once more, because 5.1 keeps each device and message separate when it
detects duplicates.

Every rule form has a **Test rule** button. It shows the messages that the rule
matches and sends nothing.

### Removal Rules

**A removal rule discards messages.** Open **Console > Syslog Settings >
Removal Rules**, and set **String Match Type**, **Syslog Message Match
String**, and **Method of Removal**:

- **Deletion** removes matching messages. They are not stored and cannot be
  recovered.
- **Transferal** moves matching messages to the `syslog_removed` table, where
  they stay until **Syslog Retention** deletes them.

The **Reprocess** action in the list of removal rules applies the selected
rules to messages that are already stored. **On a Deletion rule, Reprocess
deletes the stored history that matches, and you cannot recover it.** On a
Transferal rule, it moves that history to `syslog_removed`. Use **Test rule**
first, and back up the database.

Removal rules run on incoming messages before alert rules. A message that a
removal rule deletes or moves is not checked by alert rules. Test a new rule
with **Test rule** before you enable it. Choose **Transferal** first if you are
not sure that you will never need the messages.

![Removal Rules](images/syslog-remove-messeges.png)

### Report Rules

Report rules under **Report Rules** send matching stored messages by email at a
chosen **Frequency** and **Send Time**. A report with no valid email address is
skipped with a warning. Reports go to their **Notification List** unless that
list is disabled in Thold.

## Remote Data Collectors

You can deploy Syslog on every Data Collector or only on some. Each collector
needs its own rsyslog configuration. A collector with an independent Syslog
database needs its own `config_local.php`.

- Multiple collectors behind a Syslog load balancer.

  ![Multiple collectors with a load balancer](images/syslog-multi-poller-lb.png)

- Devices that forward to multiple collectors without a load balancer.

  ![Collectors without a load balancer][no-lb-image]

- Devices assigned to a collector at their site.

  ![Devices assigned to one collector](images/syslog-device-per-poller.png)

To set up a collector:

1. Decide whether the collector uses its Cacti database or a separate Syslog
   database. For a separate database, create it and set the connection in
   `config_local.php` before you enable the remote options. Set
   `$use_cacti_db = false;` and the `$syslogdb_*` values.
2. Configure rsyslog on the collector with the [incoming-table
   template](#configure-rsyslog). Its output must write to the database that
   the Syslog plugin of this collector uses.
3. Under **Console > Configuration > Settings > Syslog**, set the Remote Data
   Collector options. They require InnoDB.
4. Check local ingestion, processing, and delivery from each collector before
   you send production traffic to it.

![Remote Syslog settings][remote-settings-image]

Remote collectors deliver messages to the Main Collector. By default, delivery
uses the Cacti connection of the Main Collector. If the Main Collector stores
Syslog in a different database, set `$syslog_replication_main_db_default` in
the remote collector's Syslog configuration file. For another database server
or credentials, also set the other `$syslog_replication_main_db_*` values
there. On the Main Collector, the delivery account needs `SELECT`, `INSERT`,
and `UPDATE` on `syslog_status`, `INSERT` on `syslog_logs`, and `SELECT` on
`syslog_alert`. The plugin README lists the details.

<a id="note-rules-will-be-replicated-within-one-polling-cycle--to-the-remote-pollers"></a>

With **Remote Data Collector Rules Sync** on, a rule change on the Main
Collector marks the remote collectors for a sync, and Cacti copies the rules at
its next poller run. Check the status page and the Cacti log to see that the
sync completed. Remote collectors with a **Disabled** sync interval are not
marked. Sync them from **Console > Data Collectors** after you change rules.
Collectors that work independently do not need rule sync.

## How It Collects Data

Syslog does not poll devices. At the end of each polling cycle, a
`poller_bottom` hook checks pipeline health and starts `syslog_process.php` in
the background with the Cacti PHP binary. The processor moves messages from
`syslog_incoming` to `syslog`, applies removal and alert rules, and sends
reports. With **Maximum Syslog Processing Processes** above 1, worker processes
each handle a range of messages. It also creates future partitions, and
removes expired data as [Retention and Data Loss](#retention-and-data-loss)
describes.

## Rebuild the Message Tables

Run these utilities from the Cacti directory as the poller user. Each prints
usage with `--help`.

- **Back up the database and turn off Syslog Enabled first.** The partition
  utility refuses to start while processing is enabled or running. It reports
  the database size and warns about the disk space and time (possibly several
  hours) before it asks you to confirm.

```console
usage: upgrade_partitioning.php [--partition=hourly|daily] [--convert-ms] [--preserve-data | --discard-data]
    [--source-time-zone=<zone>] [--confirm]

    --partition     - Save and apply this Partitioning Level instead of the one in Settings.
    --convert-ms    - Also convert pipeline timestamps to TIMESTAMP(3); MariaDB only.
    --preserve-data - Preserve existing messages (the default), copying 50,000 rows at a time.
    --discard-data  - Delete messages in rebuilt tables; never discard the outbox.
    --source-time-zone - IANA zone (for example America/New_York) of legacy DATETIME values.
    --confirm       - Skip confirmation, not the size and maintenance warnings.
```

**`--discard-data` deletes the messages in the rebuilt tables.** Use it only
when you want that. Without it, the utility keeps messages.

## Command-Line Tools

Run these from the Cacti directory as the poller user.

`syslog_process.php` is normally started by the poller. Run it by hand to test
or to send reports now:

```console
usage: syslog_process.php [--debug] [--force-report]

options:
    --force-report   Send email reports now.
    --debug          Provide more verbose debug output.
```

The script also takes worker options (`--child`, `--run-id`, `--phase`,
`--seq-start`, `--seq-end`, and `--master-pid`). The master
process uses them. Do not set them yourself.

`cli/syslog_schema.php` checks and upgrades the database schema:

```console
usage: syslog_schema.php --audit | --repair | --upgrade

    --audit   - Report missing tables without changing the schema.
    --repair  - Repair missing tables and rerun schema migrations.
    --upgrade - Upgrade the schema, including missing-table repair.
    --version - Display version information.
    --help    - Display this help.
```

`cli/search_messages.php` prints the messages stored for one device as JSON,
newest first. It changes nothing and applies the permissions of the user that
you name:

```console
usage: search_messages.php --user-id=<id> --device-id=<id> [--since=<time>] [--until=<time>]
    [--severity=<names>] [--program=<name>] [--facility-id=<id>] [--removed]
    [--grouped] [--limit=<rows>] [--cursor=<cursor>] | [--count]
```

`--since` and `--until` take Unix times. `--limit` is 1 to 500, and the default
is 100.

## Troubleshooting

- **Syslog does not process messages, and the poller log shows `WARNING: You
  have installed the Syslog plugin, but you have not properly set a config.php
  or config_local.php`:** copy `config.php.dist` to `config.php`, or
  `config_local.php.dist` to `config_local.php`, and set the database values.
- **The log shows `ERROR: Syslog database or schema is unavailable; skipping
  processing.`:** the plugin cannot connect to its database, or tables are
  missing. Run `cli/syslog_schema.php --audit` to list missing tables.
- **Messages collect in `syslog_incoming`:** check that **Syslog Enabled** is
  on, that the Cacti poller runs, and that **PHP Binary Path** is correct. The
  **Syslog Status** tab shows backlog and processing state.
- **The log shows `NOTE: Syslog processing skipped while
  cli/upgrade_partitioning.php rebuilds the message tables.`:** processing
  resumes when the rebuild ends.
- **Saving the settings is refused:** the retention, pre-create window, and
  **Partitioning Level** need more partitions than the database server allows.
- **A change to Partitioning Level has no effect:** it applies only after
  `cli/upgrade_partitioning.php` rebuilds the tables.
- **Worker processes are not used:** parallel processing needs the PHP
  `pcntl` and POSIX extensions. It is not available on Windows.
- **A ticket command does not run:** it runs only when the executable at the
  start of **Command for Opening Tickets** exists and can be run. Failures are
  written to the Cacti log with the `SYSLOG` tag.
- **An alert does not fire for a message that you see in the list:** a removal
  rule can have removed the message before alert rules checked it, or a
  cooldown or duplicate window can suppress it.

## Uninstall

Select **Uninstall** in **Console > Configuration > Plugins**, and choose a
method. **Both methods permanently delete data. Back up first.**

- **Remove Everything (Logs, Tables, Settings)** drops every Syslog table,
  including rules, devices, saved searches, and dashboards. From 5.1, it also
  deletes the `syslog_` settings on the Main Data Collector and on the enabled
  Remote Data Collectors. It drops the tables of a remote collector too.
- **Syslog Data Only** drops the `syslog` and `syslog_removed` tables, and
  keeps the rules, devices, and settings.

Either way, the plugin removes its hooks and realms. It does not remove the
rsyslog configuration or the separate database that you created. Remove those
yourself.

## More Information

- [Syslog plugin repository](https://github.com/Cacti/plugin_syslog)
- [Syslog plugin README][syslog-readme]
- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)

[rsyslog-mysql]: https://docs.rsyslog.com/doc/configuration/modules/ommysql.html
[m]: https://dev.mysql.com/doc/refman/8.0/en/upgrading-from-previous-series.html
[no-lb-image]: images/syslog-multi-poller-no-lb.png
[messages-image]: images/plugin-syslog-messages.png
[syslog-readme]: https://github.com/Cacti/plugin_syslog/blob/develop/README.md
[remote-settings-image]: images/syslog-multipoller-settings.png

---

Copyright (c) 2004-2026 The Cacti Group
