# Automation Networks

Use **Console > Automation > Networks** to define where discovery runs.
Start with a small, approved range and keep **Automatically Add to Cacti**
off until you have checked the results.

![Configured networks and their schedules](images/automation-network-main.png)

## Define the scope

1. Choose **Add**, name the network and select the collector that can
   reach the target devices. Confirm the site for new devices.
2. Enter the approved range in **Subnet Range**. For example,
   `192.0.2.0/28` illustrates CIDR notation. Use only approved addresses. Split
   the range to omit addresses that must stay outside discovery.
3. Choose a schedule, thread count and run limit appropriate for the
   collector. Avoid overlapping discovery with other heavy jobs.

![Discovery range, collector and schedule](images/automation-networks-edit1.png)

## Verify the first run

Select the [SNMP options](SNMP-Options.md) for this network. Check the
[device rules](Device-Rules.md), enable the network and save.

![Reachability checks and SNMP option set](images/automation-reachability-settings.png)

Select the network, choose **Discover Now** and review
[Discovered Devices](Discovered-Devices.md). Compare one expected device
and one address outside the range with your inventory. Check identification and template
selection before allowing automatic additions.

![Discovery action on a selected network](images/automation-networks.png)

![Discovery process from reachability to device selection](images/automation-flow3.png)

## Network settings

| Option                     | Description                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------ |
| Schedule Type              | How often you want to scan this subnet for devices                                         |
| Discovery Threads          | How many processes to spawn during the scan                                                |
| Run Limit                  | Stop a scan that exceeds this duration                                              |
| Automatically Add to Cacti | If a device is SNMP reachable and matches a rule from this subnet the device will be added |
| Enable NetBIOS             | Attempt to resolve the hostname with NetBIOS                                                 |

---

Copyright (c) 2004-2026 The Cacti Group
