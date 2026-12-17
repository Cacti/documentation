# Alarm Manager

Alarm Manager routes Cacti alarms to notification services and scripts. It
records each alarm event, tracks which conditions are active, uses alarm rules
to decide which destinations to tell, queues the deliveries, and keeps the
results. Other plugins submit alarms through the `alarmmanager_submit` hook,
and the plugin also captures confirmed Cacti device down and recovery states
after each polling cycle. Use it if you administer Cacti and want one place to
send alarms to chat, ticket, email, SNMP trap, syslog, or script destinations.

This page describes plugin version 1.0.3, the latest release. Its `INFO` file
declares Cacti 1.2.29 as the minimum version. The development branch (`main`)
has unreleased changes. [Next release](#next-release) lists those that change
what you must do.

## Requirements

- Cacti 1.2.29 or later. The `INFO` file lists no required plugins.
- PHP 8.2 or later, with the `openssl` and `sockets` extensions. Installation
  returns failure when any of them is missing.
- MariaDB 10.11 or later with InnoDB. On other databases, the schema step stops
  with `requires_mariadb_10_11`. MySQL is not supported.
- The PHP `curl` extension for REST API and webhook destinations.
- The PHP `pcntl` and `posix` extensions for delivery workers and the daemon,
  and `/usr/bin/setsid` for email, script, and SNMP trap delivery.
- Cacti's `snmptrap` program, set in `path_snmptrap`, for SNMP trap
  destinations. The path must be absolute.
- Cacti's `DEBUG_SQL_FLOW` option must not be defined. The plugin does not run
  while it is set, and the option can expose encryption key material.

On Cacti 1.2.x, run Alarm Manager against a single database server, or a
cluster whose connections all go to one node. The plugin then uses a database
lock that one server owns. Cacti 1.3 and later can use its shared process
registry instead.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md), with these additions. The directory
name must be `alarmmanager`, not `plugin_alarmmanager`.

