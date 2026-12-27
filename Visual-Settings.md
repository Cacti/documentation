# Check system settings

Record the current value and the affected devices before making a change. The
screenshots show a test installation. Choose values that suit your collectors,
storage and users.

[Visual guide](Visual-Guide.md) · Cacti 1.3 development · Emerald

- [Start with global settings](#start-with-global-settings)
- [Verify executable paths](#verify-executable-paths)
- [Review new device defaults](#review-new-device-defaults)
- [Align polling intervals](#align-polling-intervals)
- [Distinguish statistics from samples](#distinguish-statistics-from-samples)
- [Find a display default](#find-a-display-default)
- [Review the login method](#review-the-login-method)
- [Trace deferred writes](#trace-deferred-writes)
- [Investigate a spike](#investigate-a-spike)
- [Trace report delivery](#trace-report-delivery)

## Start with global settings

Check the default language and language detection settings. If only one account
uses an unexpected language, check its profile before changing the system
default.

![Language settings → Default language and Automatic detection][map-general]

![General settings][screen-general]

[Read more about General Settings][ref-general]

## Verify executable paths

A path that works in an interactive shell can fail for the collector. Check the
exact binary and its permissions on the machine running the command.

![Configured path → Service account access → Working executable][map-paths]

![Paths and status indicators][screen-paths]

[Read more about Path Settings][ref-paths]

## Review new device defaults

Review the defaults on the new device form. Check existing devices individually
to see which values they have saved.

![Global defaults → New device form → Saved device values][map-defaults]

![Device Defaults tab][screen-defaults]

[Read more about Device Default Settings][ref-defaults]

## Align polling intervals

Compare the external scheduler's frequency with the poller interval and the
data source profile. Changing the cron schedule leaves the step in an existing
RRD file unchanged. After changing **Poller Interval**,
[rebuild the poller cache](System-Utilities.md#rebuild-poller-cache) to
avoid gaps. To pause writes for a backup, follow the
[shutdown procedure](Upgrading-Cacti.md#stop-writers-before-backing-up).

![Scheduler frequency and Poller interval → Collection schedule][map-poller]

![Poller type and timing][screen-poller]

[Read more about Poller Settings][ref-poller]

## Distinguish statistics from samples

Check statistics collection when a summary is missing but the graph still
updates. Verify the underlying series before changing statistics processing.

![Source history → Graph values and Optional summaries][map-statistics]

![Data and statistics settings][screen-statistics]

[Read more about Data Settings][ref-statistics]

## Find a display default

Compare the same graph over the same time range using a second account. Check
personal preferences before changing shared display options.

![One user affected → Check profile, Many users affected → Check Visual
settings][map-visual]

![Visual settings][screen-visual]

[Read more about Visual Settings][ref-visual]

## Review the login method

Before changing the login method, confirm that you have another way to sign in
as an administrator. Test the new method in a separate session before closing
the current one.

![Login method → Identity check → Account permissions][map-authentication]

![Authentication settings][screen-authentication]

[Read more about Authentication][ref-authentication]

## Trace deferred writes

When Boost is enabled, compare pending updates with the last time Cacti wrote
to the file. Recent samples may still be waiting for the next flush.

![Collected results → Pending Boost updates → RRD write][map-boost]

![Boost settings][screen-boost]

[Read more about Performance Settings (Boost)][ref-boost]

## Investigate a spike

Check for a real traffic burst or a counter reset before considering spike
removal. Back up the RRD file before changing historical data.

![Compare raw values → Check counter limits → Preserve original
file][map-spikes]

![Spike removal settings][screen-spikes]

[Read more about Spike Kill][ref-spikes]

## Trace report delivery

Check whether the report ran before troubleshooting delivery. If it did, verify
the mail transport and look for the recipient's address in the mail logs.

![Report schedule → Mail transport → Recipient mailbox][map-mail]

![Mail and reporting settings][screen-mail]

[Read more about Mail/Reporting/DNS Settings/Proxy][ref-mail]

[map-general]: images/guide/general.svg
[screen-general]: images/guide/general.png
[ref-general]: Settings-General.md
[map-paths]: images/guide/paths.svg
[screen-paths]: images/guide/paths.png
[ref-paths]: Settings-Paths.md
[map-defaults]: images/guide/defaults.svg
[screen-defaults]: images/guide/defaults.png
[ref-defaults]: Settings-Device-Defaults.md
[map-poller]: images/guide/poller.svg
[screen-poller]: images/guide/poller.png
[ref-poller]: Settings-Poller.md
[map-statistics]: images/guide/statistics.svg
[screen-statistics]: images/guide/statistics.png
[ref-statistics]: Settings-Data.md
[map-visual]: images/guide/visual.svg
[screen-visual]: images/guide/visual.png
[ref-visual]: Settings-Visual.md
[map-authentication]: images/guide/authentication.svg
[screen-authentication]: images/guide/authentication.png
[ref-authentication]: Settings-Auth.md
[map-boost]: images/guide/boost.svg
[screen-boost]: images/guide/boost.png
[ref-boost]: Settings-Performance.md
[map-spikes]: images/guide/spikes.svg
[screen-spikes]: images/guide/spikes.png
[ref-spikes]: Settings-Spikes.md
[map-mail]: images/guide/mail.svg
[screen-mail]: images/guide/mail.png
[ref-mail]: Settings-Mail-Reporting-DNS.md

---

Copyright (c) 2004-2026 The Cacti Group
