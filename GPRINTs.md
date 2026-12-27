# GPRINT Presets

Use a GPRINT preset to format a number in a graph legend. For example,
a measurement of `1.236` appears as `1.24` with two decimal places.
Changing the format leaves the stored value and plotted line unchanged.

Open **Console > Presets > GPRINTs**. Check the existing formats before
adding one. A preset in use by a graph or graph template cannot be deleted.

![GPRINT names and format strings](images/gprint-presets.png)

Open a preset to inspect its format. For example, the `.2` in `%8.2lf`
requests two decimal places. See the [RRDtool format
reference](https://oss.oetiker.ch/rrdtool/doc/rrdgraph_graph.en.html#PRINT)
for the available conversions.

![Edit a legend format](images/gprint-presets-edit.png)

Select the preset on a graph template's GPRINT item. Preview a graph with
both small and large readings and check the units, alignment and precision.
Cacti includes referenced presets in graph template XML exports.

Compare the printed value with the [calculation and legend](Visual-Presets.md)
for the same time range.

---

Copyright (c) 2004-2026 The Cacti Group
