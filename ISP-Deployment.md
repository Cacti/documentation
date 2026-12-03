# Deploy Cacti for a telecommunications or Internet service provider

Use an initial point of presence (PoP) with one transit link, one customer
handoff and a known traffic source. This pilot answers three different
questions: how much traffic passed, what contributed to it, and which team
should investigate. Follow the [multi-site rollout](Multi-Site-Deployment.md)
for collector placement, permissions and plugin installation.

## Measure transit and peering capacity

1. Poll the edge router from the PoP management network. Apply the
   appropriate device template and run the interface data query. Match the
   interface alias to the circuit inventory before creating graphs. Record
   the circuit ID, provider, committed rate, port speed and interface name.
2. Select 64-bit traffic counters on high-speed interfaces supporting
   SNMPv2c or SNMPv3. Add separate error and discard graphs where available.
   A physical port speed can exceed the contracted circuit rate. Use the
   contract rate when deciding when to open a capacity ticket.
3. Compare a graph interval with the router's counters over the same
   interval. For an octet counter, bits per second is the change in octets
   times eight divided by elapsed seconds. Discard comparison intervals that
   span a counter reset. Check inbound and outbound separately.
4. Install [Thold](Plugin-Thold.md) in `plugins/thold`. Under
   **Management > Notification Lists**, create a NOC test list. Under
   **Management > Thresholds**, add a high threshold for the chosen data
   source. Check whether the source stores bytes per second or bits per
   second before entering a value. Set the breach duration from the poll
   interval and the team's tolerance for bursts. Test delivery and recovery
   using a test source before applying the template to customer circuits.

For a 1 Gb/s commitment, 80% is 800 Mb/s, or 100,000,000 bytes/s. These
are example thresholds for the same directional rate. Compare the units
in the actual source and graph before choosing either number.

## Attribute a traffic surge

Use [FlowView](Plugin-Flowview.md) when the router can export a supported
NetFlow or IPFIX format and the team needs to identify traffic contributors.

1. Install `plugins/flowview`, configure its database using the supplied
   example configuration, and choose retention for raw flow records before
   enabling export. Restrict flow access to the authorized operations team.
2. Add a listener under **Console > FlowView > Listeners**. Choose its
   receiving address and UDP port, configure the router exporter to match,
   and permit that exporter through the management firewall. Install and
   start the supplied capture service. Restart it after listener changes.
3. Generate a known transfer between two approved test endpoints. Check
   the listener's last activity and find the exporter, time window and
   endpoints in a report. If nothing arrives, verify the exporter
   destination and listener first. If packets arrive without usable
   records, check the export format and template delivery.
4. Compare the flow report with the interface graph for the same direction
   and window. Sampling, export timing and protocol overhead affect totals.
   Record the sampling configuration when handing a finding to engineering.

## Show an inter-PoP link on a NOC map

Install [Weathermap](Plugin-Weathermap.md) in `plugins/weathermap`. Check
PHP GD, RRDtool and write access to the map configuration and output
directories for their respective service accounts. Grant edit access to the
map maintainer and view access to the NOC. Add one node per PoP and a
link using the monitored interface's inbound and outbound RRD data
sources. Set the link bandwidth and label both ends.

After a poller render, compare the arrow direction, utilization and
timestamp with the underlying graph. If the arrows are reversed, correct
the map's endpoint or data-source order before cloning links. Restrict a
customer-facing view to the agreed circuits and test it as that customer.

## Commission additional handoffs

For each new handoff, repeat the port-to-circuit match, graph check and
test-recipient alert. Keep a record of the expected graph, source units,
threshold, owner and escalation destination. After a router replacement
or interface reindex, compare the alias and observed traffic again before
using the new samples for capacity decisions.

## Operating procedures

- [Accept and report on an ISP circuit](ISP-Circuit-Acceptance.md)
- [Test the alert path end to end](Test-Alert-Delivery.md)

## Plugin setup references

- [Thold setup][thold-setup]
- [FlowView setup][flowview-setup]
- [Weathermap setup][weathermap-setup]

[thold-setup]:
  <https://github.com/Cacti/plugin_thold/blob/9f0db680e88b5302d504d11db35d742ba69d53e4/README.md>
[flowview-setup]:
  <https://github.com/Cacti/plugin_flowview/blob/149423a516dff7aa3730bd2f158b607338365681/README.md>
[weathermap-setup]:
  <https://github.com/Cacti/plugin_weathermap/blob/939fde8cb818ea995f8f382eb54da28fa2949c60/README.md>

---

Copyright (c) 2004-2026 The Cacti Group
