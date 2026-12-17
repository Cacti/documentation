# Evidence

The Evidence plugin collects hardware and software inventory from devices over
SNMP and keeps a history of what changed. It records SNMP system information,
Entity MIB data such as serial numbers and hardware, firmware, and software
revisions, MAC and IP addresses, and some vendor-specific data. Use it to
answer questions such as which device carries a given serial number or
firmware version, and when a part was replaced.

This page describes plugin version 1.0, the latest release. Its `INFO` file
declares Cacti 1.2.32 as the minimum version. The development branch (`main`)
differs from the release only in build and test files.

## What Evidence stores and who can read it

Evidence stores values that devices return over SNMP, in these tables:

| Table | What it holds |
| --- | --- |
| `plugin_evidence_snmp_info` | `sysDescr`, `sysContact`, `sysName`, and `sysLocation`. |
| `plugin_evidence_entity` | Entity MIB fields: name, description, hardware, firmware, and software revisions, serial number, manufacturer, model, alias, asset ID, manufacture date, and UUID. |
| `plugin_evidence_mac` | MAC addresses. |
| `plugin_evidence_ip` | IP addresses with their masks. |
| `plugin_evidence_vendor_specific` | Vendor-specific values, with the OID and a description. The value column holds text. |
| `plugin_evidence_specific_query` | The vendor-specific queries. The plugin has no screen for them. |
| `plugin_evidence_organization` | Vendor names for SNMP enterprise numbers, imported from the plugin's `data/enterprise-numbers.sql`. |

The built-in queries read inventory OIDs, not device configuration, and the
tables have no column for a configuration file. The text the plugin keeps is
whatever the device returns for the OIDs it queries. `sysContact` and
`sysLocation` are free text that administrators of the device enter, and can
name people. Anyone who can write to `plugin_evidence_specific_query` can make
the plugin store the value of another OID.

Each record carries a scan date. The plugin keeps at most **How many changes
store in database** records per device and deletes older ones. When you delete
a device in Cacti, the plugin deletes that device's data from the five
collected-data tables.

Who can read the data:

- A user with the **Plugin evidence - view** realm can read the data of the
  devices that Cacti lets that user view. This covers the **Evidence** tab, the
  record counts, the vendor chart, the scan-date list, and search results.
- The plugin shows `Permission issue` when a user requests a device outside
  that set.
- The live preview on the device edit page checks the user's permission for the
  device, but not the **Plugin evidence - view** realm. Any user who can open
  the edit page of an allowed device sees it when **Display information on
  device edit page** is on.
- The change email sends the old and new data in clear text to the addresses
  on the device's notification list. See [Email notifications](#email).
- Database users and backups that can read the Cacti database can read all of
  it.

## Requirements

- Cacti 1.2.32 or later, as declared in `INFO`, and PHP 8.2 or later, as the
  changelog and README state. The plugin does not check the PHP version when
  you install it.
- No other plugin for collection. Email change notifications use a Thold
  notification list on the device, as [Email notifications](#email) explains.
- Devices with SNMP enabled in Cacti. The plugin uses Cacti's SNMP functions
  and each device's SNMP settings. The collector skips devices that are
  disabled, not up or recovering, or set to no SNMP.
- The PHP binary set in the Cacti `path_php_binary` setting. The poller uses it
  to start the collector. If the setting is empty, the plugin runs `php`.
- Use on the main Cacti server. The `INFO` file declares no remote Data
  Collector support (`remote_collect:0`).

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md), with these additions. The directory
name must be `evidence`.

