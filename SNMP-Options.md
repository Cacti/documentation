# Automation SNMP Options

Open **Console > Presets > SNMP** to define a named set of credentials
for network discovery. To change how Cacti polls an existing device, edit
[that device](Devices.md) separately.

![Named SNMP option sets](images/automation-snmp-options.png)

1. Create a set for devices that share a discovery policy. Give it a name
   that identifies the site or group without revealing credentials.
2. Add an entry for each permitted configuration. Review the order, port,
   timeout and retry count.

![Entries in an SNMP option set](images/automation-snmp-options-edit1.png)

For SNMPv1 or v2c, choose the version and supply the matching community.
For SNMPv3, match the user, security level and protocols to the agent.

![Version and community fields](images/automation-snmp-options-edit2.png)

![SNMPv3 user and security settings](images/automation-snmp-options-edit3.png)

3. Save the set and select it under **SNMP Options** on the
   [discovery network](Automation-Networks.md).
4. Review [discovery results](Discovered-Devices.md) for a known device.
   If the agent responds but a graph is missing, check whether that user
   can read the objects required by the [data query](Data-Queries.md).

---

Copyright (c) 2004-2026 The Cacti Group
