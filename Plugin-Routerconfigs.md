# Router Configs

Router Configs backs up the configuration of routers and switches, keeps the
earlier versions in an archive, and shows the differences between two backups.
Network administrators use it to keep a record of device configuration changes
next to their monitoring. Depending on the device type, a backup either has
the device copy its configuration to a TFTP server, or has the plugin capture
the output of a command over SSH.

This guide describes Router Configs 3.0, which declares Cacti 1.2.29 as its
minimum version in its `INFO` file.

## Requirements

- Cacti 1.2.29 or later. No other plugin is required.
- For TFTP device types: a TFTP server that the devices can reach. The server
  writes to a directory that the poller user can read.
- For SSH capture device types and for SSH, SCP, and SFTP connections: the PHP
  `ssh2` extension. SSH capture device types need no TFTP server.
- For encrypted credentials: the PHP `sodium` extension.
- Optional: an external `scp` program, set in **SCP Path**.
- Optional: the Thold plugin. The **Thold Notification List** setting appears
  only when Thold's `plugin_notification_lists` table exists.
- The PHP binary path from the Cacti **Paths** settings. The poller uses it
  to start the backup script. If it is empty, the poller uses `php`.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md) for the common steps. Install the
plugin in `plugins/routerconfigs`.

The TFTP backup directory and the archive directory must be outside the Cacti
directory. The plugin refuses directories inside it, because the web server
could serve configurations from there. The archive directory must be an
absolute path to an existing directory. Create both directories before the
first backup:

- Let the TFTP server write to the TFTP backup directory.
- Let the poller user read and write both directories.

The defaults are `/var/lib/cacti/routerconfigs/incoming/` and
`/var/lib/cacti/routerconfigs/archive/`.

On install and upgrade, the plugin adds built-in device types. It never
overwrites a device type that has the same name.

| Method | Device types |
| --- | --- |
| TFTP | Cisco IOS, Cisco CatOS, Cisco Nexus, HP Comware, Dell Switch, Ruckus ICX, Ubiquiti EdgeSwitch, Netgear Managed, TP-Link JetStream |
| SSH capture | MikroTik RouterOS, Juniper Junos, Arista EOS, HPE Aruba CX, Extreme EXOS, Huawei VRP, Fortinet FortiOS |

Prompts and commands differ between models and firmware, so check each
definition against your own devices.

Uninstalling the plugin runs no cleanup. The tables and the backup files
remain.

### Encrypt stored credentials

By default, the plugin stores account and enable passwords in a reversible
encoding. To encrypt them, add a key of at least 16 characters to the Cacti
`include/config.php` file:

```php
$routerconfigs_secret_key = 'a long random value';
```

The plugin re-encrypts existing passwords the next time a backup uses them or
you enter a new password. Keep a copy of the key with your Cacti backups.
Without the key, the plugin cannot read the encrypted passwords.

## Permissions

| Realm | Allows |
| --- | --- |
| **Router Configs** | The pages `router-devices.php`, `router-accounts.php`, `router-backups.php`, `router-compare.php`, and `router-devtypes.php`. |

A user with this realm can point a device at any address and run a backup with
any stored account. Grant it only to people who may use those credentials.

## First use

1. Select **Console > Configuration > Settings**, then the **Router Configs**
   tab. Review **TFTP Server IP**, **TFTP Backup Directory Path**, and
   **Archive Directory Path**, then save.
2. Open **Console > Utilities > Router Configs** and select the
   **Authentication** tab. Add an account with a name, a username, a password,
   and, if needed, an enable password.
3. Select the **Device Types** tab. Check that the type for your device
   exists, or add one.
4. Select the **Devices** tab and add a device. Set **Description**, **IP
   Address**, **Device Type**, **Connection Type**, **Authentication
   Account**, and the schedule.
5. Select the device, then choose **Backup** from the actions list.
   The backup starts at once.
6. Select the **Backups** tab. The new configuration appears in the list.
   Select **View Config** to read it.

If **Presentation Mode** is **Top Tab**, Router Configs appears as a tab
instead of a console menu entry.

