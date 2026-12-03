# Graph Proxmox external storage usage

When a storage pool is missing from the host disk query, first run
`pvesm status` on the Proxmox host using an authorized account. Identify
the storage name and its utilization column. A local filesystem graph can
represent a different volume from the external pool.

1. Have the host administrator expose one numeric utilization value for
   the selected pool through the approved monitoring agent. For Net-SNMP,
   see the [SNMP extension walkthrough][extend]. Return no measurement
   when the pool is absent or the command fails. Zero is a valid reading.
2. From the assigned Cacti collector, query the instance for that pool
   with its read-only credentials. Compare the numeric result with
   `pvesm status` from the same collection interval.
3. [Graph the single OID](Graph-a-Single-SNMP-OID.md) as a gauge in
   percent. Include the pool name in the graph title. Repeat the comparison
   after another poll and check how the graph displays a missing sample.

Use a distinct instance and graph for each storage pool. If the agent
cannot read a pool, confirm its permissions with the host administrator.

[extend]: How-To-SNMP-Custom-Script.md

---

Copyright (c) 2004-2026 The Cacti Group
