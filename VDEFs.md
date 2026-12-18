# VDEFs

## Background

VDEFs in Cacti are a one-to-one analog to VDEFs in RRDtool. Cacti provides
an interface to create and manage them. You can import and export them with
templates. Open them at **Console > Presets > VDEFs**.

A VDEF is a formula that works on the entire data set of the selected time
range, not on a single data point of the RRD file. VDEFs can replace the
Nth Percentile and Bandwidth functions in Cacti with their VDEF equivalents.

Graph items refer to a VDEF through a VNAME. Cacti assigns VNAMES
automatically. To build a complex formula, create the formula in your
**Graph Template** and check the VNAME that Cacti assigns. A simple VDEF is
easy to use.

The formulas use Reverse Polish Notation (RPN), which RRDtool also uses. RPN
puts the operands before the operator and evaluates them with a stack.

## VDEF Interface

The image below shows the VDEFs that Cacti includes by default: Maximum,
Minimum, Average, Last (Current), First, Total: Current Data Source, and
95th Percentage: Current Data Source. Use them as examples for your own VDEFs.

You can Delete or Duplicate a VDEF. As with CDEFs, you cannot delete a VDEF
that a **Graph** uses.

![VDEFS](images/vdefs.png)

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
