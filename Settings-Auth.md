# Authentication

## Overview

Choose **Console > Configuration > Settings > Authentication** to specify
who verifies a user's identity. Cacti still checks [permissions](Permission-Model.md)
after sign-in. Test changes with a second browser session while retaining
a working administrator session and a recovery plan.

| Method | Who checks the credentials? |
| --- | --- |
| [Built-in](Settings-Auth-Local.md) | Cacti verifies a local password hash. After a successful sign-in it can update the hash if needed. |
| [Web Basic](Settings-Auth-Basic.md) | The web server authenticates the request and passes the identity to Cacti. |
| [LDAP/AD](Settings-Auth-LDAP.md) | Cacti checks credentials against a directory. |
| [Multiple LDAP/AD Domains](Settings-Domains.md) | Each domain has its own directory settings and user template. |

The LDAP options require PHP's LDAP extension on the web server.

![Authentication method and special accounts](images/settings-auth-common.png)

## Check account defaults

- **Support Authentication Cookies** lets users choose **Keep me signed in**.
  Review the policy for shared computers before enabling it.
- **Primary Admin** designates the administrative account. To receive issue
  notifications, set its email address, configure outgoing mail and enable
  **Notify Primary Admin of Issues**. [Test the delivery path](Admin-Notifications.md).
- **Guest User** grants anonymous access with that account's permissions.
  Select **No User** if viewers must sign in.
- **User Template** supplies initial settings for new accounts created at
  sign-in. Grant only the access those users need.

Test an administrator and an ordinary user separately. Check a graph each
user should see and one the ordinary user should be denied. Repeat the test
without signing in if guest access is enabled.

---

Copyright (c) 2004-2026 The Cacti Group
