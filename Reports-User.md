# Create and send a report

Send a recurring set of graphs to a team. Start with one graph and a test
mailbox so you can check the time range and layout before adding recipients.

## The Web Interface

Open **Reports** with the **Reports Creation** permission. The user-level
list shows your reports. Administrators use the [same page](Reports-Admin.md)
to manage reports across accounts.

For an existing report, select its name. For a new one, choose **Add**.
Check [outgoing mail settings](Settings-Mail-Reporting-DNS.md) before
testing delivery.

## Report Editing

1. On **Details**, enter a descriptive **Report Name**, such as
   *Weekly uplink traffic*. Leave **Enable Report** clear while editing.
2. Choose the graph dimensions and number of columns. Start with one
   column if the legend is wide. Use **Graph Linked** if recipients
   should be able to open the graphs in Cacti. They still need access.
3. Set the schedule and check the next start time. Review the
   [scheduler settings](Settings-Scheduler.md) if a run is overdue.
4. Set the subject, sender name, sender address and test recipient.
   Check all additional destinations before sending. Save the report.

![Report details and formatting options](images/guide/report.png)

5. Open [Items](Reports-Items.md) and add an uplink graph. Choose a
   one-week graph timespan for a weekly summary. The delivery schedule
   and the period displayed in a graph are independent.
6. Check [View Reports](Reports-Preview.md). Use **Send Report** for an
   actual test delivery and inspect the message in the recipient's mail
   client.
7. Replace the test address with the intended recipients, enable the report
   and save. Check **Next Start** on the report list. After the first scheduled
   run, verify receipt and the date range on the graph.

If the graph is blank in Cacti too, [trace its data source](Debugging.md).
If the preview looks right but the message never arrives, check the
[Cacti log](Cacti-Log.md) and the mail server's delivery record.

---

Copyright (c) 2004-2026 The Cacti Group
