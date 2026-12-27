# Device Templates

Use a device template to give similar devices the same graph templates and
data queries. For example, a router template can include a CPU graph and
an interface query. Check the actual measurements on one device before
applying the template to the rest of the group.

Open **Console > Templates > Device**. The list shows each template's ID
for use in CLI commands, how many devices use it and whether you can remove
it. Duplicate a shared template to test changes on a single device.

![Device templates and usage counts](images/device-templates.png)

| Action | Effect |
| --- | --- |
| Delete | Removes a template if no device uses it. |
| Duplicate | Creates a separate copy of the template. |
| Sync Devices | Adds missing graph templates and queries to devices using the template. Existing associations remain in place. |
| Archive | Saves a copy on the **Archives** tab with an optional note. |
| Download | Downloads a Cacti package. |

**Archive** and **Download** require package signing keys. See
[Import Packages](Import-Packages.md) for package handling.

Open the template and select a graph template or query in the corresponding
list. Select **Add** to save the association. Use the removal icon beside an
entry to remove it from the template. Plugins may add other associations.

![Cisco Router with a CPU graph and interface query](images/device-templates-edit.png)

[Device rules](Device-Rules.md) select a template for a discovered device.
With **Enable Automatic Graph Creation** enabled, Cacti can create graphs
for associated non-indexed templates. For indexed data, select rows under
**New Graphs** or configure [graph rules](Graph-Rules.md). Verify that the
device lists the expected rows and that the graphs receive samples.

## Bundled device packages

These tables describe the 30 archives in the [development package
inventory][package-source]. Choose a package by the measurements your device
exposes and check its query results before creating graphs. For package
installation and trust settings, see [Import Packages](Import-Packages.md).

### Generic SNMP coverage

The bundled **Generic SNMP Device** package provides interface monitoring.
The interface query includes IF-MIB and IF-X-MIB counters, interface names,
descriptions, aliases, speeds and status. Available graph choices include
traffic, errors and discards. Use 64-bit traffic counters with SNMPv2c or
SNMPv3 when the agent exposes them, particularly on fast interfaces where
32-bit counters can wrap between polls.

The **Net-SNMP Device** package adds CPU, load, memory and storage monitoring
for agents exposing the corresponding UCD-SNMP-MIB and HOST-RESOURCES-MIB
objects. It also includes lmSensors queries where the agent exposes those
sensors. This does not mean that every SNMP device implements host-resource
or environmental measurements.

Configure access using [SNMP Options](SNMP-Options.md). An SNMP-enabled switch,
router, firewall or access point from another vendor may work with the generic
interface query even when it has no dedicated package below. A successful
interface query does not establish support for wireless clients, PoE, optical
diagnostics, firewall sessions or other vendor-specific measurements.

### Bundled network packages

These are installer-importable packages. Their names identify the intended
family; they do not establish compatibility with every product from a vendor.

| Package file | Intended device or service and measurements |
| --- | --- |
| `ACME.xml.gz` | ACME Session Director CPU, memory, temperature, voltage and sessions |
| `ArubaOS_switch.xml.gz` | ArubaOS CPU, memory, learned MAC addresses and interfaces |
| `Aruba_OSCX_switch_6x00.xml.gz` | Aruba AOS-CX 6x00 fans, temperatures, power supplies, VSF status and interfaces |
| `Aruba_Instant_AP_Cluster.xml.gz` | Aruba Instant AP/client counts, radio/AP statistics and WLAN clients |
| `Aruba_Wireless_Controller.xml.gz` | Aruba controller CPU, memory, users, associations, AP statistics and interfaces |
| `Cisco_Router.xml.gz` | Cisco CPU, BGP peer status/updates, HSRP state and interfaces |
| `Citrix_NetScaler_VPX.xml.gz` | NetScaler VPX resources, connections, protocol statistics and virtual-server/service state, traffic and timing |
| `Clearpass_policy_manager.xml.gz` | ClearPass uptime, memory, disk, requests, evaluations and authentication/service statistics |
| `Fortigate.xml.gz` | FortiGate CPU, memory, sessions, disk, SSLVPN users, HA, IPsec, IPS and interfaces |
| `Generic_SNMP_Device.xml.gz` | Generic SNMP interface monitoring |
| `MikroTik_Device.xml.gz` | MikroTik resources, wireless, queues, PPP, routes, ARP, DHCP, exposed environmental values and interfaces |
| `MikroTik_Switch_SWOS.xml.gz` | MikroTik SwOS generic interface/device graphs |

