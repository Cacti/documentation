# Installing on Enterprise Linux with nginx

This guide installs Cacti 1.3 (the unreleased `develop` branch) on RHEL, Rocky
Linux, or AlmaLinux 9 or 10 with nginx, PHP-FPM, and MariaDB. It ends with a
working HTTPS site whose private directories return 403. You need a server
with root access, a host name, and an HTTPS certificate or the means to
create one. For Apache, use the [Enterprise Linux Apache
guide](Install-Under-Enterprise-Linux-LAMP.md). To upgrade, use
[Upgrading Cacti](Upgrading-Cacti.md).

The example uses `/var/www/html/cacti`, the account `apache` for PHP-FPM and
the poller, and the host name `cacti.example.com`. Replace the host name. Run
every command as root. Read [Requirements](Requirements.md) first, and see
the [conventions](General-Installing-Instructions.md#conventions-on-these-pages)
for running a command as the web account.

<a id="choose-the-rocky-linux-release-and-packages"></a>
## Choose repositories and packages

Enable the repositories as described in [Enable
repositories](General-Installing-Instructions.md#enable-repositories), then
return here.

<a id="install-the-web-and-database-packages"></a>
## Install the packages

This example uses MariaDB. For MySQL, use the package and service names of
your MySQL repository; it must meet the
[database version](Requirements.md#software-requirements).

```console
dnf install -y nginx php-fpm php-cli php-mysqlnd php-gd php-gmp php-intl \
  php-ldap php-mbstring php-xml php-process php-snmp php-pdo \
  mariadb-server rrdtool net-snmp-utils cronie git unzip fping composer curl
php -v
php -m
```

`php -v` must show 8.3 or later, and `php -m` must list `pcntl`, `posix`, and
`sqlite3`. Do not mix extensions from different PHP versions or repositories.

## Configure PHP and PHP-FPM

1. In `/etc/php.ini`, which the CLI and PHP-FPM both read, uncomment or set
   `date.timezone` (for example `America/Detroit`), `memory_limit = 800M`, and
   `max_execution_time = 60`.
2. Open `/etc/php-fpm.d/www.conf`. Edit the existing entries; do not add a
   second pool. The defaults match this guide:

   ```ini
   user = apache
   group = apache
   listen = /run/php-fpm/www.sock
   listen.acl_users = apache,nginx
   ```

   The socket ACL lets nginx connect to the socket. If your filesystem does
   not support ACLs, set `listen.owner` and `listen.group` instead, with a
   group that includes the nginx account.
3. Validate the pool and start the services:

   ```console
   php-fpm -t
   systemctl enable --now php-fpm mariadb crond
   ```

## Prepare the database server

1. Load the timezone data. As root, the `mariadb` client connects over the
   local socket on a default installation. If `mariadb-tzinfo-to-sql` is not
   found, use `mysql_tzinfo_to_sql` and `mysql`:

   ```console
   mariadb-tzinfo-to-sql /usr/share/zoneinfo | mariadb mysql
   ```

2. Save this as `/etc/my.cnf.d/99-cacti.cnf`, then restart MariaDB with
   `systemctl restart mariadb`:

   ```ini
   [mysqld]
   character-set-server=utf8mb4
   collation-server=utf8mb4_unicode_ci
   ```

3. Secure the server with the vendor's procedure. Do not put a password on a
   command line, and do not copy a fixed tuning block.

<a id="install-and-configure-cacti"></a>
## Get Cacti and create the database

nginx on Enterprise Linux serves `/usr/share/nginx/html` by default. This
guide uses `/var/www/html` so that the paths match the other guides:

```console
mkdir -p /var/www/html
```

Follow [Install and configure Cacti][general] on the general page through
**Configure access**, then return here. Use `/var/www/html/cacti`. Stop
before **Run the installer**. In step 3 of **Configure access**, set the
permissions. The nginx account needs only read access to the application
files. The write access to the last four directories is temporary:

```console
chown root:apache /var/www/html/cacti/include/config.php
chmod 640 /var/www/html/cacti/include/config.php
cd /var/www/html/cacti
chown -R apache:apache rra log cache resource/snmp_queries \
  resource/script_server resource/script_queries scripts
chmod -R u+rwX,go-rwx rra log cache
```

<a id="selinux-and-containers"></a>
## Set SELinux contexts

Follow [Set SELinux
contexts](General-Installing-Instructions.md#set-selinux-contexts), then
return here. For LXC or Proxmox, see
[Containers](General-Installing-Instructions.md#containers).

## Create a certificate

Create the certificate and key with the commands in [Cacti SSL
Configuration](Cacti-SSL-Configuration.md#self-signed-certificate-internal-use)
(or use Let's Encrypt there for a public server), with the paths
`/etc/pki/tls/certs/cacti.crt` and `/etc/pki/tls/private/cacti.key`.

<a id="configure-nginx-and-https"></a>
## Configure nginx

> **Warning**: nginx does not read Cacti's `.htaccess` files. Without the
> `deny` rules below, anyone who can reach the server can download the Cacti
> log, RRD files, and scripts.

1. Save this server configuration as `/etc/nginx/conf.d/cacti.conf`. Replace
   `cacti.example.com` in all three places:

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
       ssl_certificate /etc/pki/tls/certs/cacti.crt;
       ssl_certificate_key /etc/pki/tls/private/cacti.key;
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
           fastcgi_pass unix:/run/php-fpm/www.sock;
       }
       location /cacti/ { try_files $uri $uri/ =404; }
   }
   ```

   Keep the `deny` rules before the PHP handler. If you keep the manual in
   `docs` as Markdown files, see [Local Help
   pages](General-Installing-Instructions.md#local-help-pages).

2. Check the configuration, start nginx, and open the ports if `firewalld`
   runs:

   ```console
   nginx -t
   systemctl enable --now nginx
   firewall-cmd --permanent --add-service=http --add-service=https
   firewall-cmd --reload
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

Then remove the label of these directories, as shown in [Set SELinux
contexts][selinux-ctx].

Importing a package that contains scripts needs the same access again.

Then follow [Schedule collection after installation][schedule] on the
general page, with the account `apache` and the PHP path `/usr/bin/php`. The
shipped `cactid.service` already uses `apache`.

## Verify the installation

Open `https://cacti.example.com/cacti/` and sign in. Cacti asks for the new
administrator password, then returns to the sign-in page. After the first
scheduled poll, check `/var/www/html/cacti/log/cacti.log` for poller
completion and open a graph to see new samples.

<a id="optional-spine-and-proxies"></a>
## Next steps

- [Harden the installation](Hardening-Cacti-Installation.md)
- [Configure TLS](Cacti-SSL-Configuration.md)
- [Install Spine](Spine.md). Do not apply the `crb` commands of Rocky Linux
  and AlmaLinux to RHEL without checking its repositories.
- [Proxy notes][proxy], if a reverse proxy sits in front of Cacti

[general]: General-Installing-Instructions.md#install-and-configure-cacti
[installer]: General-Installing-Instructions.md#run-the-installer
[selinux-ctx]: General-Installing-Instructions.md#set-selinux-contexts
[schedule]:
    General-Installing-Instructions.md#schedule-collection-after-installation
[proxy]:
    General-Installing-Instructions.md#considerations-when-using-proxies-in-front-of-cacti-cacti-1223

---

Copyright (c) 2004-2026 The Cacti Group