1. Download the release into the plugins folder. This example assumes Cacti is
   in `/var/www/html/cacti`:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --depth 1 --branch v1.0 \
     https://github.com/Cacti/plugin_evidence.git evidence
   ```

2. Give the web server account ownership of the plugin files. Use `apache` on
   Enterprise Linux, or `www-data` on Debian and Ubuntu:

   ```sh
   sudo chown -R apache:apache /var/www/html/cacti/plugins/evidence
   ```

3. Open **Console > Configuration > Plugins**, then install and enable the
   plugin. The Plugins page lists it as **Evidence - SN, HW, version, ...**.
4. Grant the **Plugin evidence - view** realm only to users who may read device
   inventory.
5. Open **Console > Configuration > Settings**, select the **Evidence** tab,
   and choose how often to gather data and how much history to keep.

The first time the collector runs, it counts the rows in
`plugin_evidence_organization`. When there are fewer than 10, it writes a
message to the Cacti log and imports `data/enterprise-numbers.sql`. The import
can take several minutes and is not part of installation. If the import fails,
the collector stops.

## Upgrade

1. Back up the Cacti database and the plugin configuration.
2. Disable the plugin under **Console > Configuration > Plugins**. Do not
   uninstall it.
3. Replace the files in `plugins/evidence` with the new release and keep the
   directory name `evidence`. Check the ownership.
4. Enable the plugin. Its configuration check runs the database upgrade,
   repoints the hooks from the old `include/` directory to `includes/`, and
   removes files that the new release no longer ships.

## Permissions

| Realm | Allows |
| --- | --- |
| **Plugin evidence - view** | The pages `evidence.php` and `evidence_tab.php`: the **Evidence** tab and the device panel. |

## Settings

Settings are on the **Evidence** tab of **Console > Configuration > Settings**.

| Setting | Default | What it changes |
| --- | --- | --- |
| **How often gather data** | Every day | **Disabled**, **Every 6 hours**, **Every day**, or **Every week**. When disabled, you can only view live data for a device. |
| **When evidence will be started** | 01:30am | The base time for a run. A run starts only within five minutes before or after this time. |
| **How many changes store in database** | 10 records | History records kept for each device: **Without history**, 2, 10, or 30. **Without history** stops the collector. |
| **Display information on device edit page** | Off | Shows live evidence data at the bottom of the device edit page. |
| **Send email on evidence information change** | Off | Sends an email when the collector finds a change. |
| **Excluded notification Host IDs** | Empty | Device IDs, separated by commas, that never send email. |
| **Excluded notification device templates** | Empty | Device template IDs, separated by commas, that never send email. |

Because a run starts only near the base time, **Every 6 hours** runs at most
once a day.

## Daily tasks

The **Evidence** tab appears in the Cacti header for users with the **Plugin
evidence - view** realm. The device edit page also has an **Evidence** link,
which opens the data for that device.

The tab has these filters:

| Filter | Use |
| --- | --- |
| **Device** | Shows one device. |
| **Template** | Shows all devices that use one device template. |
| **Scan date** | **Only last changed states**, **All history**, or one scan date. |
| **Search** | Searches all data for a string, such as a serial number, firmware version, IP address, or MAC address. A pattern that is not a valid regular expression shows `Not found`. |
| **Show or hide** | Switches for SNMP info, Entity MIB, MAC addresses, IP addresses, vendor-specific data, and vendor optional data, and for expanding all dates or only the latest. Your choices are saved for you. |

The screenshot shows the tab after a search. It uses synthetic device names
and data.

![Evidence tab with a search result for four synthetic devices][evidence-img]

When a search returns results, an **Export** button appears next to the filter
buttons. It opens the results in a print view in a new window, so allow pop-ups
for the Cacti site. Use **Print** in that window to print or save to PDF.

Without a filter, the tab shows record counts for devices, Entity MIB records
and vendors, unique MAC addresses, unique IP addresses, vendor-specific data,
and the oldest record. If it shows `No data. Allow periodic scan and store
history in settings`, set **How often gather data** and a history size.

### Find a part by serial number

1. Open the **Evidence** tab.
2. Enter the serial number in **Search**.
3. Choose **All history** under **Scan date** to include older records.
4. Select **Go**.

<a id="email"></a>
### Email notifications

With **Send email on evidence information change** on, the collector sends an
email when it finds a change in a device's data. The message lists the current
and previous SNMP information, Entity MIB data, MAC addresses, IP addresses,
and vendor-specific data, and marks the changed groups in red.

- The recipients are the addresses of the notification list that the device
  selects in its Thold settings (**Notification List**). If the device has no
  list, there is no recipient.
- The sender is **From Email Address** in the Cacti mail settings.
- Devices listed in **Excluded notification Host IDs**, and devices that use a
  template listed in **Excluded notification device templates**, log the change
  and send no email.
- With the setting off, the collector only writes `host changed` to the Cacti
  log.

Treat the notification list as a list of people who may read the inventory.

## How collection works

The plugin registers the `poller_bottom` hook. At the end of each polling
cycle, it checks whether a run is due. A run starts when **How often gather
data** is not **Disabled**, the time since the last run is longer than the
interval, and the time is within five minutes of **When evidence will be
started**. The plugin then runs `poller_evidence.php --id=all` in the
background.

The collector processes devices that are enabled, up or recovering, and use
SNMP. For each device it identifies the vendor from the SNMP enterprise number,
gathers the data, compares it with the stored data, and saves a new record
when something changed. Built-in vendor-specific queries cover Aruba, Cisco,
Fortinet, MikroTik, QNAP, and Synology. At the end the collector writes a line
that starts with `EVIDENCE STATS` to the Cacti log.

## Command-line tools

Run the collector from the Cacti directory as the user that Cacti runs as.

```console
php plugins/evidence/poller_evidence.php --id=all [--force] [--debug]
```

```console
  --id=N        - run for a specific Device or 'all' for all devices
  --force       - force execution, e.g. for testing
  --debug       - debug execution, e.g. for testing
```

The script requires `--id`. Use `--id=all` or the numeric ID of one device.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| No data on the **Evidence** tab. | Set **How often gather data** and a history size other than **Without history**. |
| Nothing is collected at the expected time. | A run starts only within five minutes of the base time, and only when the interval has passed. Raise Cacti's log level to HIGH to see lines such as `Not Time to Run` with the `EVIDENCE` tag. |
| The collector exits at once. | Another Evidence process is still running, or the enterprise number import failed. |
| `Disabled/down device. No actual data`. | The device is disabled or not up, so the plugin has no current data. |
| `Permission issue`. | The user may not view that device. |
| A device has no data. | The device must use SNMP and be enabled and up. |

## Uninstall

Uninstalling the plugin keeps its tables. Cacti 1.3 (develop) adds a **Remove
Plugin Data Tables and Settings** action on the Plugins page. After you
uninstall, it drops the seven `plugin_evidence_` tables, including the vendor
list, and removes the stored history. Back up the database first.

Cacti 1.2.x has no such action, so the tables stay. Back up the database
first. Then, after you uninstall, you can drop these seven tables yourself,
naming each one, and nothing else:
`plugin_evidence_snmp_info`, `plugin_evidence_entity`, `plugin_evidence_mac`,
`plugin_evidence_ip`, `plugin_evidence_vendor_specific`,
`plugin_evidence_specific_query`, and `plugin_evidence_organization`.

## Related pages

- [Plugin Management](Plugins.md)
- [Thold](Plugin-Thold.md), for notification lists
- [Plugin repository](https://github.com/Cacti/plugin_evidence) and its
  [README][evidence-readme]

[evidence-img]: images/plugin-evidence-search.png
[evidence-readme]: https://github.com/Cacti/plugin_evidence/blob/main/README.md

---

Copyright (c) 2004-2026 The Cacti Group
