# Automation Discovered Devices

Open **Console > Automation > Discovered Devices** after a
[network discovery run](Automation-Networks.md). Finding an address and
enrolling a device are separate steps.

![Discovered Devices in the Automation menu](images/automation-discovered-devices-dropdown.png)

| Observation | Check before adding a device |
| --- | --- |
| Only an address appears | Confirm the device identity and name resolution from the collector. |
| The host responds but SNMP identification is missing | Check the network's [SNMP options](SNMP-Options.md) and agent access. |
| The identity is correct but the template is wrong | Compare the returned fields with [device rules](Device-Rules.md). |
| A known device appears again | Search [Devices](Devices.md) by address and name to avoid a duplicate. |

![Discovery results with addresses and resolved names](images/automation-devices.png)

To enroll a device manually, select its row, choose **Add Device** and
review the collector, device details and template before confirming.

![Device settings for a discovered address](images/discovered-device-add-menu.png)

Find the new entry in **Management > Devices**. Confirm that the intended
queries return rows and [check the first graph](How-to-Graph-Your-Network.md)
after collection starts.

---

Copyright (c) 2004-2026 The Cacti Group
