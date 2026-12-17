# WMI

The WMI plugin collects inventory and performance values from Windows devices
through Windows Management Instrumentation (WMI). You define named WQL
(WMI Query Language) queries, attach them to device templates, and give each
device an authentication account. Collector processes then run the due
queries in the background after each polling cycle and store the returned rows
in cache tables. Use this page if you administer Cacti and need those values
for Windows servers or workstations.

This page describes plugin version 2.0.2, the latest release. The plugin is
marked as under development and not for production use in the
[supported plugins](supported-plugins.md) list, and its own README carries the
same warning. Test it on a few devices before you roll it out. The plugin
stores the rows it collects in the `host_wmi_cache` table. It ships no graph
templates, so you build graphs from those values yourself.

## Requirements

- Cacti 1.2.29 or later and PHP 8.2 or later. The plugin refuses to install,
  upgrade, or enable on an older PHP version and writes the reason to the
  Cacti log.
- No other plugins.
- The MariaDB or MySQL server that Cacti uses. The `wmi_processes` table uses
  the MEMORY engine.
- The PHP binary set in **Settings > Paths > PHP Binary Path**. The poller
  hook uses it to start the collector.
- On a Linux Cacti server, the PHP `curl` and `dom` extensions. For Kerberos
  authentication only, PHP curl with GSS-API support and the MIT Kerberos
  client tools (`kinit`, from `krb5-workstation` or `krb5-user`). No `wmic`
  client or other WMI program is needed.
- On a Windows Cacti server, PowerShell.
- Windows devices that accept WinRM (Windows Remote Management). A Linux
  Cacti server needs an HTTPS listener on each device, as
  [Prepare the Windows devices](#prepare-the-windows-devices) describes.

The plugin picks its transport from the operating system of the Cacti server.
A Linux server uses WinRM over HTTPS on port 5986 unless you override it, and
the plugin always checks the certificate and host name. A Windows server uses
PowerShell with CIM cmdlets and is the only one that supports `PDH` counter
queries.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md), with these additions:

1. Copy the plugin into `plugins/wmi`. The directory name must be `wmi`, not
   `plugin_wmi`.
2. Install and enable the plugin.

Installation creates seven tables, adds two account columns to the Cacti
`host` table, registers the **WMI Management** realm, and creates the data
input methods **Get WMI Data** and **Get WMI Data (Indexed)**.

Disabling the plugin keeps its tables and data. Uninstalling it drops the
seven tables and deletes the graphs and data sources that use the two WMI data
input methods. The two data input methods and the two `host` columns stay in
the database. Back up the database before you uninstall. After you install the
plugin again, check the permissions of users other than admin, because the
realm is created anew.

## Permissions

| Realm | Allows |
| --- | --- |
| **WMI Management** | Opens `wmi_accounts.php` (the **Authentication** tab), `wmi_queries.php` (**WMI Queries**), and `wmi_tools.php` (**WMI Query Tool**). Also the only realm that can select a WMI account on a device. |

The **Template Editor** role also receives `wmi_queries.php`, so template
editors can define queries. Managing accounts and using the query tool
require **WMI Management**.

Only users with **WMI Management** see the **WMI Authentication Account**
field on a device. The plugin binds the account to the hostname the user
saved. If the hostname changes later, by the device page, bulk **Change Device
Options**, or any other route, the collector skips the device until a user
with **WMI Management** saves it again. This stops a user who can only edit
devices from sending stored credentials to a host of their choosing.

> **Warning:** Account passwords are stored reversibly (base64 of a
> serialized array), not encrypted, because the poller needs them in clear
> text. A database dump contains them. Limit database access to the Cacti
> service accounts, encrypt database backups, and protect `config.php`.

## Prepare the Windows devices

