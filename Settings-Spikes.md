# Spike Kill

Certain types of RRDtool based **Data Sources** can from time to time generate
what look like spikes to the casual observer. These spikes can make your
Cacti **Graphs** unreadable.

Spikes happen when you either have set no maximum value on your Cacti **Data
Template** by using a 'U' as the Maximum Value, or when certain `COUNTER` based
RRDfiles have their counter data overflow, and start counting again from zero.
When this happens, recent versions of RRDtool, like version 1.7, handle these
overflows quite well, but for some older RRDtool versions, these changes can
result in these spikes.

There are also cases where for some reason the Cacti system goes offline, and
therefore your Cacti Graphs will develop what are referred to as gaps.

## Spike Kill Settings

Cacti provides several spike removal options from the user interface. In the
image below, you can see the default Settings for Cacti's Spike Killer GUI.

![Settings Spike Kill](images/settings-spikekill.png)

Those settings include:

- **Removal Method** - The method used to find spikes.  The only choice in
  this setting is `Standard Deviation`, which removes any sample that is a
  given number of standard deviations away from the average of the samples.
  The Gap Fill, Float and Absolute Max methods are chosen from the Spikekill
  menu next to a **Graph**.  See [Spikekill](Spikekill.md) for details.

- **Replacement Method** - When filling the Gap, what data point should be used.
  There is `Last Known Good`, which would be the last good known value,
  `Average`, which uses the Average value for the RRDfile data source, and
  `NaN's` which will cause the **Graph** to gap, but the spikes will be
  removed.  The default is `Last Known Good`.

- **Number of Standard Deviations** - This is the number of
  `Standard Deviations` above the Average that are required before the value is
  considered a spike. It only applies to the `Standard Deviation` spike removal
  method.  The default is 10.

- **Max Kills Per RRA** - The maximum number of spikes to remove from a
  **Graph** RRA.  The default is 5.

- **Absolute Maximum Value** - The maximum raw value of any data point.  When
  using the `Absolute Max` method, data points above this value are removed.
  The default is 12.5 Billion (100 Gigabits).

- **DS Filter** - Specifies the data sources inside an RRDfile upon which
  Spikekill will operate, as a comma-separated list of index numbers or names.
  If blank, all data sources match.  For example, `5,traffic_*` matches data
  source index 5 and any data source whose name begins with `traffic_`.

- **RRDfile Backup Directory** - If you wish to back up RRDfiles that have been
  altered by Spike Kill, they will be placed in this directory.

## Batch Spike Kill Settings

Cacti can also remove spikes on a schedule with a batch process. The image
below shows the settings.

![Settings Spike Kill Batch](images/settings-spikekill-batch.png)

- **Removal Schedule** - How often the batch process runs: `Disabled`, `Every 6
  Hours`, `Every 12 Hours`, `Once a Day`, or `Every Other Day`.  The default is
  `Disabled`.

- **Base Time** - The time of day that the schedule starts from.  For example,
  with `12:00am` and `Once a Day`, the batch removal begins at about midnight
  every day.  The default is `12:00am`.

- **Graph Templates to Spike Kill** - The **Graph Templates** that the batch
  process works on.  Only **Graph Templates** whose data sources are of type
  `COUNTER` or `DERIVE` are listed.  Only **Data Query** type **Graph
  Templates** are supported as of the current Cacti version.

- **Backup Retention** - Spike Kill backs up an RRDfile before it removes
  spikes from it.  This is how long Cacti keeps those backups.  With `Never`,
  Cacti does not purge the backups.  The default is about 3 months.

---

Copyright (c) 2004-2026 The Cacti Group
