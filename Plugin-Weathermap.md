# Weathermap

The Weathermap plugin builds network maps in which nodes and links display
monitored values, for example link utilization colored from blue to red. You
describe a map in a text configuration file, edit it in a browser editor, and
the Cacti poller draws it into image files that appear on a **Weathermap**
tab. The plugin is based on the PHP Network Weathermap by Howard Jones.
Network operators use it to give one picture of traffic and status across a
site, a WAN, or a data center.

This guide describes Weathermap 2.2.2, which declares Cacti 1.2.29 as its
minimum version in its `INFO` file.

## Requirements

- Cacti 1.2.29 or later.
- The PHP GD extension. The environment check (`check.php`) requires
  `imagepng`, `imagecreatetruecolor`, `imagealphablending`, `imagesavealpha`,
  `imagecreatefrompng`, and `preg_match`. JPEG and GIF support,
  `imagecopyresampled` (thumbnails), and `imagettfbbox` (TrueType fonts) are
  optional.
- The RRDtool binary that Cacti uses (**RRDtool Binary Path**), for `.rrd`
  targets.
- A PHP `memory_limit` that is large enough for the poller. Large maps can
  run out of memory.
- The Thold plugin, only if you use the `cactithold` data source.
- Directories under `plugins/weathermap`: `configs` for map files, which the
  web server user must be able to write if you create or edit maps in Cacti,
  and `output` for the generated images and HTML.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md) for the common steps. The directory
must be named `weathermap`. After you enable the plugin, grant the realms in
the next section.

If the web server user cannot write `plugins/weathermap/configs`, the
management page shows a permission error and logs `FATAL: The map config
directory ... is not writable by the web server user`. Fix the ownership of
the directory.

Uninstalling drops the five plugin tables. You lose the map list, the groups,
the per-map permissions, and the per-map settings. The `.conf` files in
`configs` stay. Back up the database before you uninstall.

## Permissions

| Realm | Allows |
| --- | --- |
| **View Weathermaps** | The viewer page (`weathermap-cacti-plugin.php`). |
| **Manage Weathermap** | The management pages (`weathermap-cacti-plugin-mgmt.php`) and `check.php`. |
| **Edit Weathermaps** | The map editor (`weathermap-cacti-plugin-editor.php`). |

When Cacti supports roles, **General Administration** receives **Manage
Weathermap** and **Edit Weathermaps**, and **Normal User** receives **View
Weathermaps**.

