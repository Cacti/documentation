# Creating a Graph for a Single SNMP OID

Use **SNMP - Generic OID Template** to graph one numeric reading. For a
table of interfaces or disks, use a [data query](Data-Queries.md) so you
can choose rows by name. If the template is missing, check the **Generic
SNMP Device** package and the options in `php cli/import_package.php --help`.

From the assigned collector, query the complete numeric OID using the
device's SNMP settings. Include the instance suffix. For example,
`.1.3.6.1.2.1.7.1.0` identifies the UDP input datagram counter. Use the
numeric form so the poller can read it without loading a textual MIB.

Open **Console > Create > New Graphs**, select the device and display the
graph template choices.

![Graph template selector](images/graphs-new.png)

Choose **SNMP - Generic OID Template** and select **Create**. Review the
fields for the new graph and its data source.

![Graph and data source fields](images/graphs-new-generic-oid.png)

###### Table 10-1. Field Description: SNMP - Generic OID Template

| Field | What to enter |
| --- | --- |
| Graph title | Include the device description and measurement. |
| Vertical label | Use the plotted units, such as datagrams per second. |
| Legend color | Choose a color visible against the graph background. |
| Primary opacity | Adjust transparency if the template exposes this input. |
| Legend text | Name the plotted series, such as incoming datagrams. |
| Data source name | Include the device and metric so you can find the source later. |
| Maximum value | Set a valid upper bound for the stored value or rate. Use `U` if unknown. |
| Data source type | Use `GAUGE` for a direct reading or `COUNTER` for a cumulative counter such as incoming datagrams. |
| OID | Enter the full numeric OID, including the instance. |

Select **Create** and open **Console > Management > Graphs**. Allow at least
two successful polls for a counter. Compare the graph with the difference
between readings divided by the elapsed seconds. For a blank graph, check
the instance suffix, the collector's access and the data source limits.

To expose **Primary Opacity**, add a graph item input for opacity to a copy
of the [graph template](Graph-Templates.md). Link it to the colored item.

![Opacity input on a graph template](images/graphs-new-generic-oid-alpha.png)

---

Copyright (c) 2004-2026 The Cacti Group
