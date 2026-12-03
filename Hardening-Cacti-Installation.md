# Harden a Cacti installation

Apply these checks to the main server and to each remote collector. Start
with the service accounts and paths from your distribution's installation
guide. Test changes on a representative host while you can still restore
the previous configuration.

## Separate runtime data from application files

Identify the web, scheduler and poller accounts. Give the process that
writes each RRD or log directory access to that directory. Keep PHP
application files and plugin code writable by the deployment account.
Restrict the database configuration files to the accounts that read them.
After changing ownership, confirm that a web login succeeds, a fresh poll
produces a log entry, and an existing graph gets a new data point.

## Limit network access

Allow the web interface over HTTPS for its intended users. Restrict
database access to the hosts that require it, including both connection
directions for [remote collectors](How-To-Setup-Remote-Pollers.md). Use
read-only device credentials for polling. Keep install packages, database
exports and backups outside the web root.

## Verify the web server configuration

The distribution includes Apache access rules for directories such as
`cli/` and `log/`. Confirm the deployed virtual host enforces the
restrictions. Nginx needs equivalent location rules. Request the path to
an existing CLI script or log from a test client and verify that access is
denied. Then open a normal graph page and verify that it still renders.

Use the [Enterprise Linux](Install-Under-Enterprise-Linux-LAMP.md) or
[Ubuntu/Debian](Installing-Under-Ubuntu-Debian.md) installation guide for
the service configuration on your platform.

---

Copyright (c) 2004-2026 The Cacti Group
