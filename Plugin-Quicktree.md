# QuickTree

QuickTree is a basket for graphs. While you investigate a problem, you select
a plus icon next to any graph, and the graph joins your personal QuickTree
page. You can then save the collection as a new Cacti graph tree or as a
branch of an existing tree. Use it if you switch between graphs from different
devices, such as a server load graph and a switch port graph.

This page describes plugin version 3.0.1, the latest release. Its `INFO` file
declares Cacti 1.2.29 as the minimum version. The development branch (`main`)
differs from the release only in build and test files.

## Requirements

- Cacti 1.2.29 or later.
- No other plugin, PHP extension, or external program.
- To save a collection into an existing tree, permission to edit that tree.
- On Cacti older than 1.2.31, a short snippet in `include/layout.js` so the
  **Cancel** buttons on forms work. The plugin README gives the exact code.

<a id="installation"></a>
## Install and enable

Follow [Plugin Management](Plugins.md), with these additions. The directory
name must be `quicktree`, not `plugin_quicktree`.

1. Download the release into the plugins folder. This example assumes Cacti is
   in `/var/www/html/cacti`:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --depth 1 --branch v3.0.1 \
     https://github.com/Cacti/plugin_quicktree.git quicktree
   ```

2. Give the web server account ownership of the plugin files. Use `apache` on
   Enterprise Linux, or `www-data` on Debian and Ubuntu:

   ```sh
   sudo chown -R apache:apache /var/www/html/cacti/plugins/quicktree
   ```

3. Open **Console > Configuration > Plugins**, then install and enable
   **QuickTree for Cacti**.
4. Grant the **QuickTree Management** realm to the users who should have a
   QuickTree.

Installation creates the `quicktree_graphs` table and sets **Page Style** to
**Tab**.

## Upgrade

1. Disable the plugin under **Console > Configuration > Plugins**. Do not
   uninstall it.
2. Replace the files in `plugins/quicktree` with the new release and check the
   ownership.
3. Enable the plugin. On a version change, the plugin re-runs its table
   definition and removes files that earlier versions shipped and that have
   since moved or been deleted.

Version 3.0 changed behavior that matters when you upgrade from 2.0. Adding,
clearing, removing, and saving graphs now need a POST request with the Cacti
security token. Trees that you may not edit no longer appear in the tree
selector. Graphs that you may not view are left off the page and out of a saved
tree.

## Permissions

| Realm | Allows |
| --- | --- |
| **QuickTree Management** | The page `quicktree.php`. |

The tab, the console menu entry, and the plus icon next to graphs appear only
for users with the realm. Each user has a separate list. The plugin adds a
graph only if the user may view it.

## Settings

The plugin adds one setting to the **Misc** tab of **Console > Configuration >
Settings**, under the **Quicktree** heading.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Page Style** | Tab | Where the QuickTree page appears: **Tab**, **Console Menu**, or **Both Tab and Console Menu**. |

Installation stores the default. The setting definition has no `default`
entry of its own.

## Daily tasks

Depending on **Page Style**, open the **QuickTree** tab in the Cacti header, or
**Console > Management > QuickTree Trees**.

### Collect graphs

1. Open a graph on the graph view pages.
2. Select the plus icon, titled **Add to Quicktree**, next to the graph.
   Cacti confirms with **Graph Added to QuickTree**.

A graph already in your list is not added twice. Cacti then says that the
graph was not added because it is already there. Another user may queue the
same graph in that user's own list.

### Save the collection as a tree

The page opens with an **Information/Directions** box, an **Actions** list, and
then each queued graph with its title and a remove icon. The screenshot uses
synthetic data and shows the top of the page. The queued graphs appear below
it.

![QuickTree page with directions and Actions][qt-img]

1. Open the QuickTree page.
2. In **Actions**, choose **Save To New Tree** or **Save To Branch**, then
   select **Go**.
3. For a new tree, enter a **Tree Name** and a **Branch Name**. For an
   existing tree, choose the **Tree Name** and enter a **Branch Name**. The
   list offers only trees you may edit.
4. Select **Continue**.

Cacti creates the tree or branch, adds the graphs, and opens it in the graph
view. A new tree is sorted alphabetically. In an existing tree, the plugin
reuses a branch with the same name if one exists, and otherwise creates it.

Saving does not empty your QuickTree list. Choose **Clear All Graphs** when you
want to start over.

Cacti caches graph trees, so you may need to switch to another tree before a
newly created tree appears in the list.

### Remove graphs

To remove one graph, select the remove icon beside its title. To empty the
list, choose **Clear All Graphs** in **Actions**. Adding, removing, and
clearing change nothing else in Cacti. Only saving creates a tree.

## Command-line tools

The plugin provides none.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| **No Graphs Added Yet** | Your list is empty. |
| **QuickTree has no Graphs Queued** | You tried to save an empty list. |
| **Graph ... was NOT added to QuickTree** | The graph is already in your list. |
| **Graph Not Added to QuickTree**, with a message about access | You may not view that graph. |
| The plus icon does not appear. | The user lacks the **QuickTree Management** realm. |
| A tree is missing from the **Tree Name** list. | You may not edit that tree. |

## Uninstall

Uninstalling the plugin leaves the `quicktree_graphs` table and its rows in the
database. Trees that you saved stay, because they are normal Cacti trees.

## Related pages

- [Plugin Management](Plugins.md)
- [Plugin repository](https://github.com/Cacti/plugin_quicktree) and its
  [README](https://github.com/Cacti/plugin_quicktree/blob/main/README.md)

[qt-img]: images/plugin-quicktree-page.png

---

Copyright (c) 2004-2026 The Cacti Group
