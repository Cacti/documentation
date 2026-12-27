# Aggregate Templates

## Aggregate Overview

Create an aggregate template to compare the same measurement across
devices. For example, use two traffic graphs based on the same graph
template. Confirm that both show the same units before adding totals.

Open **Console > Templates > Aggregate**. Create a template for the shared
graph template, then [create an aggregate](Aggregates.md) from the two
graphs. Changes to the template affect attached aggregates with
**Propagation Enabled**. Check this setting before editing a shared template.

## Aggregate Template Interface

Choose the source graph template and name the aggregate template so readers
can identify the measurement and layout.

![Aggregate Templates](images/aggregate-templates.png)

Use **Prefix** to identify each member in the legend. Choose a device,
query or input variable from **Prefix Replacement Values**. Preview two
members to confirm the labels distinguish them.

Choose **Graph Types** according to whether you want to compare individual
lines or display a cumulative stack.

- **Keep Graph Types** - No transformation will occur. All `AREA`, `LINE`, and
  `STACKS` will be unchanged.
- **Keep Type and STACK** - Cacti keeps the types but stacks all data. A
  `LINEX` item becomes `LINEX:STACK`.
- **Convert to AREA/STACK Graph** - All `LINEX` items are converted to `AREA`
  and stacked.
- **Convert to LINE1 Graph** - All **Graph Items** are converted to `LINE1`.
- **Convert to LINE2 Graph** - All **Graph Items** are converted to `LINE2`.
- **Convert to LINE3 Graph** - All **Graph Items** are converted to `LINE3`.
- **Convert to LINE1/STACK Graph** - All **Graph Items** are converted to
  `LINE1` and stacked.
- **Convert to LINE2/STACK Graph** - All **Graph Items** are converted to
  `LINE2` and stacked.
- **Convert to LINE3/STACK Graph** - All **Graph Items** are converted to
  `LINE3` and stacked.

Choose which legend entries to show under **Totaling**.

- **No Totals** shows the member values without a sum.
- **Print All Legend Items** includes the selected entries and totals.
- **Print Totaling Legend Items Only** shows only the totals.

Under **Total Type**, choose **Total Similar Data Sources** to group series
by internal name. This keeps `traffic_in` separate from `traffic_out`.
Choose **Total All Data Sources** only when a combined figure is useful.
Set **Prefix for GPRINT Totals** to label the result.

Use **Reorder Type** to keep the existing order, group by data source
then graph, group by graph then data source, or use the base graph order.

![Aggregate template general options](images/aggregate-templates-edit1.png)

Under **Graph Template Items**, use **Skip** to omit an item and **Total**
to include it in a sum. Assign a [color template](Color-Templates.md) to
each series that needs a color rotation.

![Aggregate Templates Edit Canvas Options](images/aggregate-templates-edit2.png)

Override the common [graph settings](Graph-Templates.md) where necessary.
For example, check the upper limit after stacking several series.

![Aggregate Templates Edit Common Options](images/aggregate-templates-edit3.png)

![Aggregate template scaling options](images/aggregate-templates-edit4.png)

![Aggregate Templates Edit Grid Options](images/aggregate-templates-edit5.png)

![Aggregate Templates Edit Axis Options](images/aggregate-templates-edit6.png)

![Aggregate Templates Edit Legend Options](images/aggregate-templates-edit7.png)

## Summary

Compare the aggregate with its two member graphs over the same time range.
If an expected line is missing, check membership and **Skip**. If a total
is too high, check the selected series and grouping before adding members.

---

Copyright (c) 2004-2026 The Cacti Group
