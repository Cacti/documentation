# Requirements

Choose requirements for the code you plan to install. The latest published
1.2 release is [1.2.31][release]. The [1.2.x maintenance branch][branch]
identifies itself as 1.2.32 and has newer dependencies. The
[development manual][development] covers the separate `develop` branch.

## Supported operating systems

Platform guidance checked on 26 October 2026. Use the current security-updated
point release in a vendor-supported stable branch. The examples below target
these maintained operating systems; vendor OS support does not certify every
Cacti, PHP, database, or third-party binary combination.

| Operating system | Versions used for installation guidance | Lifecycle source |
| --- | --- | --- |
| RHEL | Current supported minor release of 9 or 10 | [Red Hat lifecycle][os-rhel] |
| Rocky Linux | Current minor release of 9 or 10 | [Rocky releases][os-rocky] |
| AlmaLinux | Current minor release of 9 or 10 | [AlmaLinux releases][os-alma] |
| Ubuntu Server | 24.04 LTS, 26.04 LTS, or 26.10 | [Ubuntu lifecycle][os-ubuntu] |
| Debian | 13 stable; 12 only with applicable Debian LTS coverage | [Debian lifecycle][os-debian] |
| FreeBSD | 14.5-RELEASE or 15.1-RELEASE, with current patches | [FreeBSD security support][os-freebsd] |
| Windows Server | 2022 or 2025, with current updates | [Server 2022][os-win22], [Server 2025][os-win25] |

Check the linked lifecycle information before deployment. LTS coverage can
exclude architectures or packages. Use a maintained PHP and database version
that also meets this Cacti branch's requirements. A supported OS with an
incompatible default PHP version is not ready for installation. Do not use a
beta OS or an expired point release for these procedures.

## Software requirements

| Component | Released 1.2.31 | Current 1.2.x checkout |
| --- | --- | --- |
| PHP | 8.0–8.5 for the bundled dependencies | 8.2–8.5 for the locked dependencies |
| Database | The installer recommends MySQL 5.6+ or MariaDB 10.0+ | MySQL 8.0+ or MariaDB 10.5+ |
| RRDtool | 1.3 minimum, 1.5+ recommended for `DCOUNTER`, `DDERIVE`, and `--skip-past-updates` | 1.7+ |
| Net-SNMP command-line tools | 5.5+ | 5.9+ |

Both versions need a PHP-capable web server, such as Apache, nginx with
PHP-FPM, or IIS with FastCGI, and a PHP binary for the scheduled poller.
Spine is optional. Choose a Spine release compatible with your Cacti version.
The installer still compares PHP with 5.4.0. The bundled autoloader enforces
the higher PHP minimum shown above. Both ship HTML Purifier versions whose
declared PHP support ends at 8.5. Composer reports PHP 8.6 as incompatible
with the current lock file. [Release dependencies][release-libs] ·
[Branch lock file][branch-lock]

Use the selected operating system's supported packages and their security
updates. Check the [PHP lifecycle][php-support], [MySQL
lifecycle][mysql-support], and [MariaDB maintenance policy][mariadb-support]
when choosing dependencies. Vendor maintenance alone does not establish
compatibility with every Cacti release or plugin. Test the intended combination
before production upgrades.

## PHP configuration and extensions

The [released extension checks][extensions] cover CLI and web PHP separately.
Required modules include `ctype`, `date`, `filter`, `gd`, `gmp`, `hash`,
`intl`, `json`, `ldap`, `mbstring`, `openssl`, `pcre`, `PDO`, `pdo_mysql`,
`session`, `simplexml`, `sockets`, `spl`, `standard`, `xml`, and `zlib`, with
`posix` and `pcntl` on Unix and `com_dotnet` on Windows. The installer checks
`pcntl` in CLI PHP only; the Unix polling daemon uses it to fork. The installer
also reports `snmp`, `gettext` and the `gd` TrueType functions as optional.

