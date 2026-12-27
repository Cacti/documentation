# User Domain Management

Use [multiple domains](Settings-Domains.md) when directory users need
different sign-in policies or initial permissions. For example, operations
staff and customer viewers can use different templates.

![Configured domains and the default selection](images/user-domains.png)

## Configure a domain

1. Open **Console > Configuration > User Domains**. Choose a name that
   users will recognize on the sign-in page.
2. Configure the [LDAP or Active Directory connection](Settings-Auth-LDAP.md)
   and select the template account for new users. Review the template's
   [group memberships](User-Group-Management.md) and graph permissions.

![Directory connection and template account](images/user-domains-edit1.png)

3. If the domain is restricted to a directory group, require membership
   and configure the group search. A domain name alone imposes no such
   restriction. Map the user's full name and email address if needed.

![Group membership checks and directory attributes](images/user-domains-edit2.png)

## Verify the boundary

Keep an administrator session available. Sign in through the intended
domain with a test member. Inspect the resulting [Cacti account](User-Management.md)
and its visible graphs. Try an account outside the permitted group and
confirm that it cannot use the restricted domain.

---

Copyright (c) 2004-2026 The Cacti Group
