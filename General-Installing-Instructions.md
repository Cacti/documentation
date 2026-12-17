# General Installing Instructions

This page holds the steps that are the same on every Unix-like system when you
install Cacti 1.3 (the unreleased `develop` branch) from source: packages,
the database, the Cacti configuration, the installer, and scheduling. The
platform guides cover what differs by system and send you here for the shared
steps. Read [Requirements](Requirements.md) first.

To upgrade, use [Upgrading Cacti](Upgrading-Cacti.md). For a package-managed
Cacti, follow the package maintainer's procedure instead of overlaying source
files.

## Choose a platform guide

| System | Web server | Guide |
| --- | --- | --- |
| RHEL, Rocky Linux, AlmaLinux | Apache | [Enterprise Linux with Apache][lamp] |
| RHEL, Rocky Linux, AlmaLinux | nginx | [Enterprise Linux with nginx][lemp] |
| Ubuntu, Debian | Apache | [Ubuntu or Debian with Apache][debian] |
| Ubuntu | nginx | [Ubuntu with nginx][ubuntu-lemp] |
| FreeBSD | Apache or nginx | [FreeBSD](#freebsd) on this page |
| Windows Server | IIS or Apache | [Installing Under Windows](Installing-Under-Windows.md) |

Each platform guide is a complete, ordered procedure that sends you to
[Install and configure Cacti](#install-and-configure-cacti) for the steps
that are the same everywhere.

## Conventions on these pages

- Run commands as `root` unless a step says otherwise. To run a command as
  the web server account, use `runuser -u www-data -- COMMAND`, with `apache`
  on Enterprise Linux. Minimal images have no `sudo`.
- `cacti.example.com` and `/var/www/html/cacti` are examples. Replace them
  everywhere, including in the web server configuration.

<a id="required-packages-for-most-operating-systems"></a>
<a id="base-os"></a>
<a id="database"></a>
<a id="php-modules"></a>
## Required packages

The platform guides give the package names. Every installation needs:

- A web server (Apache, nginx, or IIS) with PHP 8.3 or later for the web and
  the CLI, with the [extensions](Requirements.md#php-extensions)
- A MariaDB or MySQL server
- RRDtool, and the Net-SNMP command-line tools for SNMP collection that
  PHP's SNMP extension does not cover
- FPing, which the installer's **Critical Binary Locations and Versions**
  step requires
- Git and Composer, to fetch the source and its locked PHP dependencies
- `cron`, unless you use the `cactid` service

Spine, the optional compiled poller, has its own requirements; see
[Spine](Spine.md).

### Containers

Use an unprivileged container with its normal security profile. When an ICMP,
socket, or filesystem permission fails, adjust only that capability or
policy; do not make the container privileged.

<a id="systems-using-php-fpm"></a>
### PHP-FPM

After you change PHP configuration, restart the actual FPM service. Service
names carry the PHP version, for example `php8.5-fpm` on Ubuntu. List them
with `systemctl list-unit-files 'php*-fpm.service'`, and confirm that the
socket path and permissions match the web server handler.

## Configure PHP

Edit the PHP configuration files that the web server and the command line
read. The platform guides name them; they are often different files. Set the
same values in both:

| Setting | Value | Why |
| --- | --- | --- |
| `date.timezone` | Your zone, for example `America/Detroit` | The installer lists a missing timezone as a recommendation |
| `memory_limit` | `800M` or more | The installer recommends at least 800 MB |
| `max_execution_time` | `60` or more | The installer recommends at least 60 seconds |

Leave other settings at the distribution defaults unless the installer
recommends a change. See the [PHP configuration instructions][php-config].

<a id="configure-the-webserver-apache"></a>
<a id="configure-the-web-server-apache"></a>
## Configure the web server

Directories that hold logs, RRD files, scripts, and command-line tools must
never be reachable over HTTP. Apache protects most of them only when
`AllowOverride` lets it read Cacti's shipped `.htaccess` files. nginx and IIS
never read them. The platform guides give a tested configuration. Whatever
server you use, it must:

- Serve Cacti over HTTPS. See [Cacti SSL
  Configuration](Cacti-SSL-Configuration.md).
- Run PHP files instead of showing their source.
- Deny `bin`, `cli`, `contrib`, `log`, `mibs`, `rra`, `scripts`, `tests`,
  `service`, and the `boost`, `mibcache`, `realtime`, and `spikekill`
  subdirectories of `cache`.
- Deny `include/config.php` and its copies, and PHP files under
  `include/vendor`. Keep static files under `include/vendor` reachable.
- Deny hidden files and directories such as `.git`, and `build`,
  `changelog.d`, and `docker`. Never deny `docs`: Help opens pages from it.

Cacti ships `.htaccess` files for the private directories in the list above,
but none for `service`, `include/config.php`, `include/vendor`, or hidden
files. Debian and Ubuntu
set `AllowOverride None` for `/var/www/`, so the shipped files do nothing
there until you allow overrides. Verify the protection with a request:
`/cacti/log/` must return 403. Restrict access to administrators until
installation ends.

### Local Help pages

Help opens pages from `www.cacti.net`. With **Local Page Help Only**
selected, it opens `.html` files from the `docs` directory and falls back to
`.md` files. Apache shows `.md` files as text; nginx has no type for them, so
a browser downloads them. Build the HTML manual into `docs`, or add this
location to the nginx server block, after the rules that deny private paths
and before the PHP handler:

```nginx
location ~ ^/cacti/docs/.+\.md$ { default_type text/plain; charset utf-8; }
```

<a id="configure-mysqlmariadb"></a>
## Configure MySQL or MariaDB

Secure the database server with your distribution's procedure. Do not put
passwords on a command line. Use the administrator authentication method that
the package configures; some packages let the operating system `root`
account connect over a local socket without a password.

1. Load timezone information into the `mysql` database. Cacti requires it.
   The utility is `mysql_tzinfo_to_sql` on MySQL and `mariadb-tzinfo-to-sql`
   on current MariaDB packages. Some packages, such as the one on Ubuntu
   26.04, ship only the `mariadb-` name:

   ```sh
   mariadb-tzinfo-to-sql /usr/share/zoneinfo | mariadb mysql
   ```

2. In the `[mysqld]` section of the server configuration file that the
   platform guide names, set the character set and collation that the
   installer checks, then restart the database server:

   ```ini
   character-set-server=utf8mb4
   collation-server=utf8mb4_unicode_ci
   ```

Follow the other recommendations that the installer makes for your server
version. Do not copy a fixed `my.cnf` block from another server. Keep InnoDB
doublewrite protection enabled.

### Galera and other clusters

On `develop`, six tables use the `MEMORY` storage engine: `automation_ips`,
`automation_processes`, `data_source_stats_hourly_last`, `poller_output`,
`poller_output_boost_local_data_ids`, and `poller_output_boost_processes`.
Cluster replication does not copy `MEMORY` tables. If Cacti connects to one
node only, skip this section.

If Cacti connects through a load-balanced address, remove all nodes but one
from rotation during installation and upgrade. For Galera clustering:
convert the tables, check the engines, the replication state, and a
successful poll before you restore load balancing. For tested layouts, see
[Database High Availability](Database-High-Availability.md).

```sql
USE cacti;
ALTER TABLE `automation_ips` ENGINE=InnoDB;
ALTER TABLE `automation_processes` ENGINE=InnoDB;
ALTER TABLE `data_source_stats_hourly_last` ENGINE=InnoDB;
ALTER TABLE `poller_output` ENGINE=InnoDB;
ALTER TABLE `poller_output_boost_local_data_ids` ENGINE=InnoDB;
ALTER TABLE `poller_output_boost_processes` ENGINE=InnoDB;
```

<a id="enterprise-linux"></a>
## Enterprise Linux repositories and SELinux

### Enable repositories

PHP 8.3 or later is required. EL 9 provides it as a module stream; EL 10
provides PHP packages without streams. Do not use this procedure to switch
streams on an existing server.

1. On EL 9, enable the streams (see the [RHEL 9.6 release
   notes][php-stream]). On EL 10, do not run `dnf module`; check what
   AppStream offers:

   ```sh
   dnf module list php mariadb
   dnf module enable -y php:8.3 mariadb:10.11   # EL 9 only
   dnf info php-fpm mariadb-server              # EL 10
   ```

2. `fping` and `composer` come from EPEL. On Rocky Linux and AlmaLinux, run
   `dnf install -y epel-release`. On RHEL, follow the [EPEL
   instructions][epel]. Instead of EPEL Composer, you can use the [official
   installer][composer].

<a id="set-selinux-contexts"></a>
### Set SELinux contexts

Keep SELinux enforcing; do not use `setenforce 0`. Files under
`/var/www/html` are labeled `httpd_sys_content_t`, which PHP can read but not
write. Label the runtime directories as writable. The `semanage` command
comes from `policycoreutils-python-utils`:

```sh
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/cacti/rra(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/cacti/log(/.*)?'
semanage fcontext -a -t httpd_sys_rw_content_t '/var/www/html/cacti/cache(/.*)?'
restorecon -Rv /var/www/html/cacti
```

The installer also writes four other directories (see [Configure
access](#configure-access-and-complete-installation)). Give them the same
label before you run it:

```sh
cd /var/www/html/cacti
for d in resource/snmp_queries resource/script_server \
  resource/script_queries scripts; do
  semanage fcontext -a -t httpd_sys_rw_content_t "$PWD/$d(/.*)?"
done
restorecon -Rv resource scripts
```

After the installer finishes, remove that label:

```sh
cd /var/www/html/cacti
for d in resource/snmp_queries resource/script_server \
  resource/script_queries scripts; do
  semanage fcontext -d "$PWD/$d(/.*)?"
done
restorecon -Rv resource scripts
```

If the database runs on another server, run
`setsebool -P httpd_can_network_connect_db on`. Review denials with
`ausearch -m avc -ts recent` and authorize only the access that PHP, RRDtool,
the SNMP tools, and the poller need. See the [RHEL SELinux guide][selinux].

## Install and configure Cacti

Complete these steps after your platform guide has installed the packages and
configured PHP, the database server, and the web server. Run the commands as
the administrator or deployment account, not as the web server account.

<a id="extract-the-source-and-create-the-database"></a>
### Get the source and its dependencies

Do not run these commands over an existing deployment.

1. Fetch the source. The `develop` branch moves; record the commit.

   ```sh
   git clone --branch develop --depth 1 https://github.com/Cacti/cacti.git cacti
   git -C cacti rev-parse HEAD
   ```

2. Install the locked PHP dependencies and check the platform:

   ```sh
   cd cacti
   composer install --no-dev
   composer check-platform-reqs --no-dev
   ```

   Every line of the check must end in `success`. If a line says `missing`,
   install that PHP extension for the CLI and run the check again.

3. Move the complete tree, including `include/vendor`, to the web directory:

   ```sh
   cd ..
   mv cacti /var/www/html/cacti
   ```

   `cacti.sql`, `poller.php`, and `include/config.php.dist` must be directly
   in `/var/www/html/cacti`, not in a nested `cacti` directory.

### Create the database

1. Connect with a database administrator account. `--password` prompts for
   the password; omit it if the administrator uses the socket.

   ```sh
   mysql --user=root --password
   ```

2. Create the database and a dedicated application account. Replace the
   placeholder with a unique secret and use the same secret in
   `include/config.php`:

   ```sql
   CREATE DATABASE cacti CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'cactiuser'@'localhost'
     IDENTIFIED BY 'REPLACE_WITH_UNIQUE_DATABASE_PASSWORD';
   GRANT ALL PRIVILEGES ON cacti.* TO 'cactiuser'@'localhost';
   GRANT SELECT ON mysql.time_zone_name TO 'cactiuser'@'localhost';
   EXIT;
   ```

   The grant does not fill the timezone tables; you loaded them earlier.

3. Import the schema into the new, empty database. Never import `cacti.sql`
   over an existing installation. Use `mariadb` instead of `mysql` where the
   server provides only that name.

   ```sh
   mysql --user=root --password --default-character-set=utf8mb4 cacti \
     < /var/www/html/cacti/cacti.sql
   ```

<a id="configure-access-and-complete-installation"></a>
### Configure access

1. Copy the configuration example. Keep the example file.

   ```sh
   cp /var/www/html/cacti/include/config.php.dist \
     /var/www/html/cacti/include/config.php
   ```

2. Edit the copied file to match the account you created. `$url_path` must match
   the URL path in the web server configuration:

   ```php
   $database_type     = 'mysql';
   $database_default  = 'cacti';
   $database_hostname = 'localhost';
   $database_username = 'cactiuser';
   $database_password = 'REPLACE_WITH_UNIQUE_DATABASE_PASSWORD';
   $database_port     = 3306;
   $url_path          = '/cacti/';
   ```

3. Set ownership and permissions with the commands in your platform guide.
   The rules are the same everywhere:

   - The administrator owns the application code and `include/config.php`.
     The web and poller accounts can read them but not write them.
   - The web and poller accounts write `rra`, `log`, and `cache`.
   - The installer also writes `resource/snmp_queries`,
     `resource/script_server`, `resource/script_queries`, and `scripts`.
     Grant the web account this access only while you run the installer or
     import packages.
   - Never make the whole application tree writable.

### Run the installer

1. Open `https://cacti.example.com/cacti/` in a browser. Use HTTPS or a
   protected local connection before you enter credentials.

2. Sign in as `admin` with password `admin`. Cacti asks for a new
   administrator password; choose a unique one. After you save it, Cacti
   returns to the sign-in page. Sign in again with the new password.

3. > **Warning**: On the page with **Default Automation Network**, **Scan
   > Mode** is selected and **Network Range** holds `192.168.1.0/24`. If you
   > leave it selected, Cacti scans that network for devices as soon as
   > polling starts. Clear **Scan Mode** unless you want that scan. You can
   > turn it on later under **Console > Automation > Networks**.

4. Follow the installer pages. They check the PHP extensions
   (**Pre-installation Checks**), the **Directory Permission Checks**, the
   database, and the program paths (**Critical Binary Locations and
   Versions**). Fix every error and run the check again.

5. Finish the installer. Do not allow general access before it ends.

If the installer reports a missing locked dependency or application file,
run `cli/prepare_install.sh` from the Cacti root. It needs Composer and `npm`,
and it rewrites tracked files such as the JavaScript under `include/js`, so
run it only on a checkout that you can reset.

### Verify the installation

1. Request a private path and expect 403:

   ```sh
   curl -sk -o /dev/null -w '%{http_code}\n' https://cacti.example.com/cacti/log/
   ```

2. Run one poll as the poller account (`apache` on Enterprise Linux), and
   read the log:

   ```sh
   runuser -u www-data -- php /var/www/html/cacti/poller.php
   tail /var/www/html/cacti/log/cacti.log
   ```

Next, [schedule collection](#schedule-collection-after-installation).

### Schedule collection after installation

Use either cron or the `cactid` service, never both. The poller account must
be able to write `rra` and `log`. Do not start polling before the installer
is complete. The launch interval must match **Cron/Daemon Interval** under
**Console > Configuration > Settings > Poller**; it is separate from the
polling interval of data sources.

#### Cron

Create `/etc/cron.d/cacti` with mode `644`. Use the absolute path of PHP and
this redirection, which works with `/bin/sh`. Replace `www-data` with the
poller account (`apache` on Enterprise Linux):

```console
*/5 * * * * www-data /usr/bin/php /var/www/html/cacti/poller.php >/dev/null 2>&1
```

#### The cactid service

The supplied unit uses `Type=forking`, so the PHP CLI must provide
`pcntl_fork`. This must print `bool(true)`:

```sh
/usr/bin/php -r 'var_dump(function_exists("pcntl_fork"));'
```

Copy the unit:

```sh
cp /var/www/html/cacti/service/cactid.service /etc/systemd/system/cactid.service
```

The shipped unit uses the Enterprise Linux account `apache`. On Debian and
Ubuntu, edit the copy and set:

```ini
User=www-data
Group=www-data
ExecStart=/usr/bin/php /var/www/html/cacti/cactid.php
```

Remove the cron entry, then start the service. The unit lists
`/etc/sysconfig/cactid` and `/etc/default/cactid` as optional environment
files.

```sh
systemctl daemon-reload
systemctl enable --now cactid.service
systemctl status cactid.service
```

The unit runs the local daemon; it does not provide high availability. After
the first scheduled run, check the poller log and the newest samples of a
graph.

<a id="optional-install-and-configure-spine"></a>
## Spine

Spine is an optional poller written in C and is not part of the Cacti source.
See [Spine](Spine.md) for packages, the build, and the configuration file.
Use the database account from `include/config.php` in `spine.conf`, and
restrict read access to the poller account and administrators.

<a id="considerations-when-using-proxies-in-front-of-cacti-cacti-1223"></a>
## Considerations when using proxies in front of Cacti

A header allowlist does not authenticate a proxy. Trust forwarded client-IP
headers only when a trusted proxy replaces them and untrusted clients cannot
reach Cacti directly. Otherwise leave forwarding disabled. In
`include/config.php`, list only the headers that your proxy sets:

```php
$proxy_headers = ['X-Forwarded-For'];
```

## FreeBSD

This section covers installing from the FreeBSD `pkg` repository or the Ports
Collection on a patched [supported
release](Requirements.md#supported-operating-systems). Run package and
service commands as root, and collect as the dedicated poller account. For an
existing installation, see [Upgrading Under
FreeBSD](Upgrading-Cacti-Under-FreeBSD.md).

The `net-mgmt/cacti` port packages a Cacti 1.2 release, not the unreleased
1.3 branch. Check the version with `pkg search`. For a packaged release, follow
the
installed instructions and the [1.2.x manual][manual-12]. For the development
source, use the steps on this page with FreeBSD paths and `rc.d` services
instead of `systemctl`, and never overlay a source checkout onto files that
`pkg` owns.

<a id="choose-the-cacti-version-and-php-flavor"></a>
### Choose the PHP flavor

Cacti packages have PHP flavors. List the names that your repository offers,
review the transaction (particularly changes to PHP extensions and database
clients), and install the flavor that matches your PHP, here `cacti-php84`:

```sh
pkg update
pkg search -S name -x '^cacti(-php[0-9]+)?$'
pkg install -n cacti-php84
pkg install cacti-php84
pkg info -D cacti-php84
```

The dependencies do not configure a web server or a database server. Set up
MariaDB or MySQL, or use a remote database, and configure Apache or nginx
with the matching PHP handler yourself.

<a id="build-from-ports-when-custom-options-are-required"></a>
### Build from ports

Build from ports only when you need custom options, with a maintained ports
tree and the handbook's [ports guidance][freebsd-ports]. In
`/usr/ports/net-mgmt/cacti`, run `make FLAVOR=php84 config` and
`make FLAVOR=php84 install clean`. This does not turn the packaged release
into the development source.

### Check installed paths and services

The [Cacti port][freebsd-cacti] uses these default locations. Custom options
and existing settings can change them; inspect the installed files first.

| Item | Default location or account |
| --- | --- |
| Application and bundled schema | `/usr/local/share/cacti` |
| Database configuration | `/usr/local/share/cacti/include/config.php` |
| PHP configuration | `/usr/local/etc/php.ini` |
| RRD data | `/var/db/cacti/rra` |
| Log directory | `/var/log/cacti` |
| PHP CLI | `/usr/local/bin/php` |
| Packaged poller account | `cacti` |
| Web server account | Commonly `www`; check the service configuration |

The port supplies `include/config.php.sample`. Keep an existing
`include/config.php`; use the sample for a new one. Set the timezone in both
the CLI and the web PHP configuration. Initialize a new database from the
bundled `cacti.sql`, grant the application account access to its database and
to `mysql.time_zone_name`, and load the timezone data. Never import
`cacti.sql` over an existing installation. The current port sets
`$php_snmp_support = false` for new configurations; when polling fails, check
that setting and the Net-SNMP paths.

Grant write access only to the runtime directories, and keep the web server
restrictions on configuration, command-line, resource, and data directories.
For a five-minute schedule, add this to the `cacti` user's crontab (a system
crontab needs the account field), after you check for an existing cron entry
or daemon:

```cron
*/5 * * * * /usr/local/bin/php -q /usr/local/share/cacti/poller.php
```

Match the interval to **Cron/Daemon Interval**. After the installer
finishes, use [Data Source Debugging](Data-Debug.md) and the Cacti log to
verify collection.

<a id="optional-spine-poller"></a>
### Install Spine on FreeBSD

The [Spine port][freebsd-spine] is `net-mgmt/cacti-spine`, and its package is
`spine`. Install it only when its version matches your Cacti release
(`pkg install spine`). The binary is `/usr/local/bin/spine`, and
`/usr/local/etc/spine.conf.sample` is the configuration example. Put the
database connection into `spine.conf`, select the binary in Cacti, and check
that the poller account can run it. Grant ICMP privileges only when your
polling method needs them; do not apply a blanket setuid command.

[lamp]: Install-Under-Enterprise-Linux-LAMP.md
[lemp]: Install-Under-Enterprise-Linux-LEMP.md
[debian]: Installing-Under-Ubuntu-Debian.md
[ubuntu-lemp]: Installing-Under-Ubuntu-LEMP.md
[freebsd-ports]: <https://docs.freebsd.org/en/books/handbook/ports/>
[freebsd-cacti]:
  <https://github.com/freebsd/freebsd-ports/tree/main/net-mgmt/cacti>
[freebsd-spine]:
  <https://github.com/freebsd/freebsd-ports/tree/main/net-mgmt/cacti-spine>
[manual-12]: <https://github.com/Cacti/documentation/tree/1.2.x>
[php-config]: <https://www.php.net/manual/en/configuration.php>
[php-stream]:
  <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/9.6_release_notes/new-features>
[epel]: <https://docs.fedoraproject.org/en-US/epel/getting-started/>
[composer]: <https://getcomposer.org/download/>
[selinux]:
  <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index>

---

Copyright (c) 2004-2026 The Cacti Group
