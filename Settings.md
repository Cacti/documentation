# Settings

Open **Console > Configuration > Settings** and choose a tab by the change
you need to make. Record the previous value, save one change at a time
and verify its effect on a representative device or account.

## Collection and storage

| Task | Tab | Verify |
| --- | --- | --- |
| Set system defaults | [General](Settings-General.md) | Check the affected feature on a test account. |
| Locate executables, logs or archived files | [Paths](Settings-Paths.md) | Check the path as the collector account. |
| Set initial device values | [Device Defaults](Settings-Device-Defaults.md) | Open the new device form. |
| Change collection frequency | [Poller](Settings-Poller.md) | Rebuild the poller cache after an interval change and check the next sample. |
| Configure statistics and file checks | [Data](Settings-Data.md) | Inspect the next scheduled result. |
| Defer writes or cache images | [Performance](Settings-Performance.md) | Compare the [Boost](Boost.md) backlog over several cycles. |
| Manage spike removal | [Spikes](Settings-Spikes.md) | Review the affected time range and backup first. |

## Access and delivery

- [Authentication](Settings-Auth.md) controls how a user signs in. Choose
  [local accounts](Settings-Auth-Local.md), [web server authentication](Settings-Auth-Basic.md),
  [LDAP](Settings-Auth-LDAP.md) or [multiple domains](Settings-Domains.md).
  Check [permissions](Permission-Model.md) separately.
- [Visual](Settings-Visual.md) sets display defaults. Compare a user's
  [profile](User-Profile.md) if only one account sees a different layout.
- [Mail, reporting and DNS](Settings-Mail-Reporting-DNS.md) controls delivery
  and name resolution. Confirm that a test message reaches its destination.

Plugins can add their own tabs. For an illustrated tour, see
[Check system settings](Visual-Settings.md).

---

Copyright (c) 2004-2026 The Cacti Group
