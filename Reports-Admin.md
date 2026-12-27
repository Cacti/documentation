# Reports Administration

Use **Reports Administration** to find the owner of a scheduled report,
investigate a missed delivery or take responsibility for a report when
the owner leaves. To create a report for your own account, follow
[Create and send a report](Reports-User.md).

## The Web Interface

Cacti 1.2 uses separate administration and user pages. The administration
list (`reports_admin.php`) includes **Owner** and shows reports across
accounts. The [user list](Reports-User.md) shows the signed-in user's
reports. Check [realm permissions](Permission-Model.md) if a page is missing.

![Report owners, schedules and delivery settings](images/reports-admin-tab.png)

| Column | What to check |
| --- | --- |
| Report Name and Owner | Confirm the report and responsible account. |
| Frequency, Last Run and Next Run | Compare the schedule with the poller cycle. |
| From and To | Verify sender identity and recipients before sending. |
| Type | Check image format and whether graphs are embedded or attached. |
| Enabled | Check whether the schedule is active. |

**Next Run** is approximate. Check [Events](Reports-Events.md) for future
runs and confirm delivery separately.

## Report Editing

1. Select the report name. Record its owner, schedule and intended recipients.
2. If the report needs a new owner, select **Take Ownership** on the list.
   Check the **Owner** column again. Confirm the new owner can access the
   intended graphs.
3. Use **Disable** to pause scheduled delivery during changes. Follow the
   [editing steps](Reports-User.md#report-editing) and check the
   [preview](Reports-Preview.md) before enabling the schedule again.

**Send Now** initiates a real delivery for each selected report. Check all
destinations first. Use **Duplicate** for a separate copy and review its
settings before using it. Choose **Delete** only when the saved report
is no longer needed.

---

Copyright (c) 2004-2026 The Cacti Group