A realm controls which pages a user can open. Which maps a user sees is a
separate per-map permission. See [Manage maps](#manage-maps).

## First use

1. Select **Console > Management > Weathermaps**, then select the plus sign.
2. Under **Create Options**, enter a name that ends in `.conf` as **New Map**,
   or choose a **Source Map** to copy. The file `configs/simple.conf` is a
   sample. Select **Create**.
3. Select **Edit Map** for the new map.
4. Add nodes and links, and assign a data source to each link.
5. Save the map, then select **Rebuild All** on the management page. The page
   shows the result of the run.
6. Select the **Weathermap** tab. The map appears with colored links.

If a map says it has not been created yet, no poller cycle has drawn it. Select
**Rebuild All**, or wait for the next poller cycle.

<a id="using-weathermap"></a>
<a id="viewing-maps"></a>
<a id="managing-maps"></a>
<a id="permissions-groups-and-settings"></a>
<a id="editing-a-map"></a>
<a id="data-sources"></a>
## Daily tasks

### View maps

Open the **Weathermap** tab. Depending on **Page style**, you see thumbnails of
the maps you may view, full images, or the first map only. If you use groups,
each group is a tab, and **All Maps** appears when enabled. Cycle mode steps
through the maps with stop, previous, pause, and next controls.

![Example WAN map with colored links in the viewer][img-1]

You can also add a map to a Cacti graph tree as a **Weathermap** item.

### Manage maps

Select **Console > Management > Weathermaps**. The page, titled **Weather
Maps**, shows the result of the last run and the buttons **Group Settings**,
**Map Settings**, **Settings**, **Rebuild All**, and **Docs**.

![Weather Maps list with one example map][img-2]

- The plus sign opens the **Add Map** picker. It lists the files in `configs`.
  The red minus button, titled **Delete configuration file**, deletes the
  `.conf` file permanently after you confirm. It refuses a file that a map
  still uses.
- Select maps, then choose **Delete**, **Duplicate**, **Disable**, **Enable**,
  or **Rebuild Now**. **Delete** removes the map from the list together with
  its permissions and settings, and leaves the `.conf` file.
- **Accessible By** shows who can see a map. Select it to open **Edit
  Permissions**, where you use **Grant Access** and **Revoke Access** for users
  and groups.
- **Group Settings** and the **Weathermap Groups** menu entry open **Edit Map
  Groups**, where you create, rename, delete, and order groups.
- **Settings** in a map row and the **Map Settings** button hold `SET`
  variables for all maps, one group, or one map. A group overrides the global
  values, a map overrides its group, and both override `SET` lines inside the
  map file.

If you use Boost, the page links to a switch that enables the plugin's
`poller_output` support. If the last run did not finish, the page names the map
it stopped on. Disable that map or look for the cause. Memory limits are a
common one.

### Edit a map

Select **Edit Map** to open the editor, which needs **Edit Weathermaps**. You
can add and move nodes, add links, edit node, link, and map properties, manage
icon and background images, manage color presets, and view the generated
configuration. The editor keeps an undo and redo history. Node icons come from
`images/objects`, and backgrounds from `images/backgrounds`.

The plugin reads files only from safe places:

- An `INCLUDE` reads only a `.conf` file inside `configs` or beside the map
  that includes it. Other paths are skipped with a warning.
- `ICON`, `BACKGROUND`, and GD `FONTDEFINE` accept only local file paths. A
  URL or a network share path is skipped with a warning.
- MRTG and tab-file targets accept only local files.
- A new map whose file name has no usable characters is refused.

### Use data sources

A link or node reads its values from a `TARGET` in the map file. These target
forms are built in:

| Target form | Source |
| --- | --- |
| `cacti:<id>` | A Cacti data source. |
| `cactihost:<id>` | The status of a Cacti device. |
| `cactithold:<id>`, `cactithold:<id>:<id>`, or `cactimonitor:<id>` | Threshold or monitor state. |
| `dsstats:<id>:<name>:<name>` | Data Source Statistics values. |
| `<path>.rrd:<ds>:<ds>` or `<path>.rrd` | An RRD file that RRDtool reads. |
| `snmp:...`, plus SNMP v2c and v3 plug-ins | A live SNMP query. |
| `fping:<host>` | Ping latency and loss. |
| A `.html` or `.htm` MRTG log, or a `.txt` or `.tsv` tab file | A local file. |
| `static:<in>:<out>`, `time:...`, `wmdata:...` | Fixed, time, or stored values. |

The bundled manual in `docs/` lists every configuration keyword and target
format. Select **Docs** on the management page to open it.

## Settings

Global settings are on the **Weathermap** tab of **Console > Configuration >
Settings**, under **Network Weathermap**.

| Setting | Default | Effect |
| --- | --- | --- |
| **Debug Mode** | Off | Writes detailed status about map generation to the Cacti log. |
| **Info URL Style** | Time Graph View | The click-through for graphs that you add to a node or link: **Standard Graph View** (several graphs) or **Time Graph View** (one graph). |
| **Page style** | first choice | How the viewer shows several maps: **Thumbnail Overview**, **Full Images**, or **Show Only First**. |
| **Thumbnail Maximum Size** | 1000 | The largest width or height of a thumbnail, in pixels. It applies after the next poller run. |
| **Hover Graph Default Width** | 400 | The width of the graph that appears when you hover over a link. |
| **Hover Graph Default Height** | 125 | The height of that graph. |
| **Hover Graph Style** | first choice | **Thumbnail Graphs** or **Full Graphs** on hover. |
| **Map Processing Timeout** | 5 Minutes | How long a map run may last before Cacti treats it as timed out: 5, 10, 15, or 20 minutes. |
| **Refresh Time** | first choice | How often Cycle mode refreshes: **Automatic** (all maps in 5 minutes), 5, 15, or 30 seconds, or 1, 2, or 3 minutes. |
| **Output Format** | PNG | The image format of maps and thumbnails: **PNG**, **JPEG**, or **GIF**. |
| **Map Rendering Interval** | Every Poller Cycle | How often Cacti redraws maps: **Never (manual updates)**, every poller cycle, or every 2, 3, 4, 5, 10, 12, 24, 36, 48, 72, or 288 cycles. Change it only for a non-standard polling setup. |
| **Show Weathermap Help Links** | Off | Adds a documentation link to every Weathermap page. |
| **Show 'All' Tab** | No | With groups, adds an **All Maps** tab. |
| **Show Map Selector** | Yes | Shows a map selector on the full-screen view. |
| **Quiet Logging** | Chatty | **Quiet** logs only errors at the low log level. |

Where the default reads "first choice", the plugin sets no default and the
form shows the first option.

<a id="background-processing"></a>
## How maps are drawn

After each poll, the plugin redraws the maps according to **Map Rendering
Interval**. With **Never (manual updates)**, it draws nothing. A redraw writes
images, thumbnails, and HTML to `output`, replacing each file in one step. A
map that fails is logged as `WMPOLL14`, and the run continues with the other
maps. The failed map keeps its previous output. Map schedules follow crontab
rules.

If a previous run is still registered, the next run logs `WARNING: Weathermap
map generation process timed out.  Consider increasing the timeout in Console >
Configuration > Settings > Weathermap` and exits. A `WEATHERMAP STATS` line
summarizes each run.

<a id="command-line-tools"></a>
## Command-line scripts

All scripts need a working Cacti installation, because they load Cacti's
`include/cli_check.php`. Run `weathermap` from the plugin directory.

`check.php` tests the PHP environment. Run it from the command line and from a
browser, because the two can differ.

`weathermap` renders one map file. Run it from the plugin directory:

```shell
php weathermap --config=configs/simple.conf --output=output/simple.png
```

It also accepts `--htmloutput=FILE`, `--image-uri=URI`, `--define=name=value`,
`--no-data`, `--randomdata`, `--debug`, and `--no-warn=CODE[,CODE]`. The
`cli` directory has helpers for map files: `cacti-integrate.php` (options
`--input`, `--output`, `--target-rrdtool`, `--target-dsstats`,
`--overwrite-targets`, `--speed-width-map`), `convert-to-dsstats.php`
(`--input`, `--output`, `--reverse`), `map-tidyup.php` (`--input`,
`--output`), and `upgrade_configs.php`. Write each value as `--option=value`.

## Upgrade notes

- Back up the plugin and your map configuration files before you upgrade.
- Background images and node icons use the directories `images/backgrounds`
  and `images/objects`. When you upgrade from an older release, the upgrade
  tries to move images and update paths in the map files. Check customized
  image locations afterward.
- A map that fetched a remote icon, background, font, `INCLUDE`, MRTG log, or
  tab file stops doing so. Copy the file to the server and use a local path.
- Extensions that redeclare map item or geometry properties must use the
  native PHP types of the current release.

## Troubleshooting

| Symptom | Cause and action |
| --- | --- |
| The management page shows a permission error. | The web server user cannot write `plugins/weathermap/configs`. Fix the ownership. |
| A map has no image or thumbnail. | No poller cycle has drawn it. Select **Rebuild All** or wait for the poller. |
| Maps never update. | Check **Map Rendering Interval**. **Never (manual updates)** turns off automatic runs. |
| Maps lag behind with Boost. | Enable `poller_output` support from the link on the management page. |
| `Weathermap map generation process timed out` in the log. | Raise **Map Processing Timeout**. |
| The management page says the last run did not complete. | Disable the map it names or look for the cause. Turn on **Debug Mode** and read the log. |
| A map shows a warning and no icon, background, or included file. | The path is not local or not allowed. Use a local file, and put included `.conf` files in `configs`. |
| A GD function is missing. | Run `check.php` and install the missing PHP extension. |

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin README][readme]

[img-1]: images/plugin-weathermap-map.png
[img-2]: images/plugin-management-overview-2.0.png

[readme]: https://github.com/Cacti/plugin_weathermap/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
