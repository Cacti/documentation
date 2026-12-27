# Viewing Graphs

## Background

Open **Graphs** to see the measurements available to your account. These
examples use the Emerald theme and synthetic measurements from Core Linux.

## The Graphs Top Tab

- **Tree View** groups graphs by published [tree](Trees.md). Expand a
  branch and select a device.
- **Preview View** displays the graphs that match your filters.
- **List View** lets you choose which graphs to compare. Check **Load Average**
  and **Processes**, then select **View**.

![Graph names and selection boxes](images/guide/list.png)

The selected graphs now share a time range. Compare the timestamps of the
peaks. Each graph has its own vertical scale.

![Load and process count in one preview](images/guide/comparison.png)

## Graph Manipulation and Options

Choose a preset or enter a start and end time. Shift the window to compare
an earlier period. If you cannot find a graph, clear the search and check
the device and template filters.

![Preview filters and sample measurements](images/graph-view-filter-sub-panel.png)

Open a graph to compare time ranges. Graph actions depend on permissions
and installed plugins. Use the details view to inspect the data table or
download values. See [the illustrated examples](Visual-Viewing.md).

## Graph Zooming

Right-click inside the plot to open the zoom menu. Choose **Zoom In** to
inspect a shorter interval and **Zoom Out** to restore context. Check
the displayed start and end times before exporting.

![Zoom menu on the disk space graph](images/graph-view-zoom-context-menu.png)

## CSV Export

The CSV export downloads the data behind a **Graph** as a comma separated
file, so that you can work with the numbers outside of Cacti. It requires the
**View Graphs** permission.

There are three ways to reach it:

- The `CSV Export` action icon next to a **Graph** on the **Graphs** tab
  downloads the data for the time range that is currently set in the filter.
- The `Time View` action icon opens a page that shows the **Graph** once per
  timespan. Each of them has its own `CSV Export` icon.
- The `Details` action icon opens a page with a `Graph Data` icon. It shows
  the same data as a sortable table, with a `Summary Details` block and a
  `Download` link that downloads the CSV file.

The file is named after the title of the **Graph** with the extension `.csv`.
It starts with a block of summary rows:

###### Table 1. Summary rows of the CSV export

| Row | Content |
| --- | --- |
| `Title` | The title of the **Graph** |
| `Vertical Label` | The vertical label of the **Graph** |
| `Start Date` and `End Date` | The time range of the exported data |
| `Step` | The number of seconds between two rows |
| `Total Rows` | The number of data rows in the file |
| `Expected Rows` and `Missing Rows` | The number of rows that the time range and step call for, and how many of them are absent |
| `Graph ID` and `Host ID` | The ids of the **Graph** and its **Device** |
| `Nth Percentile` and `Summation` | One row per Nth Percentile or Summation value used by the **Graph**, with its value and format. These rows are only present when the **Graph** uses such values. |

After an empty row follows a header row with `Date` and one column per
exported **Graph** item, named after its legend, and then one row per step
with the date in the format `YYYY-MM-DD HH:MM:SS` and the values.

Text values that begin with `=`, `+`, `-` or `@` are written with a leading
single quote, so that a spreadsheet program does not treat them as formulas.
Numbers are written unchanged.

## Realtime Graphs

A Realtime **Graph** shows a single **Graph** at a much shorter interval than
the normal polling interval, down to one second, without changing the stored
data of the **Graph**.

The `Realtime` action icon is shown next to a **Graph** when **Enable
Real-time Graphing** is checked in `Console > Configuration > Settings >
Visual`, see [Visual Settings](Settings-Visual.md), and the **User** holds
the **Realtime Graphs** permission. The **Realtime View Mode** setting of the
[User Profile](User-Profile.md) decides how it opens:

- `Inline`, the default, replaces the **Graph** on the page with its Realtime
  version. Selecting the icon again, or the `Stop` button in the filter,
  returns to the normal **Graph**.
- `New Window` opens the Realtime **Graph** in a separate browser window.

The following options control the display. Cacti remembers your last choices.

###### Table 2. Realtime Graph options

| Option | Description |
| --- | --- |
| `Window`, in a new window `Presets` | The timespan shown on the **Graph**, from `30 Seconds` to `1 Hour`. The system default is the **Graph Timespan** setting, which defaults to `1 Minute`. |
| `Interval`, in a new window `Refresh Interval` | How often the **Graph** is updated, from `1 Seconds` to `2 Minutes`. In a new window, only intervals that are not shorter than the **Minimum Refresh Interval** setting are offered. That setting defaults to `10 Seconds`. |
| `Size` | The size of the **Graph** from `40%` to `100%` of its normal size. The default is `50%`. |
| `Thumbnails` | In a new window, draws the **Graph** without its legend. |

Each time a Realtime **Graph** is refreshed, the web server runs
`poller_realtime.php` for that **Graph**. It calls `cmd_realtime.php`, which
polls only the **Data Sources** used by the **Graph**. The results are
written to separate RRDfiles in the Realtime **Cache Directory**, one set per
login session, and the **Graph** image is created from those files. The
regular RRDfiles are not touched. The default **Cache Directory** is
`cache/realtime/` below the Cacti base directory.

Keep the following in mind:

- The **Cache Directory** must exist and must be writable by the web server.
  Otherwise the Realtime window shows a message that the Image Cache Directory
  does not exist or is not writable.
- The Realtime RRDfiles are created with the **Minimum Refresh Interval** as
  their step. If a **Device** caches its data and does not provide realtime
  updates, you may have to increase the **Minimum Refresh Interval** to
  prevent **Graphs** with gaps.
- Every refresh runs an additional poll of the **Data Sources** of that
  **Graph**, independent of the normal poller.
- Cacti's maintenance process removes Realtime image and RRDfiles that have
  not changed for two hours.

---

Copyright (c) 2004-2026 The Cacti Group
