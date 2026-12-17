# APC UPS

The APC UPS plugin (`apcupsd`) monitors uninterruptible power supplies (UPS)
from Cacti. It reads UPS status from an `apcupsd` daemon, from a Network UPS
Tools (NUT) `upsd` server, or from a UPS with an SNMP agent. It stores the
readings in the Cacti database, creates a Cacti device with graphs for each UPS,
and shows the readings on a fleet dashboard and on a dashboard for each UPS.

Use this page to install the plugin, add your first UPS, and find the cause when
a UPS does not report. It describes plugin version 2.0.2.

## Requirements

- Cacti 1.2.29 or later, as the plugin's `INFO` file declares.
- For a UPS of type **APC UPSD Based**, the `apcupsd` daemon on the UPS host
  with its network information server enabled (`NETSERVER on`, TCP port 3551
  unless `NISPORT` says otherwise). The Cacti poller must be able to open a TCP
  connection to it.
- For a UPS of type **NUT Based**, a NUT `upsd` server that the poller can
  reach, by default on TCP port 3493. The PHP `openssl` extension is needed for
  **Use TLS (STARTTLS)**.
- For a UPS of type **SNMP Based**, a Cacti device with working SNMP settings.
  SNMP collection covers APC UPS units only.
- `apcupsd`, `apcaccess`, and the NUT client tools do not have to be installed
  on the poller. The plugin speaks both network protocols itself.
- The Cacti poller. The plugin starts its collector at the end of every polling
  cycle, with the PHP binary that **PHP Binary Path** names under **Console >
  Configuration > Settings > Paths**.
- Remote Data Collectors are supported. Each UPS has a **Poller ID**, and the
  plugin replicates its UPS tables to remote Data Collectors.

## Installation

1. Place the plugin in the `plugins` folder of Cacti, in a directory named
   `apcupsd`. Replace the path if
   Cacti is elsewhere:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --branch v2.0.2 --depth 1 \
     https://github.com/Cacti/plugin_apcupsd.git apcupsd
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. The web server does not need
   to write to them.

2. Open **Console > Configuration > Plugins**, then install and enable **APC
   UPS**.
3. Import the device package `templates/UPS_UPSD_Device.xml.gz` from the plugin
   directory, with **Console > Import/Export > Import Packages**. It supplies
   the **UPS - UPSD Device** device template and its graph templates. Until you
   import it, the poller writes `UPSD Device Package Not Imported.  Device
   automation will not happen until it is imported!` to the Cacti log and
   creates no devices.

   On Cacti 1.3, which ships its own copy of `scripts/ss_upsd.php`, clear that
   file in the import preview to keep the copy of Cacti.
4. Enable the network information server on each `apcupsd` host. In
   `apcupsd.conf`, `NISIP` is the address on which the daemon listens, not a
   list of allowed clients. The default `0.0.0.0` listens on every interface.
   `127.0.0.1` accepts only local connections, so a remote poller cannot
   connect. Do not put the address of the poller there.
5. Allow the poller through the firewall of the UPS host on the server port,
   or add a rule in `/etc/hosts.allow` if your `apcupsd` has TCP Wrappers
   support. **The network information server has no authentication.** It is
   read-only, but expose it only to networks that you trust.
6. For NUT, `upsd` listens on localhost by default. Add a `LISTEN` line to
   `upsd.conf` (for example `LISTEN 0.0.0.0 3493`), restart `upsd`, and allow
   the poller through the firewall. Restrict that rule to the poller.

The dashboards read the minimum, average, and maximum of each reading from the
RRD files of the UPS's Cacti device, so the device needs its graphs. The plugin
creates them when it adds the device. If a device has none, for example because
you imported the package afterward, select the UPS on the **UPSes** page and
choose **Run Graph Automation** from the action list. Only users who may apply
automation rules to devices (the **Sites/Devices/Data** permission) get this
action. It leaves existing graphs alone. The collector also checks every
enabled UPS device for missing graphs once a day.

