# Converting a Debian or Ubuntu Package Installation to Source

This procedure moves a Cacti that you installed with `apt install cacti` on
Debian or Ubuntu to a source installation of Cacti 1.3 (the unreleased
`develop` branch), keeping the database, RRD files, and configuration. You
need root access, a maintenance window, and a tested backup. The
distribution packages are Cacti 1.2 releases, so the conversion includes a
database upgrade to 1.3. Test it on an isolated copy of the server first, on
a [supported operating system](Requirements.md#supported-operating-systems).

## Package layout

The table shows the layout of the Ubuntu 26.04 `cacti` package, version
`1.2.30+ds1`. Check your system with `dpkg -L cacti`; other releases and
Debian can differ.

| Item | Package location | Source installation in this manual |
| --- | --- | --- |
| Application | `/usr/share/cacti/site` | `/var/www/html/cacti` |
| Configuration | `/etc/cacti/debian.php`, linked as `include/config.php` | `include/config.php` |
| RRD files | `/var/lib/cacti/rra`, linked as `rra` | `rra` |
| Log files | `/var/log/cacti`, linked as `log` | `log` |
| Cache | `/var/lib/cacti/cache`, linked as `cache` | `cache` |
| CSRF secret | `/var/lib/cacti/csrf/secret.php`, set by `$path_csrf_secret` in `debian.php` | `include/vendor/csrf/csrf-secret.php` |
| Apache configuration | `cacti` in `/etc/apache2/conf-available` with `Alias /cacti /usr/share/cacti/site` | The site in [Installing Cacti on Ubuntu or Debian](Installing-Under-Ubuntu-Debian.md) |
| Scheduler | `/etc/cron.d/cacti`, which runs as `www-data` | The cron or `cactid` setup in the general guide |

> **Warning**: Do not run `apt-get purge cacti`. The package's removal script
> deletes `/var/lib/cacti` (your RRD files), `/var/log/cacti`, and
> `/etc/cacti/debian.php`, and can offer to delete the database. Use
> `apt-get remove`, and answer no to any prompt that removes data.

## Convert the installation

1. Record the Cacti version (`dpkg -l cacti`), the database name and
   account, the PHP and web server configuration, the scheduler, the
   plugins, and the Spine configuration. Read the database settings in
   `/etc/cacti/debian.php`, and do not paste that file anywhere: it holds the
   database password.

2. Pause the writers and take a complete backup. Follow [Stop writers before
   backing up](Upgrading-Cacti.md#stop-writers-before-backing-up) and [Back up
   the database and files](Upgrading-Cacti.md#back-up-the-database-and-files).
   Include `/var/lib/cacti/rra`, `/var/log/cacti`, `/etc/cacti`, and the
   plugins. Do not stop the system cron service. Rehearse the restore.

3. Prepare the source tree. Follow [Installing Cacti on Ubuntu or
   Debian](Installing-Under-Ubuntu-Debian.md) up to, but not including, the
   database creation. Stage the source in `/var/www/html/cacti` as described
   in [Get the source and its
   dependencies](General-Installing-Instructions.md#get-the-source-and-its-dependencies).
   Do not create a new database, and do not import `cacti.sql` over the
   existing one.

4. Create `include/config.php` from `include/config.php.dist`. Copy the
   database name, host, account, password, and port from
   `/etc/cacti/debian.php`, and set `$url_path`. If `debian.php` sets
   `$path_csrf_secret`, copy that line too, so that Cacti 1.3 accepts form
   tokens issued before the upgrade. Set the permissions as in the Ubuntu and
   Debian guide.

5. Grant the application account access to the timezone table, which the
   installer checks, and load the timezone data if it is empty (see
   [Configure MySQL or
   MariaDB](General-Installing-Instructions.md#configure-mysql-or-mariadb)):

   ```sql
   GRANT SELECT ON mysql.time_zone_name TO 'cactiuser'@'localhost';
   ```

6. Copy the RRD files into the new tree, keeping ownership and permissions.
   Copy plugins and custom scripts only after you check that they support
   Cacti 1.3. The package's `cache` contents are temporary and need no copy.

   ```console
   cp -a /var/lib/cacti/rra/. /var/www/html/cacti/rra/
   ```

7. Remove the package without purging it, and take over the scheduler and
   web server. Removal leaves `/etc/cron.d/cacti`; disable it so that two
   schedulers do not run. Disable the package's Apache configuration, which
   also answers to `/cacti`:

   ```console
   apt-get remove cacti
   mv /etc/cron.d/cacti /root/cacti.cron.disabled
   a2disconf cacti
   ```

   Then enable the site from the Ubuntu and Debian guide and reload Apache.
   Keep the backup and the old files.

8. Upgrade the database as in [Run and verify the
   upgrade](Upgrading-Cacti.md#run-and-verify-the-upgrade). If the wizard
   ends with errors, run the command-line upgrade named there, and run it
   again until it reports no errors.

9. Reset the settings that still point at the package layout. Under
   **Console > Configuration > Settings > Paths**, set **Cacti Log Path** to
   `/var/www/html/cacti/log/cacti.log` (the package value is
   `/var/log/cacti/cacti.log`), and set **Spine Binary File Location** and
   **Spine Config File Path** to your Spine files (the package values are
   `/usr/sbin/spine` and `/etc/cacti/spine.conf`).

10. Rebuild the poller cache as the web account. The `poller_item` table
    keeps the old RRD folder in its `rrd_path` column, so without this step
    polling writes nothing to the new `rra` directory:

    ```console
    runuser -u www-data -- php /var/www/html/cacti/cli/rebuild_poller_cache.php
    ```

11. Schedule polling with the single scheduler of the [general
    guide](General-Installing-Instructions.md#schedule-collection-after-installation).
    Check the paths, plugins, and collector connectivity, and upgrade any
    remote collectors, before you resume collection.

## Verify the conversion

1. Sign in and open a graph that has history. The old data appears, which
   shows that the RRD files are in place.
2. Request `https://cacti.example.com/cacti/log/`. It returns 403.
3. After the next scheduled poll, check `log/cacti.log` and confirm that a
   graph shows a recent sample.
4. Make sure no package operation can overwrite the source tree. To undo the
   conversion, stop the writers and restore the files, database, RRD files,
   and configuration together.

---

Copyright (c) 2004-2026 The Cacti Group