The [release manifest][release-composer] also requires `dom`, `mysqlnd`,
`Phar`, and `sqlite3`. The [maintenance-branch manifest][branch-composer]
adds `iconv`. Both manifests declare the Unix process extensions `pcntl`
and `posix` unconditionally. On Windows the Cacti installer checks `com_dotnet`.
The release ships its PHP libraries. On a Unix checkout of the 1.2.x
maintenance branch with Composer available, run the following check from the
Cacti root. It compares the installed CLI environment with `composer.lock`.

```sh
composer check-platform-reqs --lock --no-dev
```

The installer recommends a `memory_limit` of at least 400M, a
`max_execution_time` of at least 60 seconds, and a valid `date.timezone`.

Check `php -v`, `php --ini`, and `php -m`, then inspect the web environment in
the installer. Modules built into PHP do not need an extra extension load. The
PHP SNMP extension is optional; external Net-SNMP tools are needed for
collection paths that the extension does not handle. In 1.2.31 this includes
all SNMPv3 requests. In the 1.2.x branch it includes SNMPv3 requests that use a
context or engine ID, hex output, walks when `snmpbulkwalk` is present, and
authentication or privacy protocols the extension rejects. Configure executable
paths and verify them under the actual collector and web accounts.

## Database configuration

Create a dedicated application database and account. Use `utf8mb4` and
`utf8mb4_unicode_ci` consistently. Load timezone information and grant `SELECT`
on `mysql.time_zone_name`; the grant alone does not populate it.

Use the installer's version-aware recommendations and the database vendor's
configuration reference. Do not paste one `my.cnf` block onto every server.
Removed variables can prevent startup, and global or per-connection buffers can
exhaust memory when sized without accounting for concurrency.

Estimate Spine's connections as:

```text
total_connections = total_processes * (total_threads + script_servers + 1)
```

Allow headroom for web requests, plugins, maintenance, and other clients.
Inspect storage engines before sizing memory-table limits. Keep InnoDB
doublewrite protection enabled unless the storage or database provides atomic
writes. The installer recommends turning it off only on MariaDB 10.2.4 and
later with `innodb_use_atomic_writes` on. Storage advertised as SSD does not by
itself provide atomic page writes. Review durability before changing commit
flushing, and do not disable strict SQL modes as a setup shortcut.

Refer to the [MySQL configuration reference][mysql-variables] or
[MariaDB InnoDB reference][mariadb-variables] for the exact installed version.
For backups, pause writers and account for nontransactional tables as well as
RRD files; see [Upgrading Cacti](Upgrading-Cacti.md).

## Resources and permissions

Size CPU, RAM, storage, and database connections from representative polling
and graphing load. Account for data-source count, polling interval, retention,
collector threads, concurrent users, and storage latency. Device count alone is
not a capacity guarantee. Monitor polling duration and graph freshness.

Keep executable code owned by an administrator. Give web and collector accounts
access only to their required tools, configuration, and runtime paths. Restrict
temporary installation/import write permissions afterward. Keep credentials,
CSRF secrets, RRDs, private caches, and backups inaccessible over HTTP.
Configure platform security controls for the operations needed; do not disable
them globally to complete installation.

[release]: <https://github.com/Cacti/cacti/releases/tag/release/1.2.31>
[release-composer]:<https://github.com/Cacti/cacti/blob/release/1.2.31/composer.json>
[release-libs]:<https://github.com/Cacti/cacti/blob/release/1.2.31/include/vendor/composer/installed.json>
[branch]: <https://github.com/Cacti/cacti/tree/1.2.x#requirements>
[branch-lock]: <https://github.com/Cacti/cacti/blob/1.2.x/composer.lock>
[branch-composer]: <https://github.com/Cacti/cacti/blob/1.2.x/composer.json>
[development]:<https://github.com/Cacti/documentation/tree/develop>
[extensions]:<https://github.com/Cacti/cacti/blob/release/1.2.31/lib/utility.php>
[php-support]:<https://www.php.net/supported-versions.php>
[mysql-support]:<https://www.mysql.com/support/supportedplatforms/database.html>
[mariadb-support]:<https://mariadb.org/about/maintenance-policy/>
[mysql-variables]:<https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html>
[mariadb-variables]:<https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables>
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
