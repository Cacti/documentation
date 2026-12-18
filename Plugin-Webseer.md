# Webseer

The Webseer plugin (`webseer`) monitors web sites and web services from Cacti.
You add a service check with a URL and, optionally, a string that a working
response must contain. On every polling cycle Webseer requests the URL, records
the HTTP code and the DNS, connect, redirect, and total times, and sends email
when the site goes down or recovers.

**Webseer is deprecated.** The Service Check plugin replaces it. Plan your
migration to [Servcheck](Plugin-Servcheck.md) before you start a new
installation.

Use this page to install the plugin, add a first service check, and find the
cause when a check does not alert. It describes plugin version 4.0.1, whose
display name is Service Monitor. Its menu entry is **Service Checks**.

## Requirements

- Cacti 1.2.29 or later, as `INFO` declares. No other plugin is required.
- The PHP cURL extension. Without it, the poller script prints `FATAL: You must
  install php-curl to use this Plugin`.
- The PHP binary from **PHP Binary Path** under **Console > Configuration >
  Settings > Paths**, which starts the check processes. If it is empty, `php`
  is used.
- Optional: the Maintenance (`maint`) plugin. When it is enabled, Webseer
  skips a check that has an active maintenance schedule.

## Installation

1. Place the plugin in the `plugins` folder of Cacti, in a directory named
   `webseer`. Replace the path if
   Cacti is elsewhere:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --branch v4.0.1 --depth 1 \
     https://github.com/Cacti/plugin_webseer.git webseer
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. The web server does not need
   to write to them.

2. Open **Console > Configuration > Plugins**, then install and enable
   **Webseer**.
3. Grant the **Web Service Check Admin** realm to the users who create or edit
   service checks, servers, and proxies.
4. On Cacti releases before 1.2.31, the **Cancel** buttons on forms need a
   click binding in `include/layout.js`. Add the snippet from the plugin README
   to the `applySkin()` function. Cacti 1.2.31 and later bind it themselves.

To verify the installation, open **Console > Management > Service Checks**, add
a check as described below, and wait one polling cycle. The row then shows an
HTTP code and the timing columns.

## Upgrading

`poller_webseer.php` can keep running and hold the old code in memory. After
you replace the plugin files, stop the running `poller_webseer.php`. The Cacti
poller starts it again on the next cycle. On upgrade the plugin also removes
its own development-only files, such as the `tests` directory.

## Permissions

The plugin registers one realm in `setup.php`.

| Realm | Pages covered |
| --- | --- |
| **Web Service Check Admin** | `webseer.php`, `webseer_servers.php`, `webseer_proxies.php` |

## Settings

Webseer adds no tab to **Console > Configuration > Settings**. You configure
each service check, server, and proxy on the pages described below.

<a id="using-webseer"></a>
## Use Webseer

Open **Console > Management > Service Checks**. The page has three tabs:
**Checks**, **Servers** and **Proxies**.

The following screenshot shows the **Checks** tab with synthetic data: healthy
checks, one failing check and one disabled check, with their status, HTTP
code, timing columns and last check.

![Check list with synthetic checks in several states][img-webseer-checks]

The list columns are **Name**, **Status**, **Enabled**, **Compression**,
**HTTP Code**, **Auth**, **DNS**, **Connect**, **Redirect**, **Total**,
**Timeout** and **Last Check**. Each row has icons to edit the check, enable or
disable it, and view its history. The history page lists each result with
date, URL, error, HTTP code and the DNS, connect, redirect and total times, and
the history of one check can be purged. Bulk actions are **Delete**,
**Disable**, **Enable** and **Duplicate**.

### Add a service check

1. On the **Checks** tab, add a check.
2. Under **General Settings**, set **Service Check Name** and **Enable Service
   Check** (default on), then enter the **URL** to monitor. Webseer accepts
   only `http` and `https` URLs and refuses others, such as `file://`. **IP
   Address** forces a connection to a given address instead of DNS
   resolution. Do not put credentials in the URL.
3. Select a **Proxy Server** if the connection needs one, otherwise choose
   **None**. **Compression** sets the compression the server requires. The
   description notes that most servers do not need it.
4. Under **Available Checks**, select **Requires Authentication** if the site
   normally returns a 401 error. Keep **Check Certificate** selected, which is
   the default. It validates the TLS certificate and the host name against the
   CA bundle of the plugin. **Clear it only for a site that you trust and
   that uses a self-signed certificate.** With it cleared, the check accepts
   any certificate, so it cannot tell the real site from an impostor.
5. Under **Notification Timing**, set **Trigger** (default 3) and **Time Out**
   (default 4). **Trigger** is how many minutes the URL must be down before an
   alert is sent. For a **Site Recovered** email, the URL must also be up for
   that many minutes. **Time Out** is how many seconds to wait before the page
   is reported as down.
