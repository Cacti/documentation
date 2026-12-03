# Deploy Cacti for a manufacturing plant

A packaging line has a planned switch replacement during second shift.
The network team needs to recognize loss of the line's uplink, keep an
adjacent line under observation, and tell the incoming shift exactly
which measurements recovered. Start with approved switch management
interfaces and synthetic IT endpoints. Agree on targets, read-only access
and polling frequency with the plant network owner.

## Establish a shift baseline

1. Record the Cacti Site, assigned collector, switch and interface alias
   for each line. Trace both paths back to distribution. Mark any shared
   switch or uplink on the handover sheet. A maintenance window on a
   shared device can affect notifications for both lines.
2. From the assigned collector, confirm the expected interface counters.
   Graph traffic, discards and errors where provided. Choose one known
   busy shift and one idle shift and compare the same intervals on each
   graph. An idle line can have very little traffic while remaining healthy.
3. In [Thold](Plugin-Thold.md), create a plant network notification list
   and a rule on a measured uplink data source with known units. Choose
   its trigger from the polling interval and the team's response time.
   Send the first breach and recovery to a test recipient.
4. Use [Service Checker](Plugin-Servcheck.md) for an approved, read-only
   HTTPS status endpoint at each line. Under **Management > Service
   Checker > Tests**, select the plant collector, enable certificate
   checking, and specify the expected success text and failure trigger.
   Give the two tests distinct names. Verify a fresh healthy result for
   each from the assigned collector.

For plugin installation, realms and collector setup, follow
[Deploy Cacti across multiple sites](Multi-Site-Deployment.md). Keep the
monitoring pilot on the management network. Use a test endpoint for
failure exercises so the rehearsal can run while the line is producing.

## Scope the maintenance window

Install and enable [Maintenance](Plugin-Maint.md) in `plugins/maint`.
Under **Management > Maintenance Schedules**, create an enabled **One
Time** schedule for the approved work. Record the start, end and time zone
on the shift ticket. Save the schedule before assigning its targets.

- On **Servcheck**, associate the Line A test. Leave the Line B test
  outside the schedule.
- On **Thold Devices**, associate a device only if its affected thresholds
  can all share that window. The association is at device scope. For a
  distribution switch shared with Line B, keep its device monitoring
  active and arrange the expected individual alerts with the NOC.
- Have the second-shift operator open the saved schedule and verify the
  associations, including the line that must remain covered.

## Rehearse, then release the change

| Phase | Action using the test endpoints | Evidence the operator should see |
| --- | --- | --- |
| Before the window | Confirm two healthy checks and a current graph on each line. | Record the last successful test time and the assigned collector. |
| Window active | Make the Line A and Line B test endpoints return an unexpected result. | Servcheck skips the associated Line A test. Line B still runs, reaches its trigger and notifies the test recipient. |
| Before expiry | Restore Line B. Keep the Line A test endpoint in its test failure state. | Line B records recovery. The saved window still contains only the intended targets. |
| After expiry | Wait for Line A checks to resume and reach their trigger, then restore its test endpoint. | The Line A failure and recovery arrive. The next shift sees new results and finite uplink samples. |

During the actual change, reconcile the replacement switch's interface
names and query indexes with the recorded ports. Close the ticket with the
window end, first good sample on each line, destination that received the
recovery, and the owner of any remaining gap. If a graph stays empty,
follow [stale graph diagnosis](Diagnose-Stale-Graphs.md).

---

Copyright (c) 2004-2026 The Cacti Group
