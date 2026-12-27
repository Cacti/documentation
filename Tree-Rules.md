# Automation Tree Rules

A tree rule places matching objects on an existing [graph tree](Trees.md).
Create the destination tree first. A rule can add header branches within
that tree.

![Tree rules and their destinations](images/automation-tree-rules.png)

1. Open **Console > Automation > Tree Rules**. Add a rule or duplicate
   one with a similar scope. Select the destination **Tree** and save.

![Target tree and rule settings](images/automation-tree-rules-edit1.png)

2. Define a condition that distinguishes the intended devices. For example,
   match the hostname prefix `siteb-` to group one site's devices. Check
   the hostnames stored in Cacti before choosing a pattern.

![Matching criteria for a tree rule](images/automation-tree-rules-edit2.png)

3. Check the **Matching Items** tab against existing devices.
   Verify that the rule excludes a device from another site.

![Preview of eligible objects](images/automation-tree-rules-edit4.png)

4. Specify the branch under which the matches should appear. Check the
   resulting hierarchy after automation runs.

![Header branch for matching devices](images/automation-tree-rules-edit3.png)

If the branch appears for an administrator but a viewer cannot see it,
check [tree publication and permissions](Trees.md) with the viewer's account.

## Video Walkthrough

[Watch the tree rule walkthrough](https://youtu.be/yxO-CgaeFNc).
Menu labels can differ between versions.

---

Copyright (c) 2004-2026 The Cacti Group
