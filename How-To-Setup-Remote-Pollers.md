# Remote Poller Setup

Put a collector near the devices it polls when latency or network boundaries
make polling from the primary server unreliable. Start with one remote device.
Verify that the primary receives its samples before moving other devices.

## Setup Instructions

Install the same Cacti version on the primary and remote servers. Follow
[Installing Cacti](General-Installing-Instructions.md) to prepare each host.
Complete the database setup below before running the remote installer.

This example uses a primary server at `192.168.1.5` and two remote collectors
at `192.168.1.10` and `192.168.1.20`. Substitute your own addresses.

## Database Configuration

Each server needs its own local database. Remote collectors also connect to
the primary database, and the primary connects to each remote database for
synchronization. Configure both directions and test them separately.

| Database server | Client address | Example account | Purpose |
| --- | --- | --- | --- |
| Primary | `192.168.1.10` | `cacti_remote1` | Collector 1 reports to the primary |
| Primary | `192.168.1.20` | `cacti_remote2` | Collector 2 reports to the primary |
| Collector 1 | `192.168.1.5` | `cacti_sync` | Primary synchronizes collector 1 |
| Collector 2 | `192.168.1.5` | `cacti_sync` | Primary synchronizes collector 2 |

Create each account on the indicated database server. Restrict the account
to the client address that server sees after any address translation. Use
a separate secret for each account. Grant the required privileges on the
local Cacti database only. For example, after creating the first account,
run this statement on the primary if the database is named `cacti`.

```sql
GRANT ALL PRIVILEGES ON cacti.* TO 'cacti_remote1'@'192.168.1.10';
```

Repeat for the remaining rows with the corresponding account and address.
Keep the local database accounts in place. Restrict access to the database
port to the required hosts. Configure matching TLS settings in Cacti and
Spine if you use database TLS.

## Spine configuration

If the remote collector uses Spine, configure both connections in its
`spine.conf`. Match `DB_*` to the local database and `RDB_*` to the primary.
For collector 1, set `RDB_Host` to `192.168.1.5`, `RDB_Database` to `cacti`,
`RDB_User` to `cacti_remote1` and `RDB_Port` to the primary's database port.
Set `RDB_Pass` to that account's secret. Use collector 2's own account on
the second host. Restrict access to both configuration files.

For TLS, check `RDB_UseSSL`, `RDB_SSL_Key`, `RDB_SSL_Cert` and `RDB_SSL_CA`
in the configuration example for your Spine release.

## Spine poller and max connections

Estimate the connections needed by each Spine instance. Allow additional
capacity for the web interface, synchronization and other database clients.

```text
connections = processes × (1 + threads per process + PHP servers per process)
```

Check peak usage during a full polling cycle before adjusting the database
connection limit.

## Remote poller config.php setup

1. On each remote collector, copy `include/config.php.dist` to
   `include/config.php` only if the file does not exist. Keep `$database_*`
   pointed at its local database.
2. Enable the `$rdatabase_*` settings for the primary connection. For the
   first collector, set `$rdatabase_hostname` to `192.168.1.5`,
   `$rdatabase_default` to `cacti` and `$rdatabase_username` to
   `cacti_remote1`. Set the matching password, port and TLS options.
   Leave the remote settings disabled on the primary.
3. Give the web server write access to the remote configuration file during
   installation. Open the installer over a protected connection, select
   **New Remote Poller** and choose **Test Connection**. Resolve any error
   before continuing. The installer writes the assigned `$poller_id`.
   Restore read-only access for the web server after installation.
4. On the primary, edit each remote data collector. Under **Remote Database
   Connection**, enter the collector's reachable address, database name,
   port and synchronization credentials. For collector 1, use
   `192.168.1.10`, `cacti` and the `cacti_sync` account on that host.
   Select **Test Connection** to check the reverse connection.

## Scheduled polling

Run one scheduler per collector. Match **Cron/Daemon Interval** under
**Console > Configuration > Settings > Poller** to the scheduler. Check the
[installation guide](General-Installing-Instructions.md) for the appropriate
command and account.

Assign one device to the remote collector. Check the poller log on that host
and confirm that a graph on the primary shows new samples. If the collector
can reach the device but the graph stays empty, repeat both database tests
and check the collector ID before changing the graph template.

## References

- [Cacti configuration example](https://github.com/Cacti/cacti/blob/7ab8abcf18cfaefabfb821835062cf524d8b0a25/include/config.php.dist)
- [Remote installation checks](https://github.com/Cacti/cacti/blob/7ab8abcf18cfaefabfb821835062cf524d8b0a25/lib/installer.php)
- [MySQL CREATE USER](https://dev.mysql.com/doc/refman/8.0/en/create-user.html)
- [MariaDB CREATE USER](https://mariadb.com/docs/server/reference/sql-statements/account-management-sql-statements/create-user)

---

Copyright (c) 2004-2026 The Cacti Group
