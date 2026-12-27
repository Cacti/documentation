# Automation Graph Rules

A graph rule selects devices and then selects rows from a data query.
For example, a rule can create traffic graphs only for active interfaces
on routers at a particular site.

![Graph rules in processing order](images/automation-graph-rules.png)

## Select devices and rows

1. Open **Console > Automation > Graph Rules**. Add a rule for the
   interface query and choose the graph type. Check that a representative
   device returns rows for this [data query](Data-Queries.md).

![Rule name, query and graph type](images/automation-graph-rules-edit1.png)

2. Limit the device selection to the intended group. Verify the scope
   with **Show Matching Devices**.

![Criteria that select devices](images/automation-graph-rules-edit2.png)

![Devices that meet the rule criteria](images/automation-graph-rules-edit4.png)

3. Match the cached value of `ifOperStatus` for interfaces that are up.
   If both operational and administrative state must be up, also test
   `ifAdminStatus`. Inspect the actual query output before entering a value.

![Criteria for interface rows](images/automation-graph-rules-edit3.png)

4. Check **Show Matching Objects** for a known active interface and
   an interface that should be excluded.

![Query rows selected by the graph rule](images/automation-graph-rules-edit5.png)

After the rule runs, check [Graphs](Graphs.md) for the device and verify
that new samples appear. If there are no matches, inspect the device
selection first, then check the cached query fields and index.

---

Copyright (c) 2004-2026 The Cacti Group
