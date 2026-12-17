# Installing Under Windows

This page installs Cacti 1.3 (the unreleased `develop` branch) on Windows
Server 2022 or 2025 with IIS or Apache, PHP, MariaDB or MySQL, and RRDtool.
It ends with a signed-in Cacti that polls on a schedule. You need
administrator access to the server, a host name, and an HTTPS certificate.
CI tests the PHP extensions, RRDtool, and the script server on Windows. It
has not tested a complete installation, so try this procedure on a test
server first. For released Cacti 1.2, use the [1.2.x manual][manual-12].

<a id="development-packaging-prerequisite"></a>
## What differs from Unix

- The installer checks `com_dotnet` instead of `posix` and `pcntl`.
- Task Scheduler runs `poller.php`. The `cactid` service has no Windows
  support.
- The installer proposes Windows program paths such as
  `c:/rrdtool/rrdtool.exe` and `c:/spine/bin/spine.exe`.
- IIS never reads Cacti's `.htaccess` files.

The examples use `C:\inetpub\wwwroot\cacti` for Cacti, `C:\php` for PHP,
`C:\rrdtool` for RRDtool, and `C:\spine` for optional Spine. Replace them
with your paths. Use a dedicated Windows account for the poller and a
separate web server identity; the poller does not need administrator rights.

## Install the software

1. Choose IIS or Apache, and install only the one you will use on the
   selected address and port.

2. Install PHP 8.3 or later by following the [PHP Windows
   instructions][php-windows]. Use a Non-Thread-Safe build for IIS FastCGI
   and a Thread-Safe build for an Apache module, matching the architecture of
   your web server. A path without spaces, such as `C:\php`, simplifies the
   configuration.

