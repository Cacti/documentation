# Basic Authentication

## Overview

The web server verifies the user's identity before Cacti receives the
request. Configure authentication on every route that reaches Cacti.
Use a test installation to check the handoff before changing production.

1. Confirm in a new browser session that the web server challenges a
   signed-out visitor before Cacti displays its sign-in page.
2. Create a Cacti administrator account matching the identity that the web
   server supplies. Check any [account mapping](#basic-auth-mapfile).
3. Keep a recovery session available, enable **Web Basic Authentication**
   and sign in from a separate browser. Verify access with both an
   administrator and an ordinary account before ending the recovery session.

## Special Users

![Basic Auth Settings](images/settings-auth-basic.png)

- **Primary Admin** designates the administrative account. For issue
  email, set its address, configure mail delivery and enable
  [Notify Primary Admin of Issues](Admin-Notifications.md).

- **Guest User** - This is a special account that allows users to
  access certain pages without being prompted for a login and password.
  Choose **No User** to disable guest access.
- **User Template** - All new users who log in for the first time will
  have their initial settings based upon this **User Template**.
- **Basic Auth Login Failure Message** - This textbox can be customized
  in order to provide a useful message to users who have no access to
  Cacti via Basic Authentication and how to resolve the issue.
- **Basic Auth Mapfile** - If your basic users do not match OS users
  you can force a basic account to log in with an alternate account.
- **Enable Basic Authentication Logout** - Allow users to log out of Web Basic
  Authentication and redirect to a Single Logout (SLO) URL.
- **Single Logout (SLO) URL** - Target URL to redirect to when Basic
  Authentication logout is triggered.

## Basic Auth Mapfile

This setting is important for plugins that grant certain features
to accounts, but those accounts do not match the login account.  For
example, your basic account may be: joe.schmoe@company.com, and your
UNIX login account may be `jschmoe`, which grants you certain
plugin permissions, like controlling your own workload.

The mapfile is a file in CSV format, with the first column
being the Basic account (aka `joe.schmoe`), and the second
column being the login account (jschmoe).  When the Basic account
includes a domain, as in `joe.schmoe@company.com`, Cacti removes the
`@company.com` part before it searches the first column.  It is up to the Cacti
administrator to manage and update this file per their local
site practices.

---
Copyright (c) 2004-2026 The Cacti Group
