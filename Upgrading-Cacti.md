# Upgrading Cacti Under UNIX Compatible Operating Systems

This page upgrades a source installation of Cacti 1.2 (or an earlier 1.3
development build) to Cacti 1.3, the unreleased `develop` branch. You need
administrator access, a maintenance window, and enough disk space for a full
backup. For a package-managed installation, use the package maintainer's
procedure. For other platforms, see
[Windows](Upgrading-Cacti-Under-Windows.md) and
[FreeBSD](Upgrading-Cacti-Under-FreeBSD.md).

Read [Requirements](Requirements.md) and
[Version-Specific Release Notes](Version-Specific-Release-Notes.md) first,
and test the whole upgrade on an isolated copy of the database and files. Keep
other upgrades, such as a new database major version, separate unless Cacti
1.3 requires them.

The commands use these examples. Replace them with your values and run them
as root in one shell, so that the variables stay set:

```sh
CACTI_DIR=/var/www/html/cacti
STAGING_DIR=/var/tmp/cacti-1.3-dev
BACKUP_DIR=/srv/backups/cacti-before-1.3-dev
WEB_USER=www-data          # apache on Enterprise Linux
```

## Stop writers before backing up

1. Clear **Data Collection Enabled** under the poller settings.
2. Suspend the actual scheduler on each affected collector: disable only the
   Cacti cron entry, or stop the `cactid` service. Record the settings so you
   can restore them. Do not disable all system cron jobs.
3. Wait for running poller, Spine, script-server, Boost, and plugin jobs to
   finish, and block web requests that change the installation. The
   application switch alone does not stop every writer.
4. If a collector uses `rrdcached`, flush its pending writes first, and do
   the same on remote collectors.

Keep writers stopped until both backups are complete.

<a id="back-up-the-database-and-complete-installation"></a>
## Back up the database and files

Record the installed Cacti, Spine, PHP, and database versions, the paths, the
service accounts, the scheduler entries, and the remote-collector
configuration. Store backups outside the web root with access limited to
administrators.