3. Install a Windows build of [RRDtool](https://oss.oetiker.ch/rrdtool/),
   FPing (the installer reports an error if `c:/fping/fping.exe` is
   missing), and the Net-SNMP command-line tools, for example in `C:\usr`.
   Spine is optional ([Spine](Spine.md)); the PHP poller works without it.

4. Install [Git for Windows](https://git-scm.com/download/win) and
   [Composer](https://getcomposer.org/download/).

5. Install MySQL or MariaDB as a Windows service with its defaults, then
   follow the installer's recommendations. Do not copy a tuning block from
   another version: MySQL 8 removed `NO_AUTO_CREATE_USER`,
   `innodb_file_format`, and `innodb_large_prefix`, and these settings can
   stop the server from starting.

## Get Cacti

In **Command Prompt**, fetch the source, install the locked dependencies, and
check the platform. Every line of the check must end in `success`:

```console
git clone --branch develop --depth 1 https://github.com/Cacti/cacti.git C:\inetpub\wwwroot\cacti
cd C:\inetpub\wwwroot\cacti
git rev-parse HEAD
composer install --no-dev
composer check-platform-reqs --no-dev
```

If a line says `missing`, enable that PHP extension as described below and
run the check again.

## Configure PHP

Copy `php.ini-production` from the PHP distribution to `C:\php\php.ini`, set
the timezone and limits, and enable the extensions:

```ini
extension_dir = "C:\php\ext"
extension=curl
extension=pdo_mysql
extension=sqlite3
extension=gd
extension=gmp
extension=intl
extension=ldap
extension=mbstring
extension=openssl
extension=sockets
extension=com_dotnet
; Enable if you use PHP's SNMP extension:
extension=snmp

date.timezone = America/Detroit
memory_limit = 800M
max_execution_time = 60
file_uploads = On
```

Use only extensions that ship with your PHP build, with the DLL
dependencies that the PHP instructions describe; some modules are built in.
Check the command line with `C:\php\php.exe --ini` and `-m`. Set `PHPRC` to
`C:\php` for the web server and poller
if you need to select this file, and use the absolute path of `php.exe` in
scheduled tasks. Do not copy PHP DLLs into Windows system directories. If you
load external MIBs, set `MIBDIRS` to their directory. After a PHP change,
recycle the application pool or restart the web server service.

## Configure the web server

Serve Cacti over HTTPS (see [Cacti SSL
Configuration](Cacti-SSL-Configuration.md)) and deny the paths listed in
[Configure the web
server](General-Installing-Instructions.md#configure-the-web-server). Never
deny `docs`: Help opens pages from it.

### IIS with FastCGI

Follow the [PHP IIS instructions][php-iis] and Microsoft's [FastCGI
reference][iis-fastcgi].

1. Enable the IIS CGI role service, and create the Cacti site or application
   with a dedicated application pool that matches the PHP architecture.
2. In **Handler Mappings**, map `*.php` through `FastCgiModule` to
   `C:\php\php-cgi.exe`, not `php.exe`. PHP 8 has no ISAPI filter.
3. Add `index.php` to the **Default Document** list and apply the PHP CGI
   settings from the PHP IIS guide, including `cgi.force_redirect=0`. Choose
   authentication and impersonation so that you know which account reads
   the Cacti files.
4. Add an HTTPS binding, and restrict access until the installer finishes.
5. Deny the private paths with request filtering. Create
   `C:\inetpub\wwwroot\cacti\web.config`, or add the `requestFiltering`
   part to the file that exists. IIS already hides `bin`; a second entry for
   it causes an error:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <configuration>
     <system.webServer>
       <security>
         <requestFiltering>
           <hiddenSegments>
             <add segment="cli" />
             <add segment="contrib" />
             <add segment="log" />
             <add segment="mibs" />
             <add segment="rra" />
             <add segment="scripts" />
             <add segment="tests" />
             <add segment="service" />
             <add segment="build" />
             <add segment="changelog.d" />
             <add segment="docker" />
             <add segment="boost" />
             <add segment="mibcache" />
             <add segment="realtime" />
             <add segment="spikekill" />
           </hiddenSegments>
           <denyUrlSequences>
             <add sequence="/." />
             <add sequence="/include/config" />
           </denyUrlSequences>
         </requestFiltering>
       </security>
     </system.webServer>
   </configuration>
   ```

6. Deny PHP files under `include\vendor`, and keep its static files. Create
   `include\vendor\web.config`:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <configuration>
     <system.webServer>
       <security>
         <requestFiltering>
           <fileExtensions>
             <add fileExtension=".php" allowed="false" />
           </fileExtensions>
         </requestFiltering>
       </security>
     </system.webServer>
   </configuration>
   ```

7. Request `/cacti/log/`, `/cacti/.git/config`, `/cacti/include/config.php`,
   and `/cacti/include/vendor/autoload.php`. IIS must answer each request
   with HTTP 404. A hidden segment matches at any depth, so also check that
   graphs and themes still load.

### Apache

Follow the [PHP Apache instructions][php-apache]. For Apache 2.4 with a
Thread-Safe PHP 8 module:

```apache
LoadModule php_module "C:/php/php8apache2_4.dll"
<FilesMatch "\.php$">
    SetHandler application/x-httpd-php
</FilesMatch>
DirectoryIndex index.php index.html
PHPIniDir "C:/php"
```

Add the site rules from [Configure
Apache](Installing-Under-Ubuntu-Debian.md#configure-apache) for the
`<Directory>` and `<DirectoryMatch>` blocks, with `/var/www/html/cacti`
replaced by your directory in forward-slash form, for example
`C:/Apache24/htdocs/cacti`. They keep `AllowOverride All` so that Cacti's
`.htaccess` files apply, and add the denials for `service`, hidden files,
`build`, `changelog.d`, `docker`, copies of `config.php`, and PHP files under
`include/vendor`. Check the configuration before you restart the service.

<a id="file-permissions"></a>
## Set file permissions

Identify the web identity and the scheduled-task account first. For IIS, the
web identity can be `IIS AppPool\Cacti` for a pool named `Cacti`, or the
account that your authentication and FastCGI impersonation select; do not
assume `IUSR`. See Microsoft's [application pool identity
guidance][iis-identity].

- Give both identities read access to Cacti's code and configuration, and
  read and execute access to PHP, RRDtool, the SNMP tools, and Spine. Give
  neither identity write access to Windows executables or tool directories.
- Give the poller Modify permission on `rra`, `log`, and the cache
  subdirectories it uses, and the web identity Modify permission on `log`,
  its temporary and session directories, and `cache/boost`,
  `cache/mibcache`, `cache/realtime`, and `cache/spikekill`.
- While you run the installer or import packages, give the installing
  identity Modify permission on `resource/snmp_queries`,
  `resource/script_server`, `resource/script_queries`, and `scripts`. Remove
  it afterward.
- Edit `include/config.php` as an administrator; the web and poller
  identities need read access only.

## Create the database

Run these commands in **Command Prompt**, using the full path of `mysql.exe`
if it is not on `PATH`. `--password` prompts for the password; never type it
in the command.

1. Connect and create an empty database and a dedicated account. Replace the
   placeholder with a unique secret. The example uses TCP loopback:

   ```console
   mysql --user=root --password
   ```

   ```sql
   CREATE DATABASE cacti CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'cacti_user'@'127.0.0.1'
     IDENTIFIED BY 'REPLACE_WITH_UNIQUE_DATABASE_PASSWORD';
   GRANT ALL PRIVILEGES ON cacti.* TO 'cacti_user'@'127.0.0.1';
   GRANT SELECT ON mysql.time_zone_name TO 'cacti_user'@'127.0.0.1';
   ```

2. Exit and import the schema:

   ```console
   mysql --user=root --password --default-character-set=utf8mb4 cacti < "C:\inetpub\wwwroot\cacti\cacti.sql"
   ```

3. Fill the server's timezone tables with the procedure for Windows in the
   [MySQL timezone documentation][tz]; the grant does not fill them. In the
   `[mysqld]` section of the server configuration file (`my.ini` or
   `my.cnf`), set
   `character-set-server=utf8mb4` and
   `collation-server=utf8mb4_unicode_ci`, then restart the service.

<a id="optional-cygwin-and-spine-configuration"></a>
## Configure Spine (optional)

If your Spine or RRDtool build depends on Cygwin, install its runtime
packages with the official [Cygwin installer](https://cygwin.com/), and do
not mix incompatible Cygwin runtimes. Copy `spine.conf.dist` to `spine.conf`,
set the `DB_Host`, `DB_Database`, `DB_User`, `DB_Pass`, and `DB_Port` values
to match `include/config.php` (for example `127.0.0.1`, `cacti`,
`cacti_user`), restrict the file to administrators and the poller account,
and run Spine once from that account before you select it in Cacti.

## Finish the Cacti installation

1. Copy `include/config.php.dist` to `include/config.php` and set the
   connection. Replace the placeholder with your secret, and change
   `$url_path` if Cacti is served at another path:

   ```php
   $database_default  = 'cacti';
   $database_hostname = '127.0.0.1';
   $database_username = 'cacti_user';
   $database_password = 'REPLACE_WITH_UNIQUE_DATABASE_PASSWORD';
   $database_port     = 3306;
   $url_path          = '/cacti/';
   ```

2. Open the Cacti URL over HTTPS and sign in as `admin` with password
   `admin`. Cacti asks for a new password, then returns to the sign-in page.
   Fix every dependency, database, path, and permission error that the
   installer reports before you allow general access.

3. > **Warning**: On the page with **Default Automation Network**, **Scan
   > Mode** is selected and **Network Range** holds `192.168.1.0/24`. Clear
   > **Scan Mode** unless you want Cacti to scan that network when polling
   > starts. You can turn it on later under **Console > Automation >
   > Networks**.

4. In **Critical Binary Locations and Versions**, check the program paths.
   For the example layout:

   | Setting | Example |
   | --- | --- |
   | **PHP Binary Path** | `C:/php/php.exe` |
   | **RRDtool Binary Path** | `C:/rrdtool/rrdtool.exe` |
   | **snmpwalk Binary Path**, **snmpget Binary Path**, **snmpbulkwalk Binary Path**, **snmpgetnext Binary Path** | `C:/usr/bin/snmpwalk.exe`, `snmpget.exe`, `snmpbulkwalk.exe`, `snmpgetnext.exe` |
   | **FPing Binary Path** | `C:/fping/fping.exe` |
   | **Spine Binary File Location**, if you use Spine | `C:/spine/bin/spine.exe` |

   Use the CLI `php.exe`, not the IIS FastCGI executable. If you select
   Spine, also check **Spine Config File Path**. The **Cacti Log Path**
   defaults to `log/cacti.log` in the Cacti directory.

## Schedule and verify the poller

1. Sign in as the poller account and run the command that the task will run:

   ```console
   C:\php\php.exe -q C:\inetpub\wwwroot\cacti\poller.php
   ```

   Check `log\cacti.log`, and fix permission and configuration errors before
   you schedule. RRD files exist only for data sources that you configured.

2. In **Task Scheduler**, select **Create Task**. Select the poller account
   and **Run whether user is logged on or not**, with the right to log on as
   a batch job. Do not select **Run with highest privileges** unless a local
   requirement needs it.

3. Add a daily trigger that repeats every **5 minutes** indefinitely. If you
   change **Cron/Daemon Interval** under **Console > Configuration >
   Settings > Poller**, change the trigger to match.

4. Add a **Start a program** action:

   - **Program/script:** `C:\php\php.exe`
   - **Add arguments:** `-q "C:\inetpub\wwwroot\cacti\poller.php"`
   - **Start in:** `C:\inetpub\wwwroot\cacti`

5. Under **Settings**, select **Do not start a new instance**, and check any
   execution time limit against your polling cycle.

6. Run the task, then check the task history, the poller statistics in Cacti,
   and the freshness of a graph.

<a id="references"></a>
## Next steps

- [Upgrading Cacti under Windows](Upgrading-Cacti-Under-Windows.md)
- [Hardening a Cacti installation](Hardening-Cacti-Installation.md)

[manual-12]: <https://github.com/Cacti/documentation/tree/1.2.x>
[php-windows]: <https://www.php.net/manual/en/install.windows.manual.php>
[php-iis]: <https://www.php.net/manual/en/install.windows.iis.php>
[php-apache]: <https://www.php.net/manual/en/install.windows.apache2.php>
[tz]: <https://dev.mysql.com/doc/refman/8.4/en/time-zone-support.html>
[iis-fastcgi]:
    <https://learn.microsoft.com/en-us/iis/configuration/system.webserver/fastcgi/>
[iis-identity]:
    <https://learn.microsoft.com/en-us/iis/manage/configuring-security/application-pool-identities>

---

Copyright (c) 2004-2026 The Cacti Group
