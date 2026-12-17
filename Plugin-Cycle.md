# Cycle

The Cycle plugin shows Cacti graphs a few at a time and advances to the next
set after a delay. Use it for an operations display that shows a changing set
of graphs without anyone selecting through them. The set can come from a graph
tree or branch, from a list of graph IDs, or from all graphs.

This page describes plugin version 5.0, the latest release. It requires Cacti
1.2.29 or later and PHP 8.2 or later. It is written for administrators who set
it up and for users who run the display.

## Requirements

- Cacti 1.2.29 or later.
- PHP 8.2 or later. Version 5.0 uses PHP 8 syntax. The plugin does not check
  the version when you enable it.
- No other plugins, PHP extensions, or external programs.
- The plugin creates no database tables.

<a id="installation"></a>
## Install

1. Download the release into the plugins folder under the directory name
   `cycle`, not `plugin_cycle`. Replace `<cacti-root>` with your Cacti
   directory:

   ```bash
   cd <cacti-root>/plugins
   sudo git clone --branch v5.0 --depth 1 \
     https://github.com/Cacti/plugin_cycle.git cycle
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. Do not make them writable by the
   web server.

2. Open **Console > Configuration > Plugins**, then install and enable
   **Cycle**. See [Plugin Management](Plugins.md).
3. Grant **Plugin -> Cycle Graphs** to the users who need the view, on the
   **Permissions** tab of the user or group.

Installation grants the realm to the user who installs the plugin and adds a
**Cycle** tab to the Cacti header.

## Upgrade

1. Back up the `plugins/cycle` directory.
2. Replace the files with the new release, keeping the directory name `cycle`
   and file permissions that the web server and poller can read.
3. Open **Console > Configuration > Plugins** or the **Cycle** tab. The upgrade
   runs on one of these pages and removes files that the new release no longer
   ships.

Version 5.0 changes behavior in these ways:

- A user can cycle only the trees they may view. A request for another tree
  falls back to the configured **Default Tree**, or to the user's first
  permitted tree.
- **Save** accepts only a POST request, so a link cannot change a user's
  settings.
- Values for graphs per page, columns, width, height, and delay that the
  toolbar does not offer are replaced with defaults.
- **Graph Width** offers values up to 1500 pixels.

## Permissions

| Realm | Allows |
| --- | --- |
| **Plugin -> Cycle Graphs** | Opens the **Cycle** tab (`cycle.php`) and its graph refresh. |

Cycle shows only graphs that the user may see. A user without the realm sees
no **Cycle** tab.

## Settings

Set the defaults on the **Cycle** tab of **Console > Configuration >
Settings**. Each user can override the same fields in their profile, on the
**Cycle** tab of the graph settings. The first time a user opens Cycle, the
plugin saves its default values to that user's own settings.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Delay Interval** | 60 | Seconds before the next set of graphs shows. |
| **Graph Timespan** | 5 | The default timespan of the graphs, chosen from Cacti's timespan list. |
| **Column Count** | 2 | The number of columns, from 1 to 5, used in Tree Mode. |
| **Number of Graphs per Page** | 4 | Graphs shown at once: 1, 2, 4, 6, 8, or 10. |
| **Graph Height** | 100 | Pixels, from 75 to 500. |
| **Graph Width** | 400 | Pixels, from 100 to 1500. |
| **Display Legend** | Off | Shows the graph legend. |
| **Rotation Type** | Specific List | **Legacy (All)** cycles all graphs, **Specific List** cycles the graph IDs you list, and **Tree Mode** cycles a tree. |
| **Custom Graph List** | Empty | Comma-separated graph IDs for **Specific List**, such as `1,2,3,4`. Entries that are not whole numbers are ignored. |
| **Default Tree** | None | The tree to cycle in **Tree Mode**. The list holds only trees you may view. |

If **Rotation Type** is **Specific List** and the list is empty, Cycle
rotates through all graphs.

![Cycle settings tab](images/plugin-cycle-settings.png)

<a id="using-cycle"></a>
<a id="command-line-tools"></a>
## Run a rotation

1. Choose the **Rotation Type**, and for a list or tree, the **Custom Graph
   List** or **Default Tree**, in the Cycle settings.
2. Open the **Cycle** tab. The **Cycle Graph Filter** box shows a **Next
   Update In** countdown, and the **Cycle Graphs** box shows the graphs.
3. Adjust the timespan, delay, and layout. The toolbar has selectors for these
   and for graph height and width, plus a **Legend** checkbox.
4. In Tree Mode, choose the tree and the leaf: **All Levels**, **Top Level**,
   or a branch. To narrow the set by graph title, enter a regular expression.
   Only letters, digits, and the characters `(^_|?)` are allowed.
5. Select **Save** to keep the current values as your own defaults.
6. Select **Stop** to pause the rotation. The button becomes **Start**. Use
   **Prev** and **Next** to move by hand, **Refresh** to reload now, and
   **Clear** to clear the filter.

Graphs link to the normal graph page. Cycle requests the images as SVG
without caching.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| **No Graphs Found Matching Criteria** | The tree, list, or title filter matches no graph that the user may see. | Check the user's graph permissions and the selected tree, list, or filter. |
| A graph from the list is missing. | The user cannot see it, or the entry is not a whole number. | Check the permissions and the list. |
| A tree is missing from the list. | The user may not view it. | Grant tree access. |

## Uninstall

Disable and uninstall the plugin in **Plugin Management**. Uninstalling
removes no data, because the plugin has no tables. Saved Cycle settings remain
in the Cacti settings. Then delete the `plugins/cycle` directory.

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin repository](https://github.com/Cacti/plugin_cycle) and its
  [README](https://github.com/Cacti/plugin_cycle/blob/develop/README.md)

---

Copyright (c) 2004-2026 The Cacti Group
