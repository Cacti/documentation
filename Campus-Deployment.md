# Deploy Cacti for a higher education campus

On move-in day, users in one residence hall report slow Wi-Fi. The campus
network team needs to distinguish a busy building uplink from a problem
at one access point. Start with one hall, its distribution uplink and
one managed access point (AP) whose switch port is known to campus IT.

## Establish the measurement path

1. Follow the [multi-site deployment guide](Multi-Site-Deployment.md) to
   assign a collector that can read the building switches. Record the hall,
   switch, interface name, alias, uplink speed and departmental owner.
   Use campus inventory labels in graph titles.
2. Create inbound and outbound traffic graphs from the uplink's 64-bit
   interface counters. Add error and discard graphs where available.
   For a link aggregation group, identify the logical interface and the
   member ports. Use one level for the traffic total.
3. Verify both directions against two counter readings from the same
   interval. Keep a normal teaching-day graph and a busy evening graph.
   A switch-port graph measures traffic on the wired side of an AP.
   For radio airtime or associations, use measurements the wireless
   controller actually exposes.

## Configure the three plugins

| Plugin | Setup for the pilot | First check |
| --- | --- | --- |
| [Thold](Plugin-Thold.md) | Install and enable `plugins/thold`. In **Management > Notification Lists**, create a campus NOC test list. In **Management > Thresholds**, select the hall uplink data source and set a high limit, consecutive breach count and recovery notification. | Verify the stored units. A limit of 800 Mb/s on a 1 Gb/s link corresponds to 100,000,000 bytes/s if the source stores bytes per second. Exercise the rule on a test source. |
| [Weathermap](Plugin-Weathermap.md) | Install `plugins/weathermap` and verify its GD, RRDtool and directory requirements. In **Management > Weathermaps**, create a map with core and hall nodes. Bind each link direction to the corresponding RRD series and set its bandwidth. | Rebuild the map. Check its timestamp and compare each direction with the underlying graph. Set map access for the intended viewers. |
| [MacTrack](Plugin-Mactrack.md) | Enable `plugins/mactrack`. Create a MacTrack site, add or import the hall switch, and select a matching Device Type and MAC scanning function. MacTrack maintains its own sites and device inventory. | After a completed scan, look up the managed AP's wired MAC. Compare the switch, port, VLAN and observation time with the campus inventory. |

## Work the move-in incident

Suppose the hall's outbound graph shows 910 Mb/s on the 1 Gb/s uplink,
while comparable halls stay below 400 Mb/s. Check that the map displays
the same direction and a current sample. Look for sustained utilization
and new discards during the complaint window. Give the backbone team the
circuit, time range and graph if the symptoms affect the whole hall.

If complaints come from one floor and the uplink has headroom, give the
wireless team the AP identifier, its latest MacTrack observation and the
access-port error graph. A learned MAC on a trunk may be several hops
away from the AP. Follow the downstream switch inventory before sending
someone to a closet. Controller tunneling and client address randomization
can also limit what the wired forwarding table reveals.

## Verify departmental access

Give a departmental test account access to the hall graphs it supports.
Test an allowed graph, a different department's graph by direct URL, and
the map as that user. Keep address history available only to authorized
staff. Repeat a [test alert and recovery](Test-Alert-Delivery.md) before
using the rule during registration week. Record the responsible team and
the last verified port mapping with the handover.

---

Copyright (c) 2004-2026 The Cacti Group
