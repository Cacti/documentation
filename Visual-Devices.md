# Choose a device and collector

Start with the machine that runs the check. A site describes a location. The
assigned collector determines where the command runs and which addresses it can
reach.

[Visual guide](Visual-Guide.md) · Cacti 1.2.32 maintenance · Emerald

- [Start from the Console](#start-from-the-console)
- [Read a device row](#read-a-device-row)
- [Monitor the collector itself](#monitor-the-collector-itself)
- [Group devices by location](#group-devices-by-location)
- [Record a site](#record-a-site)
- [Check the collector first](#check-the-collector-first)
- [Check a saved device](#check-a-saved-device)
- [Choose the right template](#choose-the-right-template)
- [Check local associations](#check-local-associations)
- [Prepare for an interface graph](#prepare-for-an-interface-graph)

## Start from the Console

Use the cactus icon to return to the Console. Open Management to change an
existing object or use Graphs to inspect measurements.

![Console → Configure objects and View graphs][map-console]

![Main Console][screen-console]

[Read more about Navigating the Cacti User Interface][ref-console]

## Read a device row

Select the graph count and the data source count to open the two lists.
Core Linux has more data sources than graphs because its memory graph
uses two sources.

![Core Linux → 6 graphs and 7 data sources][map-inventory]

![Device status and counts][screen-inventory]

[Read more about Device Management][ref-inventory]

## Monitor the collector itself

Use the loopback address only to monitor the collector itself. The Local Linux
Machine scripts collect data from the collector even if you enter a different
hostname.

![Main Poller → 127.0.0.1 → Local scripts][map-local-device]

![Local Linux Machine settings][screen-local-device]

[Read more about Device Management][ref-local-device]

## Group devices by location

Use the device count to check an assignment. A site can contain devices polled
by different collectors.

![Sites → Core and Edge][map-sites]

![Site inventory][screen-sites]

[Read more about Site Management][ref-sites]

## Record a site

Give the site a recognizable name. Enter its coordinates only if you know the
location. A new record may show zeros for both latitude and longitude.

![Site name → Inventory label, Coordinates → Physical
position][map-site-record]

![Core site details][screen-site-record]

[Read more about Site Management][ref-site-record]

## Check the collector first

The lab collector has yet to run. If several unrelated devices stop updating at
once, check whether they share a collector and when it last ran.

![No recent poll? One device → Check its input, Many devices → Check the
collector][map-collectors]

![Data collector status][screen-collectors]

[Read more about Data Collectors][ref-collectors]

## Check a saved device

Reopen the device and scroll to the associated templates and queries. Check the
status and row count for each query before creating graphs.

![Device record → Template links → Query results][map-saved-device]

![Saved Core Linux device][screen-saved-device]

[Read more about Device Management][ref-saved-device]

## Choose the right template

Choose a template that uses a collection method the device supports. A local
script and a remote SNMP query can produce similar graphs for different
machines.

![Collector host → Local Linux Machine, Remote switch → Generic SNMP
Device][map-device-templates]

![Device template list][screen-device-templates]

[Read more about Device Templates][ref-device-templates]

## Check local associations

Check the list of graph templates first. Partition graphs also need rows from
the mounted partitions query.

![Local Linux Machine → Load and processes and Mounted
partitions][map-linux-template]

![Local Linux Machine associations][screen-linux-template]

[Read more about Device Templates][ref-linux-template]

## Prepare for an interface graph

Check for the interface query in the template. On the device, confirm the agent
returns the expected port before choosing its traffic graph.

![Generic SNMP Device → Interface statistics → Select a
port][map-snmp-template]

![Generic SNMP Device associations][screen-snmp-template]

[Read more about Device Templates][ref-snmp-template]

[Next guide · Create graphs and publish a tree](Visual-Graphs.md)

[map-console]: images/guide/console.svg
[screen-console]: images/navigation-layout.png
[ref-console]: Navigating-The-User-Interface.md
[map-inventory]: images/guide/inventory.svg
[screen-inventory]: images/device-datasource.png
[ref-inventory]: Devices.md
[map-local-device]: images/guide/local-device.svg
[screen-local-device]: images/new-device.png
[ref-local-device]: Devices.md
[map-sites]: images/guide/sites.svg
[screen-sites]: images/sites.png
[ref-sites]: Sites.md
[map-site-record]: images/guide/site-record.svg
[screen-site-record]: images/guide/site-record.png
[ref-site-record]: Sites.md
[map-collectors]: images/guide/collectors.svg
[screen-collectors]: images/guide/collectors.png
[ref-collectors]: Data-Collectors.md
[map-saved-device]: images/guide/saved-device.svg
[screen-saved-device]: images/navigation-layout-subpanel.png
[ref-saved-device]: Devices.md
[map-device-templates]: images/guide/device-templates.svg
[screen-device-templates]: images/guide/device-templates.png
[ref-device-templates]: Device-Templates.md
[map-linux-template]: images/guide/linux-template.svg
[screen-linux-template]: images/guide/linux-template.png
[ref-linux-template]: Device-Templates.md
[map-snmp-template]: images/guide/snmp-template.svg
[screen-snmp-template]: images/guide/snmp-template.png
[ref-snmp-template]: Device-Templates.md

---

Copyright (c) 2004-2026 The Cacti Group
