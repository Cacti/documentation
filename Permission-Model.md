# Permission Model

Cacti decides what a signed-in account may do in layers. Each layer answers a
different question, and each is built from the account's own settings plus the
settings of every enabled **User Group** the account belongs to.

| Layer | Question it answers | Where it is set |
| --- | --- | --- |
| Authentication | Who is this person? | Settings > Authentication |
| Realms and Roles | Which pages and functions may they use? | Permissions tab |
| Graph permissions | Which Graphs may they see? | Graph, Device and Template Perms tabs |
| Tree permissions | Which Trees may they browse? | Tree Perms tab |
| Viewing rights | May they use the Tree, List and Preview views? | General tab |
| User Settings | Which display preferences apply to them? | User Settings tab and User Profile |
| Login Options | Which page do they see after signing in? | General tab |

Use this page to find out why an account sees more or less than expected, and
to plan permissions before you create accounts. It describes how each layer
works and how **User** and **User Group** values combine on the Cacti 1.3
development branch. For the screens themselves, see
[User Management](User-Management.md) and
[User Group Management](User-Group-Management.md).

## Users and User Groups

Every account is a **User**. A **User Group** carries the same kinds of
permissions as a **User**, and a **User** may belong to any number of **User
Groups**.

Permissions are additive. A **User Group** can give a member access that the
member does not have on their own account, but it cannot take away access the
member already has. When several groups apply, access granted by any one of
them is enough.

A **User Group** that is disabled grants nothing. Its realms, graph, device,
template and tree permissions, viewing rights and settings are all ignored
until it is enabled again. Membership is kept, so enabling the group restores
its effect.

