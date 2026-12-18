# TopX

The TopX plugin ranks data sources across devices over the same time
interval. Use it to find, for example, the busiest interfaces or the most
loaded CPUs, and then open their graphs to see when a peak occurred. It reads
the rollup tables that Cacti's Data Source Statistics collection fills, so it
adds no polling of its own.

This page describes plugin version 1.3.2, the latest release. It requires
Cacti 1.2.32 or later. Read it if you administer Cacti and want to install
TopX, give users access, or rank a data source that TopX does not rank yet.

## Requirements

- Cacti 1.2.32 or later.
- **Enable Data Source Statistics Collection** turned on under **Console >
  Configuration > Settings > Data/Statistics**. It is off by default. Without
  it, the TopX pages show a message that asks you to enable DS Stats.
- At least one completed Data Source Statistics rollup before rankings show
  values.

<a id="requirements-and-installation"></a>
## Install

1. Download the release into the plugins folder under the directory name
   `topx`, not `plugin_topx`. Replace `<cacti-root>` with your Cacti
   directory:

   ```bash
   cd <cacti-root>/plugins
   sudo git clone --branch v1.3.2 --depth 1 \
     https://github.com/Cacti/plugin_topx.git topx
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. Do not make them writable by the
   web server.

2. Open **Console > Configuration > Plugins**, then install and enable
   **TopX**. See [Plugin Management](Plugins.md).
3. Give users access, as described under [Permissions](#permissions).
4. Make sure **Enable Data Source Statistics Collection** is on, and wait for
   a rollup to finish.

Installation creates two tables, `plugin_topx_source` and
`plugin_topx_average`, and seeds the default data source definitions. It adds
a **TopX** tab and the menu entry **Console > Management > TopX Data
Sources**.

## Permissions

Grant these realms on the **Permissions** tab of a user or group.
On install, only the administrator account set in Cacti (`admin_user`) and the
user who installs the plugin receive both realms. Grant them to everyone else.

| Realm | Shown under | Allows |
| --- | --- | --- |
| **View TopX Charts** | **Normal User** | Opens the **TopX** tab: **Overview** and **Data Source**. |
| **Manage TopX Data Sources** | **General Administration** | Opens **TopX Data Sources** to add, edit, delete, import, and export definitions. |

Versions before 1.3 named the first realm **Plugin TopX - View**. Existing
**View TopX Charts** grants carry over on upgrade. The upgrade grants **Manage
TopX Data Sources** automatically only when it first creates that realm, to
holders of the Users realm. A user without **View TopX Charts** sees no
**TopX** tab.

<a id="rank-and-investigate-a-source"></a>
## Rank and investigate a data source

1. Open the **TopX** tab. **Overview** shows a summary of the catalog, a chart
   of uptime by device, and a ranking card for each data source you add.
2. Choose the **Timespan** and the **TopX** record limit. **Top 5** ranks the
   highest values. The **Bottom** options rank the lowest values.
3. In the **Data Sources** card, select the drilldown icon of a source, or
   open the **Data Source** tab and choose the source.
4. Compare the ranking, the average and peak, and the distribution of values.
   Compare two interfaces only over the same timespan and with the same units.
5. Open the graph of the device before you change a capacity limit.

**Overview** also has these controls:

- **Site** limits the device-based figures to one or more Cacti sites.
  **All Sites** is the default. **No Site** selects devices without a site.
  The choice is kept for the session.
- **Supported** (on by default) lists only the data sources that have a
  definition. Turn it off to list the others.
- **Add card** puts another data source ranking on the page.
- The summary tiles open the list behind each number, for users who hold the
  realm of the target page.

![TopX overview with ranking cards](images/topx-overview.png)

## Add a definition

A definition tells TopX which RRD fields of a data template to rank, how to
combine and scale them, and what to call each item.

1. Open **Console > Management > TopX Data Sources**.
2. Filter by **Supported**, or select a data template that shows **Not
   Supported**. The editor opens for that template.
3. Enter the **Metric Expression** from the RRD fields, such as
   `traffic_in+traffic_out`, and choose the display unit and decimal places.
   For traffic, check whether the field holds bytes or bits per second and
   whether the definition converts it.
4. Optionally set **Normal**, **Warning**, and **Alert** thresholds. Leave all
   three blank for a plain peak and average chart.
5. Select **Save**, then compare one ranked value with the graph of the same
   data source.

Use **Import** and **Export All** to move definitions between installations.
Exports are keyed on the data template hash, so they apply only where the
same template is installed. The [definition reference][ref] describes every
field and the **Chart Label Pattern** tokens.

<a id="upgrade-and-troubleshoot"></a>
## Upgrade

1. Back up the Cacti database and the `plugins/topx` directory.
2. Replace the files with the new release, keeping the directory name `topx`
   and file permissions that the web server and poller can read.
3. Open any Cacti console page. The plugin updates its registration and
   schema, and removes files that the new release no longer ships.

> **Warning:** Do not uninstall the plugin as part of an upgrade. Uninstalling
> drops `plugin_topx_source` and `plugin_topx_average`, which deletes your
> custom definitions and the stored averages.

## Intropage panels

If the Intropage plugin is installed, TopX registers its Overview cards as
Intropage panels. They are checked per user against **View TopX Charts**. A
user without the realm sees a notice instead of data. The panels follow the
data sources you configure and are removed when you uninstall TopX.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| The page asks you to enable DS Stats. | Data Source Statistics collection is off. | Turn on **Enable Data Source Statistics Collection** under **Settings > Data/Statistics**. |
| A ranking is empty. | No rollup covers the timespan, or the definition names RRD fields that the template lacks. | Wait for a rollup, choose a longer timespan, and check the **Metric Expression**. |
| A seeded definition shows **(template not installed)**. | The template hash on your system differs from the default. | Select your template in the list and define it. |
| No **TopX** tab, or no edit screen. | The user lacks the realm. | Grant **View TopX Charts** or **Manage TopX Data Sources**. |

## Uninstall

Disable and uninstall the plugin in **Plugin Management**. Uninstalling drops
the two TopX tables, which deletes all definitions and averages, and removes
the Intropage panels. Export your definitions first if you want to keep them.
Then delete the `plugins/topx` directory.

## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [Plugin repository](https://github.com/Cacti/plugin_topx) and its
  [README](https://github.com/Cacti/plugin_topx/blob/main/README.md)

[ref]: https://github.com/Cacti/plugin_topx/blob/main/HOW_TO_ADD_YOUR_DATA.md

---

Copyright (c) 2004-2026 The Cacti Group
