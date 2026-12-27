# Map inputs to graph values

A data input method tells Cacti how to obtain values. A data query lets you
select which indexed objects to graph. Follow the field names through both
layers.

[Visual guide](Visual-Guide.md) · Cacti 1.2.32 maintenance · Emerald

- [Select a collection method](#select-a-collection-method)
- [Inspect a multi-value script](#inspect-a-multi-value-script)
- [Match an output name](#match-an-output-name)
- [Check a script argument](#check-a-script-argument)
- [Check a disk input](#check-a-disk-input)
- [Choose a query by object](#choose-a-query-by-object)
- [Trace the disk query](#trace-the-disk-query)
- [Find a graph type for a port](#find-a-graph-type-for-a-port)
- [Match disk fields](#match-disk-fields)
- [Separate errors from discards](#separate-errors-from-discards)

## Select a collection method

Decide whether the input returns a single set of measurements or lists objects
such as ports. A query that lists objects needs an index to identify each one.

![Single measurement → Script or SNMP value, Repeated objects → Indexed
method][map-methods]

![Method list and input types][screen-methods]

[Read more about Data Input Methods][ref-methods]

## Inspect a multi-value script

Read the command and its three named outputs. Run the script as the collector
account and compare the returned field names with those in the editor.

![One script run → Short load average and Longer load
averages][map-load-script]

![Unix load script and output fields][screen-load-script]

[Read more about Data Input Methods][ref-load-script]

## Match an output name

Compare the machine-readable field name with the script output. The friendly
label helps an operator recognize the value in the editor.

![Script output name → Output field → Data source item][map-output-field]

![One-minute output field][screen-output-field]

[Read more about Data Input Methods][ref-output-field]

## Check a script argument

Check which value replaces the input placeholder and which units the script
returns. The latency graph measures response time independently of the device's
availability check.

![Device hostname → Ping script → Latency value][map-ping-script]

![Unix ping method][screen-ping-script]

[Read more about Data Input Methods][ref-ping-script]

## Check a disk input

**Unix - Get Free Disk Space** takes a partition and defines one output,
**Kilobytes Free** (`kilobytes`). The bundled `scripts/diskfree.sh` prints
`megabytes` and `percent` instead. Check the output names and units before
using this method. The [first graph example](Visual-Graphs.md) uses the
separate mounted partitions query.

![Selected partition → Unix disk space method → Expected field
(kilobytes)][map-disk-script]

![Unix disk space method][screen-disk-script]

[Read more about Data Input Methods][ref-disk-script]

## Choose a query by object

Choose the query by the object you want to enumerate. Check the associated
graph types before building another query for the same objects.

![Filesystem → Mounted partitions, Network port → Interface
statistics][map-queries]

![Installed queries][screen-queries]

[Read more about Data Queries][ref-queries]

## Trace the disk query

Check the XML path and input method. Then confirm that the Disk Space entry
points to the graph template you expect.

![Query XML → Partition rows → Disk Space mapping][map-mount-query]

![Mounted partitions query][screen-mount-query]

[Read more about Data Queries][ref-mount-query]

## Find a graph type for a port

You can graph several measurements for one interface. Choose the association
that reads the counters you need.

![Interface index → Traffic counters and Errors and discards][map-port-query]

![Interface statistics associations][screen-port-query]

[Read more about Data Queries][ref-port-query]

## Match disk fields

Follow each output to its data source item. Review suggested names separately,
since a graph title can look correct even when two fields are reversed.

![Available blocks → Free space series, Used blocks → Used space
series][map-disk-mapping]

![Disk Space association][screen-disk-mapping]

[Read more about Data Queries][ref-disk-mapping]

## Separate errors from discards

Check both the direction and counter type. An outbound discard and an inbound
error describe different events, even if they appear on the same graph.

![Interface counters → Input and output errors and Input and output
discards][map-port-mapping]

![Errors and discards association][screen-port-mapping]

[Read more about Data Queries][ref-port-mapping]

[Next guide · Trace a template change](Visual-Templates.md)

[map-methods]: images/guide/methods.svg
[screen-methods]: images/guide/methods.png
[ref-methods]: Data-Input-Methods.md
[map-load-script]: images/guide/load-script.svg
[screen-load-script]: images/guide/load-script.png
[ref-load-script]: Data-Input-Methods.md
[map-output-field]: images/guide/output-field.svg
[screen-output-field]: images/guide/output-field.png
[ref-output-field]: Data-Input-Methods.md
[map-ping-script]: images/guide/ping-script.svg
[screen-ping-script]: images/guide/ping-script.png
[ref-ping-script]: Data-Input-Methods.md
[map-disk-script]: images/guide/disk-script.svg
[screen-disk-script]: images/guide/disk-script.png
[ref-disk-script]: Data-Input-Methods.md
[map-queries]: images/guide/queries.svg
[screen-queries]: images/guide/queries.png
[ref-queries]: Data-Queries.md
[map-mount-query]: images/guide/mount-query.svg
[screen-mount-query]: images/guide/mount-query.png
[ref-mount-query]: Data-Queries.md
[map-port-query]: images/guide/port-query.svg
[screen-port-query]: images/guide/port-query.png
[ref-port-query]: Data-Queries.md
[map-disk-mapping]: images/guide/disk-mapping.svg
[screen-disk-mapping]: images/guide/disk-mapping.png
[ref-disk-mapping]: Data-Queries.md
[map-port-mapping]: images/guide/port-mapping.svg
[screen-port-mapping]: images/guide/port-mapping.png
[ref-port-mapping]: Data-Queries.md

---

Copyright (c) 2004-2026 The Cacti Group