<a id="using-router-configs"></a>
<a id="set-up-a-device"></a>
<a id="background-processing"></a>
## Daily tasks

The pages share a row of tabs: **Devices**, **Device Types**,
**Authentication**, **Backups**, and **Compare**.

![Device list with three synthetic devices][img-routerconfigs-devices]

![Backups list with four synthetic backups][img-routerconfigs-backups]

### Set up a device type

A device type holds the connection type, the username and password prompts,
the **Copy TFTP** command, an optional **Capture Command**, **Show Version**,
the confirmation prompts, the timeouts, **Any Key prompt**, and **Post-Login
Prompts**. A **Capture Command** always runs over SSH and needs no TFTP
server. SSH capture types never fall back to Telnet.

### Schedule a device

Set **Schedule Type**, **Rerun Every**, and, for weekly and monthly schedules,
**Days of Week**, **Months of Year**, **Days of Month**, **Weeks of Month**, and
**Days of Week (Monthly)**. The optional **TFTP Server** field overrides the
global setting. A device with the Manual schedule type is backed up only when
you choose **Backup**.

The device bulk actions are **Backup**, **Edit (bulk change settings)**,
**Delete**, **Enable**, **Disable**, and **Clear SSH Host Key**. Use **Clear
SSH Host Key** only after you verify a legitimate host key change on the
device.

The plugin also adds **Add to RouterConfigs Backup** to the actions of the
Cacti devices list. It adds the selected devices and skips those already
present.

### Compare two backups

1. On the **Backups** tab, select **Compare** for a stored configuration, or
   open the **Compare** tab.
2. Choose the two backups.
3. Set **Diff Mode** to **Inline** or **Side by Side**, and set the number of
   **Context Lines**.

The **Compare Output** box shows the differences, or `There are no Changes`.

### How backups run

The poller starts `router-download.php` in the background during the first
poller interval of every hour. In the hour set by **Download Hour**, it backs
up each enabled device whose next backup time has come. In other hours, it
retries only the devices whose last backup failed. After a run, the retention
cleanup deletes backups older than **Retention Period** days, except those of
disabled or removed devices when **Keep Inactive Device Backups** is on.
Storage grows with the number of devices and the retention period.

## Settings

Settings are on the **Router Configs** tab of **Console > Configuration >
Settings**, in three sections.

### General Settings

| Setting | Default | Effect |
| --- | --- | --- |
| **Presentation Mode** | Console | Shows Router Configs in the console menu or as a top tab. |
| **Config Diff Context Lines** | 3 | The unchanged lines around each change in a comparison. |
| **Default timeout** | 1 | Seconds to wait for a response. |
| **Connection timeout** | 10 | Seconds to wait for the first connection. The run abandons a hung device and continues. |
| **Default sleep time** | 125000 | Sleep time in microseconds. |
| **Close without exit** | Off | When on, the plugin sends no `exit` command when it closes a connection. |
| **Debug Connection Buffer** | Off | Logs the direct output of the device connection. |
| **Assume all devices elevated** | Off | Assumes that all devices are already in privileged mode. |
| **Download Hour** | 0 | The hour of day (0 to 23) for the full run. |
| **Retry Schedule** | 4 | The time to wait before another attempt after a failed scheduled backup. |
| **Retention Period** | 30 | Days to keep old backups. |
| **Keep Inactive Device Backups** | Off | Keeps aged-out backups of disabled or removed devices. |

### Transfer Options

