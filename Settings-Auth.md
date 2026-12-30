# Authentication

## Overview

Authentication options depend on the Cacti version. In the unreleased Cacti
1.3 development branch, choose from:

- **Cacti Builtin Authentication** - Local accounts use password hashes and
  Cacti's password policies. See [Local Authentication](Settings-Auth-Local.md).
- **Web Basic Authentication** - The web server authenticates the user and
  passes the authenticated identity to Cacti. Cacti still controls access to
  its features and objects. See [Basic Authentication](Settings-Auth-Basic.md).
- **Login Providers** - Configure LDAP, Active Directory, SAML2, or OpenID
  Connect through [Login Providers](Login-Providers.md).

Cacti 1.2 instead provides separate **LDAP Authentication** and **Multiple
LDAP/AD Domains** methods. The [LDAP](Settings-Auth-LDAP.md) and
[domain](User-Domains.md) guides retain those version-specific details.
Do not assume that development interface labels are present in a 1.2 release.

For most of these `Authentication Methods`, there are some common settings
shown in the image below.

![Common Authentication Options](images/settings-auth-common.png)

Those options include:

- **Authentication Method** - One of the options below.
- **Support Authentication Cookies** - Offers a `Keep me signed in` checkbox
  on the login page.  The authentication cookie keeps the user signed in on
  that browser and expires after 90 days without use.  The client must use
  HTTPS for the cookie to be issued.  In the development source, Cacti also
  does not issue it under **Web Basic Authentication**, for the **Guest User**,
  or for an account that must change its password.
- **User Log Retention** - How long sign-in attempts are kept in the
  [User Log](System-Utilities.md#view-user-login-history).  Choose `Keep All
  Entries`, 30, 90 or 180 days, 1 year (the default) or 2 years.  Cacti's
  daily maintenance removes older entries.
- **Primary Admin** - This is the Primary Cacti Admin account.  This user
  account receives Cacti administrative notifications, such as when the
  Cacti system is experiencing issues.  Only built-in (local) accounts can be
  chosen.  The default is the account with user ID 1.
- **Guest User** - If you select a **Guest User**, anyone who can reach the
  web server can use the pages that account allows without signing in. Use
  it only for pages such as **Graphs** that you are willing to show to every
  visitor. See the warning in
  [User Management](User-Management.md#guest-anonymous-access).
- **User Template** - When Cacti creates new Web Basic or LDAP accounts, it
  takes the default authorization of the user from this Template User
  account.  Cacti disables the template account for sign-in once you select
  it.  The default is `No User`.  For some Cacti **Authentication Methods**
  you can have more than one Template User, for example
  **Login Providers**, or **Multiple LDAP/AD Domains** in Cacti 1.2.

## Sign-in Throttling

The **Sign-in Throttling** section of
`Console > Configuration > Settings > Authentication` limits how many attempts
Cacti accepts on the sign-in page, the second factor page and the password
reset page.  It is part of the development source.  Password sign-in is
throttled under every **Authentication Method** except **Web Basic
Authentication**, where the web server checks the password.  The second factor
and password reset pages are throttled under every method.  An attempt over a
limit receives the usual failure message, Cacti does not check its
credentials, and the refusal is written to the Cacti log.  Set a limit to
`Disabled` to turn it off.

- **Attempts per Client Address** - The most sign-in, second factor and
  password reset attempts accepted from one client address, or one IPv6 /64
  network, within the **Throttling Interval**.  Each kind of attempt is counted
  separately.  The default is 200.  Raise it when many users reach Cacti
  through one proxy or NAT address.
- **Attempts per Account and Client Address** - The most attempts for one
  account name from one client address within the **Throttling Interval**.  A
  successful sign-in clears this count.  The default is 10.
- **Second Factor Attempts per Account** - The most second factor codes
  accepted for one account from all client addresses together within the
  **Throttling Interval**.  Only a session that has already passed the
  password step can enter a code.  The default is 20.
- **Throttling Interval** - The period over which attempts are counted, from 5
  minutes to 1 hour.  The default is 10 minutes.  Attempts older than this
  stop counting gradually over the following period.

These limits work alongside **Lock Accounts** in
[Account Locking](Settings-Auth-Local.md#account-locking), which counts failed
passwords for an account from every address.  The counts are kept in the
`rate_limiter_state` database table, so every web server that uses the same
database shares them.  Cacti's maintenance removes expired counts.  If Cacti
cannot use the counts at all, for example before the database upgrade has
created the table, it accepts the attempt, still applies **Lock Accounts**, and
logs that sign-in throttling is unavailable.  An attempt whose count is briefly
held by other requests is refused.

## Maintenance Lockout

<a id="maintenance-settings"></a>

**Maintenance Lockout Type** applies to every authentication method. It sets
how Cacti enforces a lockout while the system is locked for maintenance. The
choices are:

- **Disable Cacti Lockout Feature**
- **Primary Admin (all logins)** - the default
- **Primary Admin (lockout session only)**

## Authentication Methods

These pages describe each **Authentication Method** and its settings:

- [Built-in Authentication](Settings-Auth-Local.md)
- [Web Basic Authentication](Settings-Auth-Basic.md)
- [Login Providers](Login-Providers.md) (development branch)
- [LDAP Authentication](Settings-Auth-LDAP.md) (concepts and settings; Cacti
  1.2 differences are at the end)
- [Multiple LDAP/AD Domains](User-Domains.md) (Cacti 1.2)

The help text beside **Authentication Method** in the interface still
describes **LDAP Authentication** and **Multiple LDAP/AD Domains**, which the
development branch no longer offers.

---
Copyright (c) 2004-2026 The Cacti Group
