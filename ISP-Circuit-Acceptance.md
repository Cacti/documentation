# Accept an ISP circuit and produce its first monthly report

Start with the [ISP deployment guide](ISP-Deployment.md) to collect the
interface counters. Before accepting a circuit, agree with the customer
on its identifier, endpoints, committed rate, measurement direction,
sampling interval, reporting time zone and treatment of missing data.
Record the physical port speed separately from the service commitment.

## Match the handoff to the graph

1. Record the router, interface name and alias, interface index, collector,
   graph ID and data source IDs. Define inbound and outbound from the
   monitored router's perspective. A customer can use the opposite labels.
2. Read the 64-bit ingress and egress octet counters from the assigned
   collector at two known times. Compare each change with the graph over
   that interval. If the router or counters reset, repeat with a clean pair.
3. Use a known test transfer where permitted to check the direction.
   Confirm that the graph title identifies the circuit and its units.
   Sign in as a customer-scoped user and verify that only the intended
   graph is available.
4. After a line-card change, router replacement or reindex, repeat the
   match against the circuit inventory. Save the old and new identifiers,
   data-source mapping and change time. Keep the earlier graph available
   when a replacement produces a new series.

## Build the reporting series

Use equally spaced, completed rate samples for the agreed billing window,
for example five-minute average bits per second. For an RRD containing
octets per second, multiply by eight once. Record the archive resolution
actually returned by RRDtool. An older month retained only as hourly
averages cannot reproduce five-minute peaks. Check the
[data profile](Data-Profiles.md) before promising a reporting resolution.

Align the start and end to interval boundaries. State whether the end
timestamp denotes the interval just completed. Generate the complete
expected timestamp grid for the chosen month and time zone, then match
both directions to it. Flag missing records, unknowns, duplicate times
and counter resets. Keep zero traffic as a valid measurement. Record
coverage and the agreement's minimum coverage rule before computing a
reportable result.

## Verify a 95th percentile by hand

This exercise uses 21 five-minute slots, of which 20 have valid readings
in both directions. The example policy excludes the missing pair, ranks
each direction independently using nearest rank, and takes the larger
directional result. Use the method in the actual service agreement.

Run this small verification example with Python 3. Values are in Mb/s.
The list positions are consecutive five-minute slots in the same order.

```python
from math import ceil

inbound = list(range(10, 200, 10)) + [900, None]
outbound = [700] + list(range(95, 0, -5)) + [None]
pairs = [(i, o) for i, o in zip(inbound, outbound)
         if i is not None and o is not None]

def nearest_rank_95(values):
    ordered = sorted(values)
    return ordered[ceil(0.95 * len(ordered)) - 1]

rx = nearest_rank_95(i for i, _ in pairs)
tx = nearest_rank_95(o for _, o in pairs)
print(len(pairs), len(inbound), rx, tx, max(rx, tx))
```

Expected output is `20 21 190 95 190`. Coverage is 20/21, or 95.24%.
The 19th of 20 sorted inbound readings is 190 Mb/s. The outbound result
is 95 Mb/s. The chosen result is 190 Mb/s, or 95% of a 200 Mb/s commitment.
If the contract requires 99% coverage, flag this example as incomplete.
Do not turn its missing slot into zero to pass a reporting threshold.

Taking the larger direction at each timestamp *before* ranking gives
700 Mb/s for the same data. The two peaks occurred in different slots.
Write the agreed order of operations on the report so another operator
can reproduce the calculation.

## Hand over the first report

Include the circuit ID, graph IDs, reporting window and time zone,
observed interval, expected and valid slots, exclusions, directional
results, chosen rule, commitment, and any equipment changes. Retain the
input export and calculation with the report. Have a second operator
recalculate the sample above and one circuit from the actual export before
releasing a customer report.

---

Copyright (c) 2004-2026 The Cacti Group
