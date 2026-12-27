# Report Items

Open a saved [report](Reports-User.md) and choose **Items**. Decide whether
the report should always show the same graph or follow a changing set of
graphs.

| Item type | Use it for |
| --- | --- |
| Graph | One specific graph, such as traffic on a WAN interface. |
| Device | Graphs on a device that match a template or title pattern. |
| Tree | Graphs under a selected tree or branch. |
| Text | A section heading or a note about the measurements. |
| Horizontal Rule | A visual break between sections. |

![Report items in display order](images/reports-items.png)

Choose **Add** or select an existing item number. The **Item Type**
determines which fields appear. Save each item and check its position in
the list. Use drag and drop when available to change the order.

## Item Edit Page

### Include a single graph

Use **Site**, **Device Template**, **Device** and **Graph Template** to
narrow the choices. These filters help find the graph. Select the actual
**Graph Name**, then set **Graph Timespan** and **Alignment**. **Sequence**
shows the item's position.

![Filters and graph selection for a new item](images/reports-item-new.png)

### Include matching graphs on a device

Select **Device**, then choose the device to include. Limit the results
with **Graph Template** or **Graph Name Regular Expression**. For example,
`eth0` matches titles containing that text. Check the preview for unintended
matches such as `eth0.10`.

![Device, graph template and title filter](images/reports-item-device.png)

### Include a tree branch

Choose **Graph Tree** and **Graph Tree Branch**. Enable **Cascade to Branches**
only when descendant branches belong in the report. Narrow the selection
with a graph name expression if needed. Set the timespan and alignment.

![Tree branch selection and cascade option](images/reports-item-tree.png)

[Preview the result](Reports-Preview.md) after editing. Check both a graph
you expect to see and one outside the intended scope. If graphs repeat,
look for overlapping device, tree and individual graph items.

---

Copyright (c) 2004-2026 The Cacti Group
