# Data Source Debugging

When one graph is blank, identify its [data source](Data-Sources.md)
and check the device status first. A device that has been down can report
stale data even when the file and template are correct.

## Run a check

1. Open **Console > Troubleshooting > Data Sources**. Match the device
   and data source to the affected graph.
2. Select the rows and choose **Run Check**. Start with one affected
   source and one working source from the same collector.

![Data sources available for a check](images/data-debug.png)

![Selection and Run Check action](images/data-debug1.png)

3. Allow the collector to run. Review the status of each check and open
   the data source name for the details.

![Completed diagnostic checks](images/data-debug3.png)

## Interpret the result

| Finding | Next step |
| --- | --- |
| No recent sample | Match the device ID and poll time in the [Cacti log](Cacti-Log.md). |
| A value falls outside the expected range | Compare the units and limits with the [data source template](Data-Source-Templates.md). |
| The file step differs from the profile | Compare the existing file with the [data source profile](Data-Profiles.md) before changing intervals. |
| Samples are current but the graph is empty | Check the graph item, selected timespan and [rendering errors](Debugging.md). |

![Last values, data source properties and individual results](images/data-debug4.png)

If Cacti offers a repair, review the proposed change and back up the affected
file first. After correcting the cause, run the check again and verify that
the graph advances. **Delete Check** removes the saved check results.

---

Copyright (c) 2004-2026 The Cacti Group
