# Tags

The Tags plugin (`tags`) draws colored tags on Cacti graphs to mark events at
a point in time. You can enter tags by hand, and the plugin can create
automatic tags for events such as a device restart, a new device, a Cacti
version change, or a plugin being enabled. Use it to match graph changes with
maintenance work and system events.

This page describes plugin version 1.0.1, the latest release. Its `INFO` file
declares Cacti 1.2.29 as the minimum version. The development branch has the
same code as the release.

## Requirements

- Cacti 1.2.29 or later. No other plugin is required.
- The PHP binary set in the Cacti `path_php_binary` setting, which the poller
  uses to start the background `poller_tags.php` script. If the setting is
  empty, the plugin runs `php`.
- The PHP `pcntl` extension. `poller_tags.php` calls `pcntl_async_signals()`
  when it starts.
- Use on the main Cacti server. The `INFO` file declares no remote data
  collector support for viewing or management.
- On Cacti older than 1.2.31, add a short snippet to `applySkin()` in
  `include/layout.js` so the **Cancel** buttons on forms work. The plugin
  README gives the exact code.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md), with these additions. The directory
name must be `tags`, not `plugin_tags`.

1. Download the release into the plugins folder. This example assumes Cacti is
   in `/var/www/html/cacti`:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --depth 1 --branch v1.0.1 \
     https://github.com/Cacti/plugin_tags.git tags
   ```

2. Give the web server account ownership of the plugin files. Use `apache` on
   Enterprise Linux, or `www-data` on Debian and Ubuntu:

   ```sh
   sudo chown -R apache:apache /var/www/html/cacti/plugins/tags
   ```

3. Open **Console > Configuration > Plugins**, then install and enable
   **Tags**.
4. Grant the realms in [Permissions](#permissions) to the users who need them.
5. Open **Console > Configuration > Settings**, select the **Tags** tab, and
   choose a device in **Select Primary Device**. Tags about the Cacti system
   appear on that device.

Installation creates the tables `plugin_tags_event`,
`plugin_tags_event_archive`, `plugin_tags_uptime`, and `plugin_tags_state`.

## Upgrade

1. Back up the Cacti database.
2. Disable the plugin under **Console > Configuration > Plugins**. Do not
   uninstall it.
3. Replace the files in `plugins/tags` with the new release and check the
   ownership.
4. Enable the plugin and open **Console > Management > Tags**. The plugin
   updates its tables when its version changes.

Version 1.0 added the **Plugin Tags - Manage** realm. On upgrade, every user
and user group that held **Plugin Tags - view** also receives the manage realm,
so access does not change. Remove the manage realm from anyone who should only
list tags.

<a id="permissions"></a>
## Permissions

| Realm | Allows |
| --- | --- |
| **Plugin Tags - view** | The page `tags.php`, which lists tags. |
| **Plugin Tags - Manage** | Adding, editing, deleting, enabling, disabling, and archiving tags. |

A user with only the view realm sees the list without the plus icon and
without the actions list. A user can tag only the devices and graphs that
Cacti lets that user view, and the edit form lists only those. Saving a tag and
every bulk action need a POST request with the Cacti security token.

## Daily tasks

Open **Console > Management > Tags**. The page is titled **Tags Management**.

The screenshot uses synthetic data. It shows seven tags, automatic and manual,
each with its color swatch, time, target, and device.

![Tags Management list with seven synthetic tags](images/plugin-tags-list.png)

The filter bar has **Device**, **Search**, **Target**, **Type**, **Tags**,
**Archive**, **Presets**, **From**, and **To**. The list columns are
**Description**, **Tag time**, **Target**, **Device**, **Graph**, **Site**, and
**Automatic**. Select tags and choose **Delete**, **Disable**, **Enable**, or
**Archive**. The archive view offers only **Delete**.

### Add a manual tag

1. Select the plus icon on **Tags Management**. You need the **Plugin Tags -
   Manage** realm.
2. Enter a **Description** of up to 64 characters. The plugin removes line
   breaks when it saves.
3. Choose **For which device**: **All devices**, **All devices with the same
   site id**, **Specific device**, **Specific graph**, or **Primary Cacti
   device**. Then select the **Device**, **Graph**, or **Site** that applies.
4. Set **Date and time of tag**, which defaults to the current time, and
   **Choose color**.
5. Leave **Enable** checked and select **Create**. A disabled tag is not shown
   on graphs.

To check the result, open a graph that the tag applies to and whose time range
includes the tag time. The tag appears as a vertical line in its color, and
the legend lists it under **Tags:**.

### Hide tags on a graph

Tags are drawn on graphs unless **Hide tags in graphs** is set. The graph view
adds a tag icon next to each graph. Selecting it switches between **Disable
Tags** and **Enable Tags** for your session.

## Settings

Settings are on the **Tags** tab of **Console > Configuration > Settings**.

### Settings section

| Setting | Default | What it changes |
| --- | --- | --- |
| **Hide tags in graphs** | Off | Stops drawing tags on graphs for everyone. |
| **Data Retention** | 1 Year | Tags older than this move to the archive and are no longer drawn. The choices are Never, 7 Days, 14 Days, 1 Month, 3 Months, 6 Months, 1 Year, and 2 Years. **Never** keeps tags in the main table. |
| **Graph legend limit** | 4 | When a graph has more tags than this value, the legend is aggregated. The number of vertical lines is limited to 5 times this value. |
| **Select Primary Device** | None | The device that shows tags about the Cacti system. Typically a local Cacti device. |

### Automatic tags: host specific

Each automatic tag has an on and off setting and a color setting. The color
choices are Black, Red, Green, Blue, Yellow, Grey, Brown, and Pink. The default
color is Black. The plugin recommends a different color for each tag type.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Host restart automatic tag** | On | Creates a tag when a device restarts. Color: **Host restart tag color**. |
| **Host added automatic tag. Will be displayed on 'Default' device and specific device** | On | Creates tags when a device is added. Color: **Host added tag color**. |
| **Device save/change automatic tag** | On | Creates a tag when a device is saved or changed. Color: **Device save/change tag color**. |
| **Data source reindex automatic tag** | On | Creates a tag when the set of indexes that a device data query returns changes. Color: **Data source reindex tag color**. |

### Automatic tags: others

| Setting | Default | What it changes |
| --- | --- | --- |
| **Choose how to display tags listed below** | All devices | Shows the tags below on **All devices** or only on the **Primary device**. |
| **Cacti version automatic tag** | On | Creates a tag when the Cacti version changes. Color: **Cacti version tag color**. |
| **Poller overrun automatic tag** | On | Creates a tag when a polling cycle exceeds the poller interval. Color: **Poller overrun tag color**. |
| **Data collector status automatic tags** | On | Creates tags when a remote Data Collector goes down or recovers. Color: **Data collector status tag color**. |
| **Plugin status automatic tag** | On | Creates a tag when a plugin is enabled, disabled, or upgraded. Color: **Plugin state tag color**. |

## How Tags works

At the end of every polling cycle, the `poller_bottom` hook runs these steps.

- On the main poller, it checks for poller overrun and Data Collector events.
- On every poller, it starts `poller_tags.php` in the background.

`poller_tags.php` then:

- archives tags older than **Data Retention**,
- checks devices for restarts and new devices,
- checks for a Cacti version change when that setting is on,
- checks for poller overrun events when that setting is on,
- checks for plugin status changes when that setting is on,
- writes a `TAGS STATS` line to the Cacti log with the run time and the number
  of tags created, and saves it in the `plugin_tags_stats` setting.

A new run exits quietly if the previous one is still active. The plugin creates
reindex tags when a data query changes its indexes, and device change tags when
a device is saved. Archived tags move to the `plugin_tags_event_archive` table.
The `plugin_tags_event` table grows with every tag, so set **Data Retention**
to a value that suits your installation.

## Command-line tools

`poller_tags.php` can run by hand from the Cacti directory as the poller user,
for testing.

```console
usage: poller_tags.php [--force] [--debug]

  --force       - force execution, e.g. for testing
  --debug       - debug execution, e.g. for testing
