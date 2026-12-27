# Graph Overview

A graph tells RRDtool which measurements to draw, how to display them and
what to put in the legend. A [data source](Data-Sources.md) supplies the
measurements. Changing a graph's appearance leaves the stored samples intact.

| Goal | Where to start |
| --- | --- |
| Create a graph for a device | [Add a device and select its graphs](How-to-Graph-Your-Network.md) |
| Zoom or compare time ranges | [View graphs](Viewing-Graphs.md) |
| Fix a missing line | [Trace the data from the collector to the graph](Debugging.md) |
| Reuse a layout across devices | [Graph templates](Graph-Templates.md) |

## Inspect an existing graph

Open **Console > Management > Graphs**, filter by device and select the
graph title. Check the template before editing.

![Graph list filtered by device](images/graph-management.png)

A graph item can draw a line or area, print a calculated value or add text.
For an interface graph, trace the inbound and outbound items to their data
sources. If the legend shows an unexpected unit, check the item's
[calculation](CDEFs.md) before changing collection.

## Choose where to make a change

For a templated graph, edit the fields available on the instance. A change
to the shared template can affect other graphs. Check a second graph that
uses the template before rolling out a common layout.

![Fields available on a templated graph](images/graphs-edit.png)

An independent graph has its own items and configuration. Use it for a
one-off layout that you intend to maintain separately.

![Items on an independent graph](images/graphs-edit-nontemplate.png)

![Canvas and display settings](images/graphs-edit-nontemplate-configuration.png)

Save and compare the same time range before and after the change. Check
the axes, legend and individual series in [Graphs](Graphs.md).

---

Copyright (c) 2004-2026 The Cacti Group