Some settings work differently. For viewing rights, custom User Settings and
Login Options, a **User Group** can either defer to the **User's** own value or
override it. Those rules are described in [Viewing rights](#viewing-rights),
[User Settings](#user-settings) and [Login Options](#login-options).

## Authentication

Authentication establishes who the person is. Permissions are always taken from
the matching Cacti **User** account and its **User Groups**, never from the
authentication source itself.

Cacti supports its own **Builtin** accounts, **Web Basic** authentication by
the web server (see [Basic Authentication](Settings-Auth-Basic.md)), and
[Login Providers](Login-Providers.md) such as LDAP, Active
Directory, SAML2 and OpenID Connect. A Login Provider can also add a **User**
to **User Groups** automatically, based on their directory groups. Those
memberships then grant permissions exactly as if an administrator had added
them.

Accounts that sign in through an external source can be created automatically
on first sign-in by copying a template account. See [Special
accounts](#special-accounts).

To sign in at all, an account must be enabled and not locked. It must also hold
at least one realm, either directly or through an enabled **User Group**, with
one exception: when a **Guest User** is configured, an account without realms
may sign in if its own **Tree**, **Graph List** or **Graph Preview** right is
checked. This sign-in check is separate from the page check described below,
which still needs the realm of each page.

## Realms and Roles

A realm is a single permission to use an area of Cacti, such as **View
Graphs**, **Console Access** or **Graph Templates**. Each Cacti page belongs to
one realm. When a page is requested, Cacti checks whether the **User** holds
that realm directly, or through any enabled **User Group** they belong to. If
neither applies, Cacti shows the **Permission Denied** page.

A few pages, such as **About**, **Help** and **Logout**, need no realm and are
available to every signed-in account. A page that Cacti does not map to any
realm is denied.

Realms are granted on the **Permissions** tab of a **User** or **User Group**.
That tab groups the realms into Roles so that related permissions are easier to
find. A Role is only a heading on that tab and is not stored or granted as a
unit. Granting every realm under a Role gives the same access as that Role
describes, and each realm can still be granted or removed on its own.

### Built-in Roles

| Role | Realms (ID) |
| --- | --- |
| Normal User | View Graphs (7), Log Viewing (19), Update Profile (20), Reports Creation (22), External Links (24), Realtime Graphs (25), Show Graph Action Icons (27), Show User Help Links (28) |
| Template Editor | Console Access (8), Data Input Methods (2), Data Source Profiles (9), Graph Templates (10), Data Templates (11), Device Templates (12), Data Queries (13), Presets (14), Export Templates (16), Import Templates (17), Package Management (29) |
| General Administration | Console Access (8), Sites/Devices/Data (3), Trees (4), Graphs (5), Automation (23), Spike Handling (1043) |
| System Administration | Console Access (8), Settings/Utilities (15), Installation/Upgrades (26), Users/Groups (1), Log Administration (18), Reports Administration (21), Plugin Administration (101) |

**Console Access** (8) is the realm of the Console home page. It appears under
several Roles because the people who use those Roles work in the Console. Cacti
does not require it in addition to the realm of each Console page: an account
that holds **Users/Groups**, for example, can open User Management directly
without **Console Access**. A **User** who only needs to look at Graphs should
therefore have **View Graphs** and none of the administrative realms, rather
than merely lacking **Console Access**. Some realms enable features rather than
pages. For example, **Show Graph Action Icons** shows the extra icons beside
each Graph, and **Realtime Graphs** allows the realtime view.

**Users/Groups** (1) lets an account edit every **User** and **User Group**,
including its own permissions. Grant it only to administrators.

### Plugin, External Link and Legacy realms

The **Permissions** tab also shows realms that do not belong to a built-in
Role:

- **Plugin Permissions** - Each installed plugin registers its own realms. A
  plugin can also add a realm to one of the built-in Roles, in which case it is
  shown under that Role instead. When a plugin is disabled, its pages are
  denied even to accounts that hold its realms.
- **External Link Permissions** - Each external link has its own realm, so
  links can be shown to some accounts and hidden from others.
- **Legacy Permissions** - Realms that belong to no Role, plugin or external
  link, usually left behind by older plugins, are listed here so they can be
  reviewed and removed.

## Graph permissions

Realms decide which pages an account can open. Graph permissions decide which
**Graphs** appear on those pages. In general they control viewing, not editing.
For example, the console **Graphs** page, which needs the **Graphs** realm,
lists every Graph regardless of graph permissions.

### Default Policy and exceptions

A **User** and each **User Group** have a **Default Policy** of `Allow` or
`Deny` for each of four object types: **Graphs**, **Devices**, **Graph
Templates** and **Trees**. The policy is set at the top of the matching tab:
**Graph Perms**, **Device Perms**, **Template Perms** or **Tree Perms**.

Each tab shows every object, not only the exceptions. An exception is an object
that an administrator has saved with **Revoke Access** under `Allow`, or with
**Grant Access** under `Deny`; the opposite action removes it. Only exceptions
change the result, and any other object on the tab follows the Default Policy:

| Default Policy | Not an exception | Exception |
| --- | --- | --- |
| `Allow` | Granted | Denied |
| `Deny` | Denied | Granted |

For example, a Device policy of `Deny` with two Device exceptions grants those
two Devices and no others. A Device policy of `Allow` with two Device
exceptions grants every Device except those two.

### Graph Permission Method

The **Graph Permission Method** under **Console > Configuration > Settings >
General** decides how the Graph, Device and Graph Template results combine into
access to a **Graph**. It applies to every account on the system.

| Method | A Graph is visible when the policy grants |
| --- | --- |
| Permissive | the Graph, **or** its Device, **or** its Graph Template |
| Restrictive | the Graph, **or** both its Device **and** its Graph Template |
| Device Based | the Graph, **or** its Device |
| Graph Template Based | the Graph, **or** its Graph Template |

A direct grant on the **Graph** always applies, whichever method is chosen.

- **Permissive** is the default. Access to a Device shows all of its Graphs,
  and access to a Graph Template shows that template's Graphs on every Device.
  Because one grant opens a whole class of Graphs, a `Default Policy` of
  `Allow` on any one object type shows almost every Graph. To limit access
  under this method, set all three policies to `Deny` and add exceptions for
  what should be granted.
- **Restrictive** needs either the Graph itself, or both its Device and its
  Graph Template. Use it to show, for example, only the traffic Graphs of only
  the routers a team owns.
- **Device Based** ignores Graph Template permissions. Access to a Device shows
  all of its Graphs. The **Template Perms** tab is hidden.
- **Graph Template Based** ignores Device permissions. Access to a Graph
  Template shows its Graphs on every Device. The **Device Perms** tab is
  hidden.

The two simplified methods each check one object type. They need fewer
exceptions and less work per query, which makes them the better choice for very
large installations.

### How User and User Group policies combine

Cacti evaluates the **User's** own policies and the policies of each enabled
**User Group** separately, using the method above. A **Graph** is visible when
any one of them grants it.

Each policy is evaluated on its own. Under **Restrictive**, the Device and the
Graph Template must both be granted by the same **User** or the same **User
Group**. A Device granted by one group and a Graph Template granted by another
do not combine.

The following example uses the **Restrictive** method. Every policy is `Deny`,
so only exceptions are granted.

| Policy holder | Devices granted | Graph Templates granted |
| --- | --- | --- |
| User | Router1 | Interface Traffic |
| Group NOC | Router2 | (none) |
| Group Capacity | (none) | CPU Usage |

- **Router1 Interface Traffic** is visible because the **User** grants both the
  Device and the Graph Template.
- **Router1 CPU Usage** is not visible. The **User** grants the Device but not
  the Graph Template, and **Capacity** grants the Graph Template but not the
  Device.
- **Router2 Interface Traffic** is not visible. **NOC** grants only the Device.

Under **Permissive**, all three of those Graphs would be visible, along with
every Graph on Router1 and Router2 and every Interface Traffic and CPU Usage
Graph on any Device.

### A Graph policy of Allow

The Graph check is part of every method, so a Graph policy of `Allow` grants
every Graph that is not an exception, whatever the Device and Graph Template
policies say. Device and Graph Template permissions never take access away.
They only decide the Graphs that the Graph check does not grant: the exceptions
under a Graph policy of `Allow`, and every other Graph under `Deny`. For
example, under **Device Based**, a Graph that is an exception to a Graph policy
of `Allow` is still visible when its Device is granted.

When a **User's** own Graph policy, or the Graph policy of an enabled **User
Group** they belong to, is `Allow` with no Graph exceptions, Cacti treats the
account as having full Graph access and skips the permission checks
altogether. This keeps Graph pages fast for accounts that may see everything.

New **Users** and new **User Groups** start with every Default Policy set to
`Allow`, so a new **User Group** grants every Graph under every method. Before
adding members, set to `Deny` the group's Graph policy and the other policies
the selected method uses: Device and Graph Template for **Permissive** and
**Restrictive**, Device for **Device Based**, and Graph Template for **Graph
Template Based**. Then add exceptions for what the group should grant.

Background processes such as the poller, and the command line tools, act on
behalf of the system and are not limited by graph permissions. Scheduled
reports are the exception: a report includes only the Graphs, Devices and Trees
that its owner may see.

### Effective permissions

The **Graph Perms** tab of a **User** shows every Graph with its effective
result, `Access Granted` or `Access Restricted`. Hover over the result to see
which **User** or **User Group** policy granted or restricted it. Use this view
to check a change before telling the **User** about it. The **User Group** tab
shows the same view for that group's policy alone.

Graph permissions also decide which **Devices** and **Graph Templates** an
account sees in Graph view lists and filters. An account sees a Device or Graph
Template name wherever it can see at least one Graph that uses it, even if the
Device or Graph Template itself is not granted.

Device lists take a similar shortcut. Under **Permissive** and **Device
Based**, an account whose own Device policy, or that of an enabled **User
Group**, is `Allow` with no Device exceptions sees every Device. Under
**Restrictive** and **Graph Template Based**, Device access alone does not
grant a Device's Graphs, so the account sees every Device only when it, or one
enabled **User Group**, has the Graph, Tree, Device and Graph Template policies
all set to `Allow` with no exceptions. Otherwise it sees only the Devices that
have a Graph it may view.

## Tree permissions

Tree permissions decide which **Trees** an account can browse. They use the
same `Allow` or `Deny` Default Policy with exceptions, on the **Tree Perms**
tab. A Tree is available when the **User's** own Tree policy or the Tree policy
of any enabled **User Group** grants it. Disabled Trees are never shown.

Opening a Tree by a direct link follows the same rules. If neither the
**User's** own Tree policy nor the policy of any enabled **User Group**
grants the Tree, Cacti shows the **Permission Denied** page. Cacti judges the
policy of each **User Group** against the Tree exceptions of that same group.
The graph permissions still decide which Graphs and Devices any Tree shows.

> **Warning**: Cacti 1.2.31 and earlier do not judge group policies this way.
> The fix is in pull requests
> [#9788](https://github.com/Cacti/cacti/pull/9788) for develop and
> [#9743](https://github.com/Cacti/cacti/pull/9743) for the next 1.2
> release. On releases without it, a Tree
> that a group exception hides from the list can still be opened by a direct
> link, and a group exception for another kind of object with the same ID can
> also allow it. On those releases, do not rely on Tree permissions to keep a
> Tree private.

A Tree is a container, not a permission on its contents. While browsing a Tree,
an account sees only the Graphs and Devices its graph permissions allow, and
branches with nothing visible in them are hidden.

## Viewing rights

The **Tree**, **Graph List** and **Graph Preview** views can each be allowed or
blocked. On a **User**, each view is a checkbox. On a **User Group**, each view
has three choices:

- **Defer to the Users Setting** - the group does not affect this view.
- **Grant Access** - members may use this view.
- **Restrict Access** - members may not use this view.

Cacti decides each view in this order:

1. If any enabled **User Group** of the **User** is set to **Restrict Access**,
   the view is blocked.
2. Otherwise, if any enabled **User Group** is set to **Grant Access**, the
   view is allowed.
3. Otherwise, every group defers, and the **User's** own checkbox decides.

**Restrict Access** therefore overrides the **User** and every other group, and
**Grant Access** overrides an unchecked **User** checkbox. A group set to
**Defer to the Users Setting** leaves the decision to the **User** account.

## User Settings

User Settings are display preferences such as the default Tree, Graphs per
page, time span, theme and language. They do not grant access to anything.

### Who may keep custom settings

On a **User**, the **Maintain Custom Graph and User Settings** option controls
whether that **User** may change their own User Settings from **User Profile**.
On a **User Group**, the matching option is **Allow Users of this Group to keep
custom User Settings**.

A **User** may keep custom settings when the option is checked on their own
account or on any enabled **User Group** they belong to. This option can only
grant. A group with the option unchecked defers to the **User** and the other
groups. To stop a **User** from keeping custom settings, clear the option on
the **User** and on every group they belong to.

A new **User Group** starts with this option checked, so the **User Settings**
tab of a new group applies to nobody until the option is cleared on the group.

### Which values apply

- When the **User** may keep custom settings, the values they save in **User
  Profile** apply to them. Anything they have not set uses the system default.
- When the **User** may not keep custom settings, the User Settings section of
  **User Profile** is hidden, and the values an administrator sets on the
  **User Settings** tab of their **User Group** apply instead. Values not set
  on the group come from the **User Settings** tab of the **User** account, and
  then from the system defaults.

Use the first approach to let people tailor their own view. Use the second to
give everyone in a group the same view, for example a shared wall display or a
team that should always land on the same Tree.

Saving the **User Settings** tab of a **User Group** stores a value for every
setting on the tab, not only the ones that were changed. When a member belongs
to more than one enabled group whose **User Settings** tab has been saved, the
group with the lowest id therefore supplies every value. Give such members only
one group with saved **User Settings**. A group value must pass the same checks
as a value the **User** saves. If the lowest-id group's value for a setting is
no longer valid, the next enabled group's value applies, and then the value on
the **User** account.

Releases before pull requests
[#9416](https://github.com/Cacti/cacti/pull/9416) (1.2.x) and
[#9417](https://github.com/Cacti/cacti/pull/9417) (develop) save the values on
the **User Settings** tab of a **User Group** but do not apply them. On those
releases, members who may not keep custom settings use the values on the
**User Settings** tab of their own account, and then the system defaults.

An administrator can always edit a **User's** values on the **User Settings**
tab of that **User**, whatever the custom-settings option says.

## Login Options

Login Options decide which page an account sees after signing in:

| Choice | Value | Result |
| --- | --- | --- |
| Show the Page that the User pointed their browser to | 1 | The page that was requested before sign-in, if the account may open it |
| Show the Console | 2 | The Console, or the Graph screen if the account lacks **Console Access** |
| Show the default Graph Screen | 3 | The Graph screen |
| Defer to the Users Setting | 4 | Groups only. The group does not affect the choice |

A **User Group** set to any choice other than **Defer to the Users Setting**
overrides the **User's** own choice. When several enabled groups set a choice,
the one with the highest value wins, so **Show the default Graph Screen** takes
priority over **Show the Console**, which takes priority over the requested
page. When every group defers, the **User's** own choice applies. The same
rule applies when the account signs in with two-factor authentication.

A new **User Group** starts with **Show the Page that the User pointed their
browser to** selected, not **Defer to the Users Setting**. Until the group is
set to defer, it overrides the Login Option of each of its members.

Releases before pull requests
[#9413](https://github.com/Cacti/cacti/pull/9413) (1.2.x),
[#9414](https://github.com/Cacti/cacti/pull/9414) (1.2.31) and
[#9415](https://github.com/Cacti/cacti/pull/9415) (develop) also count the
Login Options of **disabled** User Groups. On those releases, set a group to
**Defer to the Users Setting** before you disable it if its choice should no
longer apply.

## Special accounts

The **Special Users** section of **Console > Configuration > Settings >
Authentication** names three accounts with particular roles:

- **Primary Admin** - receives Cacti's system notification emails. It is an
  ordinary account for permission purposes and has exactly the realms it is
  granted.
- **Guest User** - the account used for people who have not signed in. Pages
  that allow the guest account give unauthenticated visitors that account's
  realms, graph and tree permissions and settings. Those pages are the Graph
  viewing pages, including realtime, image and export, the log viewers, User
  Profile, Help, External Links and Reports. The guest account's realms still
  decide which of them a visitor may open, so grant it only the realms it
  needs, usually **View Graphs**. The guest account must be enabled; Cacti
  does not use a disabled account for visitors who have not signed in. Leave it
  set to `No User` to require everyone to sign in.
- **User Template** - the account copied to create a new **User** the first
  time someone signs in through an external authentication source. Each [Login
  Provider](Login-Providers.md) can name its own template account. The copy
  receives the template's realms, graph, device, template and tree permissions,
  User Settings and **User Group** memberships. A **User** created this way
  keeps those permissions; later changes to the template do not reach existing
  **Users**. An account selected as the **User Template** cannot sign in
  itself.

Giving a template account **User Group** memberships rather than direct
permissions is usually easier to maintain. Every **User** created from it then
follows later changes to those groups.

## When permission changes take effect

Cacti remembers an account's realms, Tree access and whether it has full Graph
access for the rest of its session. When an administrator changes a **User**,
or a **User Group** that the **User** belongs to, Cacti marks that **User's**
permissions as changed, and on the **User's** next page request it reloads
their permissions and refreshes the page.

Changes to a **User's** realms, policies, exceptions or **User Group**
memberships, and changes to a **User Group** they belong to, also revoke their
**Keep me signed in** tokens, so they must sign in again once the current
session ends. Saving the **General** tab of a **User** revokes those tokens
only when it changes the password, requires a password change at next login, or
disables the account.

After any change, check the result on the **Graph Perms** tab, or sign in as
the affected account in a new browser session. Test both an object that should
be granted and one that should be denied.

## Troubleshooting checklist

When an account sees more or less than expected, check in this order:

1. Is the account enabled and unlocked, and does it hold a realm directly or
   through an enabled group?
2. Does it hold the realm for the page it is opening?
3. Is each **User Group** that should apply enabled, and is the **User** still
   a member?
4. Which **Graph Permission Method** is selected?
5. What is each Default Policy, on the **User** and on every group, and which
   objects are listed as exceptions?
6. Is the Graph policy of the **User** or of any group `Allow`? If so, every
   Graph that is not an exception to that policy is visible, whatever the
   Device and Graph Template policies say.
7. Under **Restrictive**, do the Device and Graph Template grants come from the
   same **User** or **User Group**?
8. For views and settings, is any group set to **Restrict Access** or
   overriding the **User's** choice?

---

Copyright (c) 2004-2026 The Cacti Group