Do this on every Windows device before you add it to Cacti. The
[README](https://github.com/Cacti/plugin_wmi/blob/develop/README.md) has the
full PowerShell commands, a Group Policy rollout, and an undo script.

1. Use a dedicated Cacti account that is not an administrator.
2. Give the device a certificate whose subject alternative names include the
   name Cacti uses for the device, with the Server Authentication purpose.
   An IP address works only if the certificate lists that address.
3. Start the WinRM service and create an HTTPS listener on port 5986.
   Allow the Cacti server through the Windows firewall. The HTTP listener on
   port 5985 is not used.
4. Make the account a member of **Remote Management Users** and **Performance
   Monitor Users**, and grant it **Enable Account** and **Remote Enable** on
   each WMI namespace you query.
5. For **Basic** authentication with a local account, also enable Basic on the
   device. **Negotiate** and **Kerberos** are on by default.

On the Cacti server, make the device certificates trusted. Either add the
issuing CA to the system trust store, or put the PEM certificates in one file
readable by the web server and poller users and set **WinRM CA Certificate
File**. For Kerberos, configure `/etc/krb5.conf` for the realm, enter the
account as `user@REALM`, and use fully qualified device names.

## First use

1. Open **Console > Data Collection > WMI Queries** and select **Add**.
2. Enter a **Name**, a **Namespace** such as `root\cimv2`, and a **Query**
   such as `SELECT Caption,Version FROM Win32_OperatingSystem`. Check
   **Enabled** and select **Create**. The query appears in the list.
3. Select the **Authentication** tab and add an account with the **Username**
   (include the domain if needed) and **Password** of the Windows account.
   Select **Create**. The account appears in the **WMI Accounts** list.
4. Open **Console > Utilities > WMI Query Tool**. Enter the device in
   **Host**, the **Username** and **Password**, the **Namespace**, and the
   query in **Command**, then select **Run**. The **Query Results** box shows
   the columns and the first one or two rows. If you get an error instead, see
   [Troubleshooting](#troubleshooting).
5. Open **Console > Templates > Device**, edit the template of your
   Windows devices, choose the query under **Add WMI Query** in **Associated
   WMI Queries**, and select **Add**. The query appears in the list.
6. Open **Console > Management > Devices**, edit a Windows device, choose the
   account in **WMI Authentication Account** under **WMI Account Options**,
   and save. The section **Associated WMI Queries** now shows each query of
   the template with the status **WMI Query Exists** or **WMI Query Does Not
   Exist**. Until the next poll, every query shows **WMI Query Does Not
   Exist**.
7. Wait for the next polling cycle. The **Last Poll** column of the query on
   **WMI Queries** gets a date, and rows appear in `host_wmi_cache`.

A device is polled only when it has an account selected, is not down or
disabled, and its template has an enabled query whose frequency has elapsed
since the query last started.

<a id="using-wmi"></a>
<a id="queries"></a>
<a id="authentication-accounts"></a>
<a id="device-templates-and-devices"></a>
<a id="wmi-query-tool"></a>
## Daily tasks

### Review query health

**WMI Queries** lists each query with the columns **Name**, **ID**,
**Frequency**, **Namespace**, **WQL Query**, **Primary Key**, **Polled
Devices**, **Last Poll**, **Failing Devices**, **Timeouts**, and **Most Recent
Error**. Use the search box, the row count, and the **Has Graphs** switch to
narrow the list. A query that fails keeps its previous cached values, and
the plugin purges cached rows that the device stopped returning.

![WMI Queries list with five example queries](images/plugin-wmi-queries.png)

### Change queries and accounts

Select a name in the **WMI Queries** or **WMI Accounts** list to edit it. To
delete several, select the rows, choose **Delete**, and confirm.

An account has a **Name**, **Username**, **Password**, and three WinRM
fields.

| Field | Default | Effect |
| --- | --- | --- |
| **WinRM Transport** | **Use Server Default** | **HTTP** or **HTTPS** for this account. A Linux Cacti server accepts only **HTTPS**. |
| **WinRM Port Override** | blank | Port for this account. Blank uses the server setting, then the Windows default. |
| **WinRM Authentication** | **Use Server Default** | **Negotiate**, **Kerberos**, or **Basic (HTTPS only)**. |

### Test a query

The **WMI Query Tool** runs a query against a host before you save it. Besides
**Run**, it has **Clear**, **Queries** (a list of common queries), **Help**
(WinRM setup hints), and **Add** (creates a WMI query from the current one).
The **Host** can be an IPv4 address, an IPv6 address, or a host name.

## Settings

The plugin adds these settings to **Console > Configuration > Settings >
Misc**, under **WMI Settings**.

| Setting | Default | Effect |
| --- | --- | --- |
| **Enable WMI Data Collection** | on | None yet. No code reads this setting, so clearing it does not stop collection. Disable the plugin to stop it. |
| **Concurrent Processes** | 10 Processes | Most collector processes that run at once, from 1 to 50. |
| **Auto Create WMI Queries** | on | None yet. The hook that reads it does nothing, so queries are not created when you create or save a device. |
| **Use WinRM over HTTPS** | on | Default for accounts set to **Use Server Default**. A Linux Cacti server supports HTTPS only. |
| **WinRM Port Override** | blank | Default port for accounts that inherit server settings. Blank uses the Windows default, 5986 for HTTPS. |
| **WinRM Authentication** | Negotiate | Default for accounts that inherit server settings: **Negotiate**, **Kerberos**, or **Basic (HTTPS only)**. **Basic** needs HTTPS. |
| **WinRM CA Certificate File** | blank | PEM file with the CAs that issued the device certificates. Blank uses the system trust store of the Cacti server. |

### Query fields

| Field | Default | Effect |
| --- | --- | --- |
| **Name** | none | Display name, up to 64 characters. |
| **Collection Frequency** | 5 Minutes | How often the query runs on a device. Choices run from 1 Minute to 1 Day. |
| **Enabled** | off | Whether devices that use the query poll it. A query that is not enabled never runs. |
| **Namespace** | none | A WMI namespace, or `PDH` to collect native performance counter paths. |
| **Query** | none | WQL, up to 1024 characters. For `PDH`, one counter path per line, at most 64. |
| **Primary Key** | none | The column that identifies each row when a query returns several. Separate several columns with a comma. |

`PDH` queries need a Windows Cacti server. On a Linux Cacti server, query the
`Win32_PerfFormattedData_*` classes with WQL instead.

<a id="background-processing"></a>
## How collection works

On the main poller, the plugin starts `poller_wmi.php -M` in the background
after each polling cycle. This master process:

1. Removes `wmi_processes` rows older than one hour. If any row remains, it
   prints a warning and stops.
2. Selects devices that are not down and not disabled, have an account, and
   have an enabled query whose frequency has elapsed.
3. Starts one child process per device, at most **Concurrent Processes** at a
   time.
4. Waits for the children, for at most one hour, and writes a `WMI STATS` line
   to the Cacti log.

Each child runs the due queries and stores the rows in `host_wmi_cache`.

<a id="command-line-tools"></a>
## Command-line scripts

`poller_wmi.php` is in the plugin directory, and the poller starts it. It needs
a working Cacti installation. Write each value after an equals sign, as in
`--host-id=12`.

| Option | Meaning |
| --- | --- |
| `-M` | Master run. Polls every device that is due. |
| `--host-id=N` | Child run for one device. |

To poll one device by hand, run this from the Cacti directory as the poller
user, with the device ID in place of `12`:

```sh
php plugins/wmi/poller_wmi.php --host-id=12
```

`script/wmi-script.php` is a script server entry point that runs a saved WMI
query by name. The sample resource
`templates/resource/script_server/exchange_messages.xml` uses it. The plugin
does not import the sample, and it needs a saved query named
`exchangemessages`.

## Upgrade notes

Replace the plugin files, then run the Cacti database audit and upgrade, which
runs the plugin upgrade. When you upgrade from a version before 2.0 on a Linux
Cacti server:

- The `wmic` transport and its **WMI Client (wmic) Path** setting are gone.
  The upgrade deletes the setting. Remove the `wmic` package if nothing else
  uses it.
- Queries run over WinRM HTTPS only. Prepare every Windows device first.
  Devices that answered only DCOM fail with a connection error until you do.
- The upgrade turns on **Use WinRM over HTTPS** unless you saved a value
  before. An account that is set to **HTTP**, or a saved **off**, fails with
  `WinRM from a Linux Cacti server requires HTTPS` until you select HTTPS.
- The upgrade confirms each existing account for the current hostname of its
  device.

## Troubleshooting

Messages use the `WMI` tag in the Cacti log, and the query tool and the **Most
Recent Error** column show the `ERROR:` messages.

| Message or symptom | Cause | Action |
| --- | --- | --- |
| `WARNING: Another WMI Collector is still running!  Exiting` (printed in a manual run, not logged) | `wmi_processes` has rows from a running or killed collector. | Wait. The next master run removes rows older than one hour. |
| `WARNING: Gave up waiting for WMI collectors after 3600 seconds` | A collector ran longer than one hour. | Narrow the query or lower the load on the device. |
| `WARNING: Errored WMI Query[id] for Device [id]` | The query failed. | Read **Most Recent Error** on **WMI Queries**. |
| `WARNING: WMI Device[id] experienced N WMI Errors ...` | One or more queries of the device failed. | Raise the device logging level to High to see each error. |
| `ERROR: WinRM from a Linux Cacti server requires HTTPS ...` | The account or the setting selects HTTP. | Select HTTPS. |
| `ERROR: The WinRM HTTPS certificate is not trusted or does not match the host name ...` | The Cacti server does not trust the certificate, or the device hostname is not in it. | Trust the CA, set **WinRM CA Certificate File**, and make the hostname match a name in the certificate. |
| `ERROR: Unable to connect to WinRM over HTTPS ...` | No HTTPS listener, a firewall, or the wrong port. A dropping firewall shows a timeout. | Check the listener, the firewall rule, and **WinRM Port Override**. |
| `ERROR: WinRM authentication failed (HTTP 401) using Negotiate` or `Kerberos` | Wrong user name or password, an account that may not use WinRM, a restrictive NTLM policy, or, for Kerberos, no ticket. | Check the account and its **Remote Management Users** membership. For Kerberos, use the fully qualified name, check `/etc/krb5.conf`, and check PHP curl for GSS-API support. |
| `ERROR: Kerberos login failed: ...` | `kinit` rejected the account. | Fix the account or the realm configuration. |
| `WinRM fault: ... access denied` | The account lacks rights on the WMI namespace. | Grant **Enable Account** and **Remote Enable** on the namespace. |
| A performance query succeeds with no rows. | The account is not in **Performance Monitor Users**. | Add it to the group. |
| `WinRM fault: Invalid class` or `Invalid namespace` | The class or namespace does not exist on that Windows version. | Check the names in the query. |
| `ERROR: WinRM did not respond within 120 seconds`, or the response exceeds 16 MiB | The device or the query is too slow or too large. | Narrow the query, or select fewer columns or rows. |
| `ERROR: The WMI account of this device is not confirmed for host ...` or `WMI account is not confirmed for this hostname` | The device hostname changed after an account was assigned. | A user with **WMI Management** saves the device again. |
| A device is never polled. | No account, device down or disabled, template without the query, or query not enabled. | Check each in turn. |

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin repository](https://github.com/Cacti/plugin_wmi) and its
  [README](https://github.com/Cacti/plugin_wmi/blob/develop/README.md)

---

Copyright (c) 2004-2026 The Cacti Group
