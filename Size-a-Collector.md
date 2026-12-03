# Measure and size a Cacti collector

Size against the work that must finish in one polling interval. A router
with thousands of indexed interfaces and a switch with a single uptime
graph each count as one device. Record both the device count and the
number and type of polling items. Start with one representative collector
and an agreed margin for slower responses and maintenance.

## Capture a baseline

| Measure | Where to obtain it | How to compare it |
| --- | --- | --- |
| Polling interval and completion time | Collector settings and the `SYSTEM STATS` line in the Cacti log | Record every cycle over a busy period, then compare the median, 95th percentile and longest run with the interval. |
| Work per cycle | `Hosts`, `DataSources`, `RRDsProcessed`, method, processes and threads in the stats line | Keep SNMP, external scripts, timeouts and fast profiles identifiable. Check the same collector each time. |
| Missed or late samples | Expected timestamps and finite values for a representative set of RRDs | Count completed slots at the native step. Record unknowns, late arrivals and missed scheduled runs separately. |
| Database and storage load | Database status counters, database host CPU and disk latency, queue depth if buffering is enabled | Sample the same counters at the beginning and end of each window. Also record other work sharing the database. |

For a five-minute schedule expect 12 completed slots in a fully elapsed
hour when the data source also has a five-minute step. Count the slots in
the same time zone with a consistent start/end convention. A log line
saying a poll completed does not prove every expected data source produced
a usable result. Use [stale graph diagnosis](Diagnose-Stale-Graphs.md) to
locate missing values.

On MariaDB, a DBA can read `SHOW GLOBAL STATUS LIKE 'Questions'` at both
ends of the observation window. The difference counts client statements
across the entire server, including the observation queries. A shared
database needs additional attribution. Pair this proxy for database work
with query latency and disk measurements before deciding it is saturated.

## Add one controlled batch

1. Choose a batch resembling the intended rollout. Record working and
   timing-out targets, data-source mix, collection interval and timeout
   settings. Keep poller method and concurrency fixed for this comparison.
2. Collect scheduled cycles before and after the addition at comparable
   times. Include a busy period and any regular discovery or backup work.
   For each cycle record which collector, elapsed seconds, processed
   sources, and any warnings about overlap or late completion.
3. Compare the slowest runs and missing slots as well as the median. For
   example, if a scheduled cycle takes 240 seconds at a 300-second
   interval, the remaining margin for that cycle is 60 seconds. Set the
   team's acceptable margin from observed variation and recovery needs.
4. If performance deteriorates, stop adding devices. Revert the pilot
   batch or one tuning change at a time and repeat the measurements.

## Worked measurement on a disposable collector

This small run used the Cacti 1.2.32 maintenance code, MariaDB 10.11, the
PHP poller, one process and one thread. Each logical device polled one
local **Unix - Processes** script and updated one RRD. The configured
interval was 300 seconds. After one warm-up per batch, five manually
triggered cycles ran on an isolated container network.

| Enabled devices / sources | Median cycle | Observed range | Median database statements per cycle | RRDs processed per cycle |
| --- | --- | --- | --- | --- |
| 1 / 1 | 0.2103 s | 0.2091 to 0.2144 s | 700 | 1 |
| 8 / 8 | 0.2111 s | 0.2096 to 0.2130 s | 789 | 8 |

The seven additional sources increased the observed statement count by 89
per cycle. Cycle times overlapped. These manual runs measured local script
processing and database work. They did not measure WAN delay, scheduled
slot coverage, or production capacity. Repeat the scheduled baseline with
your own devices before extrapolating.

## Tune locally or add a remote collector

- If one device or script dominates the cycle, investigate its response
  time, retries and query design first. More workers can multiply a load
  the device is already struggling to serve.
- If independent targets are waiting and the database and storage have
  spare capacity, test one [poller configuration](Settings-Poller.md)
  change. Revert it if timeouts, queue depth or missing slots increase.
- If slow sites share a WAN path, test a [remote collector][remote] close
  to the devices and compare the same workloads. Account for its database
  connections, synchronization, and behavior during a WAN outage.
- If many collectors slow down together with database latency or an RRD
  write backlog, investigate the shared service before adding another
  writer.

Record the accepted batch size, worst observed cycle, missing samples,
database load and the condition that should trigger the next review.

[remote]: How-To-Setup-Remote-Pollers.md

---

Copyright (c) 2004-2026 The Cacti Group
