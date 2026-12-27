# Report Events

The development report editor has **Details**, **Items** and **View Reports**.
For a report's next scheduled run, use **Next Start** on the Reports list.
There is no separate **Events** tab in this version.

To inspect an earlier run, open [View Reports](Reports-Preview.md), choose
an available **Report Date** and apply the filter. Cacti reads the saved
output from `reports_log`. An archived copy shows what Cacti produced.
Check the mail system separately to confirm delivery.

If the schedule is overdue, compare **Last Started** and **Last Runtime**
with **Run Limit** and check the [scheduler](Settings-Scheduler.md).

---

Copyright (c) 2004-2026 The Cacti Group
