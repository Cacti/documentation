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

## Realtime Graphs

A Realtime **Graph** redraws one **Graph** every few seconds from samples that
Cacti collects only for the user who is viewing it, without changing the
stored RRDfiles.  The description below follows the development source.

The **Realtime** action is offered beside a **Graph** when
**Enable Real-time Graphing** is checked in
[Visual Settings](Settings-Visual.md#realtime-and-rrdtool-graph-options) and
the user has the **Realtime Graphs** permission.  Graph action icons are shown
only to users with the **Show Graph Action Icons** permission.  The user
setting **Realtime View Mode** in the [User Profile](User-Profile.md) selects
how the action behaves:

- **Inline** (the default) - The **Graph** is replaced in place by its Realtime
  version.  The filter shows a **Window** and an **Interval** selection, a
  countdown, and a **Stop** button.  Selecting the action again, which is then
  labeled **Stop Realtime**, restores the normal **Graph**.
- **New Window** - The **Graph** opens in a pop-up window with **Timespan**,
  **Refresh Interval**, **Size** and **Thumbnails** controls, and a countdown
  to the next refresh.

The **Timespan** or **Window** ranges from 30 seconds to 1 hour.  The refresh
interval ranges from 1 second to 2 minutes; the pop-up window offers only
intervals at or above the **Minimum Refresh Interval** setting.  The values
that a user selects are saved as that user's settings and are used the next
time.

On each refresh, the web server runs `poller_realtime.php`, which runs
`cmd_realtime.php` to collect the **Data Sources** of that **Graph**.  The
samples are written to RRDfiles in the **Cache Directory**, with a one second
step, and the image is rendered from them.  The cache files are named after a
hash of the user's session, so each session has its own files.  Realtime data
is always stored locally on the web server, also when the RRDtool Proxy Server
is the storage location.  Cacti's maintenance process removes `.png` and
`.rrd` files from the **Cache Directory** two hours after their last change.

Limits shown by the code:

- The page reports an error when Realtime has been disabled by the
  administrator, or when the **Cache Directory** does not exist or is not
  writable.
- The page reports that the Cacti poller has not run yet when no poller
  statistics exist.
- Every refresh collects from the **Device** again, in addition to normal
  polling.

## CSV Export

The CSV export downloads the values behind a **Graph**, for the time range
being viewed, as a comma separated file.  The description below follows the
development source.

Select the **CSV Export** action beside a **Graph** in the **Tree View** or
**Preview View**, or beside one of the time ranges on the **Graph** details
page.  The details page also has a **Graph Data** action that shows the same
data as a sortable table, with a **Download as CSV** link.  The export uses
the **View Graphs** permission and the user's access to that **Graph**.

The file is named after the **Graph** title, with a `.csv` extension, and is
UTF-8 encoded with a byte order mark.  It starts with summary rows, followed
by an empty row, a header row, and one row per sample:

| Row                       | Content                                         |
| ------------------------- | ----------------------------------------------- |
| Title                     | The **Graph** title                             |
| Vertical Label            | The vertical label of the **Graph**             |
| Start Date and End Date   | The exported time range                         |
| Step                      | The number of seconds between rows              |
| Total Rows                | The number of data rows returned                |
| Expected Rows             | The rows the time range and step should contain |
| Missing Rows              | Expected Rows minus Total Rows                  |
| Graph ID and Host ID      | The Cacti IDs of the **Graph** and **Device**   |
| Nth Percentile, Summation | One row per such item on the **Graph**, if any  |

The header row has a **Date** column and one column per exported **Graph**
item, named after its legend.  Dates use the `Y-m-d H:i:s` format.

If RRDtool returns no data, no file is produced.  The page reports that the
export returned no data, and the reason is written to the Cacti log.

---

Copyright (c) 2004-2026 The Cacti Group
