# How to Graph Your Network

This example adds a disk graph for the Linux host running the collector.
The same steps work for a switch port once you choose an SNMP template and
the interface query. The screenshots show the Emerald theme on the Cacti
1.2.32 maintenance build with sample data.

## Creating a Device

1. Open **Console > Management > Devices**. Search for the host first. If it
   already exists, open its record and check its associated queries below.
2. To add a device, select **Add** (+). Give it a recognizable **Description**.
   The example uses **Core Linux**.
3. Select **Main Poller** and **Local Linux Machine** for this example. Set
   **Hostname** to `127.0.0.1`, **SNMP Version** to **Not In Use**, and
   **Downed Device Detection** to **None**. Select **Create**.

![Local Linux Machine on the main poller](images/new-device.png)

The scripts in this template run on the collector. Use these settings only
to monitor the collector itself. For a remote switch, enter its address and
choose a suitable template such as **Generic SNMP Device**. If a template
is missing, check [Device Templates](Device-Templates.md).

### Device Field Definitions

**Poller Association** determines which collector contacts the device.
**Device Site Association** groups devices by location. **Disable Device**
lets you save a device without starting collection. See [Devices](Devices.md)
for the other fields and a command-line example.

### Availability/Reachability Options

Choose a check that the assigned collector can run and the device can
answer. For example, a firewall can block ICMP pings even when the device
responds to SNMP requests. A failed availability check can prevent polling.

### SNMP Options

For a switch, match the agent's SNMP version, port and credentials. Grant
the collector read access to the required interface counters. Check the
timeout and retry settings if larger queries fail.

### Security Options for SNMP V3

Match the agent's user name, security level, authentication settings and
privacy settings. Supply a context or engine ID if the agent requires it.
Check the protocols available on both the device and the collector.

<a id="a-word-about-snmp"></a>
<a id="snmp-v3-options-explained"></a>

#### SNMP Retrieval Types

Cacti can use the PHP SNMP extension or external Net-SNMP tools. Spine
uses the Net-SNMP library. Test from the collector that polls the device.

### Verify device discovery

Open the saved device. Under **Associated Graph Templates**, check for
**Is Being Graphed** before adding another graph. The Local Linux Machine
template can create the load and memory graphs when you save the device.

![Existing graphs and the partition query](images/navigation-layout-subpanel.png)

Under **Associated Data Queries**, check that **Unix - Get Mounted
Partitions** returned rows. For a switch, check **SNMP - Interface
Statistics** instead. If the query returns no rows, run the verbose query
and check the [data query configuration](Data-Queries.md).

## Creating the Graphs

Open **Console > Create > New Graphs** or use **Create Graphs for this Device**
on the saved device.
Select the **Device** and set **Graph Types** to **All** so the query
rows and the graph templates appear together.

1. Find **Unix - Get Mounted Partitions**. Check the row for the mount
   point you want to monitor. The example uses `/srv`.
2. For a switch, select the interface row instead. If a graph type selector
   appears, choose a traffic graph. Use 64-bit counters when the device and
   SNMP version support them.
3. Select **Create** below the rows. The button beside **New Graph Template**
   is for a separate selection. If prompted, supply the template values and
   confirm. Check the name in the creation message.

![The selected partition and its Create button](images/new-graphs.png)

## Verify and publish

1. Open **Console > Management > Graphs**. Look for **Core Linux - Available
   Disk Space**. Open it and check that the used and free inputs point to
   the same partition.
2. Wait for scheduled polling. A counter rate needs two valid readings.
   If the graph stays empty, [check the source](Visual-Storage.md) and
   [diagnose stale graphs](Diagnose-Stale-Graphs.md).
3. Add the device or graph to a [tree](Trees.md). Publish it and check
   access with a reader account.

![Used and free space on the sample partition](images/guide/disk-graph.png)

To add more devices, review the [discovery and graph rules](Visual-Automation.md).

---

Copyright (c) 2004-2026 The Cacti Group
