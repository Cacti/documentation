# Data Source Templates

A data source template, also called a Data Template, describes how Cacti
stores the values that the poller collects. This page helps you choose the
data input method and the data source type, and set the item fields. A graph
template then reads the values from the data source items of the template.

A data source holds the values that the poller collects from a device, for
example the incoming traffic of an interface. The template tells Cacti which
type of data to expect. You can also associate a data source template with a
data query.

Choose the **Data Input Method** first:

- Select **Get SNMP Data** for a single OID that does not change, for example
  the CPU usage of a device. This method has no index.
- Select **Get SNMP Data (Indexed)** for data that has one value per row, for
  example the traffic of each interface. Cacti queries the device to find the
  index of each interface. See [Data Queries](Data-Queries.md).

Then set the data source type. The most common types are `GAUGE` and `COUNTER`.
These types come from RRDtool. The sections below describe the types that Cacti
offers. For more information, see the [RRDtool create
documentation](https://oss.oetiker.ch/rrdtool/doc/rrdcreate.en.html).

Each data source item has these fields:

| Field | Description |
| ----- | ----------- |
| Internal Data Source Name | The name of the item in the RRD file. The default is `ds`. |
| Minimum Value | The lowest value that RRDtool accepts. Enter `U` for no minimum. The default is `0`. |
| Maximum Value | The highest value that RRDtool accepts. Enter `U` for no maximum. The default is `U`. |
| Data Source Type | One of the types below. |
| Heartbeat | The maximum number of seconds between updates before RRDtool stores unknown data. The default is `600`, which is two 300-second intervals. |
| Output Field | The field of the data input method whose value Cacti stores in this item. |

## GAUGE

GAUGE is for things like temperatures or number of people in a room or the value
of a RedHat share.

## COUNTER

COUNTER is for continuous incrementing counters like the ifInOctets counter in a
router. The COUNTER data source assumes that the counter never decreases, except
when a counter overflows. The update function takes the overflow into account.

The counter is stored as a per-second rate. When the counter overflows, RRDtool
checks if the overflow happened at the 32bit or 64bit border and acts
accordingly by adding an appropriate value to the result.

## DCOUNTER

Requires RRDtool 1.5 or later to create the RRD file. Cacti lists this type
for every RRDtool version and does not hide it on older versions.

DCOUNTER is the same as COUNTER, but for quantities expressed as
double-precision floating-point numbers. Use it to track quantities that
increment by non-integer numbers, for example the number of seconds that a
routine took to run or the total weight that a machine processed.

The only substantial difference is that DCOUNTER can either be upward counting
or downward counting, but not both at the same time. The current direction is
detected automatically on the second non-undefined counter update and any
further change in the direction is considered a reset. The new direction is
determined and locked in by the second update after reset and its difference to
the value at reset.

## DERIVE

DERIVE will store the derivative of the line going from the last to the current
value of the data source. This can be useful for gauges, for example, to measure
the rate of people entering or leaving a room. Internally, derive works exactly
like COUNTER but without overflow checks. So if your counter does not reset at
32 or 64 bit you might want to use DERIVE and combine it with a MIN value of 0.

## DDERIVE

Requires RRDtool 1.5 or later to create the RRD file. Cacti lists this type
for every RRDtool version and does not hide it on older versions.

DDERIVE is the same as DERIVE, but for quantities expressed as
double-precision floating-point numbers.

> **NOTE**: on COUNTER vs DERIVE
>
> by Don Baarda <don.baarda@baesystems.com>
>
> If you cannot tolerate ever mistaking the occasional counter reset for a
> legitimate counter wrap, and would prefer "Unknowns" for all legitimate
> counter wraps and resets, always use DERIVE with min=0. Otherwise, using
> COUNTER with a suitable max will return correct values for all legitimate
> counter wraps, mark some counter resets as "Unknown", but can mistake some
> counter resets for a legitimate counter wrap.
>
> For a 5 minute step and 32-bit counter, the probability of mistaking a counter
> reset for a legitimate wrap is arguably about 0.8% per 1Mbps of maximum
> bandwidth. This equates to 80% for 100Mbps interfaces, so for high
> bandwidth interfaces and a 32bit counter, DERIVE with min=0 is probably
> preferable. If you are using a 64bit counter, just about any max setting will
> eliminate the possibility of mistaking a reset for a counter wrap.

## ABSOLUTE

ABSOLUTE is for counters which get reset upon reading. This is used for fast
counters which tend to overflow. So instead of reading them normally you reset
them after every read to make sure you have a maximum time available before the
next overflow. Another usage is for things you count like number of messages
since the last update.

## COMPUTE

RRDtool supports computed data sources using an RPN expression derived from
other data sources in the same file. That is distinct from a graph-time CDEF.

The current Cacti type list includes `COMPUTE`, but the ordinary data-template
editor has no expression field and the normal RRD creation path emits the
heartbeat/minimum/maximum form used by collected data sources. That form is not
a valid COMPUTE definition. Do not select it for a new data source through this
workflow. Use a [CDEF](CDEFs.md) for graph-time calculations, or an explicitly
managed external RRD workflow when persistent computed data is required.
Advanced RRD/XML helpers do not supply the missing template editor and creation
support.

![Data-Source-Templates](images/datasource-template-create.png)

You can use variables in the name of the data source. See
[Variables](Variables.md) for the list.

![Data-Source-Templates](images/datasource-template.png)

What is also an important setting is the internal data source name. This will
be used to associate the data source with the graph template. The template
editor accepts 1–19 letters, digits, or underscores. Use a recognizable name,
such as `traffic_in`. Do not rename an existing item without also planning the
matching RRD file change; a metadata edit alone does not rename the stored
series.

![Data-Source-Templates](images/datasource-template2.png)

---

Copyright (c) 2004-2026 The Cacti Group
