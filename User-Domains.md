# User Domains (Cacti 1.2)

Use User Domains in **Cacti 1.2** when users of different directories, or of
different groups in one directory, must sign in with different permissions.
This page covers the 1.2 interface. The unreleased Cacti 1.3 development
branch has no User Domains screen. Its
[Login Providers](Login-Providers.md) replace them.

When you upgrade to 1.3, Cacti converts each User Domain into a Login
Provider and keeps its ID. The realm of existing accounts, which is 1000 plus
the domain ID, stays valid, so users keep their accounts. Review and test
each converted provider after the upgrade.

You need at least one LDAP or Active Directory server and a local Cacti
account to use as a template. Read the [LDAP guide](Settings-Auth-LDAP.md)
for the meaning of the connection fields.

## How domains work

You can define one or many LDAP and Active Directory entries. Each one is a
domain. A domain sets how Cacti connects to a directory and which local
account Cacti copies when a user signs in for the first time. The new account
inherits the permissions and the user groups of that template account.

A common use is three levels of users, each controlled by a directory group:

- Administrators
- Managers
- Client Team

Create one domain for each level. Give each domain its own template account
and set **Require Group Membership** with the directory group of that level.
A user who is not a member of that group cannot sign in through that domain.
Without **Require Group Membership** and a group, any user whom the directory
authenticates can sign in through any domain.

## Turn on domains

1. Create at least one domain, as described below.
2. Open **Console > Configuration > Settings > Authentication**.
3. Set **Authentication Method** to **Multiple LDAP/AD Domains**.
4. Select **Save**.

The sign-in page then shows a drop-down with the domains. Local accounts
still work: users select **Local** in the drop-down. The settings for local
accounts stay on the Authentication tab. See
[Local Authentication](Settings-Auth-Local.md).

![Multiple LDAP/AD Domains](images/settings-domains.png)

> **Warning**: Keep a working local administrator account and an open
> session while you test. A wrong setting can stop every directory user from
> signing in.

## The domain list

![User Domains](images/user-domains.png)

Open **Console > Configuration > User Domains**. The list shows each domain,
which domain is the default, and its status. Select a domain, then choose
one of these actions:

- **Delete** removes the domain.
- **Disable** stops users from signing in through the domain.
- **Enable** turns a disabled domain back on.
- **Default** makes the domain the one that the sign-in page preselects. If
  no enabled domain is the default, the page preselects **Local**.

## Add a domain

![User Domains Edit](images/user-domains-edit1.png)

1. Open **Console > Configuration > User Domains** and select **Add**.
2. Enter a **Name**. It appears in the drop-down on the sign-in page. The
   maximum is 20 characters.
3. Select the **Domains Type**: **LDAP** or **Active Directory**.
4. Select a **User Template**. It holds the base permissions of new accounts.
5. Select **Enabled** when the domain is ready for users.
6. Fill in the LDAP fields: **Server(s)**, **Port Standard**, **Port SSL**,
   **Protocol Version**, **Encryption**, **Referrals**, **Mode**, and
   **Distinguished Name (DN)**.
7. To limit who can sign in, select **Require Group Membership** and set
   **Group Distinguished Name (DN)**, **Group Member Attribute**, and
   **Group Member Type**.
8. For **Specific Searching**, set **Search Base**, **Search Filter**,
   **Search Distinguished Name (DN)**, and **Search Password**.
9. Optionally set **Full Name** and **eMail** to the directory attributes
   that fill those fields when Cacti creates the account.
10. Select **Save**.

![User Domains Edit](images/user-domains-edit2.png)

Select **Require Group Membership** only when the group settings are
complete. If you turn it on without them, every sign-in through the domain
fails.

The domain form has no field for **TLS Certificate Requirements**. Cacti 1.2
reads that value from the global LDAP setting of the same name. Use **LDAPS**
or **LDAP + TLS** and keep certificate verification on. See
[Certificate verification](Settings-Auth-LDAP.md#certificate-verification).

## Verify

1. Open a new private browser window and go to the Cacti sign-in page.
2. Select the domain in the drop-down and sign in with a directory account
   that is a member of the group.
3. Confirm that the account has the permissions of the template.
4. Sign in with a directory account that is not in the group and confirm
   that Cacti refuses it.

## Next steps

- [LDAP Authentication](Settings-Auth-LDAP.md)
- [Authentication](Settings-Auth.md)
- [User Management](User-Management.md)

---
Copyright (c) 2004-2026 The Cacti Group
