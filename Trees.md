# Cacti Trees

## Trees

A tree organizes graphs for readers. Adding a device to a tree makes its
permitted graphs available together. Add a single graph when the branch
should show only one measurement. Tree placement does not change polling.

Open **Console > Management > Trees**. Check **Published** and **Locked**
separately. Publication controls visibility, and the lock identifies an
editing session.

![Tree publication and lock status](images/trees.png)

## Creating a Tree

1. Select **Add** (+), enter a name, choose a sorting type and select
   **Create**.
2. On the saved tree, select **Edit Tree** to lock it. The **Publish**
   option appears here. Leave it off until the tree is ready. Select
   **Add Root Branch** for a heading. Right-click a branch to add a child.
3. Drag a site, device or graph from the available items into **Tree Items**.
   For example, drag **Core Linux** from **Available Devices**. Use the
   search fields to narrow the lists.
4. Save any changes to the tree settings and select **Finish Editing Tree**
   to release the lock. To publish from the tree list, select the tree,
   choose **Publish** and confirm.

![Tree editor with Core Linux in Tree Items](images/tree-options.png)

### Table 8-1. Tree Sorting Type Definitions

![Sorting options in the locked editor](images/tree-options-sorting.png)

| Sorting type | When to use it |
| --- | --- |
| Manual Ordering (No Sorting) | Put critical devices first by hand. |
| Alphabetic Ordering | Sort text labels alphabetically. |
| Natural Ordering | Keep numbered names in the order port1, port2, port10. |
| Numeric Ordering | Compare numeric labels by value, ignoring leading zeroes. |

## Verify the tree

Open **Graphs** in Tree View as a reader. Expand **Core systems** and select
**Core Linux**. A tree root can be empty even when devices below it have
graphs. If a graph appears in Preview but is missing here, check the tree
entry, filters and [permissions](Permission-Model.md).

![Disk space and load in the Core Linux branch](images/tree-view.png)

---

Copyright (c) 2004-2026 The Cacti Group