In particular, the Cisco Router package is not a model matrix for Catalyst,
Nexus, IOS XR or Meraki. Check the objects returned by the actual device before
selecting its graphs. Cloud management services and their managed devices can
expose different capabilities; a controller package does not imply direct
support for every managed access point.

The FortiGate package does not establish FortiSwitch or FortiAP coverage.
The SwOS package does not provide the RouterOS-specific measurements in the
MikroTik Device package. Some of these packages use PHP helpers to query SNMP;
they still require the device's SNMP objects.

### Bundled server and storage packages

| Package file | Intended measurements or collection path |
| --- | --- |
| `Dell_iDrac.xml.gz` | iDRAC hardware health, disk, controller, battery, power-supply, temperature and cooling status |
| `HPE_iLO.xml.gz` | iLO system, CPU, memory and drive condition; fan and temperature sensors; management NIC statistics |
| `HPE_NimbleAlletra_storage.xml.gz` | Nimble/Alletra array and volume I/O, latency, cache and capacity measurements |
| `Synology_NAS.xml.gz` | Synology system, RAID, disk, SMART and performance measurements |
| `NetSNMP_Device.xml.gz` | Agent-exposed host resources and lmSensors |
| `ESXi_Device.xml.gz` | VMware ESXi collection; see [ESXi configuration](template_esxi_config.md) |
| `Local_Linux_Machine.xml.gz` | Local Linux script-based collection |
| `Windows_Device.xml.gz` | SNMP host resources and interfaces |

BMC health is different from operating-system utilization. The iDRAC and iLO
CPU and memory status fields do not establish CPU utilization or available
memory capacity. Some iLO fan measurements are speed states rather than RPM.
Availability depends on the management controller and its exposed tables.
The Nimble/Alletra package does not cover every HPE storage product, and iDRAC
disk monitoring does not establish support for Dell EMC SAN/NAS arrays.

### Bundled power and environmental packages

| Package file | Intended measurements |
| --- | --- |
| `SNMP_UPS.xml.gz` | UPS-MIB battery, runtime, alarms and input/output lines |
| `APC_InfraStruXure_PDU.xml.gz` | APC PDU breaker, phase and electrical measurements |
| `APC_InfraStruXure_InRow_CRAC.xml.gz` | APC InRow cooling, airflow, temperature, humidity and fluid measurements |
| `BayTech_PDU.xml.gz` | BayTech PDU measurements |
| `AKCP_Device.xml.gz` | AKCP environmental sensors |

The UPS package requires the relevant UPS-MIB objects. Its presence is not a
vendor-specific compatibility claim for all Schneider Electric, Eaton or
Vertiv models. The APC InRow package does not establish support for arbitrary
chillers, HVAC units or liquid-cooling distribution units.

### Other bundled packages

| Package file | Purpose |
| --- | --- |
| `Apache_Webserver.xml.gz` | Apache server statistics; see [Apache configuration](template_apache_config.md) |
| `Cacti_Stats.xml.gz` | Cacti operational statistics |
| `Motorola_SB6141.xml.gz` | Motorola SB6141 signal, power and error statistics through an HTTP scraper |
| `PING_Advanced_Ping.xml.gz` | Reachability and latency through ping collection |
| `SNMP_Printer.xml.gz` | SNMP printer monitoring |

These packages include collection methods other than SNMP. Their presence
does not mean that all services can be monitored solely through SNMP.

[package-source]:
  <https://github.com/Cacti/cacti/tree/506714b166d5c7a9db87d8b04595f800a0d0021e/install/templates>

---
Copyright (c) 2004-2026 The Cacti Group
