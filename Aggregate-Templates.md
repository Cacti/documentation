# Aggregate Templates

## Aggregate Overview

**Aggregate Templates** are a special form of a **Graph Template**. They allow
you to create **Graphs** that combine data from multiple common **Graphs** from
multiple **Devices**, and to manage the resulting **Aggregate Graphs** by adding
and removing elements from other common **Graphs**.

To create **Aggregate Graphs** that are managed through a Template, you first
must create the **Aggregate Template**. Then from the Cacti **Graphs** page, you
can select the **Graphs** that you want used as part of the **Aggregate**. You
then select **Create Aggregate from Template** from the Actions drop-down.

Once you have created your **Aggregate Graphs**, they behave like any other
Cacti Graph. They can be part of a Tree and you can zoom them. You can also
add and remove **Graphs** from an aggregate in a controlled way, which reduces
the effort to maintain them.

If you wish to change settings for **Graphs** managed by the **Aggregate
Template**, make the changes in the **Aggregate Template**. They cascade to
attached **Aggregate Graphs** with **Propagation Enabled**. An aggregate whose
propagation is disabled no longer follows these template settings. See
[Aggregate Graphs](Aggregates.md) for membership and propagation.

## Aggregate Template Interface

The image below shows an Aggregate Template for Traffic.

![Aggregate Templates](images/aggregate-templates.png)

When you edit the **Aggregate Template**, you are presented with an interface
that allows you to define the Graph Canvas as well as its formatting. You
should experiment until you find the mechanism that works best to suit your
needs.

The `Prefix` setting of the **Aggregate Template** provides a pattern that
Cacti applies to the **Aggregate Graph** legend items. You can use any `host`,
`query`, or `input` variable in the `Prefix` to identify each **Graph Item**
uniquely. The **Prefix Replacement Values** list on the edit page, and on the
**Create Aggregate from Template** page, shows the variables that you can use.

There are several `Graph Types` transformations that deal with how `AREA`,
`LINEX` and `STACK` items are handled in the resulting **Aggregate Graph**,
they include:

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

The `Totaling` setting has multiple values. They include:

- **No Totals** - There will be no Summation of Data in the Legend
- **Print All Legend Items** - Means that all Legend Items selected will be
  included with a Total
- **Print Totaling Legend Items Only** - This option means that the Legend will
  total all the Legend items into a single Legend.

The `Total Type` - Will create groupings of common elements on the **Graph**,
and reset stacking rules when a change in the common element occurs. The options
include:

- **Total Similar Data Sources** - Means that you will Total legend items and
  **Data Sources** through similar **Data Source** names, for example
  `traffic_out` and `traffic_in`.
- **Total All Data Sources** - It means that you will sum the values for all
  **Data Sources** regardless of their **Data Source** name.

When using `Total Type`, you are provided an option to additionally prefix your
legends using the `Prefix for GPRINT Totals` with a text value. The default
works in most cases.

The `Reorder Type` will re-order the **Data Sources** within their respective
grouping on the Graph so that they are ordered in a common way, in alphabetic
order. The options include:

- **No Reordering** - Don't make any changes in ordering.
- **Data Source, Graph** - Order by **Data Source** name and then by **Graph**
  name
- **Graph, Data Source** - Order by **Graph** name and then by **Data Source**
  name
- **Base Graph Order** - Focus on the **Graph** name only

![Aggregate template general options](images/aggregate-templates-edit1.png)

The `Graph Template Items` section allows you to either Skip or Total (aka
include) the **Graph Items** in the resulting **Aggregate Graphs**. When you
think about how a resulting **Aggregate** graph will look, there are some
elements that do not result in a good looking **Graph**. In those cases
you will want to remove them from the resulting **Aggregate Graphs**.

The `Color Template` option allows you to use differing Color rotations when
displaying elements on the resulting **Aggregate Graphs**. **Color Templates**
can be added and removed under **Console > Templates > Color**.

![Aggregate Templates Edit Canvas Options](images/aggregate-templates-edit2.png)

The several sections allow you to override any of the common **Graph Template**
elements from the resulting **Aggregate Graph**. This page does not explain
those options here, only let you know that you can override them in your
resulting
**Aggregate Graph**.

![Aggregate Templates Edit Common Options](images/aggregate-templates-edit3.png)

![Aggregate template scaling options](images/aggregate-templates-edit4.png)

![Aggregate Templates Edit Grid Options](images/aggregate-templates-edit5.png)

![Aggregate Templates Edit Axis Options](images/aggregate-templates-edit6.png)

![Aggregate Templates Edit Legend Options](images/aggregate-templates-edit7.png)

## Summary

There are several combinations of options that you can use when working with an
**Aggregate Template**. Some of these options will result in horrible and
unexpected outcomes, so you will have to experiment until you come up with a
desirable **Aggregate Template**.

---

Copyright (c) 2004-2026 The Cacti Group
