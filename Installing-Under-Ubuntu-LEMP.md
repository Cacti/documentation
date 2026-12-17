# Installing Cacti on Ubuntu Server with nginx

This guide installs Cacti 1.3 (the unreleased `develop` branch) on Ubuntu
Server with nginx, PHP-FPM, and MariaDB. It ends with a working HTTPS site
whose private directories return 403. You need a server with root access, a
host name, and an HTTPS certificate or the means to create one. For Apache,
use the [Apache guide](Installing-Under-Ubuntu-Debian.md). To upgrade, use
[Upgrading Cacti](Upgrading-Cacti.md). Do not overlay source files onto a
package-managed Cacti. Read [Requirements](Requirements.md) first.

The example uses `/var/www/html/cacti`, the account `www-data`, and the host
name `cacti.example.com`. Replace the host name. Run every command as root.
See the
[conventions](General-Installing-Instructions.md#conventions-on-these-pages)
for running a command as the web account.

<a id="choose-a-supported-ubuntu-release"></a>
## Choose an Ubuntu release

Use fully updated packages from Ubuntu Server 24.04 LTS, 26.04 LTS, or 26.10
(an interim release with a shorter maintenance window; see the [Ubuntu
lifecycle][ubuntu-cycle]). Ubuntu 24.04 provides PHP 8.3, and 26.04 and 26.10
provide PHP 8.5. The PHP version names the FPM service and socket. The
examples use PHP 8.5 (`php8.5-fpm.service`, `/run/php/php8.5-fpm.sock`); for
8.3, replace `8.5` with `8.3` in every path and unit name. Check the
candidate with `apt-cache policy php-fpm` before you install.

<a id="install-nginx-php-fpm-and-mariadb"></a>
## Install the packages

1. Enable the Universe repository if it is not enabled, then install the
   packages:

   ```console
   apt-get update
   apt-get install -y software-properties-common
   add-apt-repository -y universe
   apt-get update
   apt-get install -y nginx mariadb-server rrdtool snmp fping cron git curl \
     composer php-fpm php-cli php-mysql php-snmp php-xml php-mbstring php-gd \
     php-gmp php-zip php-ldap php-intl php-curl php-sqlite3
   php -v
   php -m
   ```

   Do not install `libapache2-mod-php`. If Apache already uses the HTTP or
   HTTPS port, stop it first. `php -v` must show 8.3 or later, and `php -m`
   must list `pcntl` and `posix`.

2. In both PHP configuration files, uncomment or set `date.timezone` (for
   example `America/Detroit`), `memory_limit = 800M`, and
   `max_execution_time = 60`:

   ```console
   /etc/php/8.5/cli/php.ini
   /etc/php/8.5/fpm/php.ini
   ```

3. Check the FPM pool in `/etc/php/8.5/fpm/pool.d/www.conf`. Edit the
   existing entries; do not add a second pool. The defaults match this guide:

   ```ini
   user = www-data
   group = www-data
   listen = /run/php/php8.5-fpm.sock
   listen.owner = www-data
   listen.group = www-data
   ```

4. Validate the pool and start the services. Keep nginx stopped until its
   configuration protects the private directories:

   ```console
   php-fpm8.5 -t
   systemctl enable --now mariadb php8.5-fpm cron
   systemctl stop nginx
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

<a id="deploy-cacti-and-create-the-database"></a>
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

## Configure nginx

> **Warning**: nginx does not read Cacti's `.htaccess` files. Without the
> `deny` rules below, anyone who can reach the server can download the Cacti
> log, RRD files, and scripts.

1. Save this server configuration as `/etc/nginx/sites-available/cacti`.
   Replace `cacti.example.com` in all three places:

   ```nginx
   server {
       listen 80;
       server_name cacti.example.com;
       return 301 https://cacti.example.com$request_uri;
   }

   server {
       listen 443 ssl;
       server_name cacti.example.com;
       root /var/www/html;
       index index.php;
       ssl_certificate /etc/ssl/certs/cacti.crt;
       ssl_certificate_key /etc/ssl/private/cacti.key;
       ssl_protocols TLSv1.2 TLSv1.3;

       location = / { return 302 /cacti/; }
       location = /cacti { return 301 /cacti/; }

       # nginx does not read Apache .htaccess files.
       location ~ (^|/)\. { deny all; }
       location ~ ^/cacti/(bin|build|changelog\.d|cli|contrib|docker|log|mibs|rra|scripts|service|tests)/ {
           deny all;
       }
       location ~ ^/cacti/cache/(boost|mibcache|realtime|spikekill)/ {
           deny all;
       }
       location ~ ^/cacti/include/(config(_local)?\.php|vendor/.*\.php) {
           deny all;
       }

       location ~ ^/cacti/(.+\.php)$ {
           try_files $uri =404;
           include /etc/nginx/fastcgi_params;
           fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
           fastcgi_pass unix:/run/php/php8.5-fpm.sock;
       }
       location /cacti/ { try_files $uri $uri/ =404; }
   }
   ```

   Keep the `deny` rules before the PHP handler. If you keep the manual in
   `docs` as Markdown files, see [Local Help
   pages](General-Installing-Instructions.md#local-help-pages).

2. Enable the site once, without overwriting an existing link. Remove the
   packaged default site if it uses the same ports, then check the
   configuration and start nginx:

   ```console
   ln -s /etc/nginx/sites-available/cacti /etc/nginx/sites-enabled/cacti
   rm -f /etc/nginx/sites-enabled/default
   nginx -t
   systemctl enable nginx
   systemctl restart nginx
   ```

   `nginx -t` must report that the syntax is ok.

3. Check that private paths are denied. Use `-k` only with a self-signed
   certificate:

   ```console
   curl -sk -o /dev/null -w '%{http_code}\n' https://cacti.example.com/cacti/log/
   curl -sk -o /dev/null -w '%{http_code}\n' https://cacti.example.com/cacti/.git/config
   curl -sk -o /dev/null -w '%{http_code}\n' https://cacti.example.com/cacti/include/config.php
   ```

   Each command must print `403`.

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
<a id="complete-installation-and-schedule-polling"></a>

Then follow [Schedule collection after installation][schedule] on the
general page, with the account `www-data` and the PHP path `/usr/bin/php`.

Keep AppArmor enforcing. If it denies an access, adjust only the specific
profile and path.

## Verify the installation

Open `https://cacti.example.com/cacti/` and sign in. Cacti asks for the new
administrator password, then returns to the sign-in page. After the first
scheduled poll, check `/var/www/html/cacti/log/cacti.log` for poller
completion and open a graph to see new samples.

## Next steps

- [Harden the installation](Hardening-Cacti-Installation.md)
- [Configure TLS](Cacti-SSL-Configuration.md)
- [Set up a reverse proxy][proxy] if one sits in front of Cacti

[general]: General-Installing-Instructions.md#install-and-configure-cacti
[installer]: General-Installing-Instructions.md#run-the-installer
[schedule]:
    General-Installing-Instructions.md#schedule-collection-after-installation
[proxy]:
    General-Installing-Instructions.md#considerations-when-using-proxies-in-front-of-cacti-cacti-1223
[ubuntu-cycle]: <https://ubuntu.com/about/release-cycle>

---

Copyright (c) 2004-2026 The Cacti Group
