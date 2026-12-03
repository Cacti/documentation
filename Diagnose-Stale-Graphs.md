# Diagnose an empty or stale graph

Start with the first missing interval. Record the graph and data source
IDs, device, expected interval, assigned collector and time zone. Compare
another graph on the same device, one on the same collector and one on a
different collector. This narrows the investigation before anyone changes
polling settings.

| Pattern | First comparison | Where to look next |
| --- | --- | --- |
| One interface graph is stale | Is another interface on the same router current? | Interface identity, SNMP view, poller cache item and the individual RRD. |
| Every graph at one site is stale | Is the local collector completing polls, and is another site current? | Local scheduler, site management network, remote database and synchronization path. |
| Graphs at every site are stale | Do the latest local RRD values advance anywhere? | Shared scheduler, central storage or database, time synchronization and graph rendering. |

## Trace one interface

1. Open the device's interface query. Match the expected interface by
   name, alias and circuit inventory. A replacement device can reuse an
   interface index. Check what object the graph now represents before
   running a reindex or creating replacement graphs.
2. From the assigned collector, read the selected counter twice using
   the configured SNMP version and read-only monitoring account. Record
   timestamps and device uptime. An increasing counter on a busy port
   confirms that the agent is returning data. A constant counter can be
   valid on an idle port. A reset invalidates that comparison interval.
3. In the [poller cache](System-Utilities.md), find the device and data
   source. Check its collector, query index, OID or script, and RRD data
   source name. Compare the normal poller's log for that device and time
   with the two manual readings. A successful query from a laptop does
   not establish that the assigned collector can reach the device.
4. Read the actual RRD path shown by the data source. Run the following
   as an account that can read it. Choose a window covering several polls
   and a consolidation function present in `rrdtool info`.

```sh
rrdtool info "$RRD_FILE"
rrdtool lastupdate "$RRD_FILE"
rrdtool fetch "$RRD_FILE" AVERAGE --start end-1h --end now
```

A changing last-update time alone does not prove that the selected series
contains finite values. In the fetched rows, distinguish zero from
`NaN` (unknown), and inspect completed intervals. Check heartbeat and
collection frequency if updates arrive late. When using Boost or an RRD
cache, check buffered writes before concluding that collection stopped.

## Resolve the three cases

- **One graph.** If SNMP succeeds but the cache points at the retired
  interface, correct the association using the device query workflow.
  Preserve the old graph's identity and history. If the RRD contains
  recent finite values, check the graph item's source, units, time range
  and view permissions.
- **One site.** Compare the collector's last completed cycle with the
  time of its last contact at the main server. A fresh local poll and
  stale central data direct attention to synchronization or buffered
  updates. A stale local poll directs attention to the site scheduler or
  its device path. Follow [Remote Poller Setup](How-To-Setup-Remote-Pollers.md)
  to check database connections in both directions.
- **Every site.** If independent local data is current, inspect the
  common graph server, RRD path, cache and database. If polling stopped
  everywhere, confirm the expected scheduler is running and inspect its
  last completed cycles. Check disk space and service-account write
  access before changing templates.

Close the incident after two expected intervals show the right series
advancing on the graph and in the RRD. Record the first missing and first
recovered sample. A gap in the historical data can remain after recovery.
See [Data Debugging](Data-Debug.md) for the tools provided by Cacti.

See the [RRDtool fetch reference][fetch] for time alignment and available
archive resolutions.

[fetch]: <https://oss.oetiker.ch/rrdtool/doc/rrdfetch.en.html>

---

Copyright (c) 2004-2026 The Cacti Group