To verify the installation, add a UPS as described in [Add a UPS](#add-a-ups).
After the next polling cycle, the **UPS** tab shows it.

## Upgrading

1. Replace the plugin files with the new release.
2. Open **Console > Configuration > Plugins** or the **UPSes** page. When the
   version in `INFO` differs from the stored version, the plugin changes its
   tables on this visit.
3. If the new release has a new device package, import it with **Console >
   Import/Export > Import Packages**. Then open **Console > Templates >
   Device**, select **UPS - UPSD Device**, and run its **Sync Devices**
   action. The import adds the new graph templates to the device template,
   but only the sync adds them to UPS devices that already exist.

## Permissions

| Realm | Pages |
| --- | --- |
| **Manage UPS's** | `upses.php`: the UPS list and UPS editor |
| **View UPS Dashboards** | `apcupsd.php`: the Fleet Dashboard and the UPS dashboards |

Both realms belong to Cacti's **System Administration** role. **View UPS
Dashboards** also belongs to the **Normal User** role. A user who may not manage
UPSes sees only the UPSes whose Cacti device the user's device permissions
allow. To link a UPS to a Cacti device, a user also needs the device editing
realm and permission on that device.

## Settings

The plugin adds no tab to **Console > Configuration > Settings**. You
configure each UPS on its editor page. Open **Console > Management > UPSes**,
then add a UPS or edit one.

| Field | Default | What it changes |
| --- | --- | --- |
| **UPS Name** | New UPS | The name of the UPS. For `apcupsd` and NUT UPSes, Cacti creates a device with this name. For SNMP UPSes, create the Cacti device first. |
| **UPS Description** | | A longer description. |
| **UPS Type** | | **APC UPSD Based**, **SNMP Based**, or **NUT Based**. |
| **Poller ID** | 1 | The poller that monitors this UPS. |
| **Site Name** | | The site of the UPS. |
| **Location** | | Free-form physical location, such as a room or rack. |
| **Cacti Device** | Autocreate on First Poll | For SNMP UPSes, the device that supplies the SNMP credentials. Otherwise select **None**, and the plugin creates the device. |
| **Enabled** | on | Polls the UPS. |

The **APC UPSD Information** section applies to `apcupsd` and NUT UPSes:

| Field | Default | What it changes |
| --- | --- | --- |
| **Hostname** | | The host that runs `apcupsd` or the NUT server (`upsd`). |
| **TCP Port** | | The TCP port. `apcupsd` uses 3551 and NUT uses 3493 by default. |
| **Timeout (seconds)** | 5 | How long the poller waits for the server, from 1 to 120 seconds. SNMP UPSes use the SNMP timeout instead. |

The **NUT Options** section applies to NUT UPSes:

| Field | Default | What it changes |
| --- | --- | --- |
| **NUT UPS Name** | | The UPS name on the NUT server, as `upsc -l` lists it. One server can serve several UPSes. Add one UPS for each name. |
| **NUT Username** | | An optional `upsd.users` account. Leave it blank for anonymous read-only access. An account without actions is enough. |
| **NUT Password** | | The password of that account. The edit form never shows a saved password. Leave the field blank to keep it. |
| **Use TLS (STARTTLS)** | off | Encrypts the connection before credentials are sent. It requires TLS 1.2 or 1.3 and verifies the server certificate and host name. |
| **CA / Certificate File** | | The full path on the poller to a PEM file with the CA certificate, or with the self-signed server certificate, to verify the server against. The host name must match the certificate. This is the recommended choice for a self-signed certificate. The poller ignores this file while **Allow Self-Signed Certificate** is on. |
| **Allow Self-Signed Certificate** | off | Pins the self-signed server certificate by its fingerprint. The host name is not checked, but any other certificate is refused. It requires the fingerprint. |
| **Certificate SHA-256 Fingerprint** | | The fingerprint that **Allow Self-Signed Certificate** requires. Without it, the poller refuses a self-signed connection. Print it on the NUT server with `openssl x509 -noout -fingerprint -sha256 -in upsd.pem`. Update it when the certificate is renewed. |

The **SNMP Options** section applies to SNMP UPSes. It takes the host name of
the SNMP agent and the SNMP credentials.

## Use APC UPS

### Add a UPS

1. Open **Console > Management > UPSes** and add a UPS.
2. Enter a **UPS Name** and choose the **UPS Type**.
3. Enter the **Hostname** and **TCP Port**. For NUT, also enter the **NUT UPS
   Name** and, if needed, the credentials and the TLS options. Do not select
   **Allow Self-Signed Certificate** unless you also enter the fingerprint.
4. Leave **Enabled** selected, and save.
5. After the next polling cycle, the plugin creates the Cacti device for an
   `apcupsd` or NUT UPS, if you imported the device package.

For a UPS with SNMP, select the **Cacti Device** that holds its SNMP
credentials instead.

### Manage UPSes

**Console > Management > UPSes** lists the name, status, collector, UPS status,
model, line voltage, load percent, estimated power, time left,
`Hostname:Port`, enabled state, and last update time of each UPS. Select UPSes
and use the action list:

| Action | Effect |
| --- | --- |
| **Delete** | Removes the selected UPSes from the plugin. It does not remove their Cacti devices or graphs. |
| **Enable** | Starts polling the selected UPSes. |
| **Disable** | Stops polling the selected UPSes. |
| **Duplicate** | Copies the selected UPSes under a new name. |
| **Reset Detection** | Clears the stored list of SNMP readings that the poller skipped for the UPS. |
| **Run Graph Automation** | Runs graph automation for the linked Cacti device. |

### Dashboards

The **UPS** tab opens the **Fleet Dashboard**. Only users with the **View UPS
Dashboards** realm see it. The cards are Fleet Overview, Status Distribution,
Fleet Readings, Fleet Power, Fleet Gauges, and UPSes. **Site** limits the cards
to one or more sites, or to UPSes without a site. With nothing selected, it
shows every site. **Timespan** sets the period of the readings, **Add card**
adds a card you removed, and **Refresh** sets an automatic refresh interval.

![Fleet Dashboard for three synthetic UPSes][apc-fleet]

The screenshot uses synthetic data from three test UPSes.

Select a UPS to open its **UPS Dashboard**. Its cards are UPS Information, one
gauge card for each available reading, Estimated Power, Input and Load, Battery
and Runtime, and Events and Transfers.

If Intropage is installed, the plugin also registers the six Fleet Dashboard
cards as Intropage panels. Users see them only with the **View UPS Dashboards**
realm. See [Intropage](Plugin-Intropage.md).

## How It Collects Data

At the end of each polling cycle, the `poller_bottom` hook starts
`poller_apcupsd.php` in the background. The poller handles the enabled UPSes
that belong to its own poller ID, in this order: `apcupsd`, SNMP, NUT. It
stores the readings in the `apcupsd_ups` and `apcupsd_ups_stats` tables and
writes a summary line tagged `APCUPSD STATS` to the Cacti log.

- **APC UPSD Based:** the poller asks the daemon for its status over the
  `apcupsd` network protocol.
- **NUT Based:** the poller talks to `upsd` with its own PHP implementation of
  the NUT protocol. It translates the NUT power flags to the `apcupsd`
  vocabulary (`OL` to `ONLINE`, `OB` to `ONBATT`, `LB` to `LOWBATT`, `RB` to
  `REPLACEBATT`, `OVER` to `OVERLOAD`), so the dashboards treat both types the
  same way.
- **SNMP Based:** the poller reads the UPS through the SNMP settings of the
  linked Cacti device.

The estimated watts on the dashboards are the nominal power rating times the
load. The plugin does not store the real power that NUT reports
(`ups.realpower`).

## Command-Line Tools

Cacti starts the poller script. To run it by hand, run this from the Cacti
directory as the user that runs the poller:

```sh
php plugins/apcupsd/poller_apcupsd.php [--force] [--graphs] [--debug]
```

| Option | Effect |
| --- | --- |
| `--debug` (`-d`) | Prints more output. |
| `--force` (`-f`) | Accepted and listed in the usage text, but this release does not use it. |
| `--graphs` (`-g`) | Checks every UPS device for missing graphs now. Otherwise the check runs once a day. |
| `--version` | Prints the version. |

## Troubleshooting

- **No Cacti device is created:** import the device package. Without it, the
  poller logs `UPSD Device Package Not Imported`.
- **The log shows `apcupsd query for UPS ... failed`:** the poller could not
  read status from the `apcupsd` server. Check the host name, the port, the
  firewall, and that `NETSERVER` is on. A `NUT query for UPS ... failed` message
  means the same for a NUT server.
- **A remote poller cannot connect:** `NISIP` is `127.0.0.1`, so `apcupsd`
  accepts only local connections. Set it to the reachable address of the UPS
  host, or leave the default.
- **The poller refuses a NUT connection with TLS:** the server offers only TLS
  1.0 or 1.1, the certificate is not trusted, or a self-signed certificate has
  no fingerprint. Upgrade the server, set **CA / Certificate File**, or enter
  the fingerprint.
- **The dashboards show no minimum, average, or maximum values:** the UPS's
  Cacti device has no graphs. Run **Run Graph Automation** from the UPS list.
- **A UPS is not polled:** check that **Enabled** is on and that its **Poller
  ID** matches the poller that runs the collector.
- **Graph creation seems stuck:** only one graph check runs at a time. On
  Cacti 1.2.29 to 1.2.32, the plugin uses a database lock, which is safe only
  when every Cacti connection goes to one database server. The plugin README
  describes the locks for other releases.

## Uninstall

Select **Uninstall** in **Console > Configuration > Plugins**. The plugin drops
its `apcupsd_ups` and `apcupsd_ups_stats` tables, which deletes the stored
readings and the UPS definitions, and withdraws its Intropage panels. It does
not delete the Cacti devices that it created, their graphs, their RRD files, or
the **UPS - UPSD Device** template. Delete those in Cacti if you no longer
need them. Back up first if you want to keep the readings.

## More Information

- [APC UPS plugin repository](https://github.com/Cacti/plugin_apcupsd)
- [APC UPS README][apc-readme]
- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)

[apc-fleet]: images/plugin-apcupsd-fleet.png
[apc-readme]: https://github.com/Cacti/plugin_apcupsd/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