1. Confirm that `DEBUG_SQL_FLOW` is not defined in `include/config.php`.
2. Download the release into the plugins folder. This example assumes Cacti is
   in `/var/www/html/cacti`:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --depth 1 --branch v1.0.3 \
     https://github.com/Cacti/plugin_alarmmanager.git alarmmanager
   ```

3. Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. The web server does not need
   write access to the plugin code.

   At run time the poller user writes `workers.json` in `cache/alarmmanager/`
   under the Cacti folder, outside the plugin directory, and creates that
   folder when it can.

4. Open **Console > Configuration > Plugins**, then install and enable **Alarm
   Manager**. Installation creates the database schema and an encryption key.
5. Grant **Alarm Manager View** to the users who read alarms. Administrators
   also need **Alarm Manager Administration** and Cacti realm 1.
6. Back up the encryption key. It is the `alarmmanager_key` row in the
   `settings_user` table, with `user_id` 0. You can also write a key backup
   with `cli/credentials.php --backup-dir=...`. Encrypted destination
   credentials cannot be read without the key, and enabling or upgrading the
   plugin fails when the key is missing or malformed.

On a distributed installation, put the plugin files on the main poller and on
every Data Collector, and enable the plugin on the main poller. Manage
destinations, rules, and credentials on poller 1. Script programs and custom CA
files must exist at the same paths on each collector that delivers with them.

## Upgrade

1. Back up the Cacti database and the encryption key.
2. Disable the plugin under **Console > Configuration > Plugins**. Do not
   uninstall it.
3. Replace the files in `plugins/alarmmanager` with the new release and check
   the ownership. Restart any `alarmmanager` service that you installed.
4. Enable the plugin. Its configuration check runs the schema upgrade.

Installations from before version 1.0 keep the key in the `settings_user` row
of user 1. The plugin moves it to user 0 on upgrade, so resetting the admin
account's Cacti profile cannot delete it.

<a id="next-release"></a>
### Next release

The development branch changes two things for the release that follows 1.0.3:

- The upgrade stops with `legacy_profiles_require_route_migration` when the
  database still has saved routing profiles. Record each profile's destinations
  and the rules that use it. Create rules with direct destinations on a new
  installation before you switch delivery.
- The upgrade check also verifies that all 27 plugin tables exist, and
  repairs the schema when some are missing.

## Permissions

| Realm | Page | Allows |
| --- | --- | --- |
| **Alarm Manager View** | `alarmmanager.php` | The **Alarm Manager** tab: **Dashboard**, **Active conditions**, and **Events**. |
| **Alarm Manager Administration** | `alarmmanager_admin.php` | The administration pages. It also requires Cacti realm 1 and an enabled authentication method. |

Users with only the view realm see alarms for the devices that Cacti lets them
see.

## Settings

Settings are on the **Alarm Manager** tab of **Console > Configuration >
Settings**. Cacti replicates them to collectors.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Offline Summary** | Device Offline | The summary of new device down alarms. Existing history keeps its original summary. |
| **Recovering Summary** | Device Recovering | The summary of recovering updates within the same outage. |
| **Online Summary** | Device Online | The summary of recovery alarms once Cacti confirms the device is up. |
| **Keep Alert History For** | 90 | How many days, weeks, or months to keep history. The maximum is 3650 days, 520 weeks, or 120 months. |
| **Retention Unit** | Indefinitely | **Days**, **Weeks**, **Months**, or **Indefinitely**. With **Indefinitely**, nothing is purged and the number is ignored. |
| **Enable Daemon** | Off | Runs processing and delivery workers in the resident service instead of the Cacti poller. |
| **Processing Workers** | 2 Worker Processes | The daemon workers that evaluate rules: 1, 2, 4, 6, 8, or 16. |
| **Delivery Workers** | 4 Worker Processes | The daemon workers that deliver notifications: 0, 1, 2, 4, 6, 8, or 16. |

The default retention keeps history forever, so the history tables grow until
you set a period. The purge job runs with the poller. It removes aged events
together with their decisions, deliveries, and attempts, and never removes
active conditions or queued or failed work. Each collector purges its own
history.

To run workers in a resident service, copy `service/alarmmanager.service` from
the plugin to `/etc/systemd/system/` and edit the copy. Set `User=` and
`Group=` to your web server account, and correct `WorkingDirectory` and the PHP
path. Then run `sudo systemctl daemon-reload` and `sudo systemctl enable --now
alarmmanager`, and select **Enable Daemon**.

## Daily tasks

### Read alarms

Users with the view realm get an **Alarm Manager** tab in the Cacti header. It
has three pages: **Dashboard**, **Active conditions**, and **Events**. The
screenshot shows the **Events** page with a demo alarm. Above the table are
search conditions that you build with AND, OR, NOT, and groups, a time range
and refresh choice, and quick filters for source, severity, device, and
collector.

![Alarm Manager Events page][alarmmanager-image]

The table lists the collector, time received, source, transition, severity,
device, event ID, summary, payload, routing decision, and integration status of
each event. Open one event to see its deliveries and to replay failed jobs.
Time ranges on the history pages use UTC. Current conditions and queues ignore
the time window.

### Administer destinations and rules

Users with the administration realm get an **Alarm Manager** group in the
console menu, after **Import/Export**. Its pages are titled **Alarm Manager
Administration**:

| Page | Use it to |
| --- | --- |
| **Alarm Destinations** | Create destinations, preview the payload, send a test, and enable them. |
| **Alarm Rules** | Create rules that match alarms and select destinations. |
| **Credentials** | Manage the encrypted credentials that destinations use. |
| **Configuration Backup/Restore** | Export and import endpoints, message templates, and rules as JSON. |
| **Alarm Queue** | Inspect waiting messages, pause and resume delivery, and clear waiting deliveries. |
| **Workers and failed processing** | See worker status and failed jobs. |

Destination types are Webhook / REST API, Email, Script, SNMP trap, and Syslog.
Presets exist for Slack, Microsoft Teams Workflows, Telegram, Twilio SMS,
Twilio WhatsApp, PagerDuty Events v2, ServiceNow incidents, and ServiceNow
events. A WebSocket destination type is not implemented.

The configuration export does not include credentials or settings. Endpoint
URLs can contain secrets, so keep the file private. For a generic REST API or
webhook URL that contains a token, choose the **Secret URL** authentication
type. The plugin stores that URL encrypted and keeps it out of exports.

### Set up your first alarm route

1. Open **Alarm Destinations** and add a destination, from a preset or a
   generic type. A preset starts as a disabled draft.
2. Replace the placeholder values and enter the credentials.
3. Preview the payload. Preview sends nothing.
4. Enable the destination, then select **Test destination**. It queues one
   sample alarm.
5. Open **Alarm Rules** and create an enabled rule with its conditions and the
   destination selected. An enabled destination alone sends nothing.
6. Open **Events** and check the routing decision and the delivery result. A
   `No matching rule` decision means that no enabled rule matched.

HTTP destinations can use public, private, and loopback addresses. The plugin
refuses a destination whose host is, or resolves to, a link-local, unspecified,
or cloud instance-metadata address, such as 169.254.169.254, with
`http_destination_blocked`. Email attachments carry their data; a file path is
refused.

## How Alarm Manager collects data

Alarm Manager has two sources of alarms. Source plugins call the
`alarmmanager_submit` hook with an event envelope (see `examples/event.json` in
the plugin), and the plugin handles Cacti's `admin_alert` hook. It also checks
device status after each poller cycle and records device down, recovering, and
online alarms.

The `poller_bottom` hook does the work after every polling cycle:

- It applies daemon settings and checks device status.
- It purges aged history according to **Keep Alert History For**.
- Unless the daemon is enabled and running, it runs one pass of the processing
  and delivery workers inside the poller and logs a line that starts with
  `ALARMMANAGER STATS:`.

With **Enable Daemon** on, the resident service runs the workers instead.
Turning it off lets current jobs finish and returns processing to the poller.
On collectors, each collector processes and delivers its own alarms. Collector
history returns to the main poller.

When Intropage is installed, Alarm Manager registers its statistics cards as
Intropage panels, and withdraws them when you uninstall it.

## Command-line tools

Run these as the Cacti poller user from the plugin directory. Each prints its
usage when you pass invalid arguments.

```console
php cli/status.php
php cli/submit_event.php --file=examples/event.json
php cli/endpoint.php --endpoint=1 --file=examples/event.json --preview|--test-send
php cli/producers.php --retry-pending [--limit=100]
php cli/credentials.php --save=ENDPOINT_ID --file=/secure/credentials.json
php cli/credentials.php --backup-dir=/secure/new-backup
php cli/credentials.php --rotate
php cli/credentials.php --restore=/secure/credentials.json --key-file=/secure/key.txt --replace-local-credentials
php cli/remote.php --identity
php cli/remote.php --export-for=2 --endpoints=1,2 --output=/secure/poller-config.json
php cli/remote.php --provision=/secure/poller-config.json
php cli/remote.php --configure=/secure/routing.json
php cli/remote.php --grant-file=/secure/device-grant.json
php cli/remote.php --send [--limit=100]
php cli/remote.php --seed=event|processing|decision|delivery|attempt [--after=0 --limit=100]
php alarmmanager_daemon.php [--config=/path/to/workers.json]
```

- `--preview` sends nothing. `--test-send` queues one explicit test for the
  delivery workers.
- For `cli/credentials.php`, use `--file=php://stdin` to avoid storing
  plaintext input. Restore also provisions an authorized remote poller and
  replaces its entire local key and credential set.
