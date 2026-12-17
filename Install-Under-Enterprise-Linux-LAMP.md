# Installing on Enterprise Linux with Apache

This guide installs Cacti 1.3 (the unreleased `develop` branch) on RHEL, Rocky
Linux, or AlmaLinux 9 or 10 with Apache, PHP-FPM, and MariaDB. It ends with a
working HTTPS site whose private directories return 403. You need a server
with root access, a host name, and an HTTPS certificate or the means to
create one. For nginx, use the [Enterprise Linux nginx
guide](Install-Under-Enterprise-Linux-LEMP.md). To upgrade, use
[Upgrading Cacti](Upgrading-Cacti.md).

The example uses `/var/www/html/cacti`, the account `apache` for PHP-FPM and
the poller, and the host name `cacti.example.com`. Replace the host name. Run
every command as root. Read [Requirements](Requirements.md) first, and see
the [conventions](General-Installing-Instructions.md#conventions-on-these-pages)
for running a command as the web account.

## Choose repositories and PHP

Enable the repositories as described in [Enable
repositories](General-Installing-Instructions.md#enable-repositories), then
return here.

<a id="install-the-web-and-database-packages"></a>
## Install the packages

This example uses MariaDB. For MySQL, use the package and service names of
your MySQL repository; it must meet the
[database version](Requirements.md#software-requirements).

```console
dnf install -y httpd mod_ssl php-fpm php-cli php-mysqlnd php-gd php-gmp \
  php-intl php-ldap php-mbstring php-xml php-process php-snmp \
  mariadb-server rrdtool net-snmp-utils cronie git unzip fping composer curl
php -v
php -m
```

`php -v` must show 8.3 or later, and `php -m` must list `pcntl`, `posix`
(from `php-process`), and `sqlite3`. Do not mix extensions from different PHP
versions or repositories.

## Configure PHP and PHP-FPM

1. In `/etc/php.ini`, which the CLI and PHP-FPM both read, uncomment or set
   `date.timezone` (for example `America/Detroit`), `memory_limit = 800M`, and
   `max_execution_time = 60`.
2. The default pool in `/etc/php-fpm.d/www.conf` runs as `apache` and listens
   on `/run/php-fpm/www.sock`. The packaged `/etc/httpd/conf.d/php.conf`
   already hands `.php` files to that socket, so keep these settings.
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

Follow [Install and configure Cacti][general] on the general page through
**Configure access**, then return here. Use `/var/www/html/cacti`. Stop
before **Run the installer**. In step 3 of **Configure access**, set the
permissions. The write access to the last four directories is temporary:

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

The packaged TLS virtual host in `/etc/httpd/conf.d/ssl.conf` points at
`localhost.crt`, which does not exist on a new system, and `httpd -t` fails
without it. Create the default certificate:

```console
/usr/libexec/httpd-ssl-gencerts
```

## Configure Apache

> **Warning**: Do not remove `AllowOverride All` or the denied paths from this
> configuration. Without them, anyone who can reach the server can download
> the Cacti log, RRD files, and scripts.

1. Save this site as `/etc/httpd/conf.d/cacti.conf`. Replace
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
       SSLCertificateFile /etc/pki/tls/certs/cacti.crt
       SSLCertificateKeyFile /etc/pki/tls/private/cacti.key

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
   server](General-Installing-Instructions.md#configure-the-web-server)). If
   your policy disables overrides, use the rules in [Hardening a Cacti
   Installation](Hardening-Cacti-Installation.md#apache).

2. Check the configuration, start Apache, and open the ports if `firewalld`
   runs:

   ```console
   httpd -t
   systemctl enable --now httpd
   firewall-cmd --permanent --add-service=http --add-service=https
   firewall-cmd --reload
   ```

   `httpd -t` must print `Syntax OK`. A warning about the fully qualified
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
   (`httpd -S`) and that you restarted Apache.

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
