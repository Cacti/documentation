# Local Authentication

## Overview

With [built-in authentication](Settings-Auth.md), Cacti verifies the
user's password against a hash stored in its database. Review the policy
before creating accounts. Directory and web server accounts use their
own authentication services.

## Local Account Complexity Requirements

Use these settings to control password length, complexity, history and
change frequency. Verify the policy with a test account.

![Local Complexity Settings](images/settings-auth-local-complexity.png)

Those options include:

- **Minimum Length** - The minimum length password that is acceptable
- **Require Mix Case** - Require that the password have mixed case
- **Require Number** - The password must include a number.
- **Require Special Character** - The password must include a Special
  Character.
- **Force Complexity Upon Old Passwords** - If set, and a user attempts
  to log in with a password that does not meet the current complexity
  requirements, they will be forced to change their password.
- **Expire Inactive Accounts** - Disable inactive accounts after
  a certain number of days of inactivity.  The Admin account is excluded
  from this policy.
- **Expire Password** - The maximum number of days before a password is set
  to expire.
- **Password History** - Maintain a list of previous passwords, and
  do not allow a user to use one of those prior passwords during
  their password changes.

## Account Locking

Repeated failed sign-ins can lock an account. Check **Auto Unlock**
before enabling a threshold and keep a separate administrator account
available for recovery. Review the [login history](System-Utilities.md#view-user-login-history)
when investigating unexpected lockouts.

![Local Lockout Settings](images/settings-auth-local-locking.png)

Those options include:

- **Lock Accounts** - Number of consecutive failed login attempts before locking
  the account (`Disabled` or 1–6 attempts).
- **Auto Unlock** - Duration after which a locked account is automatically
  unlocked (default `1 Hour`, or `Disabled`).

---
Copyright (c) 2004-2026 The Cacti Group
