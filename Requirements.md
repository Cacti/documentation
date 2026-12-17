# Requirements

This page lists what a server needs before you install or upgrade Cacti
1.3, the unreleased `develop` branch that this manual describes. For released
Cacti 1.2, use the [1.2.x manual][manual-12]. Compare this page with
`composer.json` of the revision you deploy, because
a development branch can change. To see what changed since 1.2, read
[Version-Specific Release Notes](Version-Specific-Release-Notes.md).

## Supported operating systems

Platform guidance checked on 26 October 2026. Use the current security-updated
point release of a vendor-supported stable branch. Vendor support does not
certify every Cacti, PHP, database, or third-party binary combination.

| Operating system | Versions used for installation guidance | Installation guide |
| --- | --- | --- |
| RHEL | Current supported minor release of 9 or 10 | [Apache][lamp], [nginx][lemp]; lifecycle: [Red Hat][os-rhel] |
| Rocky Linux | Current minor release of 9 or 10 | [Apache][lamp], [nginx][lemp]; lifecycle: [Rocky][os-rocky] |
| AlmaLinux | Current minor release of 9 or 10 | [Apache][lamp], [nginx][lemp]; lifecycle: [AlmaLinux][os-alma] |
| Ubuntu Server | 24.04 LTS, 26.04 LTS, or 26.10 | [Apache][deb], [nginx][ubuntu-lemp]; lifecycle: [Ubuntu][os-ubuntu] |
| Debian | 13 stable; 12 only with applicable Debian LTS coverage | [Apache][deb]; lifecycle: [Debian][os-debian] |
| FreeBSD | 14.5-RELEASE or 15.1-RELEASE, with current patches | [FreeBSD section][bsd]; lifecycle: [FreeBSD][os-freebsd] |
| Windows Server | 2022 or 2025, with current updates | See [Windows](#windows) below; lifecycle: [Server 2022][os-win22], [Server 2025][os-win25] |

Check the linked lifecycle information before deployment; LTS coverage can
exclude architectures or packages. A supported operating system with PHP
below 8.3 is not ready for installation. The PHP versions that the guides
rely on:

| Distribution | PHP from the distribution | Usable without another repository |
| --- | --- | --- |
| Debian 12 | 8.2 | No |
| Debian 13 | 8.4 | Yes |
| Ubuntu 24.04 LTS | 8.3 | Yes |
| Ubuntu 26.04 LTS | 8.5 | Yes |
| RHEL, Rocky Linux, AlmaLinux 9 | 8.3 from the `php:8.3` module stream | Yes, after you enable the stream |
| RHEL, Rocky Linux, AlmaLinux 10 | 8.3 from AppStream, without module streams | Yes |

The PHP versions come from the package indexes of each release, checked in
containers in December 2026. Do not use a beta operating system or an
expired point release.

### Windows

Cacti 1.3 supports Windows Server. CI tests the PHP extensions, RRDtool, and
the script server on Windows. It has not tested a complete installation, so
try the procedure on a test server first. See [Installing Under
Windows](Installing-Under-Windows.md).

## Software requirements

| Component | Requirement for Cacti 1.3 |
| --- | --- |
| Web server | Apache, nginx, or IIS with FastCGI, running PHP |
| PHP | PHP 8.3 or later in the PHP 8 series (`^8.3` in Composer) |
| Database | MySQL 8.4 or later, or MariaDB 10.11 or later. The installer raises a warning for older versions. |
| RRDtool | 1.5 or later. Cacti 1.2 also offered 1.3 and 1.4 as a setting. |
| FPing | Required: the installer's **Critical Binary Locations and Versions** step reports an error when the **FPing Binary Path** file does not exist. |
| Net-SNMP tools | `snmpwalk`, `snmpget`, `snmpbulkwalk`, `snmpgetnext`, and `snmptrap`. The installer checks each path. |
| Spine | Optional; use a version compatible with Cacti and its runtime libraries |
| Composer | Required to prepare a source checkout. Not needed for a release package that already contains `include/vendor`. |

The PHP requirement comes from the [dependency manifest][manifest] and the
[runtime minimum][constants]. The database values are the [installer
recommendations][checks], not a certification of every vendor release.

### PHP extensions

Cacti checks the command line (CLI) and web PHP environments separately.
Enabling an extension in one PHP configuration does not enable it in the
other. Two lists apply, and they overlap.

Both lists apply. The Composer manifest requires `dom`, `mysqlnd`, `Phar`,
and `sqlite3` in addition to the installer's list. The installer checks, in
both PHP environments:

- `ctype`, `curl`, `date`, `filter`, `gd`, `gmp`, `hash`, `intl`, `json`,
  `ldap`, `mbstring`, `openssl`, `pcre`, `PDO`, `pdo_mysql`, `session`,
  `simplexml`, `sockets`, `spl`, `standard`, `xml`, and `zlib`.
- On Unix, `posix` and, for the CLI only, `pcntl`. Composer does not check
  these two.
- On Windows, `com_dotnet` instead.

The installer lists `snmp`, `gettext`, and the GD TrueType functions as
optional. Some modules are built into PHP. Run `php -v`, `php --ini`, and
`php -m` for the CLI, then check web PHP in the installer.

The PHP SNMP extension is optional. Net-SNMP tools are still needed for
collection paths such as some SNMPv3 and bulk requests. Configure their paths
and verify that the web and collector accounts can run them.

### Composer and source deployments

A source checkout needs its locked PHP dependencies. Run these commands from
the Cacti source root as the deployment owner; never run `composer update`
during an installation or upgrade, and do not bypass the platform check:

```console
composer install --no-dev
composer check-platform-reqs --no-dev
```

A release package can already contain `include/vendor/autoload.php`; verify
its platform checks and the release's instructions. If the installer reports
missing dependencies, see [Run the
installer](General-Installing-Instructions.md#run-the-installer) for
`cli/prepare_install.sh`.

## Hardware sizing

Size from the polling interval, data sources, retention profiles, and
measured storage latency, not from the device count. See [Size a
Collector](Size-a-Collector.md).

## Database configuration

Use `utf8mb4` with the `utf8mb4_unicode_ci` collation, grant the application
account `SELECT` on `mysql.time_zone_name`, and load the timezone data; see
[Configure MySQL or
MariaDB](General-Installing-Instructions.md#configure-mysql-or-mariadb).
Changing server defaults does not convert existing tables; plan any
conversion of an installed database separately.

Start with the vendor's defaults and review the installer's checks for your
engine and version. Size global and per-connection buffers together with PHP
and operating-system memory. Estimate Spine's connection demand as:

```text
total_connections = total_processes * (total_threads + script_servers + 1)
```

Allow more connections for web requests, plugins, and maintenance. Keep
InnoDB doublewrite protection enabled, and review the durability
consequences before you change commit flushing. Removed settings can prevent
startup: MySQL 8 no longer accepts `innodb_file_format`,
`innodb_large_prefix`, or `innodb_additional_mem_pool_size`, and MariaDB 10.6
removed `innodb_buffer_pool_instances`. Validate settings against the
[MySQL reference][mysql] or [MariaDB reference][mariadb].

## Accounts and platform controls

Give the web and collector accounts only the access that [Hardening a Cacti
Installation](Hardening-Cacti-Installation.md) lists, and keep SELinux,
AppArmor, and container confinement on while you install.

[manual-12]:<https://github.com/Cacti/documentation/tree/1.2.x>
[manifest]:<https://github.com/Cacti/cacti/blob/develop/composer.json>
[constants]:<https://github.com/Cacti/cacti/blob/develop/include/global_constants.php>
[checks]:<https://github.com/Cacti/cacti/blob/develop/lib/utility.php>
[lamp]: Install-Under-Enterprise-Linux-LAMP.md
[lemp]: Install-Under-Enterprise-Linux-LEMP.md
[deb]: Installing-Under-Ubuntu-Debian.md
[ubuntu-lemp]: Installing-Under-Ubuntu-LEMP.md
[bsd]: General-Installing-Instructions.md#freebsd
[mysql]:<https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html>
[mariadb]:<https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables>

[os-rhel]:<https://access.redhat.com/support/policy/updates/errata>
[os-rocky]:<https://docs.rockylinux.org/releases/>
[os-alma]:<https://wiki.almalinux.org/release-notes/>
[os-ubuntu]:<https://ubuntu.com/about/release-cycle>
[os-debian]:<https://www.debian.org/releases/>
[os-freebsd]:<https://www.freebsd.org/security/>
[os-win22]:<https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2022>
[os-win25]:<https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2025>

---

Copyright (c) 2004-2026 The Cacti Group
