# Trace data sources and retention

Start with the data source attached to a graph. Use its RRD path, step and
named series to narrow down where a problem occurs during collection, storage
or display.

[Visual guide](Visual-Guide.md) · Cacti 1.2.32 maintenance · Emerald

- [Count sources for a device](#count-sources-for-a-device)
- [Find a file from its source](#find-a-file-from-its-source)
- [Identify an indexed source](#identify-an-indexed-source)
- [Read the creation command](#read-the-creation-command)
- [Choose a sampling profile](#choose-a-sampling-profile)
- [Interpret a five-minute step](#interpret-a-five-minute-step)
- [Estimate polling work](#estimate-polling-work)
- [Calculate an archive span](#calculate-an-archive-span)
- [Check the scheduled input](#check-the-scheduled-input)
- [Check the discovered index](#check-the-discovered-index)

## Count sources for a device

Count source rows separately from graphs. Here, the memory graph uses two rows
while the load graph uses three series from one row.

![Free memory and Free swap → Memory Usage graph][map-sources]

![Core Linux data sources][screen-sources]

[Read more about Data Source Management][ref-sources]

## Find a file from its source

Record the path shown in the editor. Locate the RRA directory on the system
that stores the file, then check when the file last received data.

![Load Average → Data source path → One RRD file][map-load-source]

![Load Average source path][screen-load-source]

[Read more about Data Source Management][ref-load-source]

## Identify an indexed source

Check the index value as well as the device. A changed disk name can leave the
graph connected to an index that no longer exists.

![Partition index → Disk Space query → Hard Drive Space][map-disk-source]

![Disk source and index fields][screen-disk-source]

[Read more about Data Source Management][ref-disk-source]

## Read the creation command

Read the DS and RRA lines in debug mode. Check the existing file separately
with `rrdtool info` because its layout may predate a template change.

![RRD definition → DS names and heartbeat and RRA steps and
rows][map-source-debug]

![RRDtool creation arguments][screen-source-debug]

[Read more about Data Source Debugging][ref-source-debug]

## Choose a sampling profile

Compare the sampling interval and the archives. Shorter intervals increase the
collector's workload even if users usually view daily graphs.

![Required detail? One minute → Check collector capacity, Five minutes → Check
retention][map-profiles]

![Available data source profiles][screen-profiles]

[Read more about Data Source Profiles][ref-profiles]

## Interpret a five-minute step

At a 300-second step, twelve complete intervals span one hour. Check the
heartbeat setting when a graph has a gap. A missing value and a measured zero
have different meanings.

![300 seconds → 12 steps per hour → 288 steps per day][map-five-minute]

![Five Minute Collection profile][screen-five-minute]

[Read more about Data Source Profiles][ref-five-minute]

## Estimate polling work

A one-minute schedule has five times as many intervals per day as a five-minute
schedule. Verify that the collector can finish each poll before the next one
starts.

![300-second step → 288 intervals per day, 60-second step → 1,440 intervals per
day][map-one-minute]

![One Minute Collection profile][screen-one-minute]

[Read more about Data Source Profiles][ref-one-minute]

## Calculate an archive span

Each row in this archive holds one five-minute step. Multiply the step length
by the number of steps per row and then by the row count. The archive can
retain more history than the daily graph shows.

![300 seconds per row → 600 rows → 50 hours of storage][map-archive]

![Daily archive settings][screen-archive]

[Read more about Data Source Profiles][ref-archive]

## Check the scheduled input

Find the device and check the command or OID. A cache entry shows what the
poller should collect. Check when the RRD file was last updated to confirm a
recent write.

![Active data source → Poller cache entry → Command or OID][map-poller-cache]

![Poller cache entries][screen-poller-cache]

[Read more about System Utilities][ref-poller-cache]

## Check the discovered index

Compare the cached index with the current device response. If the mapping
changed, re-index the device and check the affected graph again.

![Partition index → Device name and Mount point][map-query-cache]

![Data query cache entries][screen-query-cache]

[Read more about System Utilities][ref-query-cache]

[Next guide · Map inputs to graph values](Visual-Inputs.md)

[map-sources]: images/guide/sources.svg
[screen-sources]: images/data-sources-per-device.png
[ref-sources]: Data-Sources.md
[map-load-source]: images/guide/load-source.svg
[screen-load-source]: images/guide/load-source.png
[ref-load-source]: Data-Sources.md
[map-disk-source]: images/guide/disk-source.svg
[screen-disk-source]: images/guide/disk-source.png
[ref-disk-source]: Data-Sources.md
[map-source-debug]: images/guide/source-debug.svg
[screen-source-debug]: images/guide/source-debug.png
[ref-source-debug]: Data-Debug.md
[map-profiles]: images/guide/profiles.svg
[screen-profiles]: images/data-source-profiles.png
[ref-profiles]: Data-Profiles.md
[map-five-minute]: images/guide/five-minute.svg
[screen-five-minute]: images/data-source-profiles-edit1.png
[ref-five-minute]: Data-Profiles.md
[map-one-minute]: images/guide/one-minute.svg
[screen-one-minute]: images/guide/one-minute.png
[ref-one-minute]: Data-Profiles.md
[map-archive]: images/guide/archive.svg
[screen-archive]: images/data-source-profiles-edit2.png
[ref-archive]: Data-Profiles.md
[map-poller-cache]: images/guide/poller-cache.svg
[screen-poller-cache]: images/guide/poller-cache.png
[ref-poller-cache]: System-Utilities.md
[map-query-cache]: images/guide/query-cache.svg
[screen-query-cache]: images/guide/query-cache.png
[ref-query-cache]: System-Utilities.md

---

Copyright (c) 2004-2026 The Cacti Group
