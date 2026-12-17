# User Management

In addition to giving you the tools to create sophisticated **Graphs**, Cacti
enables you to manage **User** and **User Group** access to those **Graphs** as
well as various other areas of Cacti. Each **User** has a variety of settings
and permissions. Some of these settings can be controlled by the individual
**User** via editing their Profile, or controlled by the Cacti Administrator. A
**User's** Cacti permissions are only modifiable by authorized Cacti
Administrators.

![User Management](images/users-list.png)

Every Cacti installation has two users. The "admin" user is the main user. By
default it can see and change everything in Cacti. It is the user that you
first sign in with, and you should keep it unless you know otherwise. The
second user is the "guest" user, which controls which areas and graphs are
allowed for unauthenticated users.

The **Guest User** setting is `No User` by default, so unauthenticated
visitors cannot use Cacti. If you select the "guest" user there, any
unauthenticated visitor can open `graph_view.php` and view graphs, but not
change them. Change the realm permissions of the "guest" user to change what
visitors can do. See [Guest (Anonymous) Access](#guest-anonymous-access).

## Editing an existing User

To edit an existing user, open **Console > Configuration > Users**. Once at the
user management screen, click the username of
the user you wish to edit. You will see a screen that looks similar to the image
below.

![Editing a User](images/users-edit.png)

At minimum, you must specify a User Name and a Password for each user. Each user
field is described in more detail below. In addition to these fields, each user
can have their own realm permissions, graph permissions, and graph settings.
Each of these items is described in this section of the manual.

### User Management Options

- **_User Name_**

   This field contains the login name for the user. Use the account name
   expected by the selected login realm. The development
   editor permits up to 255 characters; external providers can impose their
   own identity requirements.

- **_Full Name_**

   (Optional) You can use this field as a more descriptive identifier for the
   user. It is currently only used for display on the user management page.

- **_Password_**

   Enter the password for the user twice, once in each text box. Keep in mind
   that passwords are case sensitive and the password will remain unchanged if
   the boxes are both left empty.

- **_Account Options_**

   The **General** tab also has **Email Address**, **Enabled**, and
   **Locked**. There are three account options for each user.

   - **_Must Change Password at Next Login_**

      Force a password change immediately after the user logs in.

   - **_Change Password_**

      Controls whether the user sees the **Change Password** entry. On by
      default.

   - **_Maintain Custom Graph and User Settings_**

      Allows user to maintain their own custom graph viewing settings. On by
      default.

- **_Graph Options_** -

   Enables certain defined graph viewing options.

   - _User Has Rights to Tree View_

   - _User Has Rights to List View_

   - _User Has Rights to Preview View_

- **_Login Options_**

   These options set what occurs after the user logs in.

   - **_Show the page that user pointed their browser to._**

      Will point the user to whatever page they were heading to before being
      interrupted by the login page.

   - **_Show the default console screen._**

      This option will always point the user to 'index.php' after a successful
      login.

   - **_Show the default graph screen._**

      This option will point the user to default graph view after login.

- **_Authentication Realm_**

   This setting allows you to specify a user for use with `Local`, `Web Basic`
   or `LDAP` Authentication. When the authentication method is **Login
   Providers**, the drop-down lists `Local` and the enabled LDAP and Active
   Directory providers by name.

   **Note:** Template users must be Local.

## User Interface Permissions

Realm permissions control which areas of Cacti a user can access. You can edit a
user's realm permissions by selecting User Management and choosing the user you
want to edit the permissions for. The Realm Permissions box will be displayed in
the lower part of the screen. Each "realm" is a grouping that represents common
tasks in Cacti, making it easier to fine tune each user's access.

If you want to create a user that can only view graphs, you should select the
View Graphs realm and leave everything else unchecked. See the Graph Permissions
section for more information about how to fine tune this even more on a
per-graph basis. Conversely, if the user needs to access the console, they will
need Console Access and any additional realms that you see fit.

![User Realm Management](images/users-permissions.png)

## Graph Permissions

For how realms, graph permissions, viewing rights, settings and Login Options
combine across a **User** and their **User Groups**, see
[Permission Model](Permission-Model.md).

**Graph Permissions** control which graphs a user is allowed to view. However,
in general, these permissions do not apply to editing graphs. You can edit a
**User's** **Graph Permissions** either by assigning that **User** to one or
more **User Groups**, or by modifying their **Graph Permissions** directly.

![User Realm Management](images/users-permissions-graph.png)

Cacti supports four Graph Permission models on the development branch. There is
the `Permissive` Graph
permission which states that if a user has access either to the Graph, the
Device or Graph Template, the user will have access to all the Graphs that match
that class. For example, in the `Permissive` model, if you have access to the
**Device**, you have access to all its **Graphs**. If you have access to a
**Graph Template**, you have access to every **Device Graph** that matches that
**Graph Template**.

The second Graph Permission model is `Restrictive`. In the `Restrictive` Graph
permission model, you must have access either to the **Graph** directly, or both
the **Device** and **Graph Template**. Using this permission model requires the
**Users** and **User Groups** have much more specific access if they want to
gain access to various device Graphs.

The development branch also offers `Device Based` and `Graph Template Based`
methods. These use the corresponding device or graph-template policy, while
retaining direct graph permissions. Check the selected method when diagnosing
access that differs from the device or template checkbox alone.

In addition to the `Permissive` and `Restrictive` models, which can be set from
**Console > Configuration > Settings > General**, a **User** or **User Group**
is either `Allowed` or `Denied` all **Graphs**, **Devices** and **Graph
Templates** through a setting called the **Default Policy** in each of the
Permission Tabs. The **Graph Permissions** tab includes an `Effective Policy`,
which combines all the **User** and **User Group** permissions of the **User**
to provide an effective permission. If the **Graph** is ultimately permitted for
the **User** to view, you will see for what reason from this Permission tab.

Note: even if a **User** is denied access to a **Device** or **Graph Template**,
but has access to at least one **Graph** from that **Device** or **Graph
Template**, they will see that **Device** or **Graph Template** name in areas of
Cacti that display it.

## Default Permission Policies

![Default Policies Example 1](images/users-permissions-graph-policy1.png)

![Default Policies Example 2](images/users-permissions-graph-policy2.png)

## Device Permissions

**Device Permissions** allow you to `Grant` or `Revoke` access to specific
**Devices**. If you wish to `Grant` or `Revoke` access to a **Device**, you can
select it, and then choose the specified action from the drop down, and press
the `Go` button to make that permission change. As mentioned above, revoking
**Device** access does not necessarily block a **User** from seeing that
**Device** from the User Interface.

![User Realm Management](images/users-permissions-device.png)

## Template Permissions

**Template Permissions** allow you to `Grant` or `Revoke` access to specific
**Graph Templates**. If you wish to `Grant` or `Revoke` access to a **Graph
Template**, you can select it, and then choose the specified action from the
drop down, and press the `Go` button to make that permission change. As
mentioned above, revoking **Graph Template** access does not necessarily block a
**User** from seeing that **Graph Template** from the User Interface.

![User Realm Management](images/users-permissions-templates.png)

## Tree Permissions

Cacti allows the Administrator to `Grant` and `Revoke` **Tree** permissions from
this tab. The Cacti **Tree** permissions are a single level security object.
However, when you browse a **Tree** to its various branches, a user will only
be allowed access to the Graphs and Devices that they have access to. Managing
permissions to **Trees** is identical to **Graphs**, **Devices** and **Graph
Templates** otherwise. Additionally, Cacti will hide branches from a
**User** when they have no access to any **Devices** or **Graphs** within it.

## User Specific Settings

Cacti optionally allows **Users** to control certain **User Settings** such as
their `Email Address` and `Full Name`. However, the Cacti Administrator also has
the ability to view a **User's** settings and modify them for the **User** from
the **User Settings** tab. This feature allows the Cacti Administrator to better
support their **Users**. However, you can disable a **User's** ability to modify
defaults from the `General` **User Management** tab. This is important for the
`guest` account for example.

![User Realm Management](images/users-settings1.png)

![User Realm Management](images/users-settings2.png)

![User Realm Management](images/users-settings3.png)

## Caching of Permissions

Cacti remembers a **User's** realms, Tree access and related permission results
for the rest of their session. When an administrator changes a **User**, or a
**User Group** they belong to, Cacti reloads that **User's** permissions on
their next page request. Permission and membership changes also revoke their
**Keep me signed in** tokens; saving only the **General** tab does so only when
it changes the password, requires a password change at next login, or
disables the account. See
[Permission Model](Permission-Model.md#when-permission-changes-take-effect).
After changing access, check the **Graph Perms** tab or sign in as the affected
account in a new session, and test both allowed and denied objects.

## Creating a New User

To create a new user, open **Console > Configuration > Users**. Once at the
user management screen, click the plus
(+) glyph.

![Adding a User](images/users-new.png)

At minimum, you must specify a `User Name`, `Password` and `Login Realm` for
each user. Each **User** field is self-documented either below the field, or in
the help bubble to the right of it. In addition to the fields on the `General`
tab, settings can be controlled from the various sub-tabs when editing a user.
Those sub tabs include:

### General

From this sub-tab, you can modify general **User** attributes including Full
Name, Email Address, Lockout status, Account Options, Graph Options, etc.

### Permissions

From this sub-tab, you control what areas of Cacti a **User** has access to.
Cacti has broken those access areas into various `Roles` to make the setting of
permissions easier to understand. Note that **Plugin** permissions are still
grouped by Plugin in the current version of Cacti. This will change over the
next few releases to be more in line with the various Cacti Roles.

![Permissions](images/users-permissions.png)

### Group Membership

From this sub-tab, you can assign or remove users from various **User Groups**.

### Graph Perms

From this sub-tab, you can view a user's `Effective` Graph permissions and also
`Grant` or `Revoke` access to **Graphs** for an individual **User**.

![Graph Permissions](images/users-permissions-graph.png)

### Device Perms

From this sub-tab, you can view and edit a user's **Device** permissions. Note
that removing a user's permission to a **Device** can be overridden if they have
access to either a **Graph** or, depending on the permission model you have
chosen, a **Device's** **Graph Template**.

![Graph Permissions](images/users-permissions-device.png)

### Template Perms

From this sub-tab, you can `Grant` or `Revoke` a **User's** access to various
Cacti **Graph Templates**.

![Graph Permissions](images/users-permissions-templates.png)

### Tree Perms

From this sub-tab, you can `Grant` or `Revoke` a **User's** access to the
various Cacti **Trees**.

### User Settings

From this sub-tab, you can modify a **User's** settings to assist the **User**
with their use of Cacti, or to set defaults for that **User**.

![User Settings](images/users-settings.png)

## Copying a user

![Copy a User Part 1](images/users-copy1.png)

To copy a **User** to a new one, go to **Console > Configuration > Users**. Once
at the **Users** interface, highlight the **User** you would like to copy from
and select `Copy` from the `Choose an action` drop down selection box, click
`Go` to continue. If you select multiple users, only the first selected **User**
will be used as the source **User**.

![Copy a User Part 2](images/users-copy2.png)

Specify the New Username, New Full Name and New Realm of the new user. Click
`Continue` to copy the selected template user to the designated new user. An
error will be returned if you attempt to copy over an existing user. If you
would like to copy over an existing user, use Batch Copy.

## Enable/Disable Users

![Enable/Disable Users Part 1](images/users-enable-disable1.png)

To enable or disable a set of or a single user, open **Console > Configuration
> Users**. Once at the **Users** interface,
highlight the **User** you would like to `Enable` or `Disable` and select either
`Enable` or `Disable` from the `Choose an action` drop down selection box, click
`Go` to continue.

![Enable/Disable Users Part 2](images/users-enable-disable2.png)

Confirm that you want to disable or enable the listed users. Click `Continue` to
perform the action. Disabling your own account is not permitted.

## Reset 2FA

When **Enable Localized 2FA** is on, the actions list also offers **Reset
2FA**. It clears the two-factor token and status of the selected users, so
that they can set up two-factor authentication again. See
[Local Authentication](Settings-Auth-Local.md#localized-2fa) and
[Two-Factor Authentication](User-Profile.md#two-factor-authentication).

## Batch Copy Users

Batch Copy is a helpful utility that helps Cacti Administrators maintain users.
It copies a template account's settings to selected users. For ongoing shared
permissions, use [User Groups](User-Group-Management.md).

![Batch Copy Users Part 1](images/users-batch-copy1.png)

To Batch Copy a set of or a single user, select the **Users** interface under
**Console > Configuration**. Once at the **Users** interface, highlight the
**Users** you would like to batch copy information to and select `Batch Copy`
from the `Choose an action` drop down selection box, click `Go` to continue.

![Batch Copy Users Part 2](images/users-batch-copy2.png)

Select the `Template User` and confirm that you want to `Batch Copy` the listed
**Users**. Click `Continue` to perform the action.

When you use `Batch Copy`, each selected **User** keeps the account data that
belongs to the person: the user name, password, realm, full name, email
address, **Must Change Password at Next Login**, and enabled state. The user
also keeps the lock state, failed sign-in counters, password history, last
sign-in and password change dates, two-factor data, and the reason that Cacti
disabled the account.

Cacti replaces everything else with the values of the selected `Template
User`. That includes the realm permissions, the graph, device, template, and
tree permissions, the policies, the settings, and the **User Group**
memberships. After a `Batch Copy`, the user is a member of the groups of the
template only.

## Delete Users

![Delete Users Part 1](images/users-delete1.png)

To delete users, select their rows under **Console > Configuration > Users**,
choose **Delete** from the actions menu, and click **Go**.

![Delete Users Part 2](images/users-delete2.png)

Confirm that you want to delete the listed users. Click `Continue` to perform
the action. Deleting your own account is not permitted.

## Guest (Anonymous) Access

Guest or anonymous access is off by default. The **Guest User** setting under
**Console > Configuration > Settings > Authentication** is `No User`.

> **Warning**: Anyone who can reach the web server can use the permissions of
> the "Guest" user without signing in. Give that user only the realms and graph
> permissions that you want visitors to have. Do not give it more than access
> to graphs.

To enable guest access:

1. Use the "guest" user that Cacti creates at installation, or create another
   user for the purpose. The default "guest" user has access to only graphs,
   and to all graphs on the system.
2. Check the realm and graph permissions of that user.
3. Open **Console > Configuration > Settings > Authentication** and select the
   user in **Guest User**. The user must be enabled.
4. Select **Save**.

Verify the setup in a private browser window: open `graph_view.php` without
signing in and confirm that only the graphs you intended appear.

---

Copyright (c) 2004-2026 The Cacti Group
