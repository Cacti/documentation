# Check access and reporting

Compare what a reader can see with what the administrator configured. The
sample guest account illustrates permission screens. Use a dedicated test
account for access checks.

[Visual guide](Visual-Guide.md) · Cacti 1.2.32 maintenance · Emerald

- [Identify the account](#identify-the-account)
- [Set up a reader](#set-up-a-reader)
- [Separate features from objects](#separate-features-from-objects)
- [Check a graph exception](#check-a-graph-exception)
- [Review device permissions](#review-device-permissions)
- [Review template permissions](#review-template-permissions)
- [Diagnose a missing tree](#diagnose-a-missing-tree)
- [Define a group for a role](#define-a-group-for-a-role)
- [Check personal preferences](#check-personal-preferences)
- [Prepare a report](#prepare-a-report)

## Identify the account

Match the user name and realm before editing. Similar account names can come
from different login sources.

![User name and Authentication realm → Account record][map-users]

![User list and account state][screen-users]

[Read more about User Management][ref-users]

## Set up a reader

Choose the landing page and graph views the reader needs. Check the resulting
account before granting any administrative permissions.

![Create account → Choose allowed views → Test sign-in][map-new-user]

![New user controls][screen-new-user]

[Read more about User Management][ref-new-user]

## Separate features from objects

First check that the reader can open Graphs. Then check access to the
individual graphs the reader needs.

![Feature permissions → Which pages open, Object permissions → Which graphs
appear][map-realms]

![User feature permissions][screen-realms]

[Read more about Permission Model][ref-realms]

## Check a graph exception

Inspect the individual graph and the default policy together. Check group
membership and other permission scopes before changing the default.

![Default graph policy and Graph exceptions → Review effective
access][map-graph-perms]

![Graph Perms tab][screen-graph-perms]

[Read more about Permission Model][ref-graph-perms]

## Review device permissions

Use device permissions when a reader needs access to graphs for a particular
host. Test a second graph on that device and one on a device the reader should
not see.

![One device → Existing graphs and Future device graphs][map-device-perms]

![Device Perms tab][screen-device-perms]

[Read more about Permission Model][ref-device-perms]

## Review template permissions

A graph template can apply to many hosts. Check an unrelated device that uses
the same template before granting broad access.

![One graph template → Matching graph on host A and Matching graph on host
B][map-template-perms]

![Template Perms tab][screen-template-perms]

[Read more about Permission Model][ref-template-perms]

## Diagnose a missing tree

Check whether the tree is published and review Tree Perms before editing the
branch. If the branch opens but a graph is missing, look for that graph in
Preview.

![Can the user see the tree? No → Check tree access, Yes → Check graph
visibility][map-tree-perms]

![Tree Perms tab][screen-tree-perms]

[Read more about Permission Model][ref-tree-perms]

## Define a group for a role

Use a group for shared permissions. Check how individual permissions affect
what a member can see.

![Reader account A and Reader account B → Shared group policy][map-group]

![New user group][screen-group]

[Read more about User Group Management][ref-group]

## Check personal preferences

If two accounts show different layouts, compare their themes and default graph
views before changing the installation defaults.

![Global default → Starting choice, User preference → Personal
display][map-profile]

![User profile and general preferences][screen-profile]

[Read more about User Profile][ref-profile]

## Prepare a report

Keep the report disabled while choosing its contents. Check the time window,
owner and recipients before scheduling delivery.

![Define report → Add graph items → Preview the report][map-report]

![New report settings][screen-report]

[Read more about Reports Administration][ref-report]

[Next guide · Check system settings](Visual-Settings.md)

[map-users]: images/guide/users.svg
[screen-users]: images/guide/users.png
[ref-users]: User-Management.md
[map-new-user]: images/guide/new-user.svg
[screen-new-user]: images/guide/new-user.png
[ref-new-user]: User-Management.md
[map-realms]: images/guide/realms.svg
[screen-realms]: images/guide/realms.png
[ref-realms]: Permission-Model.md
[map-graph-perms]: images/guide/graph-perms.svg
[screen-graph-perms]: images/guide/graph-perms.png
[ref-graph-perms]: Permission-Model.md
[map-device-perms]: images/guide/device-perms.svg
[screen-device-perms]: images/guide/device-perms.png
[ref-device-perms]: Permission-Model.md
[map-template-perms]: images/guide/template-perms.svg
[screen-template-perms]: images/guide/template-perms.png
[ref-template-perms]: Permission-Model.md
[map-tree-perms]: images/guide/tree-perms.svg
[screen-tree-perms]: images/guide/tree-perms.png
[ref-tree-perms]: Permission-Model.md
[map-group]: images/guide/group.svg
[screen-group]: images/guide/group.png
[ref-group]: User-Group-Management.md
[map-profile]: images/guide/profile.svg
[screen-profile]: images/guide/profile.png
[ref-profile]: User-Profile.md
[map-report]: images/guide/report.svg
[screen-report]: images/guide/report.png
[ref-report]: Reports-Admin.md

---

Copyright (c) 2004-2026 The Cacti Group
