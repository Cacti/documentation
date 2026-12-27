# Read and compare measurements

Use the same time range for related graphs. In this example, load and process
count rise together. Look for other measurements that might explain the
increase.

[Visual guide](Visual-Guide.md) · Cacti 1.3 development · Emerald

- [Survey the device](#survey-the-device)
- [Pick graphs by name](#pick-graphs-by-name)
- [Compare processes and load](#compare-processes-and-load)
- [Compare time ranges](#compare-time-ranges)
- [Read the underlying numbers](#read-the-underlying-numbers)
- [Trace a plotted value](#trace-a-plotted-value)
- [Inspect an interval](#inspect-an-interval)
- [Choose the time window](#choose-the-time-window)
- [Set the thumbnail size](#set-the-thumbnail-size)
- [Customize Tree View](#customize-tree-view)

## Survey the device

Find the busiest interval in the grid. Align the time axes and check each
graph's vertical scale before comparing peaks.

![Preview → Restrict the time range → Compare peaks][map-preview]

![Graph preview grid][screen-preview]

[Read more about Viewing Graphs][ref-preview]

## Pick graphs by name

Select the checkboxes beside the graphs you want to compare, then click View.
Clicking a title opens that graph.

![List → Check graph rows → View][map-list]

![Graph list and selection boxes][screen-list]

[Read more about Viewing Graphs][ref-list]

## Compare processes and load

Look for peaks that line up. Process count alone cannot tell you which
processes were waiting for CPU time or storage.

![Load Average and Processes → Same time window][map-comparison]

![Two selected graphs in Preview][screen-comparison]

[Read more about Viewing Graphs][ref-comparison]

## Compare time ranges

Open the graph to see its time ranges. The lab has about two days of data, so
longer ranges show a gap on the left.

![Short range → Recent detail, Long range → Longer trend][map-history]

![Load Average across time ranges][screen-history]

[Read more about Viewing Graphs][ref-history]

## Read the underlying numbers

Use the time column to locate a peak. Compare values at that timestamp before
downloading the series as CSV.

![Time on the plot → Matching table row → Exported values][map-values]

![Graph details and data table][screen-values]

[Read more about Viewing Graphs][ref-values]

## Trace a plotted value

Find the RRD path and series name in the DEF line. Follow the variable through
the drawing commands to identify the measurement on the graph.

![DEF reads a series → Drawing command → Legend entry][map-command]

![RRDtool graph command][screen-command]

[Read more about Troubleshoot Missing or Incorrect Graphs][ref-command]

## Inspect an interval

Right-click inside the plot to open the zoom controls. Zoom back out to see
what happened before and after the event.

![Select an interval → Zoom in → Zoom out for context][map-zoom]

![Graph zoom context menu][screen-zoom]

[Read more about Viewing Graphs][ref-zoom]

## Choose the time window

For daily comparisons, use a one-day window and a one-day shift. Moving by a
shorter interval gives overlapping windows.

![Timespan → Width of the window, Shift → Distance moved][map-timespan]

![Time spanning and shifting preferences][screen-timespan]

[Read more about User Profile][ref-timespan]

## Set the thumbnail size

Choose dimensions that leave the time labels legible at the usual column count.
Open the full graph to read precise values.

![Small thumbnails → Scan many graphs, Large thumbnails → Read one
trend][map-thumbnails]

![Thumbnail preferences][screen-thumbnails]

[Read more about User Profile][ref-thumbnails]

## Customize Tree View

Use the profile to adjust how you browse an existing tree. Change membership or
ordering in the Console tree editor.

![Tree display → Navigation pane and Graph layout][map-tree-defaults]

![Tree view preferences][screen-tree-defaults]

[Read more about User Profile][ref-tree-defaults]

[Next guide · Trace data sources and retention](Visual-Storage.md)

[map-preview]: images/guide/preview.svg
[screen-preview]: images/graph-view-filter-sub-panel.png
[ref-preview]: Viewing-Graphs.md
[map-list]: images/guide/list.svg
[screen-list]: images/guide/list.png
[ref-list]: Viewing-Graphs.md
[map-comparison]: images/guide/comparison.svg
[screen-comparison]: images/guide/comparison.png
[ref-comparison]: Viewing-Graphs.md
[map-history]: images/guide/history.svg
[screen-history]: images/guide/history.png
[ref-history]: Viewing-Graphs.md
[map-values]: images/guide/values.svg
[screen-values]: images/guide/values.png
[ref-values]: Viewing-Graphs.md
[map-command]: images/guide/command.svg
[screen-command]: images/guide/command.png
[ref-command]: Debugging.md
[map-zoom]: images/guide/zoom.svg
[screen-zoom]: images/graph-view-zoom-context-menu.png
[ref-zoom]: Viewing-Graphs.md
[map-timespan]: images/guide/timespan.svg
[screen-timespan]: images/guide/timespan.png
[ref-timespan]: User-Profile.md
[map-thumbnails]: images/guide/thumbnails.svg
[screen-thumbnails]: images/guide/thumbnails.png
[ref-thumbnails]: User-Profile.md
[map-tree-defaults]: images/guide/tree-defaults.svg
[screen-tree-defaults]: images/guide/tree-defaults.png
[ref-tree-defaults]: User-Profile.md

---

Copyright (c) 2004-2026 The Cacti Group
