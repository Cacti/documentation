# How To Work with Templates

Graph incoming and outgoing UDP datagrams per second for a test device. Each
direction needs a counter. Create two data templates, plot the counters on
one graph, then make the graph available through a device template.

## Data Template Creation

From the assigned collector, check that the device returns both counters.
This example uses the collector's configured Net-SNMP credentials. Replace
`router.example.org` with the device address.

```console
$ snmpget -On router.example.org .1.3.6.1.2.1.7.1.0 .1.3.6.1.2.1.7.4.0
.1.3.6.1.2.1.7.1.0 = Counter32: 7778
.1.3.6.1.2.1.7.4.0 = Counter32: 8514
```

Open **Console > Templates > Data Source**, filter for `SNMP` and select
**SNMP - Generic OID Template**.

![Filter data templates by name](images/data-templates.png)

Select **Duplicate** and enter a descriptive name for the inbound copy.
The older screenshots illustrate field locations. Use the names and OIDs in
this table for the UDP example.

| Template | Internal name | Numeric OID |
| --- | --- | --- |
| udpInDatagrams | `udp_in` | `.1.3.6.1.2.1.7.1.0` |
| udpOutDatagrams | `udp_out` | `.1.3.6.1.2.1.7.4.0` |

![Name the duplicate template](images/data-templates-copy.png)

Change the filter to `udp` to find the copy.

![Find the new template](images/data-templates-new.png)

Edit the copy. Enter the inbound OID and internal name, and set the type to
**COUNTER**. RRDtool calculates a rate from successive readings.

![Data template fields](images/data-templates-new1.png)

Use a minimum of `0` and a maximum of `U` if there is no known upper bound.
An upper bound that is too low can make valid rates appear as unknown.

![Counter type and limits](images/data-templates-new2.png)

Save the inbound template. Repeat the procedure for the outbound counter,
using the second row of the table.

![Custom OID field](images/data-templates-new3.png)

## Graph Template Creation

Open **Console > Templates > Graph** and select **Add**.

![Graph template list](images/graph-templates.png)

Name the template `UDP datagrams` and label the vertical axis
`datagrams per second`. Include the device description in the graph title.

![Graph title and axis options](images/graph-templates-new1.png)

Select **Create** to open the graph item editor.

![New graph template](images/graph-templates-new2.png)

Add a line for `udp_in`. Choose the inbound template's series, a color and
a legend label that identifies the direction.

![Select the series to plot](images/graph-templates-item1.png)

Save the item and check that its graph item input refers to the same series.

![Saved graph item and input](images/graph-templates-item1s.png)

Add a legend for that series. Verify the selected data source before saving.

![Legend settings](images/graph-templates-item2.png)

Review the three resulting legend items. Repeat for `udp_out` with a
different color and label. Check that the outbound legend uses the outbound
series.

![Legend items for one direction](images/graph-templates-item2s.png)

## Device Template Creation

Under **Console > Templates > Device**, select **Add**.

![Add a device template](images/device-template-add.png)

Give the template a name such as `UDP test device` and create it. The
screenshots show a different custom device as an example.

![Name the device template](images/device-template-new.png)

Under **Associated Graph Templates**, select **UDP datagrams**.

![Select a graph template](images/device-template-new-gt.png)

Select **Add** and check that the template appears in the list.

![Saved graph association](images/device-template-new-gts.png)

The two UDP OIDs are scalars. You can leave the query list empty unless you
also want indexed measurements such as interface traffic.

![Optional data query association](images/device-template-new-dqs.png)

Assign the template to the test device. Check for an existing graph before
using **New Graphs** to create one. After at least two successful polls,
compare the graph with the increase in each counter divided by the elapsed
seconds. If one line is missing, check that direction's OID and graph input.

To trace changes to an existing device, follow the [template examples](Visual-Templates.md).

---

Copyright (c) 2004-2026 The Cacti Group