1. Dump the database. `--lock-tables` blocks writers and is correct only
   because every writer is stopped. `--single-transaction` does not cover
   non-`InnoDB` tables, and the `MEMORY` tables listed in [Galera and other
   clusters](General-Installing-Instructions.md#galera-and-other-clusters)
   lose their rows when the server restarts. Use `mariadb-dump` where the
   server provides only that name. Enter the password at the prompt:

   ```sh
   umask 077
   mkdir -p "$BACKUP_DIR"
   mysqldump --user=backup_user --password --lock-tables --quick \
     --routines --events --triggers cacti > "$BACKUP_DIR/cacti.sql"
   ```

   An output file does not prove a successful dump; stop if the command
   fails. See the [mysqldump documentation][dump] for the privileges.

2. Archive the installation, including the RRD files and hidden files, and
   list the archive:

   ```sh
   tar -czpf "$BACKUP_DIR/cacti-files.tar.gz" -C "$(dirname "$CACTI_DIR")" \
     "$(basename "$CACTI_DIR")"
   tar -tzf "$BACKUP_DIR/cacti-files.tar.gz" | head
   ```

   Back up separately any RRD, configuration, or resource path outside the
   tree; `tar` keeps a symbolic link, not its target. Keep the permissions
   and ownership needed for a restore.

3. Note the CSRF secret. Cacti 1.2 stores it in
   `include/vendor/csrf/csrf-secret.php`, or at the path in
   `$path_csrf_secret` in `include/config.php`. Cacti 1.3 reads it only to
   accept form tokens issued before the upgrade; the commands below keep it.

4. Save the database account and grant definitions and any connection
   certificates; a dump does not include them. Back up remote-collector
   databases and local files too. Do not exclude `*.rrd`: they are your
   history.

Rehearse a restore on an isolated system before you continue.

## Stage the new files

1. Get the source and record its commit. The first line ends the private
   file mode of the backup steps. Without it, the web account could not read
   the new files:

   ```sh
   umask 022
   git clone --branch develop --depth 1 https://github.com/Cacti/cacti.git \
     "$STAGING_DIR"
   git -C "$STAGING_DIR" rev-parse HEAD
   ```

   For a release archive instead, follow that release's own instructions.

2. Cacti 1.3 needs PHP 8.3 or later (1.2.x needs 8.2); check every web
   server and collector. The `develop` source has no `include/vendor`, so
   build it in the staging directory. Never run `composer update` on a live
   installation:

   ```sh
   cd "$STAGING_DIR"
   composer install --no-dev
   composer check-platform-reqs --no-dev
   ```

   Every line of the check must end in `success`.

<a id="check-development-dependencies"></a>
<a id="install-the-staged-files"></a>
## Install the staged files

A plain `cp -a "$STAGING_DIR"/. "$CACTI_DIR"/` is unsafe: it copies `.git`,
changes the owner and mode of `rra`, `log`, and `cache`, and merges the new
`include/vendor` into the old one, which keeps packages that 1.3 no longer
uses. This sequence avoids all three:

```sh
: "${CACTI_DIR:?}" "${STAGING_DIR:?}" "${BACKUP_DIR:?}" "${WEB_USER:?}"
CSRF="$CACTI_DIR/include/vendor/csrf/csrf-secret.php"
[ -f "$CSRF" ] && cp -p "$CSRF" "$BACKUP_DIR/csrf-secret.php"
mv "$CACTI_DIR/include/vendor" "$BACKUP_DIR/vendor-old"
tar -C "$STAGING_DIR" --exclude=./.git -cf - . |
  tar -C "$CACTI_DIR" --no-same-owner --no-overwrite-dir -xf -
if [ -f "$BACKUP_DIR/csrf-secret.php" ]; then
  mkdir -p "$CACTI_DIR/include/vendor/csrf"
  cp -p "$BACKUP_DIR/csrf-secret.php" "$CACTI_DIR/include/vendor/csrf/"
fi
find "$CACTI_DIR/cache" -type d ! -user "$WEB_USER" \
  -exec chown "$WEB_USER" {} +
```

The first line stops with an error if a variable is not set. The commands use
GNU `tar`. The sequence moves the old `include/vendor` away and restores the
CSRF secret (a secret at another `$path_csrf_secret` is outside the vendor
tree and stays). It copies the staged tree without `.git`; files that the
staged tree does not contain, such as `include/config.php`, plugins, and
custom scripts, stay, and existing directories keep their owner and mode. The
last command gives the web account the cache subdirectories that this release
adds.

Then check the result:

1. Confirm that `$CACTI_DIR/poller.php` exists directly in the installation,
   not in a nested directory, and that `$CACTI_DIR/.git` does not.
2. Compare `include/config.php.dist` with your `include/config.php` for new
   options. Do not replace credentials, collector IDs, or paths.
3. Check plugin and custom-script compatibility with the new files.
4. Compare the deny rules of your web server with the current install guide
   for your platform, such as [Configure
   Apache](Installing-Under-Ubuntu-Debian.md#configure-apache). A 1.2
   configuration can lack rules for `service`, hidden files, or `build`.
5. Check permissions for the accounts that run the web server, the poller,
   and maintenance jobs. Do not make the whole tree writable.

## Run and verify the upgrade

1. Open the Cacti URL as an administrator and follow the database upgrade
   pages. Read each error before you continue. The installer needs the
   timezone grant: `GRANT SELECT ON mysql.time_zone_name TO
   'cactiuser'@'localhost';`. Replace `cactiuser` with the account in
   `include/config.php`.

   If the wizard ends with errors, run the upgrade from the command line as
   the web account. Its options are `--debug`, `--forcever=VERSION`, and
   `--local`. Use `--local` on a Remote Data Collector. Do not use
   `--forcever` or edit the database version to bypass a check.

   ```sh
   runuser -u "$WEB_USER" -- php "$CACTI_DIR/cli/upgrade_database.php"
   ```

2. Check the result. Cacti upgrades through every release in its list of
   known versions. If the database reports a version outside that list,
   `cli/upgrade_database.php` stops with `Unable to identify version, cannot
   upgrade.` Wait for a build that knows that release.

### Large log tables after an upgrade from 1.2

The upgrade adds a primary key to `user_log` and `rrdcheck`. On large
tables, Cacti swaps in empty copies, keeps the old ones as
`user_log_pre_1_3_0` and `rrdcheck_pre_1_3_0`, and copies the rows inside the
**User Log Retention** (default 1 year) and **Result Retention** (default 1
week) windows back in the background. The installer reports the running
tasks, the Cacti log records each completed copy, and the poller restarts an
unfinished one. Until then the User Log and the RRDfile Checker show only new
and already copied entries. A completed copy drops the old table; keep the
pre-upgrade backup if you need older entries.

### Confirm and resume

Confirm the installed version, the upgrade result, credentials, paths, plugin
state, and collector configuration. Check each remote collector; two polling
cycles do not prove an upgrade. Restore web access and the saved scheduler
only after the checks succeed, then re-enable collection with either cron or
the daemon, not both. Verify the logs, data freshness, and RRD updates.

## Recovery

If the upgrade fails, keep writers stopped while you decide whether to retry
or restore. Replacing PHP files does not undo a database migration. Restore
the matching database, application files, RRD data, and external
configuration, including remote-collector state, and verify the result before
you re-enable schedulers. A restore discards data collected after the backup.

[dump]:<https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html>

---

Copyright (c) 2004-2026 The Cacti Group