| Setting | Default | Effect |
| --- | --- | --- |
| **Default connection type** | SSH | The connection type for devices that inherit it: **SSH/Telnet**, **SSH**, **Telnet**, **SCP**, or **SFTP**. |
| **Separate By Device** | On | Archives configurations in a folder for each device. |
| **Dated Subdirectory** | Off | Inserts a date-based folder in the archive path, before the device folder. |
| **SCP Path** | empty | An external SCP program. Empty uses the PHP SCP module. External SCP is off while **Verify SSH Host Keys** is on. |
| **Verify SSH Host Keys** | On | Records each device's SSH host key on first connection, and refuses to send credentials if the key later changes. |
| **Allow Telnet Fallback** | Off | Lets a device with the **SSH/Telnet** connection type retry over Telnet when SSH fails. Telnet sends passwords unencrypted. The plugin ignores this setting while **Verify SSH Host Keys** is on. |
| **TFTP Server IP** | The address of the Cacti server's host name | The address of the Cacti server as the devices see it. |
| **TFTP Backup Directory Path** | /var/lib/cacti/routerconfigs/incoming/ | The directory that the TFTP server writes to. It must be outside the Cacti directory. |
| **Archive Directory Path** | /var/lib/cacti/routerconfigs/archive/ | The absolute path to which the plugin moves backups from the TFTP directory. It must be outside the Cacti directory. See the warning below. |

> **Warning:** Each stored backup keeps the absolute directory it was written
> to. If you change **Archive Directory Path**, the plugin refuses the older
> backups that are outside the new path. **View Config** and **Compare** fail
> for them, and the retention cleanup deletes their database rows but leaves
> the files. Copy the old archive before you change the path, and keep the
> files for as long as you need them.

### Email Options

| Setting | Default | Effect |
| --- | --- | --- |
| **From Address** | empty | The sender address of the nightly backup e-mail. |
| **From Name** | empty | The sender name of the e-mail. |
| **Email Address** | empty | A comma-separated list of recipients. |
| **Include Config Diffs** | Off | Adds a unified diff of each changed device to the e-mail. It skips binary configurations. |
| **Include Secrets in Diffs** | Off | Sends secret values in the diff as they are. When off, the plugin hides secret-like lines, such as management users, hashes, and ciphers. |
| **Diff Exclude Patterns** | empty | Regular expressions, one for each line, for lines to ignore when comparing. |
| **Thold Notification List** | None | Sends the e-mail also to a Thold notification list. Shown only when Thold is installed. |

<a id="command-line-tools"></a>
## Command-line scripts

`router-download.php` runs the backups, and the poller starts it. You can run
it from the Cacti directory as the poller user, with `--device=ID` (or
`--devices=ID,ID`) for particular devices, `--force` to back up all enabled
devices whatever their schedule, `--retry` for failed devices only, and
`--quiet` to log without printing:

```shell
php -q plugins/routerconfigs/router-download.php --device=12 --debug
```

## Upgrade notes

After an upgrade, check that the TFTP and archive directories are outside the
Cacti directory and that the archive path is absolute, as described under
[Install and enable](#install-and-enable). A backup run stops with an error
otherwise.

- New installations default to SSH with host key verification and no Telnet
  fallback. An upgrade keeps the earlier behavior for settings that you never
  saved.
- The Authentication page no longer sends the stored enable password to the
  form. Leave the field blank to keep it, or select **Clear Enable Password**
  to remove it.

## Troubleshooting

| Symptom | Cause and action |
| --- | --- |
| `FATAL: TFTP Backup Path is not set, is not a directory, or is inside the Cacti directory` | Set **TFTP Backup Directory Path** to an existing directory outside the Cacti directory that the TFTP server writes to. |
| `ERROR: Backup Path is not set, is not a directory, or is inside the Cacti directory` during the cleanup | Check **Archive Directory Path** the same way. |
| SSH devices fail, and the debug output says PHP does not have the ssh2 module. | Install the PHP `ssh2` extension. |
| `ERROR: SSH host key verification failed for Device ...` | The device key differs from the stored key. Verify the change on the device, then use **Clear SSH Host Key**. |
| Output of some HP devices contains ANSI codes. | The plugin README states that these devices do not work yet. Turn on **Debug Connection Buffer** to see the output. |
| Every backup shows a difference because of a timestamp line. | Add the line to **Diff Exclude Patterns**. |
| You want to restore a configuration to a device. | Router Configs does not restore configurations. |

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin README][readme]

[img-routerconfigs-devices]: images/plugin-routerconfigs-devices.png
[img-routerconfigs-backups]: images/plugin-routerconfigs-backups.png

[readme]: https://github.com/Cacti/plugin_routerconfigs/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
