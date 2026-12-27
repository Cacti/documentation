# Graph Management

Open **Console > Management > Graphs** and filter by device. Compare
**Source Type** and **Source Name**. In the example, **Load Average** comes
from a graph template. **Available Disk Space** comes from a query row.

![Graphs created for Core Linux](images/graph-management.png)

## Check the graph inputs

Open **Core Linux - Load Average**. Check that the one-, five- and
fifteen-minute inputs refer to the matching series. If the graph is blank,
check [the data source](Data-Sources.md) before editing the template.

![Load Average inputs and rendered graph](images/graph-management-graph.png)

## Modifying a graph

A graph inherits shared settings from its template. To change one graph,
check which fields allow a per-graph value. To change the shared definition,
open **Console > Templates > Graph** and review the affected graphs before
saving. See [the template examples](Visual-Templates.md).

![Drawing and legend items in the load template](images/graph-template-options.png)

---

Copyright (c) 2004-2026 The Cacti Group
