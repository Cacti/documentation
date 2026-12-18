# Audit

The Audit plugin records who changed what in Cacti, when, and from which IP
address. Use it to trace a problem back to a user action or to keep an
activity trail for compliance. It logs submitted web requests and
command-line scripts to the Cacti database. It can also copy events to a file
or to a remote Syslog receiver, and it can record sign-in and access-denied
events.

This page describes plugin version 2.0.1, the latest release. It is written
for administrators who install the plugin, decide who may read the log, and
send events to other systems.

## What Audit records, and who can read it

Read this section before you install the plugin. The log is itself sensitive.

- **What is stored.** For each submitted web request, Audit stores the page,
  the user, the action, the IP address, the browser's user-agent text, the
  event time, and the submitted form data. For bulk actions, it also stores
  details of the selected objects. For command-line scripts, it stores the
  script name and its arguments. Event times are stored in UTC.
- **What is not stored.** Requests that submit no data are skipped, such as
  the graph view and the console index. Poller and data collection scripts
  are skipped. Database changes made outside Cacti are not seen.
- **Redaction is by name.** Before storage, Audit replaces the values of
  fields whose names suggest a credential with `[REDACTED]`. These include
  names that contain `pass`, `password`, `phrase`, `pwd`, `token`, `secret`,
  `api_key`, `private_key`, `community`, `readstring`, `writestring`,
  `credential`, `authorization`, or `authentication`, and names that end in
  `pw`. It also redacts private keys, `Bearer` and `Basic` header values,
  token-shaped values, and the password part of a URL, and it redacts the
  values of custom data input fields whose name marks a credential. A secret
  in a field with an ordinary name is stored as typed.
- **Who can read it.** Users with the **Audit Log User** realm can view,
  search, and export every stored event, including the request data of other
  users. Grant it only to people who may see that data. Viewing, searching,
  exporting, and purging the log are themselves recorded.
- **Command-line arguments** are redacted with a narrower pattern than web
  requests. It matches option names that contain `pass`, `password`, `phrase`,
  `token`, `secret`, `api_key`, `private_key`, `community`, `credential`,
  `authorization`, or `authentication`, and URL passwords. Other arguments are
  stored as typed.
- **Where copies go.** With **External Audit Log** or **Enable Remote Syslog**
  on, each event is also written to the file or sent to the receiver. Those
  copies are outside the plugin's retention and purge, so protect them
  yourself.
- **How long it is kept.** Events stay for **Audit Log Retention**, which
  defaults to 3 months. The poller deletes older events once a day.

## Requirements

- Cacti 1.2.29 or later and PHP 8.2 or later. On an older PHP, the plugin
  refuses to install or enable, and Plugin Management and the Cacti log give
  the reason.
