# User Group Management

Use User Groups to give several users the same permissions. A User Group
carries the same kinds of settings as a user: **Graph** permissions, Roles and
Realms, default pages, and settings. On the development branch,
[Login Providers](Login-Providers.md) can also add users to a group when they
sign in. See [Automatic group assignment](#automatic-group-assignment).

User Group permissions add to the permissions of each member. If a user lacks
a permission but a group of the user has it, the user gains the permission. A
group cannot take away access that a member already has. A disabled User
Group grants nothing.

Viewing rights, custom User Settings, and Login Options work differently. A
group can defer to the setting of the member or override it, and for viewing
rights **Restrict Access** wins over **Grant Access**. See
[Permission Model](Permission-Model.md) for the full rules, including how the
four Graph Permission Methods evaluate group policies.

## The User Group list

The list shows every group, the number of users in it, and whether it is
enabled. Select one or more groups, then choose an action in the drop-down:

- **Delete** removes the groups.
- **Copy** copies the groups. Cacti asks for a **Group Prefix**, which is
  `New Group` by default, and uses it to name the copies.
- **Enable** turns the groups on.
- **Disable** turns the groups off. A disabled group grants nothing.

![User Groups](images/user-groups.png)

## Edit a User Group

The Edit page has these tabs:

- **General** - General settings about the User Group
- **Members** - A list of User Group members
- **Permissions** - Roles and Realms that provide group member access to Cacti
  components
- **Graph Perms** - Effective Graph Permissions, rolling up Device and Template
  permissions
- **Device Perms** - User Group Device Permissions
- **Template Perms** - Graph Template Permissions
- **Tree Perms** - Tree Permissions
- **User Settings** - Settings for the User of the Group if they cannot manage
  settings on their own

The **Graph Permission Method** hides one tab. **Template Perms** is hidden
under **Device Based**, and **Device Perms** is hidden under **Graph Template
Based**.

### General

![User Groups General](images/user-groups-edit-general.png)

- **Group Name** and **Group Description** - The name and a longer
  description of the group.
- **Enabled** - A disabled group grants nothing.
- **Allow Users of this Group to keep custom User Settings** - On by default.
  See [User Settings](Permission-Model.md#user-settings).
- **Tree Rights**, **Graph List Rights**, and **Graph Preview Rights** - Each
  has the choices **Defer to the Users Setting** (the default),
  **Grant Access**, and **Restrict Access**. They control the three **Graph**
  viewing modes. See [Viewing rights](Permission-Model.md#viewing-rights).
- **Login Options** - The page that members see after they sign in: **Defer
  to the Users Setting**, **Show the Page that the User pointed their browser
  to** (the default), **Show the Console**, or **Show the default Graph
  Screen**. A new group does not defer, so it overrides the choice of each of
  its members until you change it. See
  [Login Options](Permission-Model.md#login-options).

### Automatic group assignment

<a id="automatic-group-assignment"></a>

When Login Providers exist, the General tab has an **Auto Assignment** section
with one field for each provider that can resolve group membership. Enter the
name of the identity provider group, or the directory group, whose members
Cacti adds to this User Group when they sign in. A blank field means that the
provider does not assign this group. Cacti stores the values by provider ID.

### Members

![User Groups Members](images/user-groups-edit-members.png)

The Members tab lists every user and whether the user belongs to the group.
You can add or remove many users at once.

### Permissions

![User Groups Realm Permissions](images/user-groups-edit-permissions.png)

This tab shows Cacti's Roles and the Realms in each Role. Plugins can add
Roles, so you can find more Roles after you install plugins.

### Graph Perms

![User Groups Graph Permissions](images/user-groups-edit-graph-permissions.png)

This tab shows every **Graph** and whether the group alone can view it. Which
objects grant access depends on the **Graph Permission Method** in
**Console > Configuration > Settings > General**. See
[Graph permissions](Permission-Model.md#graph-permissions). The Device,
Template, Tree, and User Settings tabs work as they do for a user. See
[User Management](User-Management.md).

---
Copyright (c) 2004-2026 The Cacti Group
