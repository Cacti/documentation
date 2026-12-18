# Local Authentication

Use this reference to set the password rules, account locking, two-factor
settings, and account emails for local Cacti accounts. These settings are on
the **Authentication** tab under **Console > Configuration > Settings**. They
apply to accounts whose realm is **Local**, which sign in with a password that
Cacti checks itself. They appear when the **Authentication Method** is
**Cacti Builtin Authentication** or **Login Providers**, and in both cases they
apply to local accounts. They are hidden under **Web Basic Authentication**.
See [Authentication](Settings-Auth.md).

Cacti stores local accounts and password hashes in its database, not
recoverable plain-text passwords. Protect database access and backups as part
of your credential security.

## Local Account Complexity Requirements

![Local Complexity Settings](images/settings-auth-local-complexity.png)

| Setting | Default | What it changes |
| --- | --- | --- |
| **Minimum Length** | 8 | The shortest password that Cacti accepts. |
| **Require Mix Case** | On | New passwords need upper-case and lower-case letters. |
| **Require Number** | On | New passwords need at least one digit. |
| **Require Special Character** | On | New passwords need at least one special character. |
| **Force Complexity Upon Old Passwords** | Off | When on, a user who signs in with a password that does not meet the current rules must change it. |
| **Expire Inactive Accounts** | 0 | Days without a sign-in before Cacti disables a local account. `0` never disables accounts. Accepted values: 0 to 3650. |
| **Warn Before Expiring Inactive Accounts** | 0 | A user who signs in within this many days of being disabled gets a warning. `0` never warns. Accepted values: 0 to 3650. |
| **Expire Password** | Disabled | The days before a password expires. Choices: Disabled, 30, 60, 90, or 120 days. |
| **Password History** | Disabled | The number of old passwords that a user cannot reuse. Choices: Disabled, or 1 to 12 changes. |

These accounts are never disabled by **Expire Inactive Accounts**:

- The account with user ID 1 and the Primary Admin.
- The **Guest User** and every user template account.
- The last enabled account that has User Management rights.

An account that has never signed in starts its inactive period at the next
maintenance run.

## Account Locking

![Local Lockout Settings](images/settings-auth-local-locking.png)

Cacti can lock an account after repeated wrong passwords. This stops someone
from guessing a password through the sign-in page.

| Setting | Default | What it changes |
| --- | --- | --- |
| **Lock Accounts** | Disabled | Locks an account after this many failed attempts in 1 hour. Choices: Disabled, or 1 to 6 attempts. |
| **Auto Unlock** | 1 Hour | The minutes after which a locked account unlocks again. The account stays locked until then, even if the user enters the correct password. Choices: Disabled, 1, 2, 5, 10, 20, or 30 minutes, 1, 2, 4, 8, or 16 hours, or 1 day. With **Disabled**, Cacti never unlocks the account by itself. |

The [Sign-in Throttling](Settings-Auth.md#sign-in-throttling) settings also
limit attempts per client address and per account, without locking the
account.

<a id="pwned-checks"></a>

## Pwned Checks (Online)

| Setting | Default | What it changes |
| --- | --- | --- |
| **Pwned Check** | Off | Checks new passwords against haveibeenpwned.com. |
| **Pwned Threshold** | 8 | Blocks a password once it appears this many times in reported breaches. |

## Localized 2FA

| Setting | Default | What it changes |
| --- | --- | --- |
| **Enable Localized 2FA** | Off | Lets users turn on two-factor authentication for their own accounts. Most enterprise multi-factor systems need no action from the Cacti administrator. |
| **Token Lifetime** | 1 Day | How long a two-factor token lasts before Cacti checks it again. Choices run from 1 day to 1 week. |

Each user turns on two-factor authentication in their own profile. See
[Two-Factor Authentication](User-Profile.md#two-factor-authentication).

## Account Email Notification

These settings control the emails that Cacti sends when an account is created
or a password changes. Cacti sends nothing unless the email settings work. See
[Mail settings](Settings-Mail-Reporting-DNS.md).

| Setting | Default | What it changes |
| --- | --- | --- |
| **Send email to new user** | Off | When an administrator creates an account with an email address, send that address a message. |
| **Subject of new account message** | `New Cacti account created` | The subject of the new account message. Maximum 80 characters. |
| **Email body for new account message** | A short text with the server, the user name, and the reset link | The message body. Maximum 1024 characters. Limited HTML is allowed: Cacti removes tags that are not safe in email. |
| **Send email when an admin changes an account password** | Off | When an administrator changes a password for an account with an email address, send that address a message. |
| **Subject of password reset message** | `Cacti password reset` | The subject used when an administrator changes a password or a user selects **Forgot password**. Maximum 80 characters. |
| **Email body for password reset message** | A short text with the server, the user name, and the reset link | The message body. Maximum 1024 characters. Limited HTML is allowed: Cacti removes tags that are not safe in email. |
| **Reset link validity** | 15 Minutes | How long the reset link works. Choices: 5, 10, 15, or 20 minutes. |

In both message bodies you can use these replacement tags:

- `<CACTIURL>` is the address of Cacti.
- `<USERNAME>` is the account name.
- `<PWDRESETLINK>` is the link that lets the user set a password.

Cacti never emails a password, so the reset link is the only way for a new
user to set one. Cacti does not replace the `<PASSWORD>` tag. It removes it,
so the message shows nothing where the tag was. The help text beside these
fields in the interface still lists `<PASSWORD>`. Do not use it.

An account has only one valid reset link at a time. Requesting a new link, or
an administrator sending one, replaces the earlier link. A link works once.
After the user sets a password through it, Cacti also ends the other sessions
of the account and removes its **Keep me signed in** cookies.

<a id="maintenance-settings"></a>

## Maintenance Lockout

**Maintenance Lockout Type** applies to every authentication method, so it is
documented under [Authentication](Settings-Auth.md#maintenance-lockout).

---
Copyright (c) 2004-2026 The Cacti Group