- No other plugins.
- For remote Syslog over TLS, a PHP build with TLS stream support.
- For authentication auditing, indexes on the `user_log` table that you
  create once with a command-line script. See
  [Authentication events](#authentication-events).

<a id="installation"></a>
## Install

1. Download the release into the plugins folder under the directory name
   `audit`, not `plugin_audit`. Replace `<cacti-root>` with your Cacti
   directory:

   ```bash
   cd <cacti-root>/plugins
   sudo git clone --branch v2.0.1 --depth 1 \
     https://github.com/Cacti/plugin_audit.git audit
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. Do not make them writable by the
   web server.

2. Open **Console > Configuration > Plugins**, then install and enable
   **Audit**. See [Plugin Management](Plugins.md).
3. Open the **Audit** tab under **Console > Configuration > Settings** and
   review the retention and the file and Syslog options.
4. Grant **Audit Log User** and **Audit Log Admin** as you need them. See
   [Permissions](#permissions).

Installation creates the tables `audit_log`, `audit_syslog_delivery`, and
`audit_user_log_state`, registers the realms, and grants both realms to the
user who installs the plugin. **Enable Audit Log** is on by default.
Authentication auditing, failed-login detection, and remote Syslog are off
until you turn them on.

## Upgrade

1. Back up the Cacti database and the `plugins/audit` directory.
2. Replace the files with the new release, keeping the directory name `audit`
   and file permissions that the web server and poller can read.
3. Open **Console > Configuration > Plugins** or the audit log page. The
   upgrade runs when one of these pages loads, and it keeps your settings.

Do not uninstall the plugin as an upgrade step. Uninstalling deletes the log.

## Permissions

The plugin registers two realms. They appear under **Audit Plugin** on the
**Permissions** tab of a user or group.

| Realm | Allows |
| --- | --- |
| **Audit Log User** | Opening the audit log page, then viewing, searching, and exporting events. |
| **Audit Log Admin** | The **Audit** settings, **Purge**, **Test Syslog**, and **Retry Dead-letter**. |

The settings are shown only to users who hold **Audit Log Admin**, and the
plugin refuses to save them from other users. The purge and Syslog buttons are
on the log page, so give administrators both realms.

## Settings

Open **Console > Configuration > Settings** and select the **Audit** tab.

### Audit Log Settings

| Setting | Default | What it changes |
| --- | --- | --- |
| **Enable Audit Log** | On | Records submitted web activity. |
| **Audit Log Retention** | 3 Months | How long events stay: 2 Weeks, 1 Month, 2 Months, 3 Months, 4 Months, 6 Months, 1 Year, 2 Years, 3 Years, or Indefinitely. |
| **External Audit Log** | Off | Also writes each finalized event to a file. |
| **External Audit Log Format** | JSON | **Text** or **JSON**. Both write one event per line. |
| **External Audit Log File Path** | `/var/www/html/cacti/log/audit.log` | The file for external events. See the rules below. |

The file path must be absolute, end in `.log`, and contain no markup or
control characters. A path inside the Cacti directory must be in its `log/`
directory, which is not served to browsers. The directory must exist, and the
file must be a regular file, not a symbolic link. Audit refuses a bad path
when you save it and again before each write. Events for a refused path are
marked failed and retried after you correct the path.

### Authentication Auditing

| Setting | Default | What it changes |
| --- | --- | --- |
| **Enable Authentication Auditing** | Off | Records new sign-in, sign-out, token, password-change, and authorization-denied events from now on. It does not import earlier history. |
| **Enable Failed-login Volume Detection** | Off | Records one global event when failed sign-ins across the installation exceed the threshold. |
| **Failed-login Window (minutes)** | 5 | The rolling window, 1 through 1440. |
| **Failed-login Volume Threshold** | 10 | The failed-sign-in count, 1 through 1000, that triggers the event. |
| **User Log Ingestion Batch Size** | 1000 | The most `user_log` rows read per poller cycle, 1 through 5000. |

### Remote Syslog

| Setting | Default | What it changes |
| --- | --- | --- |
| **Enable Remote Syslog** | Off | Queues finalized events for delivery. The external file stays independent. |
| **Syslog Receiver** | Empty | Host name or IP address, without scheme, path, or credentials. |
| **Syslog Port** | Empty | 1 through 65535. Empty means 514 for UDP and TCP, and 6514 for TLS. |
| **Syslog Transport** | UDP | **UDP**, **TCP**, or **TLS**. TCP and TLS use octet-count framing (RFC 6587). |
| **Syslog Payload Format** | JSON | **RFC 5424**, **CEF**, or **JSON**. All use an RFC 5424 header. |
| **Syslog Facility** | `local0` | The facility used to compute the message priority. |
| **Syslog Application Name** | `cacti-audit` | The APP-NAME field, up to 48 printable ASCII characters. |
| **Audit Node Identity** | The server's host name | A stable name for this Cacti node. Do not use a value that changes on restart. |
| **Connection and Write Timeout** | 5 | Seconds, 1 through 30. |
| **Maximum UDP Record Size** | 8192 | Bytes. Larger records are dead-lettered, never truncated. |

The **Syslog TLS** group has **TLS CA File**, **TLS Client Certificate**, and
**TLS Client Private Key**. All are optional and empty by default. The
plugin always verifies the receiver's certificate and host name, and no
setting turns that off. Use TLS for any receiver outside a network you
control, because UDP and TCP send events in clear text.

The **Syslog Delivery Queue** group controls retries:

| Setting | Default | What it changes |
| --- | --- | --- |
| **Retry Base Delay** | 30 | Seconds before the first retry, 1 through 3600. |
| **Maximum Retry Delay** | 3600 | The retry delay ceiling in seconds, from the base delay through 86400. |
| **Maximum Delivery Attempts** | 10 | Attempts before a record is dead-lettered, 1 through 100. |
| **Poller Batch Size** | 100 | Records sent per poller cycle, 1 through 1000. |
| **Pending Age Warning** | 900 | Seconds the oldest queued record may wait before the box shows **Unhealthy**. |
| **Dead-letter Warning Count** | 1 | Dead-lettered records that trigger **Unhealthy**. |

<a id="using-audit"></a>
## Read the audit log

Open **Console > Utilities > Audit Log**. When Syslog is enabled, the
**Remote Syslog Delivery** box above the log shows the queue status. In the
screenshot, Syslog is disabled.

![Audit Log page listing events][audit-image]

The filter has **Search** (matches the page name or the submitted data),
**Page**, **User** (use `cli` for command-line activity), and **Events**
(rows per page). The buttons are **Go**, **Clear**, **Export**, and, for
**Audit Log Admin** users, **Purge**. The columns are **Page Name**, **User
Name**, **Requested Action**, **Request Status**, **External File
Delivery**, **User Agent**, **IP Address**, and **Event Time**. Hover over an
action to see the request data, event ID, and outcome.

An event starts as `started` and is finalized as `completed` or `failed`.
`completed` means that PHP finished the request without a fatal error or an
HTTP error. It does not prove that every operation behind the request
succeeded.

### Purge the log

> **Warning:** **Purge** deletes every event in the log, not only old ones.
> It cannot be undone. It can also remove an event whose Syslog delivery is
> in the sending state. Export first if you need a copy.

1. Open **Console > Utilities > Audit Log** as an **Audit Log Admin** user.
2. Select **Purge** and confirm.

Events whose Syslog delivery is pending, retrying, or dead-lettered are kept,
and the page reports how many were protected.

### Test remote Syslog

1. Set and enable the Remote Syslog settings.
2. On the audit log page, select **Test Syslog** in the **Remote Syslog
   Delivery** box.

The message says that Audit wrote the test record to the local socket. Syslog
does not confirm that the receiver stored it. When dead-lettered records
exist, **Retry Dead-letter** resets them for another attempt.

<a id="command-line-tools"></a>
### Authentication events

Before you enable **Enable Authentication Auditing**, run this once as the
Cacti poller user from the Cacti directory:

```bash
php plugins/audit/audit_auth_indexes.php
```

It checks the primary key of the `user_log` table and adds indexes that
ingestion needs. It prints `Authentication audit indexes are ready.` on
success. If the key is unsupported or the indexes cannot be created, it prints
an error and exits with code 1. Without the indexes, saving the setting fails
with the message to run this script. Uninstalling removes only the indexes
that the plugin added.

Cacti writes a `user_log` row with result 1 before it checks that the account
is enabled, has a realm, or has passed two-factor authentication. Audit
therefore records it as `credentials_accepted` with an unknown outcome, not as
a confirmed sign-in.

## Background processing

After every polling cycle, the poller runs these tasks:

- Retries failed appends to the external file.
- Sends queued Syslog records in batches of **Poller Batch Size**.
- With authentication auditing on, reads up to **User Log Ingestion Batch
  Size** new `user_log` rows and checks for failed-login volume.
- Once a day, deletes events older than **Audit Log Retention**, except those
  whose Syslog delivery is pending, retrying, sending, or dead-lettered. It
  writes `NOTE: Purged N Audit Log Records from Cacti` to the Cacti log.

Web requests never send over the network. They queue events in
`audit_syslog_delivery`, and the poller sends them.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| The settings page rejects the external path. | The path breaks the rules under [Audit Log Settings](#audit-log-settings). | Use an absolute `.log` path, inside `log/` if it is in the Cacti directory. |
| The Cacti log shows `ERROR: Unable to create Audit Log file` or `ERROR: Audit Log file path ... does not exist and the path is not writeable`. | The web server and poller user cannot create the file. | Give only that user and the web server user write access to the directory. Do not make it writable by everyone. |
| `Authentication auditing was not enabled. Run the audit_auth_indexes.php CLI maintenance command first.` | The `user_log` indexes are missing. | Run the script under [Authentication events](#authentication-events). |
| The box shows **Configuration Error** or **Last Error**. | A Syslog setting is invalid, or delivery failed. | Read the message and correct the setting. |
| A large record is dead-lettered. | It exceeds **Maximum UDP Record Size**. | Use TCP or TLS. |
| Delivery shows **Sent (Unconfirmed)**. | A socket write succeeded, but Syslog gives no receipt. | This is normal. Receivers can deduplicate on the event ID, which every retry reuses. |
| Install or enable fails. | PHP is older than 8.2. | Use PHP 8.2 or later. |

## Uninstall

Export any events you need first. Uninstalling drops the three tables, deletes
the plugin's settings, and removes the `user_log` indexes that it added. Copies
that went to a file or a Syslog receiver stay where they are. Then delete the
`plugins/audit` directory.

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Audit repository](https://github.com/Cacti/plugin_audit) and its
  [README](https://github.com/Cacti/plugin_audit/blob/develop/README.md)

[audit-image]: images/plugin-audit-log.png

---

Copyright (c) 2004-2026 The Cacti Group
