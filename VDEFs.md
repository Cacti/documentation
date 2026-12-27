# VDEFs

## Background

Use a VDEF to summarize one series over the graph's selected time range.
For example, the maximum of 2, 4 and 6 is 6, and the average is 4. If you
need to transform every point before computing a summary, use a
[CDEF](CDEFs.md) for the transformation.

Open **Console > Presets > VDEFs**. Choose a preset and check its source
and function. Apply it to a graph item, then change the time range to
check that the summary follows the displayed data. See the
[worked examples](Visual-Presets.md).

Cacti assigns variable names (VNAMEs) to graph items. Check these names
in the graph definition when one formula refers to another. RRDtool uses
reverse Polish notation, so the source comes before the function.

## VDEF Interface

Use the built-in maximum, minimum, average, first, last, total and
95th percentile presets as starting points. Duplicate a preset before
experimenting. You cannot delete one while a graph uses it.

![VDEF presets](images/vdefs.png)

The VDEF edit page resembles the CDEF edit page. Unlike CDEFs, a VDEF has
only one **Special Data Source**: **Current Graph Item Data Source**.

![VDEF Edit](images/vdefs-edit1.png)

The image below shows a completed VDEF for the 95th percentile of the
current data source.

![VDEF Item Edit](images/vdefs-edit2.png)

The next two images show the VDEF item types (**Function**, **Special Data
Source**, and **Custom String**) and the list of VDEF functions: `MAXIMUM`,
`MINIMUM`, `AVERAGE`, `STDEV`, `LAST`, `FIRST`, `TOTAL`, `PERCENT`,
`PERCENTNAN`, `LSLSLOPE`, `LSLINT`, and `LSLCORREL`. See the
[RRDtool documentation](https://oss.oetiker.ch/rrdtool/doc/rrdgraph_rpn.en.html)
for examples.

![VDEF Item Edit](images/vdefs-edit3.png)

![VDEF Item Edit](images/vdefs-edit4.png)

---

Copyright (c) 2004-2026 The Cacti Group
