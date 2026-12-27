# Create graphs and publish a tree

Follow one device from its query results to the published tree. The example
uses a disk mounted at `/srv`. Substitute a mount point from your own query.

[Visual guide](Visual-Guide.md) · Cacti 1.2.32 maintenance · Emerald

- [Add one disk graph](#add-one-disk-graph)
- [Identify a graph by source](#identify-a-graph-by-source)
- [Check the three load inputs](#check-the-three-load-inputs)
- [Check disk capacity](#check-disk-capacity)
- [Check publication and locks](#check-publication-and-locks)
- [Prepare the tree](#prepare-the-tree)
- [Place a device on a tree](#place-a-device-on-a-tree)
- [Choose a sorting rule](#choose-a-sorting-rule)
- [Find a branch](#find-a-branch)
- [Check what readers see](#check-what-readers-see)

## Add one disk graph

Select the checkbox in the `/srv` row and click Create below the table. The
Create button beside New Graph Template applies to the template selector.

![Mounted partitions → /srv on /dev/vdb1 → Available Disk Space][map-partition]

![Selected /srv partition][screen-partition]

[Read more about How to Graph Your Network][ref-partition]

## Identify a graph by source

Compare the source type and name before editing. A disk graph refers to a
specific query row, even when two graphs have similar titles.

![Load Average → Graph template, Available Disk Space → Disk Space
query][map-graph-list]

![Graphs for Core Linux][screen-graph-list]

[Read more about Graph Management][ref-graph-list]

## Check the three load inputs

Match the 1-, 5- and 15-minute fields to their corresponding series. These
windows tell you how long the system averages the load. The polling interval
determines how often Cacti collects those averages.

![1- and 5-minute series and 15-minute series → Load Average
graph][map-load-graph]

![Load Average graph editor][screen-load-graph]

[Read more about Graph Management][ref-load-graph]

## Check disk capacity

Read the legend before interpreting the stacked areas. Both series should refer
to the same partition and use the same units.

![Used space and Free space → Total capacity][map-disk-graph]

![Available Disk Space graph editor][screen-disk-graph]

[Read more about Graph Management][ref-disk-graph]

## Check publication and locks

Check both columns. A published tree can be locked for editing. Finishing an
edit and publishing the tree are separate actions.

![Published → Visible to permitted users, Locked → Editing in
progress][map-tree-list]

![Tree list with publication and lock status][screen-tree-list]

[Read more about Cacti Trees][ref-tree-list]

## Prepare the tree

Choose a name and sorting type, then select **Create**. Select **Edit Tree**
on the saved tree to change **Publish**. The example shows an already
published tree. Leave a new tree unpublished until it is ready for readers.

![Name the tree → Choose ordering → Save settings][map-tree-name]

![Core systems tree settings][screen-tree-name]

[Read more about Cacti Trees][ref-tree-name]

## Place a device on a tree

Drag the device from Available Devices to Tree Items. To show just one metric,
drag a graph from Available Graphs instead.

![Edit Tree → Drag Core Linux → Finish Editing Tree][map-tree-edit]

![Tree Items and Available Devices][screen-tree-edit]

[Read more about Cacti Trees][ref-tree-edit]

## Choose a sorting rule

Natural ordering keeps numbered interface labels in sequence. Use manual
ordering when the most important device must come first.

![Alphabetic → port1, port10, port2, Natural → port1, port2,
port10][map-tree-order]

![Tree ordering choices][screen-tree-order]

[Read more about Cacti Trees][ref-tree-order]

## Find a branch

Expand the tree on the left. A root with no directly attached graphs can still
have devices below it.

![Graphs → Core systems → Core Linux][map-tree-root]

![Core systems tree root][screen-tree-root]

[Read more about Viewing Graphs][ref-tree-root]

## Check what readers see

Using the same account, compare the graphs under the device with those in
Preview. Clear any saved filters before changing permissions.

![Missing graph? In Preview → Check tree placement, Absent there too → Check
filters and access][map-tree-device]

![Graphs under Core Linux][screen-tree-device]

[Read more about Viewing Graphs][ref-tree-device]

[Next guide · Read and compare measurements](Visual-Viewing.md)

[map-partition]: images/guide/partition.svg
[screen-partition]: images/new-graphs.png
[ref-partition]: How-to-Graph-Your-Network.md
[map-graph-list]: images/guide/graph-list.svg
[screen-graph-list]: images/graph-management.png
[ref-graph-list]: Graphs.md
[map-load-graph]: images/guide/load-graph.svg
[screen-load-graph]: images/graph-management-graph.png
[ref-load-graph]: Graphs.md
[map-disk-graph]: images/guide/disk-graph.svg
[screen-disk-graph]: images/guide/disk-graph.png
[ref-disk-graph]: Graphs.md
[map-tree-list]: images/guide/tree-list.svg
[screen-tree-list]: images/trees.png
[ref-tree-list]: Trees.md
[map-tree-name]: images/guide/tree-name.svg
[screen-tree-name]: images/guide/tree-name.png
[ref-tree-name]: Trees.md
[map-tree-edit]: images/guide/tree-edit.svg
[screen-tree-edit]: images/tree-options.png
[ref-tree-edit]: Trees.md
[map-tree-order]: images/guide/tree-order.svg
[screen-tree-order]: images/tree-options-sorting.png
[ref-tree-order]: Trees.md
[map-tree-root]: images/guide/tree-root.svg
[screen-tree-root]: images/guide/tree-root.png
[ref-tree-root]: Viewing-Graphs.md
[map-tree-device]: images/guide/tree-device.svg
[screen-tree-device]: images/tree-view.png
[ref-tree-device]: Viewing-Graphs.md

---

Copyright (c) 2004-2026 The Cacti Group
