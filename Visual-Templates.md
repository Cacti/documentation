# Trace a template change

Check which settings are shared before editing a live graph. Trace a
measurement from its data template to the inputs and items in the graph
template.

[Visual guide](Visual-Guide.md) · Cacti 1.2.32 maintenance · Emerald

- [Locate the data definition](#locate-the-data-definition)
- [Inspect a load series](#inspect-a-load-series)
- [Review a reusable disk definition](#review-a-reusable-disk-definition)
- [Determine the scope of an edit](#determine-the-scope-of-an-edit)
- [Read the item order](#read-the-item-order)
- [Inspect the first area](#inspect-the-first-area)
- [Trace a shared input](#trace-a-shared-input)
- [Read a stacked disk graph](#read-a-stacked-disk-graph)
- [Check the traffic units](#check-the-traffic-units)
- [Plan a combined graph](#plan-a-combined-graph)

## Locate the data definition

Find the template by its measurement and inspect its input method. Similar
names can refer to scripts, SNMP or indexed queries.

![Measurement name → Data template → Collection method][map-data-templates]

![Data template list][screen-data-templates]

[Read more about Data Source Templates][ref-data-templates]

## Inspect a load series

Use a gauge for load so the graph shows the sampled level. On Linux, the
third load average from `uptime` covers 15 minutes. The bundled script
`scripts/loadavg_multi.pl` calls this output `10min`. Keep that field
mapped to `load_15min` in the Unix - Load Average template.

![15-minute Linux load → 10min script output → load_15min][map-load-template]

![Unix load data template][screen-load-template]

[Read more about Data Source Templates][ref-load-template]

## Review a reusable disk definition

The template defines the items that partitions share. When you create a graph,
select the partition from the device's query results.

![Hard Drive Space → Free space item and Used space item][map-disk-template]

![Hard Drive Space data template][screen-disk-template]

[Read more about Data Source Templates][ref-disk-template]

## Determine the scope of an edit

Review the graphs that use the template before changing shared settings. If
only some devices need the change, consider a separate template for that group.

![Who needs the change? One graph → Check per-graph fields, Every instance →
Review the template][map-graph-templates]

![Graph templates and usage][screen-graph-templates]

[Read more about Graph Templates][ref-graph-templates]

## Read the item order

Read the items in order. Drawing items build the plot, while GPRINT items add
numbers to the legend. Check both after changing the template.

![First area → Stacked areas → Legend values][map-graph-items]

![Load Average graph template][screen-graph-items]

[Read more about Graph Templates][ref-graph-items]

## Inspect the first area

Check the data source, consolidation function and drawing type together.
Switching from average to maximum changes what each point in the area
represents.

![Source and function and Color and drawing type → One plotted
area][map-graph-item]

![One-minute graph item][screen-graph-item]

[Read more about Graph Templates][ref-graph-item]

## Trace a shared input

Check which items use this input. The colored area and its Current, Average and
Maximum values should all refer to the same measurement.

![1 Minute Data Source → Drawing item and Related legend
items][map-graph-input]

![One-minute item input][screen-graph-input]

[Read more about Graph Templates][ref-graph-input]

## Read a stacked disk graph

Trace the first area and the area stacked above it. Each band's thickness
represents one series. The top boundary shows their combined value.

![Used area → Add free area → Capacity boundary][map-disk-items]

![Available Disk Space template][screen-disk-items]

[Read more about Graph Templates][ref-disk-items]

## Check the traffic units

Check the conversion for each direction. If the source already reports bits per
second, multiplying by eight will overstate the traffic.

![Octets per second → Multiply by eight → Bits per second][map-traffic-items]

![Interface traffic template][screen-traffic-items]

[Read more about Graph Templates][ref-traffic-items]

## Plan a combined graph

Choose the source graph template first. Check that the contributing graphs use
compatible units and represent the intended traffic directions.

![Compatible graph items and Common units → Aggregate template][map-aggregate]

![New aggregate template][screen-aggregate]

[Read more about Aggregate Templates][ref-aggregate]

[Next guide · Check calculations and legends](Visual-Presets.md)

[map-data-templates]: images/guide/data-templates.svg
[screen-data-templates]: images/guide/data-templates.png
[ref-data-templates]: Data-Source-Templates.md
[map-load-template]: images/guide/load-template.svg
[screen-load-template]: images/guide/load-template.png
[ref-load-template]: Data-Source-Templates.md
[map-disk-template]: images/guide/disk-template.svg
[screen-disk-template]: images/guide/disk-template.png
[ref-disk-template]: Data-Source-Templates.md
[map-graph-templates]: images/guide/graph-templates.svg
[screen-graph-templates]: images/guide/graph-templates.png
[ref-graph-templates]: Graph-Templates.md
[map-graph-items]: images/guide/graph-items.svg
[screen-graph-items]: images/graph-template-options.png
[ref-graph-items]: Graph-Templates.md
[map-graph-item]: images/guide/graph-item.svg
[screen-graph-item]: images/guide/graph-item.png
[ref-graph-item]: Graph-Templates.md
[map-graph-input]: images/guide/graph-input.svg
[screen-graph-input]: images/guide/graph-input.png
[ref-graph-input]: Graph-Templates.md
[map-disk-items]: images/guide/disk-items.svg
[screen-disk-items]: images/guide/disk-items.png
[ref-disk-items]: Graph-Templates.md
[map-traffic-items]: images/guide/traffic-items.svg
[screen-traffic-items]: images/guide/traffic-items.png
[ref-traffic-items]: Graph-Templates.md
[map-aggregate]: images/guide/aggregate.svg
[screen-aggregate]: images/guide/aggregate.png
[ref-aggregate]: Aggregate-Templates.md

---

Copyright (c) 2004-2026 The Cacti Group
