# Device Templates

Use a device template to give similar devices the same graph templates and
data queries. For example, a router template can include a CPU graph and
an interface query. Check the actual measurements on one device before
applying the template to the rest of the group.

See [Supported Devices](Supported-Devices.md) for the bundled packages and
their coverage.

Open **Console > Templates > Device**. The list shows each template's ID
for use in CLI commands, how many devices use it and whether you can remove
it. Duplicate a shared template to test changes on a single device.

![Device templates and usage counts](images/device-templates.png)

| Action | Effect |
| --- | --- |
| Delete | Removes a template if no device uses it. |
| Duplicate | Creates a separate copy of the template. |
| Sync Devices | Adds missing graph templates and queries to devices using the template. Existing associations remain in place. |

Open the template and select a graph template or query in the corresponding
list. Select **Add** to save the association. Use the removal icon beside an
entry to remove it from the template. Plugins may add other associations.

![Cisco Router with a CPU graph and interface query](images/device-templates-edit.png)

[Device rules](Device-Rules.md) select a template for a discovered device.
With **Enable Automatic Graph Creation** enabled, Cacti can create graphs
for associated non-indexed templates. For indexed data, select rows under
**New Graphs** or configure [graph rules](Graph-Rules.md). Verify that the
device lists the expected rows and that the graphs receive samples.

---

Copyright (c) 2004-2026 The Cacti Group
