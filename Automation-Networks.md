# Automation Networks

Use **Console > Automation > Networks** to define where discovery runs.
Start with a small, approved range and keep **Automatically Add to Cacti**
off until you have checked the results.

![Configured networks and their schedules](images/automation-network-main.png)

## Define the scope

1. Choose **Add**, name the network and select the collector that can
   reach the target devices. Confirm the site for new devices.
2. Enter the approved range in **Subnet Range**. For example,
   `192.0.2.0/28` illustrates CIDR notation. Replace it with your range
   and list any exclusions.
3. Choose a schedule, thread count and run limit appropriate for the
   collector. Avoid overlapping discovery with other heavy jobs.

![Discovery range, collector and schedule](images/automation-networks-edit1.png)

The default **Maximum Addresses per Network** is 65,536. Check
[General Settings](Settings-General.md#automation-settings) for the local
limit. Cacti rejects an oversized range when saving and skips an existing
network above the limit. Split the range into smaller networks.

## Verify the first run

Select the [SNMP options](SNMP-Options.md) for this network. Check the
[device rules](Device-Rules.md), enable the network and save.

![Reachability checks and SNMP option set](images/automation-reachability-settings.png)

Select the network, choose **Discover Now** and review
[Discovered Devices](Discovered-Devices.md). Compare one expected device
and one exclusion with your inventory. Check identification and template
selection before allowing automatic additions.

![Discovery action on a selected network](images/automation-networks.png)

![Discovery process from reachability to device selection](images/automation-flow3.png)

## Network settings

| Option                                | Description                                                                                                                                           |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                                  | The name of this network range                                                                                                                        |
| Data Collector                        | The Data Collector that scans this network range                                                                                                      |
| Associated Site                       | The Site to associate discovered Devices with                                                                                                         |
| Subnet Range                          | Network ranges separated by commas, such as 192.168.1.0/24, 192.168.1.0/255.255.255.0 or 192.168.*.*                                                  |
| IP Addresses to Ignore                | A comma separated list of IP addresses from this range that are not scanned                                                                           |
| Alternate DNS Servers                 | A space delimited list of DNS servers to use for name resolution.  If blank, the poller OS is used                                                    |
| Discovery Threads                     | How many processes to spawn during the scan                                                                                                           |
| Run Limit                             | After the selected Run Limit, the discovery process is terminated                                                                                     |
| Enabled                               | Enable this network range                                                                                                                             |
| Enable NetBIOS                        | Use NetBIOS to attempt to resolve the hostname of up hosts                                                                                            |
| Automatically Add to Cacti            | If a device is SNMP reachable and matches a rule from this subnet the device will be added                                                            |
| Allow same sysName on different hosts | Allow devices with duplicate sysNames to be added on different hosts                                                                                  |
| Rerun Data Queries                    | If a device previously added to Cacti is found, rerun its data queries                                                                                |
| Schedule Type                         | How often you want to scan this subnet for devices.  The other schedule fields, such as Starting Date/Time and Rerun Every, depend on the type chosen |
| Notification Enabled                  | Send a report to the Notification Email account when this network is scanned                                                                          |
| Notification Email                    | The email account the report is sent to                                                                                                               |
| Notification From Name                | The sender name for the notification email.  If blank, the default Automation Notification Name or the Cacti system default is used                   |
| Notification From Email Address       | The sender address for the notification email.  If blank, the default Automation Notification Email Address or the Cacti system default is used       |

---

Copyright (c) 2004-2026 The Cacti Group
