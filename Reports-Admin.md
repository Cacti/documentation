# Reports Administration

Use **Reports Administration** to find the owner of a scheduled report,
investigate a missed delivery or take responsibility for a report when
the owner leaves. To create a report for your own account, follow
[Create and send a report](Reports-User.md).

## The Web Interface

The development version uses one Reports page (`reports.php`). **Reports
Creation** grants access to the page. **Reports Administration** extends
the list to other owners and permits **Take Ownership**. Check the
[account's realms](Permission-Model.md) if the expected report is missing.

| Column | What to check |
| --- | --- |
| Owner | Confirm who manages the content and recipients. |
| Schedule and Next Start | Check the next time the report is due. |
| Notification Detail | Review the delivery channels, including blind copies and notification lists. |
| Enabled | Check whether the schedule is active. |
| Last Started, Last Runtime and Run Limit | Compare the last start and duration with the permitted runtime. |

The [schedule and history](Reports-Events.md) are separate. A start time
does not confirm delivery.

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
