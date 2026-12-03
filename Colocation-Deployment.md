# Deploy Cacti for a data center or colocation provider

Commission one rack with two network uplinks and documented power feeds.
The NOC needs to see each path independently. A tenant needs access to
its contracted circuits, while facilities owns the authoritative power
readings. Start with two test tenants so access boundaries can be checked
before sharing any production graphs.

## Map the rack to its power sources

1. Record the rack, tenant, circuit IDs, feed labels, upstream UPS IDs
   and monitored network interfaces. Ask facilities whether a UPS serves
   several racks and which meter measures each tenant feed. Store the
   mapping and the date it was verified.
2. Install [APC UPS](Plugin-Apcupsd.md) in `plugins/apcupsd` and enable
   it. For a supported SNMP UPS, create the Cacti device with read-only
   credentials first. In UPS management add an **SNMP Based** entry,
   select that device, **Poller ID** and **Site Name**, then enable it.
   For an existing apcupsd or NUT service, select the corresponding UPS
   type and configure the approved service address.
3. After a poll, compare line state, load percentage, battery condition
   and runtime with the UPS management display for the same timestamp.
   Record which fields the model supplies. The plugin's estimated watts
   can be derived from nominal watts and load percentage. Label those
   values as estimates and retain the units of the source.
4. Where per-rack or per-tenant power is required, graph the assigned
   PDU outlet or feed meter with its verified unit and multiplier. Use
   actual metered energy and the contractual measurement point for
   billing. A shared UPS load percentage cannot identify tenant usage.

For example, a UPS rated at 4,000 W and reporting 60% load gives an
estimated 2,400 W for its entire load. Another rack on that UPS prevents
attribution of the 2,400 W to the pilot rack. Ask facilities to confirm
the allowable load and redundancy policy for each feed. Validate the
monitoring against readings while the production feeds stay energized.

## Monitor redundant uplinks independently

- Assign each interface to its circuit and physical path. Create
  separate inbound and outbound traffic graphs, errors and discards.
  Compare the interface alias, speed and fresh samples with the device.
- Enable [Thold](Plugin-Thold.md) and create a NOC notification list and
  a high-usage threshold on each intended data source. Choose limits
  that preserve the agreed headroom. Check whether the stored rate is
  bytes/s or bits/s. Exercise an alert and recovery on a test source.
- If the NOC uses [Weathermap](Plugin-Weathermap.md), register a private
  map with separate links for A and B. Map each direction to its own
  RRD series and configure the link bandwidth. Compare the rendered map
  with the graphs before drawing conclusions from its colors.

Suppose two 10 Gb/s uplinks carry 6 Gb/s and 5 Gb/s in the same direction
over the same interval. If all that traffic had to cross one surviving
10 Gb/s link, the offered load would be 11 Gb/s. Report the 1 Gb/s
shortfall even though each path is below its individual limit. Check the
actual failover design with network engineering. Repeat the calculation
for the opposite direction and for the agreed busy periods.

## Verify tenant visibility before handover

1. Create separate test groups and accounts for Tenant A and Tenant B.
   Under [user permissions](User-Management.md), grant each the required
   graph-viewing realm and its own circuit graphs. Review effective
   graph, device and template grants, including group membership. A
   tenant tree helps navigation, but the graph permissions govern access.
2. Sign in as A. Open an A graph and confirm the expected title and
   series. Try B's graph by direct URL and confirm access is denied.
   Repeat as B for the opposite pair. Verify the NOC account can see
   both. Record graph IDs and results without copying tenant identifiers
   into a shared ticket.
3. Check plugin access separately. Keep the UPS management realm and
   shared NOC maps with authorized staff. If providing a tenant map,
   restrict its viewers and make sure every label and data source on it
   belongs in that tenant's view. Recheck after cloning a map or changing
   group membership.

Deliver the NOC a per-path capacity report and the timestamp of the last
verified UPS readings. Give each tenant its approved circuit report,
measurement units and reporting window. For monthly traffic reporting,
follow [ISP circuit acceptance](ISP-Circuit-Acceptance.md).

---

Copyright (c) 2004-2026 The Cacti Group
