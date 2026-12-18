# Service Check

Servcheck monitors network services from Cacti. You define a service check,
choose a service type (HTTP, mail, DNS, LDAP, FTP, SNMP, SSH, and others), and
optionally give a string that a healthy response must contain. Servcheck runs
the check on the poller cycle, records the result and connection statistics,
and sends email when the state changes, a certificate is about to expire, or a
check is slow. Use it for service-level checks beside device monitoring. It is
based on the Webseer plugin and replaces it.

This page describes plugin version 1.0.3, the latest release. The plugin's
display name is Service Monitor, and its menu entry is **Service Checker**. It
requires Cacti 1.2.29 or later.

## Requirements

- Cacti 1.2.29 or later, and the PHP version that your Cacti release requires.
- The PHP cURL extension for the cURL-based checks: HTTP, HTTPS, mail, LDAP,
  FTP, SCP, SMB, MQTT, DNS over HTTPS, and REST. A default libcurl build does
  not include every protocol, so SMB or LDAP can need a libcurl built with
  them.
- Cacti's SNMP functions for **SNMP get** and **SNMP walk**.
- The phpseclib 3 or 4 library that Cacti supplies, for **SSH command on
  remote system** and **SFTP**.
- The OpenSSL PHP extension, which the plugin uses to encrypt credentials.
- The PHP binary path in **Console > Configuration > Settings > Paths**. The
  poller uses it to start the check processes. If it is empty, the plugin uses
  `php`.
- Optional: the Maintenance (`maint`) plugin. Servcheck skips tests that have
  an active maintenance schedule.

Servcheck supports remote Data Collectors. It replicates tests, credentials,
proxies, and CA chains to them.

<a id="installation"></a>
## Install

