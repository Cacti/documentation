# Navigating the Cacti User Interface

Use the **Console** to configure monitoring and the **Graphs** tab to read
measurements. The screenshots show Emerald on the Cacti 1.3 development
build. Your account, theme and plugins determine which menus appear.

![Main Console and its shortcuts](images/navigation-layout.png)

## Cacti Core Panels and Sub-Panels

- The top bar switches between **Console**, **Graphs**, **Reporting** and
  **Logs**. In Emerald, select the cactus icon for the Console.
- The user menu at the upper right contains **Edit Profile** when your
  account has permission. Check [User Profile](User-Profile.md) for display
  preferences.
- The navigation menu on the left groups related pages. Open **Management**
  and select **Devices** to see the table below.
- Use filters to narrow the table. Open a name to edit one record. For a
  bulk action, check the rows first and review the selection before you
  confirm.

![Device filters, status, counts and actions](images/device-datasource.png)

In the default **Modern** filter layout, use the pencil beside **Layouts**
to edit filters. With **Legacy** filters, choose the device on the page.

## The Cacti Graphs Top Tab

Use the menu beside **Graphs** to switch views. **Tree** follows the
published hierarchy. **List** lets you select graphs by name. **Preview**
shows a grid of graphs that match the filters and your permissions.

![Core Linux selected in Tree View](images/tree-view.png)

See [Viewing Graphs](Viewing-Graphs.md) to compare selected measurements.

## The Cacti Console

| Menu | What you can do |
| --- | --- |
| Create | [Add a device or graph](How-to-Graph-Your-Network.md) |
| Management | Edit [devices](Devices.md), sites, graphs, sources and trees |
| Data Collection | Check [collectors](Data-Collectors.md), queries and input methods |
| Templates | [Trace shared definitions](Visual-Templates.md) |
| Automation | [Apply discovery, graph and tree rules](Visual-Automation.md) |
| Presets | Choose profiles, colors and [calculations](Visual-Presets.md) |
| Import/Export | Move [template definitions](Import-Template.md) |
| Configuration | Manage [users](User-Management.md), groups and settings |
| Utilities | Inspect [caches and system information](System-Utilities.md) |
| Troubleshooting | [Check a data source](Data-Debug.md) |

---

Copyright (c) 2004-2026 The Cacti Group