6. Under **Verification Strings**, set **Response Search String**,
   **Response Search String - Maintenance Page** and **Response Search String
   - Failed**. The maintenance string marks a response that shows the service
   is under maintenance. The failed string alerts only when it is found,
   ignoring time-outs and the other strings.
7. Under **Notification Settings**, set **Notify Format** (`html` or `plain`),
   **Notification List**, **Notify Accounts**, and **Extra Alert Emails**.
   Separate extra addresses with commas, semicolons, or spaces. Webseer drops
   blank and duplicate addresses.
8. Save the check.

### Servers

The **Servers** tab lists the servers that run checks. A server has a name,
**Enable Server**, **Is this server the local server?**, **Master Server**,
**IP Address**, **URL** (the address of `remote.php` on that server) and
**Location**. The master server handles all email operations. Bulk actions are
**Delete**, **Disable** and **Enable**, and a history page lists results
reported by a server.

A registered server reports back to the main installation through
`remote.php`. It accepts only POST requests from an enabled peer server, which
it identifies by the connection address (`REMOTE_ADDR`). It ignores
`X-Forwarded-For`, and it refuses requests from its own address and from
loopback addresses. A reverse proxy on the same host therefore cannot reach it.
The URL of a server must be empty or an `http` or `https` URL. `remote.php`
trusts a peer by its IP address only. Using `https` does not authenticate the
peer, so restrict who can reach the address with a firewall. The plugin
replicates its server, proxy, contact, and URL tables to remote pollers.

### Proxies

The **Proxies** tab holds web proxies. A proxy has a **Name**, **Hostname**,
**HTTP Port** (default 80), **HTTPS Port** (default 443) and, if the proxy
requires it, a **User Name** and **Password**. Leave **Password** blank to keep
the stored one. Webseer does not print it in the form and masks it in the debug
log. Select a proxy in a check.

## Background Processing

Webseer hooks into `poller_bottom` and starts `poller_webseer.php` in the
background on every poller cycle. The script registers the local server,
then starts one `webseer_process.php` for each enabled check of that poller,
with at most 12 running at the same time, and waits for them to finish. Each
check tries up to three times and stops at the first success. After a check
finishes, Webseer evaluates the **Trigger** timing and sends a **Site Down** or
**Site Recovered** email. A check with an active maintenance schedule is
skipped.

At the end of a run, `poller_webseer.php` writes a `WEBSEER STATS` line to the
Cacti log. On poller 1 it deletes history rows older than 30 days. The history
table grows by one row per check per run, until the purge.

## Command-Line Tools

Run these as the Cacti poller user.

```console
usage: poller_webseer.php [--debug] [--force]

This binary will exec all the Web Service check child processes.

--force    - Force all the service checks to run now
--debug    - Display verbose output during execution
```

```console
usage: webseer_process.php --id=N [--debug]

--id=N     - The url ID from the WebSeer database.
--debug    - Display verbose output during execution
```

## Troubleshooting

- Nothing is checked and the poller output says php-curl is required:
  install the PHP cURL extension.
- A check never alerts: **Trigger** counts minutes of downtime. A site that
  recovers within the trigger time does not alert.
- A site with a self-signed certificate shows as down: the check rejects the
  certificate. Prefer a certificate from a trusted authority. Clear **Check
  Certificate** only as the last resort, and only for a site that you trust.
- A check shows an error while the site is in a planned outage: set up a
  maintenance schedule with the Maintenance plugin, or use **Response Search
  String - Maintenance Page**.
- The log shows "ERROR: Unable to obtain Proxy settings": the proxy selected
  in the check no longer exists. Select another proxy or **None**.
- The log shows "ERROR: No users to send WEBSEER Notification": the check has
  no notification list, accounts or extra emails that resolve to an address.
- A remote server does not report: `remote.php` accepts only POST requests from
  an enabled registered server, matched by the address it connects from. The
  **IP Address** on the **Servers** tab must match that address. A server
  behind a reverse proxy on the same host, or on a loopback address, is
  refused.
- A check never alerts although the site was down (before 4.0): version 4.0
  fixed a failure count that doubled, so upgrade to 4.0 or later.

## Uninstall

Select **Uninstall** in **Console > Configuration > Plugins**. The plugin drops
all its tables, which deletes every check, server, proxy, and history row. Back
up first if you need that data.

## More Information

- [Webseer repository](https://github.com/Cacti/plugin_webseer)
- [Servcheck, the replacement](Plugin-Servcheck.md)
- [Webseer README][readme]
- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)

[img-webseer-checks]: images/plugin-webseer-checks.png
[readme]: https://github.com/Cacti/plugin_webseer/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
