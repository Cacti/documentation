# Plan discovery and check results

Check discovery, matching and graph creation separately. Test with one
authorized device and inspect the objects Cacti creates before applying the
rule to a larger network.

[Visual guide](Visual-Guide.md) · Cacti 1.2.32 maintenance · Emerald

- [Limit a discovery run](#limit-a-discovery-run)
- [Select a device template by rule](#select-a-device-template-by-rule)
- [Limit automatic graph creation](#limit-automatic-graph-creation)
- [Place matching objects](#place-matching-objects)
- [Name an SNMP option set](#name-an-snmp-option-set)
- [Review a template import](#review-a-template-import)
- [Choose what to export](#choose-what-to-export)
- [Check a package before importing](#check-a-package-before-importing)
- [Choose a diagnostic view](#choose-a-diagnostic-view)
- [Investigate one source](#investigate-one-source)

## Limit a discovery run

Enter only the approved network range. Review the schedule and collector before
enabling discovery. The example form has no active target.

![Approved address range → Assigned collector → Discovered
devices][map-network]

![New discovery network][screen-network]

[Read more about Automation Networks][ref-network]

## Select a device template by rule

Match a field that distinguishes this device family. Compare one expected match
and one near miss before relying on the rule.

![Observed device fields → Matching rule → Device template][map-device-rule]

![Device rule editor][screen-device-rule]

[Read more about Automation Device Rules][ref-device-rule]

## Limit automatic graph creation

Start with the query that returns the desired rows. Check both device selection
and row selection to avoid graphing every port on a matching switch.

![Eligible devices and Matching query rows → Selected graph
type][map-graph-rule]

![Graph rule editor][screen-graph-rule]

[Read more about Automation Graph Rules][ref-graph-rule]

## Place matching objects

Choose whether the rule places devices or graphs. Verify the resulting branch
using a reader account after the rule runs.

![Matching object → Tree rule → Target branch][map-tree-rule]

![Tree rule editor][screen-tree-rule]

[Read more about Automation Tree Rules][ref-tree-rule]

## Name an SNMP option set

Name the set for its purpose. Keep credentials out of the name because
operators see it when choosing a set.

![Option set name → Connection options → Discovery network][map-snmp-options]

![New SNMP option set][screen-snmp-options]

[Read more about Automation SNMP Options][ref-snmp-options]

## Review a template import

Choose a file from a trusted source. Preview the import to see which existing
definitions it would change.

![Template XML → Preview changes → Confirm dependencies][map-import]

![XML template import options][screen-import]

[Read more about Template Import][ref-import]

## Choose what to export

Check what the receiving installation already has. An export carries
definitions. Move historical RRD data separately when migrating a server.

![Selected template → Definition only and Include dependencies][map-export]

![Template export and dependencies][screen-export]

[Read more about Template Exporting][ref-export]

## Check a package before importing

Inspect the package contents and source before applying it. A package can
contain supporting files as well as template definitions.

![Package file → Review contents → Import selected items][map-package]

![Package import options][screen-package]

[Read more about Template Import][ref-package]

## Choose a diagnostic view

Inspect the cache first. Record which entries are missing so you can check
whether a rebuild restores them.

![What is missing? An indexed object → Inspect query cache, A scheduled input →
Inspect poller cache][map-utilities]

![System Utilities menu][screen-utilities]

[Read more about System Utilities][ref-utilities]

## Investigate one source

Choose one failing source and a working source on the same collector. Compare
the inputs and file updates to separate device issues from collector failures.

![Select affected source → Run checks → Inspect failed step][map-debug]

![Data source troubleshooting list][screen-debug]

[Read more about Data Source Debugging][ref-debug]

[Next guide · Check access and reporting](Visual-Access.md)

[map-network]: images/guide/network.svg
[screen-network]: images/guide/network.png
[ref-network]: Automation-Networks.md
[map-device-rule]: images/guide/device-rule.svg
[screen-device-rule]: images/guide/device-rule.png
[ref-device-rule]: Device-Rules.md
[map-graph-rule]: images/guide/graph-rule.svg
[screen-graph-rule]: images/guide/graph-rule.png
[ref-graph-rule]: Graph-Rules.md
[map-tree-rule]: images/guide/tree-rule.svg
[screen-tree-rule]: images/guide/tree-rule.png
[ref-tree-rule]: Tree-Rules.md
[map-snmp-options]: images/guide/snmp-options.svg
[screen-snmp-options]: images/guide/snmp-options.png
[ref-snmp-options]: SNMP-Options.md
[map-import]: images/guide/import.svg
[screen-import]: images/guide/import.png
[ref-import]: Import-Template.md
[map-export]: images/guide/export.svg
[screen-export]: images/guide/export.png
[ref-export]: Export-Template.md
[map-package]: images/guide/package.svg
[screen-package]: images/guide/package.png
[ref-package]: Import-Template.md
[map-utilities]: images/guide/utilities.svg
[screen-utilities]: images/guide/utilities.png
[ref-utilities]: System-Utilities.md
[map-debug]: images/guide/debug.svg
[screen-debug]: images/guide/debug.png
[ref-debug]: Data-Debug.md

---

Copyright (c) 2004-2026 The Cacti Group
