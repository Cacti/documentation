# Visual Guide to Cacti

Start with a task or follow Core Linux from the device list to the first graph.
Each section pairs a diagram with the controls you use and links to the
relevant manual page.

1. [Choose a device and collector](Visual-Devices.md)
2. [Create graphs and publish a tree](Visual-Graphs.md)
3. [Read and compare measurements](Visual-Viewing.md)
4. [Trace data sources and retention](Visual-Storage.md)
5. [Map inputs to graph values](Visual-Inputs.md)
6. [Trace a template change](Visual-Templates.md)
7. [Check calculations and legends](Visual-Presets.md)
8. [Plan discovery and check results](Visual-Automation.md)
9. [Check access and reporting](Visual-Access.md)
10. [Check system settings](Visual-Settings.md)

## About the examples

The screenshots show the Emerald theme on the [Cacti 1.2.32 maintenance
build][source] running in Docker with PHP 8.3 and MariaDB 12.3. The lab uses
the Local Linux Machine and Generic SNMP Device templates. Measurements, device
status and the `/srv` mount are sample data. Cacti uses RRDtool to render
the graphs.

The screenshots show an administrator account. Menu choices depend on
permissions, installed templates and personal preferences. Use your own
collector, paths and credentials. The values shown here illustrate the
controls.

[source]: https://github.com/Cacti/cacti/tree/3233f58bdfe3b0f128c12e1cacb58c6bc0ca56f5

---

Copyright (c) 2004-2026 The Cacti Group
