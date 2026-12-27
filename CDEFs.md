# CDEFs

## Background

Use a CDEF to calculate a new series from the values in a graph. For
example, convert bytes per second to bits per second by multiplying every
sample by eight. The RRD file retains the original units. Use a
[VDEF](VDEFs.md) for a single result over the graph's time range.

## CDEF Interface

Open **Console > Presets > CDEFs**. Inspect **Turn Bytes into Bits** or
duplicate an existing formula to experiment. You cannot delete a CDEF
while a graph or template uses it.

![CDEF list and actions](images/cdefs.png)

Cacti evaluates items in order using RRDtool's reverse Polish notation
(RPN). Put the operands before the operator. For the byte conversion, use
the following three items in order.

1. Choose **Special Data Source** and **Current Graph Item Data Source**.
2. Add **Custom String** with the value `8`.
3. Add **Operator** and choose multiplication (`*`).

![Ordered items in a CDEF](images/cdefs-edit1.png)

Assign the CDEF to the graph item and to the legend items that should use
the same units. Update the axis label. A source reading of 125 bytes per
second should appear as 1,000 bits per second. If the legend still shows
125, inspect its CDEF selection.

| Item type | Use |
| --- | --- |
| Function | Apply an RRDtool function to values on the stack. |
| Operator | Perform arithmetic such as addition or multiplication. |
| Another CDEF | Reuse a calculation. |
| Special Data Source | Insert a value from the graph, source or poller. |
| Custom String | Enter a constant or expression fragment. |

![Choose a CDEF item type](images/cdefs-edit3.png)

## Special Data Sources

Select **Special Data Source** to use the current graph item's value,
combine several series or inspect the graph limits.

Name | Description
--- | ---
Current Graph Item Data Source | The value of the Data Source associated with the Graph Item
Current Graph Item Polling Interval | This value is otherwise known as the Step in RRDtool terminology
All Data Sources (Do not Include Duplicates) | The total of all Data Sources removing any duplicate DEF's
All Data Sources (Include Duplicates) | Add the values from all the Data Sources whether or not they are duplicated
All Similar Data Sources (Do not Include Duplicates) | Adds distinct series with the same internal name, such as `traffic_in`
All Similar Data Sources (Do not Include Duplicates) Polling Interval | The max of the poller intervals returned from all similar Data Sources
All Similar Data Sources (Include Duplicates) | Add the values from all similar Data Sources whether or not they are duplicated
Current Data Source Item: Minimum Value | The RRDtool minimum value of the Current Data Source
Current Data Source Item: Maximum Value | The RRDtool maximum value of the Current Data Source
Current Data Source Item: Least Squares Line Function | The RRDtool LSLINT, LSLSLOPE and LSLCORREL set as a least squares line
Current Data Source Item: Least Squares Line Y-intercept | The y-intercept of the least squares line for the Current Data Source
Current Data Source Item: Least Squares Line Slope | The slope of the least squares line for the Current Data Source
Current Data Source Item: Least Squares Line Correlation Coefficient | The correlation coefficient of that least squares line
Graph: Lower Limit | The lower Limit of the Graph
Graph: Upper Limit | The upper Limit of the Graph
Count of All Data Sources (Do not Include Duplicates) | The total count of all Data Sources without Duplication
Count of All Data Sources (Include Duplicates) | The total count of all Data Sources including Duplicates
Count of All Similar Data Sources (Do not Include Duplicates) | The total count of Data Sources with the same RRDtool Data Source Name, counted once each
Count of All Similar Data Sources (Include Duplicates) | The total count of Data Sources with the same RRDtool Data Source Name, including Duplicates

![Choose a special data source](images/cdefs-edit2.png)

## CDEF Functions

Compare the [worked examples](Visual-Presets.md) with the
[RRDtool CDEF tutorial](https://oss.oetiker.ch/rrdtool/tut/cdeftutorial.en.html).
The [RPN reference](https://oss.oetiker.ch/rrdtool/doc/rrdgraph_rpn.en.html)
lists the operands and order required by each function.

---

Copyright (c) 2004-2026 The Cacti Group