```

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| The Cacti log shows `Cannot create tag, primary device not set`. | Choose a device in **Select Primary Device** on the **Tags** settings tab. |
| Choosing the **Primary Cacti device** target shows a message about the primary device. | Set the primary device in the **Tags** settings, as the message says. |
| `Another Tags Process Still Running` appears in debug output. | A previous run has not finished. |
| The plus icon or the actions list is missing. | The user lacks the **Plugin Tags - Manage** realm. |
| Tags do not appear on graphs. | Check **Hide tags in graphs**, the **Disable Tags** icon on the graph, the tag's **Enable** setting, and **Data Retention**. |
| You need more detail. | Run `poller_tags.php --debug`. It logs debug messages under the `TAGS` category. |

## Uninstall

Uninstalling the plugin keeps its tables and settings. Cacti 1.3 (develop) adds
a **Remove Plugin Data Tables and Settings** action on the Plugins page. After
you uninstall, it drops the four tables and deletes the settings whose names
begin with `plugin_tags` or `tags_`. Back up the database first.

Cacti 1.2.x has no such action, so the tables and settings stay. Back up the
database first. Then, after you uninstall, you can drop the four tables
yourself, naming each one, and nothing else: `plugin_tags_event`, `plugin_tags_event_archive`, `plugin_tags_uptime`,
and `plugin_tags_state`. The plugin has no other removal step in 1.2.x.

## Related pages

- [Plugin Management](Plugins.md)
- [Plugin repository](https://github.com/Cacti/plugin_tags) and its
  [README](https://github.com/Cacti/plugin_tags/blob/develop/README.md)

---

Copyright (c) 2004-2026 The Cacti Group
