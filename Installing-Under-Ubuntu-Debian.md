# Installing Cacti on Ubuntu or Debian with Apache

This guide installs Cacti 1.3 (the unreleased `develop` branch) on Ubuntu or
Debian with Apache, `mod_php`, and MariaDB. It ends with a working HTTPS site
whose private directories return 403. You need a server with root access, a
host name, and a distribution that provides PHP 8.3 or later. For nginx, use
the [Ubuntu nginx guide](Installing-Under-Ubuntu-LEMP.md). To upgrade, use
[Upgrading Cacti](Upgrading-Cacti.md).

The example uses `/var/www/html/cacti`, the web account `www-data`, and the
host name `cacti.example.com`. Replace the host name. Run every command as
root. See the
[conventions](General-Installing-Instructions.md#conventions-on-these-pages)
for running a command as the web account.

## Choose a release

The distribution's `php` packages must provide PHP 8.3 or later: Ubuntu
24.04 LTS has 8.3, Ubuntu 26.04 LTS has 8.5, and Debian 13 has 8.4. Debian 12
has 8.2 and needs another PHP repository. See the [supported operating
systems](Requirements.md#supported-operating-systems).

<a id="install-the-required-packages"></a>
## Install the packages

1. Install the web server, PHP, the database server, and the tools:

   ```console
   apt-get update
   apt-get install -y apache2 libapache2-mod-php mariadb-server rrdtool snmp \
     fping git cron curl composer php-cli php-curl php-sqlite3 php-mysql \
     php-snmp php-xml php-mbstring php-gd php-gmp php-zip php-ldap php-intl
   systemctl enable --now mariadb cron
   systemctl stop apache2
   ```

   The packages start Apache. Keep it stopped until its configuration
   protects the private directories. Do not mix PHP extensions from different
   PHP versions.

2. Check that `php -v` shows 8.3 or later and that `php -m` lists `pcntl` and
   `posix`. If you use PHP-FPM instead of `mod_php`, follow your
   distribution's Apache FPM integration and use the pool's account.

3. In both PHP configuration files, uncomment or set `date.timezone`
   (for example `America/Detroit`), `memory_limit = 800M`, and
   `max_execution_time = 60`. Replace `8.5` with your PHP version:

   ```console
   /etc/php/8.5/apache2/php.ini
   /etc/php/8.5/cli/php.ini
   ```

## Prepare the database server

1. Load the timezone data. As root, the `mariadb` client connects over the
   local socket without a password. If `mariadb-tzinfo-to-sql` is not found,
   use `mysql_tzinfo_to_sql` and `mysql`:

   ```console
   mariadb-tzinfo-to-sql /usr/share/zoneinfo | mariadb mysql
   ```

2. Save this as `/etc/mysql/mariadb.conf.d/99-cacti.cnf`, then restart
   MariaDB with `systemctl restart mariadb`:

   ```ini
   [mysqld]
   character-set-server=utf8mb4
   collation-server=utf8mb4_unicode_ci
   ```

3. Secure the server with your distribution's procedure. Do not put a
   password on a command line, and do not copy a fixed tuning block.

<a id="download-the-cacti-source"></a>
<a id="create-the-database"></a>
<a id="configure-cacti-and-filesystem-permissions"></a>
## Get Cacti and create the database

Follow [Install and configure Cacti][general] on the general page through
**Configure access**, then return here. Use `/var/www/html/cacti`. Stop
before **Run the installer**. In step 3 of **Configure access**, set the
permissions. The write access to the last four directories is temporary:

```console
chown root:www-data /var/www/html/cacti/include/config.php
chmod 640 /var/www/html/cacti/include/config.php
cd /var/www/html/cacti
chown -R www-data:www-data rra log cache resource/snmp_queries \
  resource/script_server resource/script_queries scripts
chmod -R u+rwX,go-rwx rra log cache
```

## Create a certificate

Create the certificate and key with the commands in [Cacti SSL
Configuration](Cacti-SSL-Configuration.md#self-signed-certificate-internal-use)
(or use Let's Encrypt there for a public server), with the paths
`/etc/ssl/certs/cacti.crt` and `/etc/ssl/private/cacti.key`.

## Configure Apache

> **Warning**: Debian and Ubuntu set `AllowOverride None` for `/var/www/`.
> Without `AllowOverride All` and the denied paths below, Apache ignores
> Cacti's `.htaccess` files, and anyone who can reach the server can download
> the Cacti log, RRD files, and scripts.

1. Save this site as `/etc/apache2/sites-available/cacti.conf`. Replace
   `cacti.example.com` in both places:

   ```apache
   <VirtualHost *:80>
       ServerName cacti.example.com
       Redirect permanent / https://cacti.example.com/
   </VirtualHost>

   <VirtualHost *:443>
       ServerName cacti.example.com
       DocumentRoot /var/www/html
       SSLEngine on
       SSLCertificateFile /etc/ssl/certs/cacti.crt
       SSLCertificateKeyFile /etc/ssl/private/cacti.key

       <Directory /var/www/html/cacti>
           Options -Indexes
           AllowOverride All
           Require all granted
           DirectoryIndex index.php
           <FilesMatch "^\.">
               Require all denied
           </FilesMatch>
       </Directory>

       # Cacti ships no .htaccess file for these paths.
       <DirectoryMatch "^/var/www/html/cacti/(service|(.*/)?\.[^/]+)(/|$)">
           Require all denied
       </DirectoryMatch>
       <DirectoryMatch "^/var/www/html/cacti/(build|changelog\.d|docker)(/|$)">
           Require all denied
       </DirectoryMatch>
       <Directory /var/www/html/cacti/include>
           <FilesMatch "^config(_local)?\.php">
               Require all denied
           </FilesMatch>
       </Directory>
       <Directory /var/www/html/cacti/include/vendor>
           <FilesMatch "\.php$">
               Require all denied
           </FilesMatch>
       </Directory>
   </VirtualHost>
   ```

   `AllowOverride All` lets Cacti's shipped `.htaccess` files deny the
   private directories; the other rules cover what Cacti ships no file for
   (see [Configure the web
   server](General-Installing-Instructions.md#configure-the-web-server)).

2. Enable the SSL module and the site, and disable the packaged default site:

   ```console
   a2enmod ssl
   a2ensite cacti
   a2dissite 000-default
   apache2ctl configtest
   systemctl enable apache2
   systemctl restart apache2
   ```

   `configtest` must print `Syntax OK`. A warning about the fully qualified
   domain name is harmless.

3. Check that private paths are denied. Use `-k` only with a self-signed
   certificate:

   ```console
   curl -sk -o /dev/null -w '%{http_code}\n' https://cacti.example.com/cacti/log/
   curl -sk -o /dev/null -w '%{http_code}\n' https://cacti.example.com/cacti/.git/config
   curl -sk -o /dev/null -w '%{http_code}\n' https://cacti.example.com/cacti/include/config.php
   ```

   Each command must print `403`. If one prints another number, do not
   continue: check that `AllowOverride All` is in the file that Apache loaded
   (`apache2ctl -S`) and that you restarted Apache.

## Run the installer

Complete [Run the installer][installer] on the general page. On the page
with **Default Automation Network**, clear **Scan Mode** unless you want
Cacti to scan `192.168.1.0/24`. When the installer finishes, remove the
temporary write access:

```console
cd /var/www/html/cacti
chown -R root:root resource/snmp_queries resource/script_server \
  resource/script_queries scripts
```

Importing a package that contains scripts needs the same access again.
<a id="cron"></a>
<a id="systemd"></a>
<a id="considerations-when-using-proxies-in-front-of-cacti-cacti-1223"></a>

Then follow [Schedule collection after installation][schedule] on the
general page, with the account `www-data` and the PHP path `/usr/bin/php`; see
the [Debian crontab format][crontab-format] if you change the cron line.

## Verify the installation

Open `https://cacti.example.com/cacti/` and sign in. Cacti asks for the new
administrator password, then returns to the sign-in page. After the first
scheduled poll, check `/var/www/html/cacti/log/cacti.log` for poller
completion and open a graph to see new samples.

## Next steps

- [Harden the installation](Hardening-Cacti-Installation.md)
- [Configure TLS](Cacti-SSL-Configuration.md)
- [Set up a reverse proxy][proxy] if one sits in front of Cacti

To move a distribution-package installation to this layout, see
[Converting a Debian or Ubuntu package to
source](convert-from-package-to-source-debian-ubuntu.md).

[general]: General-Installing-Instructions.md#install-and-configure-cacti
[installer]: General-Installing-Instructions.md#run-the-installer
[schedule]:
    General-Installing-Instructions.md#schedule-collection-after-installation
[proxy]:
    General-Installing-Instructions.md#considerations-when-using-proxies-in-front-of-cacti-cacti-1223
[crontab-format]: <https://manpages.debian.org/bookworm/cron/crontab.5.en.html>

---

Copyright (c) 2004-2026 The Cacti Group