- `cli/remote.php --export-for` writes a plaintext credential bundle. It
  refuses a symlink, and requires an output directory that you own and that is
  closed to group and others.
- `cli/producers.php` retries bounded pending receipts from source plugins,
  using their original event IDs.
- `alarmmanager_daemon.php` is the command the service runs. Without
  `--config`, worker counts come from the settings.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| The plugin does not enable or upgrade. | Check the PHP version, that `openssl` and `sockets` are loaded, that MariaDB is 10.11 or later, and that the `alarmmanager_key` row exists in `settings_user`. |
| No notification is sent. | Confirm that an enabled rule matches the alarm and selects an enabled destination. The **Events** page shows `No matching rule` when nothing matched. |
| Deliveries wait in the queue. | Check whether delivery is paused on **Alarm Queue**, and whether workers run on **Workers and failed processing**. |
| SNMP trap delivery fails with `snmptrap_unavailable`. | `path_snmptrap` is not an absolute path to an executable file, or `posix` or `/usr/bin/setsid` is missing. |
| An HTTP destination fails with `http_destination_blocked`. | The host is, or resolves to, a link-local, unspecified, or instance-metadata address. |
| You need the plugin's log lines. | The Cacti log lines from this plugin use the name `Alarm Manager`. |

## Uninstall

Uninstalling the plugin removes the Cacti registration and the Intropage
panels. It keeps the tables, which hold queued jobs, and the encryption key.
A later reinstall can then resume pending work. Keep the key backup for as long
as you keep the data.

Before you retire the plugin, let the queues drain if their notifications
should still be sent. Pause delivery on the main poller, and stop and disable
any `alarmmanager` service on each poller.

## Related pages

- [Plugin Management](Plugins.md)
- [Thold](Plugin-Thold.md)
- [Plugin repository](https://github.com/Cacti/plugin_alarmmanager) and its
  [README][readme]

[alarmmanager-image]: images/plugin-alarmmanager-events.png
[readme]: https://github.com/Cacti/plugin_alarmmanager/blob/main/README.md

---

Copyright (c) 2004-2026 The Cacti Group
