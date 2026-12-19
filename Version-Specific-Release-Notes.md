# Version Specific Release Notes

This page tells you where to find what changed in each Cacti release and which
requirements change when you upgrade from Cacti 1.2 to the unreleased 1.3
(`develop`) branch. Read it before you plan an upgrade, then follow
[Upgrading Cacti](Upgrading-Cacti.md).

## Where to find release notes

- [Cacti releases][releases] on GitHub hold the notes of every published
  release. Cacti 1.3 has no release yet.
- `CHANGELOG` in the Cacti source root lists changes per version, newest
  first. The top section, `1.3.0-dev`, lists the changes on `develop`.
- `changelog.d/` holds one-line fragments for changes that a release fold
  has not yet moved into `CHANGELOG`.
- [Security advisories][advisories] list fixed vulnerabilities and the
  versions that contain the fixes.

Each `CHANGELOG` line starts with `-issue#1234:` (a fix),
`-feature#1234:` (an enhancement), or `-security#1234:` (a security fix; a
GitHub advisory identifier can replace the number). Search the file for the
issue number you care about, and read the sections for the versions in
between to see what changed between two 1.2 releases.

## Requirement changes from 1.2 to 1.3

These values come from the code of the 1.2.x branch and of `develop`. Check
them again against the revision that you deploy.

| Requirement | Cacti 1.2.x | Cacti 1.3 (`develop`) |
| --- | --- | --- |
| PHP | 8.2 or later (`composer.json`) | 8.3 or later in the PHP 8 series (`^8.3`) |
| Recommended database | MariaDB 10.5 or MySQL 8.0 and later | MariaDB 10.11 or MySQL 8.4 and later |
| RRDtool versions that you can select | 1.3 and later | 1.5 and later |
| PHP dependencies | The release tree ships `include/vendor`. | `include/vendor` ships only bundled files (`GoogleAuthenticator`, `parsedown`, `phpgettext`); Composer packages and `include/vendor/autoload.php` are absent until you run `composer install --no-dev` in the staging directory. |

[Requirements](Requirements.md#php-extensions) lists the PHP extensions for
1.3.

## What the upgrade changes in your installation

The database upgrade from 1.2 to 1.3 (`install/upgrades/1_3_0.php`) changes
the following. Plan for these effects before you upgrade production, and read
the script if you maintain plugins that read or write these tables.

- **Log tables:** it adds a primary key to `user_log` and `rrdcheck` by
  swapping in new tables and copying the rows inside the retention windows
  in the background. See [Large log
  tables](Upgrading-Cacti.md#large-log-tables-after-an-upgrade-from-12).
- **Login providers:** it moves the LDAP and domain settings into the
  `login_providers` table and drops `user_domains` and `user_domains_ldap`
  once every row is migrated. It adds OpenID Connect account-link tables,
  two-factor columns and a `disabled_reason` column on `user_auth`, and an
  `auto_assignments` column on `user_auth_group`.
- **Collection:** it converts `processes` to `InnoDB` with a unique task key
  and a `hostname` column, adds the process lock table, adds retry, SSL, and
  log-level columns to `poller`, `host`, and `poller_item`, and changes the
  statistics tables (`data_source_stats_*`) to a new primary key, using Aria
  on MariaDB.
- **Reports:** it converts report schedules to the new schedule columns.
- **Admin Notifications:** it creates the notification tables and moves the
  old debounce and interval settings into them.
- **Packages and automation:** it adds package repositories, public keys, and
  host-template metadata, new automation rule tables, and `ignore_ips` on
  automation networks. It removes the `trust_signer` setting, clears the
  `plugin_available` download cache, and deletes files from old releases
  (`prune_deprecated_files()`).
- **Settings and themes:** it widens `settings.name` to 255 characters and
  resets the retired themes `carrot` and `hollyberry` to `modern`, for the
  system default and for each user who selected one of them.

[releases]: <https://github.com/Cacti/cacti/releases>
[advisories]: <https://github.com/Cacti/cacti/security/advisories>

---

Copyright (c) 2004-2026 The Cacti Group
