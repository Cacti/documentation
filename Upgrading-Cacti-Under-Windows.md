# Upgrading Cacti under Windows

This page upgrades a source installation of Cacti 1.2 (or an earlier 1.3
development build) to Cacti 1.3, the unreleased `develop` branch, on Windows
Server. You need administrator access, a maintenance window, and space for a
full backup. CI tests the PHP extensions, RRDtool, and the script server on
Windows; it has not tested a complete installation, so rehearse the upgrade
on a test server first. For a managed installation, follow the upgrade
procedure of its installer and do not overwrite its files with an unrelated
archive.

Read [Requirements](Requirements.md) and the [release
notes](Version-Specific-Release-Notes.md) first. The checks and the database
upgrade are the same as in [Upgrading Cacti](Upgrading-Cacti.md).

## Pause collection and take a recoverable backup

1. Under **Console > Configuration > Settings > Poller**, clear **Data
   Collection Enabled** and save. Disable the Scheduled Task that launches
   `poller.php`, or stop the service that manages your poller, and record its
   settings so that you can restore them. Use [Task Scheduler][tasks]; this
   does not finish a poll that is already running.

2. Wait for running pollers, Spine processes, script servers, and plugin
   jobs to finish, including on remote collectors. Restrict web access to the
   upgrade administrator, flush pending RRD-cache writes, and do not start a
   manual poll.

3. Create a protected backup directory outside the web root. From **Command
   Prompt**, dump the database. Replace the executable path, account,
   database name, and output path, and add your host, port, and TLS options.
   `--password` prompts instead of putting a password in the command:

   ```bat
   "C:\path\to\mysqldump.exe" --user=YOUR_BACKUP_USER --password ^
     --lock-tables --quick --routines --events --triggers ^
     --databases cacti --result-file="D:\CactiBackup\cacti-YYYYMMDD.sql"
   ```

   With all writers paused, this [dump example][dump] uses table locks to
   cover transactional and non-transactional tables; see [Back up the
   database and files](Upgrading-Cacti.md#back-up-the-database-and-files) for
   the reasons. Use a new output file name and check that the dump finished.

4. Back up the Cacti tree, including hidden files, to a destination outside
   the web root. [Robocopy][robocopy] keeps permissions when you run it with
   the required privileges:

   ```bat
   robocopy "C:\inetpub\wwwroot\cacti" "D:\CactiBackup\cacti-YYYYMMDD" /E /COPYALL /SL /XJ /R:2 /W:2
   ```

   Exit codes of 8 or greater are copy failures. Confirm that the backup
   holds `include\config.php`, the RRD files, custom scripts, query
   resources, plugins, and the CSRF secret
   (`include\vendor\csrf\csrf-secret.php`
   or the path in `$path_csrf_secret`). Also save the paths outside the tree,
   the Spine configuration, the scheduler and web server settings, database
   grants, and certificates. The example copies symbolic links and excludes
   junctions, so back up junction targets separately. Keep the file backup and
   the dump together as one recovery set, and test a restore.

## Install and verify the upgrade

1. Stage the new source in a separate directory, and build its dependencies
   there. Record the commit:

   ```bat
   git clone --branch develop --depth 1 https://github.com/Cacti/cacti.git D:\cacti-staging
   git -C D:\cacti-staging rev-parse HEAD
   cd /d D:\cacti-staging
   composer install --no-dev
   composer check-platform-reqs --no-dev
   ```

2. Move the old `include\vendor` to the backup directory, so that no old
   packages remain. Robocopy can move a directory to another drive; the `move`
   command cannot. Then copy the staged files over the installation without
   `.git`. Existing files such as `include\config.php`, plugins, and the RRD
   and log directories stay, because the staged tree does not contain them:

   ```bat
   robocopy "C:\inetpub\wwwroot\cacti\include\vendor" "D:\CactiBackup\vendor-old-YYYYMMDD" /E /MOVE /R:2 /W:2
   robocopy "D:\cacti-staging" "C:\inetpub\wwwroot\cacti" /E /XD .git /R:2 /W:2
   ```

   Restore the two site files that the old directory held, the CSRF secret
   and, on IIS, the `web.config` that blocks PHP files:

   ```bat
   robocopy "D:\CactiBackup\vendor-old-YYYYMMDD\csrf" "C:\inetpub\wwwroot\cacti\include\vendor\csrf" csrf-secret.php
   robocopy "D:\CactiBackup\vendor-old-YYYYMMDD" "C:\inetpub\wwwroot\cacti\include\vendor" web.config
   ```

   Then request `/cacti/include/vendor/autoload.php` in a browser. The server
   must refuse it. If it does not, stop and repair the [web server
   rules](Installing-Under-Windows.md#configure-the-web-server).

3. Compare `include\config.php.dist` with your `include\config.php` and keep
   your credentials, collector IDs, and paths.
   Check plugin and custom-script compatibility.

4. Check the file permissions for the web and poller accounts, and compare
   your web server rules with [Installing Under
   Windows](Installing-Under-Windows.md#configure-the-web-server). Open the
   Cacti URL as an administrator and complete the database upgrade. If it
   ends with errors, run `C:\php\php.exe cli\upgrade_database.php` as the
   poller account.

5. Update remote collectors with their schedulers paused, and check each
   one's version, connectivity, logs, and Spine version.

6. Re-enable **Data Collection Enabled** and restore the scheduled task only
   after the upgrade succeeds. Check a full poll cycle, new RRD samples, and
   representative graphs. To recover, stop the writers and restore the
   matching files, database, RRDs, and configuration together.

[tasks]:<https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-change>
[dump]:<https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html>
[robocopy]:<https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy>

---

Copyright (c) 2004-2026 The Cacti Group
