# Automation Device Rules

A device rule selects a [device template](Device-Templates.md) from the
identity an SNMP agent returns. Open **Console > Automation > Device Rules**
to compare existing rules before adding one.

![Device rules and assigned templates](images/automation-device-templates.png)

## Match a device family

1. Inspect the identification fields of a representative device. Use
   `sysDescr` for platform or software text, `sysName` for the configured
   name and the system object ID for a product identifier.
2. Choose the template and enter a distinctive value. For example, use
   `Cisco IOS` in the description field only if the agent returns that text.
3. Compare the rule with a similar device that should use another template.
   Test with automatic addition disabled on the [network](Automation-Networks.md).

![Identification criteria and target device template](images/automation-device-templates-edit1.png)

Cacti compares nonempty values returned by the agent using database
`REGEXP` and substring matching. It combines the field checks with `AND`.
A missing value cannot distinguish devices. Check what the agent actually
returns before relying on a rule to separate two models.

Check the assigned template and its queries on a newly added device before
enabling automatic addition across the network. [Graph rules](Graph-Rules.md)
determine which query rows produce graphs.

---

Copyright (c) 2004-2026 The Cacti Group