1. Download the release into the plugins folder under the directory name
   `servcheck`, not `plugin_servcheck`. Replace `<cacti-root>` with your Cacti
   directory:

   ```bash
   cd <cacti-root>/plugins
   sudo git clone --branch v1.0.3 --depth 1 \
     https://github.com/Cacti/plugin_servcheck.git servcheck
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. Do not make them writable by the
   web server.

2. Open **Console > Configuration > Plugins**, then install and enable
   **Service Monitor**. See [Plugin Management](Plugins.md).
3. Grant **Service Check Admin** to the users who manage checks.
4. Open **Console > Management > Service Checker**.

On Cacti releases before 1.2.31, the **Cancel** buttons on forms need a click
binding for the `cactiReturnTo` class in `include/layout.js`. The [plugin
README][readme] has the snippet.

Installation creates the tables `plugin_servcheck_test`,
`plugin_servcheck_log`, `plugin_servcheck_proxy`, `plugin_servcheck_ca`, and
`plugin_servcheck_credential`. It registers one realm and adds the menu
entry. It also registers Intropage panels if the Intropage plugin is installed.

## Upgrade

1. Back up the Cacti database and the `plugins/servcheck` directory.
2. Replace the files with the new release, keeping the directory name
   `servcheck` and file permissions that the web server and poller can read.
3. Stop the running `poller_servcheck.php` process. It runs for a while and
   keeps the old code in memory. Cacti's poller starts it again on the next
   cycle.

On upgrade, the plugin updates its tables, removes files that the release no
longer ships, and removes the `tests` directory.

Read these notes when you upgrade from an earlier release:

- Release 1.0 encrypts credentials with AES-256-GCM under a random key and
  re-encrypts the credentials that earlier releases saved. The plugin logs any
  credential it cannot read. Enter those again on the **Credential** tab.
- Release 1.0.3 encodes the user name and password in FTP, SCP, and MQTT
  addresses and in SMB and proxy logins. If you stored a value pre-encoded as a
  workaround, such as `%2F` for `/` or `%25` for `%`, save it again with the
  real character.
- Release 1.0 sends certificate expiry notices daily once the certificate
  expires within 5 days, not only after it expires.

Do not uninstall the plugin as an upgrade step. Uninstalling drops the tables,
which deletes all tests, credentials, and logs.

## Permissions

The plugin registers one realm.

| Realm | Allows |
| --- | --- |
| **Service Check Admin** | Opens every page of the plugin: the dashboard, tests, CA certificates, proxies, credentials, and cURL return codes. |

A check makes the Cacti server, or the Data Collector you select, connect to
the address you enter, with the credential you choose. Grant the realm only to
administrators you trust with that.

## Settings

Open **Console > Configuration > Settings** and select the **Servcheck** tab.

### Notification Preferences

| Setting | Default | What it changes |
| --- | --- | --- |
| **Send Email separately for each address** | Off | Sends each email separately for each address. |
| **Stop sending all notification** | Off | Servcheck sends no email at all. You can also turn notification off for one test. |
| **Enable Command Execution** | Off | Allows a command to run on Servcheck events. Each test can opt in or out. |
| **Status Change Command** | Empty | The command to run when a basic, search, or certificate expiration test returns a different result. It cannot take command-line arguments. The test details arrive in environment variables such as `SERVCHECK_TEST_NAME`, `SERVCHECK_EXTERNAL_ID`, and `SERVCHECK_TEST_TYPE`. |
| **Concurrent Check Processes** | 8 | The number of check processes that run at once, from 1 to 30. Staying below twice the number of CPU cores is advised. |
| **Certificate expiry date advanced notification email** | 1 week in advance | Days before expiry to start notices: Disabled, 3 days, 1 week, 3 weeks, 30, 60, or 90 days. |
| **Certificate expiry notification email interval** | 10 days | Days between notices: 1, 3, 5, 7, 10, 15, 20, or 30. Notices are daily once the certificate expires within 5 days, and after it expires. |
| **How long to keep logs** | 90 days | The age after which Servcheck deletes log entries: Never, 24 hours, 7 days, 90 days, 180 days, or 1 year. A stored value that is not in the list counts as 90 days. |
| **Maximum test duration in seconds** | 3 | The default limit for tests without a duration threshold. With a threshold, the limit is the threshold plus 2 seconds. |

The **Status Change Command** runs on the Cacti server with the poller's
rights. Use a command you control and keep its file writable only by trusted
accounts. The plugin's `example_script.sh` shows how to use the variables.

### HTTP/HTTPS Check Settings

| Setting | Default | What it changes |
| --- | --- | --- |
| **User Agent** | A current desktop browser string | The User-Agent that HTTP, HTTPS, and other cURL-based checks send. Leave it empty for the built-in default. |

<a id="using-service-check"></a>
## Use Service Check

Open **Console > Management > Service Checker**. The page has six tabs:
**Dashboard**, **Tests**, **CA certificates**, **Proxies**, **Credential**,
and **Curl return codes**.

The **Dashboard** shows cards for service health, a status grid, certificate
expiry, and, over the timespan you choose, availability, failed runs, response
time, the slowest checks, and the top offenders. Use the **Site** filter to
limit the cards to Cacti sites. Cacti remembers your layout, sites, and
refresh interval. When Intropage is installed, the cards are also available as
Intropage panels. Only users who hold **Service Check Admin** see data in them.

The **Tests** tab lists the checks. This screenshot shows synthetic data: one
disabled test, one in error, and several healthy ones.

![Test list with synthetic tests in several states][img-servcheck-tests]

The list has a regular expression search and the **State**, **Refresh**, and
**Checks** filters. The states are Error, Long duration, Warning, Failing, Ok,
and Disabled. Each row has icons to edit the test, enable or disable it, view
its history, view the last returned data, and view its graph. The bulk actions
are **Delete**, **Disable**, **Enable**, **Duplicate**, **Clear statistics**,
and **Clear log**.

### Add a service check

1. On the **Tests** tab, add a test.
2. Under **General Settings**, set **Service Check Name**, **How many
   attempts** (default 3), **Enable test** (default on), **Enable run script
   for this test** (default on), and **Poller**. The first successful attempt
   ends the check. If none succeeds, Servcheck records a failure.
3. Choose **Type of service**. The default is HTTP plaintext. The list shows
   the default port of each type. It includes HTTP and HTTPS, SMTP, IMAP, and
   POP3 (plain, STARTTLS, and encrypted), DNS and DNS over HTTPS, LDAP and
   LDAPS, FTP, TFTP, SCP, SMB and SMBS, MQTT, REST API (Basic, API key,
   OAuth2/Bearer, and cookie), SNMP get and walk, SSH command, and SFTP.
4. Enter **IP Address or DNS name of server**. Add `:port` to use another
   port. **Resolve DNS to Address** makes a name resolve to an address that you
   give.
5. Under **Service settings**, fill in the fields that apply to the type, such
   as **Credential**, **SNMP OID**, **SSH command**, **LDAP Search**, **DNS
   Name for Query**, **Path Part of URL**, **Proxy Server**, and **CA Chain**.
   Leave **Check Certificate** on. For a TLS test, also select **Check and
   notify Certificate expiration**, because expiry notices depend on it. See
   [Certificate and host key checks](#certificate-and-host-key-checks).
6. Under **Parameters**, set **How Often to Test** (every N poller runs),
   **Trigger** (how many times the service must be down before an alert),
   **Long duration alert**, and **Number of duration violations in a row**.
7. Under **Verification Strings**, set **Response Search String**, **Response
   Search String - Maintenance**, and **Response Search String - Failed**. The
   maintenance string marks a response that shows planned maintenance. The
   failed string alerts only when Servcheck finds it.
8. Under **Notification Settings**, set **Email notification** (default on),
   **Notify Format**, **Notification List**, **Notify Accounts**, **Extra
   Alert Emails**, **Notes**, and **External ID**.
9. Save the test. After the next poller cycle, check its **Status** and
   history.

Only test servers that you are allowed to test.

### Credentials, proxies, and CA chains

- **Credential** entries hold the secrets for tests. The types are user name
  and password, REST API (Basic, API key, OAuth2/Bearer, cookie), SNMP v1 or
  v2, SNMP v3, and SSH private key.
- **Proxies** hold a name, host name, HTTP port (default 80), HTTPS port
  (default 443), and an optional credential.
- **CA certificates** hold a name and a CA chain.

Servcheck encrypts credentials in the database with AES-256-GCM. The key is
stored in the same database, so a database dump or account with database
access can reach the credentials. Limit database access, encrypt backups, and
use accounts that have only the rights the check needs. Do not put real
credentials in notes, descriptions, or the test name.

### Certificate and host key checks

- **Check and notify Certificate expiration** is off by default. Turn it on
  per test, or Servcheck sends no expiry notices for that test.
- **Check Certificate** is on by default for new TLS tests. Leave it on.
  Turn it off only for a server you control that has a self-signed
  certificate, and only until you can add that certificate as a CA chain.
- Servcheck checks certificates against a bundled file of common root
  certificate authorities. For a private authority, such as one in a
  Microsoft Active Directory environment, upload the whole chain (the CA and
  its intermediate certificates) on the **CA certificates** tab and select it
  as **CA Chain** in the test.
- A plain HTTP test that redirects to HTTPS always checks the HTTPS server's
  certificate.
- Mail checks that use STARTTLS or implicit TLS negotiate only TLS 1.2 and
  1.3.
- SSH and SFTP tests check the server's host key before they send a
  credential. The first check records its SHA256 fingerprint in **SSH Host Key
  Fingerprint**, and later checks fail if the server presents another key.
  After a planned key change, clear the field or enter the new fingerprint.
  `ssh-keygen -lf` prints it. SCP tests check the key only when you enter a
  fingerprint, and they need cURL 7.80 or later to do so.
- MQTT checks use plaintext. A user name and password you give an MQTT test
  cross the network in clear text.

### Graph template

The `templates` directory has a data query and script server files for
graphing a test.

1. Copy `servcheck.xml` to the Cacti `resource/script_server` directory.
2. Copy `ss_servcheck.php` to the Cacti `scripts` directory.
3. Import `cacti_data_query_servcheck_plugin.xml` at **Console >
   Import/Export > Import Templates**.
4. Add the **Plugin Servcheck** data query to the device.

## Background processing

Servcheck hooks into the end of each poller cycle and starts
`poller_servcheck.php` in the background. The master process registers itself
so that only one copy runs per poller. It starts up to **Concurrent Check
Processes** `servcheck_process.php` children, each with a share of the enabled
tests, and waits for them. It skips a test that is not yet due or that has an
active maintenance schedule.

For each test, Servcheck stores the result, search result, duration,
certificate data, cURL code, and returned data in the log table, and updates
the statistics. It sends email for a state change, a change in the search
result, certificate expiration, and a long duration. With **Enable Command
Execution** on, it can also run the **Status Change Command**.

At the end of a run, the master process writes a `SERVCHECK STATS` line to the
Cacti log. On poller 1, it also deletes log entries older than **How long to
keep logs**, including those of deleted or disabled tests.

## Command-line tools

Run these as the Cacti poller user.

```text
usage: poller_servcheck.php [--debug] [--force]

