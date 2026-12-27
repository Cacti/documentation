# User Group Management

Use **Console > Configuration > User Groups** to give several users the
same access. For example, a regional operations team may need to view a
site's graphs without administering its devices.

![Groups, member counts and enabled state](images/user-groups.png)

## Configure the group

1. Add a group or open an existing one. On **General**, check its enabled
   state, graph views and login destination. Review whether the group
   overrides personal settings or defers to the member.

![Group defaults and viewing options](images/user-groups-edit-general.png)

2. On **Members**, add a representative test account. Check its other
   memberships before using it to verify the group's effect.

![Accounts assigned to a group](images/user-groups-edit-members.png)

3. On **Permissions**, grant the realms needed for the task. A disabled
   group grants no access. Removing a group grant can leave access in
   place through the account or another group.

![Roles and realms for group members](images/user-groups-edit-permissions.png)

4. Review **Graph Perms**, **Device Perms**, **Template Perms** and
   **Tree Perms** together. The configured graph permission method
   determines how object rules combine. See the [permission model](Permission-Model.md).

![Graph policies for group members](images/user-groups-edit-graph-permissions.png)

## Verify effective access

Sign in as the test user in a new session. Check a permitted graph,
an excluded graph and the expected tree. If the user can see too much,
inspect [individual permissions](User-Management.md) and all enabled
groups before adding more members.

---

Copyright (c) 2004-2026 The Cacti Group