--force    - Force all the service checks to run now. Run even if the job is disabled or set to run less frequently than every poller cycle
--debug    - Display verbose output during execution
```

```text
usage:
servcheck_process.php --id=N [--debug] [--force]

or:
servcheck_process.php --process=N [--debug] [--force]

--id=N      - The Test ID from the Servcheck database.
--process=N - This process then processes (total number of tests/max. process) tests.
--force     - Run even if the job is disabled or set to run less frequently than every poller cycle
--debug     - Display verbose output during execution
```

To debug one test, run `servcheck_process.php --id=<ID> --force --debug` from
the plugin directory.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| A certificate check fails for a private authority. | Servcheck does not know the authority. | Add the whole chain on the **CA certificates** tab and select it in the test. |
| POP3 or IMAP checks give wrong results. | cURL can return an incorrect result without credentials. | Enter a correct user name and password. |
| SMB or LDAP does not work. | The libcurl build lacks the protocol. | Use a libcurl built with it. |
| A test is slow or times out. | The default maximum duration is 3 seconds. | Raise **Long duration alert** on the test. The limit becomes that value plus 2 seconds. |
| A test never runs. | It is disabled, **How Often to Test** is long, or a maintenance schedule is active. | Check each, or run it with `--force`. |
| The log shows `Not Running Service Check process N because it is still running`. | A previous child process has not finished. | Wait, or find the slow test. |
| The tests download large files. | Download tests read the whole file. | Download only small text files. |

## Uninstall

Export or note the tests you need. Uninstalling drops the test, log, proxy, CA,
and credential tables, which deletes all of them, and removes the Intropage
panels. Then delete the `plugins/servcheck` directory.

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Servcheck repository](https://github.com/Cacti/plugin_servcheck)

[img-servcheck-tests]: images/plugin-servcheck-tests.png
[readme]: https://github.com/Cacti/plugin_servcheck/blob/main/README.md

---

Copyright (c) 2004-2026 The Cacti Group
