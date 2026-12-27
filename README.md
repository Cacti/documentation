# Cacti (tm) Documentation

![Cacti](images/logo.svg)

Cacti collects measurements from network devices, servers, and applications
and uses RRDtool to store time-series data and display graphs. Use this manual
to install Cacti, configure monitoring, and keep your installation running.

**Version:** This manual follows the 1.2.x maintenance branch, which
identifies itself as 1.2.32. Check the
[requirements for your version](Requirements.md#software-requirements)
before installing. For Cacti 1.3, see the [development manual][manual-dev].

## Getting Started

[Browse the illustrated guides](Visual-Guide.md) to follow a device from
setup to its first graph, compare measurements and check access.

Follow this sequence for a new installation:

1. [Check requirements](Requirements.md).
2. Choose the operating-system guide under
   [Cacti Installation](#cacti-installation).
3. [Add a device and create its graphs](How-to-Graph-Your-Network.md).
4. [Verify data collection](Data-Debug.md) and check the
   [Cacti log](Cacti-Log.md).

For an existing installation, follow the upgrade guide for your platform under
[Cacti Installation](#cacti-installation) instead of the fresh-install
commands.

For the concepts behind these steps, read
[Principles of Operation](Principles-of-Operation.md). If graphs are empty or
polling fails, start with [Debugging](Debugging.md) and the
[Frequently Asked Questions](Frequently-Asked-Questions.md).

For downloads and news, visit the [Cacti website](https://www.cacti.net/).
For community support, use the [Cacti Forums](https://forums.cacti.net/).

## Core Developers - Both active and emeritus

### Active Developers

Developers working on Cacti, its architecture, documentation and future
releases.

- [Larry Adams](https://github.com/TheWitness) (TheWitness)
- [Mark Brugnoli-Vinten](https://github.com/netniV) (netniV)
- [Jimmy Conner](https://github.com/cigamit) (cigamit)
- [Petr Macek](https://github.com/xmacan) (xmacan)
- [Sean Mancini](https://github.com/bmfmancini) (bmfmancini)
- [Andreas Braun](https://github.com/browniebraun) (browniebraun)
- [Thomas Vincent](https://github.com/somethingwithproof) (somethingwithproof)

### Contributors

Contributors to documentation, QA, packaging, the forums and the YouTube
channel.

- [Thomas Urban](https://github.com/thurban) (phalek)
- [Paul Gevers](https://github.com/paulgevers) (Debian) (paulgevers)
- [Morten Stevens](https://github.com/mortenstevens) (Fedora) (mortenstevens)

### Emeritus Members

Members of the original Cacti Group who have since moved on in their careers.
We continue to wish them the best.

- [Ian Berry](https://github.com/iankberry) (raX)
- [Reinhard Scheck](https://github.com/gan-dalf) (gandalf)
- [Tony Roman](https://github.com/ronytomen) (rony)
- [Chris Bell](https://github.com/BSOD2600) (Windows) (BSOD2600)
- [Andy Blyler](https://github.com/ablyler) (ablyler)
- [Jing Chen](https://github.com/ddb4github) (ddb4github)

### In Memoriam

[Jeff Pasnak](https://github.com/Linegod), credited as
**J.P. Pasnak, CD (Linegod)**, was a longtime core contributor. Cacti's
[1.2.31 release announcement][release] records his passing and honors his
contributions to the project and community.

## Thanks

Thank you to Tobi Oetiker, the creator of RRDtool and MRTG, and to everyone
who reports problems, contributes fixes, or supports Cacti and its users.

Cacti is licensed under the GNU GPL:

This program is free software; you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation; either version 2 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE. See the GNU General Public License for more details.

## Table of Contents

1. [Cacti Installation](README.md#cacti-installation)

   This section contains information on how to install and/or upgrade the Cacti
   system. It covers requirements, different platforms and the steps needed to
   get your system working under normal circumstances.

2. [Cacti Overview](README.md#cacti-overview)

   This section describes Cacti components and their purpose as well as
   providing examples including on how to create **Templates** in Cacti.

3. [Advanced Operations](README.md#advanced-operations)

   This section covers advanced data collection, replacement variables that
   can be used within **Templates**, debugging and release notes.

4. [Plugin Development](README.md#plugin-development)

   This section contains all Plugin development related information. Guidelines,
   hooks, references, etc. More information can be found on the
   [Cacti Forums](https://forums.cacti.net/viewforum.php?f=6).

5. [Plugins](README.md#plugins)

   This section lists the supported plugins and the plugin manuals kept in
   this repository.

6. [How To's](README.md#how-tos)

   This section contains how-tos for several topics.

7. [Video Tutorials](README.md#video-tutorials)

   This section links to the official Cacti YouTube channel.

8. [Contributing](README.md#contributing)

   This section contains information on how to contribute to Cacti.

9. [Development Standards](README.md#development-standards)

   This section contains the standards the Cacti Group applies to
   contributions. Non-compliance does not automatically exclude a proposed
   change.

10. [Template Specific Documentation][template-docs]

    This section contains configuration requirements for particular
    templates.

### Illustrated guides

1. [Choose a device and collector](Visual-Devices.md)
2. [Create graphs and publish a tree](Visual-Graphs.md)
3. [Read and compare measurements](Visual-Viewing.md)
4. [Trace data sources and retention](Visual-Storage.md)
5. [Map inputs to graph values](Visual-Inputs.md)
6. [Trace a template change](Visual-Templates.md)
7. [Check calculations and legends](Visual-Presets.md)
8. [Plan discovery and check results](Visual-Automation.md)
9. [Check access and reporting](Visual-Access.md)
10. [Check system settings](Visual-Settings.md)

### Deployment guides

- [Deploy Cacti across multiple sites](Multi-Site-Deployment.md)
- [Telecommunications and Internet service providers](ISP-Deployment.md)
- [Hospital IT infrastructure](Hospital-Deployment.md)
- [Higher education and campus networks](Campus-Deployment.md)
- [Manufacturing plants](Manufacturing-Deployment.md)
- [Retail stores and logistics sites](Retail-Logistics-Deployment.md)
- [Data centers and colocation providers](Colocation-Deployment.md)

### Operating Cacti

- [Restore Cacti on a replacement server](Restore-Cacti.md)
- [Diagnose an empty or stale graph](Diagnose-Stale-Graphs.md)
- [Measure and size a collector](Size-a-Collector.md)
- [Run the database on a cluster or replica](Database-High-Availability.md)
- [Test the alert path end to end](Test-Alert-Delivery.md)
- [Accept and report on an ISP circuit](ISP-Circuit-Acceptance.md)
- [Hand over a clinic WAN incident](Hospital-WAN-Handover.md)

### Known Issues

[List of Known issues](Known-Issues.md)

### Cacti Installation

Earlier [LAMP][previous-lamp] and [LEMP][previous-lemp] guide URLs point to
the maintained Enterprise Linux instructions.

1. [Requirements](Requirements.md)

2. [General Installing Instructions](General-Installing-Instructions.md)

3. Installing Cacti on Linux

   3.1. [Enterprise Linux - Apache/LAMP][linux-lamp]

   3.2. [Rocky Linux 9 and 10 - nginx/LEMP][linux-lemp]

   3.3. [Ubuntu/Debian - Apache/LAMP](Installing-Under-Ubuntu-Debian.md)

   3.4. [Ubuntu Server 26.04 LTS and 26.10 - nginx/LEMP][ubuntu-lemp]

4. [Installing Under Windows](Installing-Under-Windows.md)

5. [Upgrading Cacti Under Linux/UNIX](Upgrading-Cacti.md)

6. [Upgrading Cacti Under Windows](Upgrading-Cacti-Under-Windows.md)

7. [Upgrading Cacti Under FreeBSD](Upgrading-Cacti-Under-FreeBSD.md)

8. [Harden a Cacti installation](Hardening-Cacti-Installation.md)

### Cacti Overview

1. Overview

   1.1. [Navigating the User Interface](Navigating-The-User-Interface.md)

   1.2. [Principles of Operation](Principles-of-Operation.md)

   1.3. [Graph Overview](Graph-Overview.md)

   1.4. [How to Graph Your Network](How-to-Graph-Your-Network.md)

   1.5. [Viewing Graphs](Viewing-Graphs.md)

2. Management

   2.1. [Devices](Devices.md)

   2.2. [Sites](Sites.md)

   2.3. [Trees](Trees.md)

   2.4. [Graphs](Graphs.md)

   2.5. [Data Sources](Data-Sources.md)

   2.6. [Aggregates](Aggregates.md)

3. Data Collection

   3.1. [Data Collectors](Data-Collectors.md)

   3.2. [Spine Data Collection](Spine.md)

   3.3. [Data Input Methods](Data-Input-Methods.md)

   3.4. [Data Queries](Data-Queries.md)

4. [Templates](Templates.md)

   4.1. [Device](Device-Templates.md)

   4.2. [Graph](Graph-Templates.md)

   4.3. [Data Source](Data-Source-Templates.md)

   4.4. [Aggregate](Aggregate-Templates.md)

   4.5. [Color](Color-Templates.md)

   4.6. [Supported Devices in Cacti 1.2](Supported-Devices.md)

5. Automation

   5.1. [Networks](Automation-Networks.md)

   5.2. [Discovered Devices](Discovered-Devices.md)

   5.3. [Device Rules](Device-Rules.md)

   5.4. [Graph Rules](Graph-Rules.md)

   5.5. [Tree Rules](Tree-Rules.md)

   5.6. [SNMP Options](SNMP-Options.md)

6. Presets

   6.1. [Data Profiles](Data-Profiles.md)

   6.2. [CDEFS](CDEFs.md)

   6.3. [VDEFS](VDEFs.md)

   6.4. [Colors](Colors.md)

   6.5. [GPRINTs](GPRINTs.md)

7. Import/Export

   7.1. [Import Templates](Import-Template.md)

   7.2. [Export Templates](Export-Template.md)

8. [Settings](Settings.md)

   8.1. [General](Settings-General.md)

   8.2. [Paths](Settings-Paths.md)

   8.3. [Device Defaults](Settings-Device-Defaults.md)

   8.4. [Poller](Settings-Poller.md)

   8.5. [Data](Settings-Data.md)

   8.6. [Visual](Settings-Visual.md)

   8.7. [Performance](Settings-Performance.md)

   8.8. [Spikes](Settings-Spikes.md)

   8.9. [Mail/Reporting/DNS](Settings-Mail-Reporting-DNS.md)

9. [Settings - Auth](Settings-Auth.md)

   9.1. [Local Auth](Settings-Auth-Local.md)

   9.2. [LDAP Auth](Settings-Auth-LDAP.md)

   9.3. [Basic Auth](Settings-Auth-Basic.md)

   9.4. [Domains Auth](Settings-Domains.md)

10. [Configuration - Users, Groups and Domains][users-groups-domains]

    10.1. [Users](User-Management.md)

    10.2. [User Groups](User-Group-Management.md)

    10.3. [Permission Model](Permission-Model.md)

    10.4. [User Domains](User-Domains.md)

    10.5. [User Profile](User-Profile.md)

11. [Configuration - Plugins](Plugins.md)

12. [Configuration - Admin Notifications](Admin-Notifications.md)

13. Utilities

    13.1. [System Utilities](System-Utilities.md)

    13.2. [Data Debug](Data-Debug.md)

    13.3. [External Links](External-Links.md)

    13.4. [SNMP Agent and Notification Receivers](SNMP-Agent.md)

14. Reporting

    14.1. [Manage reports and ownership](Reports-Admin.md)

    14.2. [Create and send a report](Reports-User.md)

    14.3. [Report Items Page](Reports-Items.md)

    14.4. [Report Preview Page](Reports-Preview.md)

    14.5. [Check upcoming report dates](Reports-Events.md)

    14.6. [Add graphs or devices to a report](Reports-Other-Options.md)

15. [The Cacti Log](Cacti-Log.md)

### Advanced Operations

1. Data Collection

   1.1. [Command Line Scripts](Command-Line-Scripts.md)

   1.2. [PHP Script Server](PHP-Script-Server.md)

   1.3. [Spine Data Collection](Spine.md)

   1.4. [Performance Setting (Boost)](Boost.md)

2. [Frequently Asked Questions](Frequently-Asked-Questions.md)

3. [Replacement Variables](Variables.md)

4. [RRDtool Specific Features](RRDtool-Specific-Features.md)

5. [RRDProxy Specific Features](RRDproxy.md)

6. [Spikekill](Spikekill.md)

7. [Debugging](Debugging.md)

8. [Version Specific Release Notes](Version-Specific-Release-Notes.md)

9. [Themes and plugin appearance](Themes.md)

### Plugin Development

1. [Plugin Overview](Plugin-Development.md)

2. [Plugin Guidelines](Plugin-Guidelines.md)

3. [Creating Plugins](Plugin-Creating-Plugins.md)

4. [References](Plugin-Reference.md)

5. [Hook API Reference](Plugin-Hook-API-Ref.md)

6. [Development and Testing](Development-and-Testing.md)

7. [Card API Developer Guide](Card-API.md)

8. [Card API Chart Reference](Card-API-Charts.md)

9. [Build a Filterable Plugin Page](Plugin-Filterable-Page.md)

10. [Upgrade a Plugin with Existing Data](Plugin-Schema-Upgrades.md)

11. [Test a Plugin through the Browser](Plugin-Browser-Testing.md)

12. [Remote collector plugin output](Plugin-Remote-Collection.md)

### Plugins

1. [Supported Plugins](supported-plugins.md)

2. [Syslog Plugin documentation](Plugin-Syslog.md)

3. [Mactrack Plugin documentation](Plugin-Mactrack.md)

4. [Thold Plugin documentation](Plugin-Thold.md)

5. [Monitor Plugin documentation](Plugin-Monitor.md)

6. [Maintenance Plugin documentation](Plugin-Maint.md)

7. [Intropage Plugin documentation](Plugin-Intropage.md)

8. [Host MIB Plugin documentation](Plugin-Hmib.md)

9. [APC UPS Plugin documentation](Plugin-Apcupsd.md)

10. [Evidence Plugin documentation](Plugin-Evidence.md)

11. [FlowView Plugin documentation](Plugin-Flowview.md)

12. [MikroTik Plugin documentation](Plugin-Mikrotik.md)

13. [ReportIt Plugin documentation](Plugin-Reportit.md)

14. [Router Configs Plugin documentation](Plugin-Routerconfigs.md)

15. [Service Check Plugin documentation](Plugin-Servcheck.md)

16. [Slowlog Plugin documentation](Plugin-Slowlog.md)

17. [Weathermap Plugin documentation](Plugin-Weathermap.md)

18. [WMI Plugin documentation](Plugin-Wmi.md)

19. [ReportIt legacy PDF manual](resource/pdf/manual_reportit.pdf)
   (older version, PDF format)

20. [Alarm Manager](Plugin-Alarmmanager.md)

21. [Audit](Plugin-Audit.md)

22. [Credentials](Plugin-Credentials.md)

23. [Cycle](Plugin-Cycle.md)

24. [Graph Export](Plugin-Gexport.md)

25. [GPSMap](Plugin-Gpsmap.md)

26. [Nagios Plugin for Cacti](Plugin-Npc.md)

27. [QuickTree](Plugin-Quicktree.md)

28. [Tags](Plugin-Tags.md)

29. [TopX](Plugin-Topx.md)

30. [Webseer](Plugin-Webseer.md)

### How Tos

1. [How To Work with Templates](How-To-Work-With-Templates.md)

2. [How To Create a Data Input Method](How-To-Create-Data-Input-Method.md)

3. [How To Work with Data Queries](How-To-Data-Queries.md)

4. [How To Work with Existing SNMP Data Queries][existing-snmp-queries]

5. [How To Work with New SNMP Data Queries](How-To-New-SNMP-Data-Queries.md)

6. [How To Work with Script Data Queries](How-To-Script-Data-Queries.md)

7. [How To Setup Remote Pollers](How-To-Setup-Remote-Pollers.md)

8. [How To Determine Template Version](How-To-Determine-Template-Version.md)

9. [How To Setup SSH Tunnels](How-To-SSH-Tunnels.md)

10. [Enable SSL for Cacti](Cacti-SSL-Configuration.md)

11. [Graph a Single SNMP OID](Graph-a-Single-SNMP-OID.md)

12. [How To Extend snmpd with custom script/data][snmp-custom-script]

13. [Change poller interval from 5 minutes to 1 minute][poller-interval]

14. [Convert from Package install to source on Ubuntu/Debian][package-to-source]

### Video Tutorials

Watch how-tos and tutorials on the [official Cacti YouTube channel][videos].
Check the demonstrated version against your installation. If you have ideas
for videos or would like to contribute, let us know on the
[Cacti Forums](https://forums.cacti.net/).

### Contributing

1. [Open Source Code](Contributing.md)

2. [Language Translations](Contributing-Translations.md)

### Development Standards

1. [Documentation](Standards-Documentation.md)

2. [Code Formatting](Standards-Code-Formatting.md)

3. [PHP Specific Constructs](Standards-PHP-Spec-Constructs.md)

4. [File System Layout](Standards-FileSystem-Layout.md)

5. [Patch Creation](Standards-Patch-Creation.md)

6. [SQL Standards](Standards-SQL.md)

7. [Security](Standards-Security.md)

### Template Specific Documentation

This section contains template specific configuration requirements.

1. [Apache Server Template](template_apache_config.md)

2. [ESXi/VMWare Template](template_esxi_config.md)

3. [Graph Proxmox external storage usage](device-template-specific-proxmox.md)

[manual-dev]: <https://github.com/Cacti/documentation/tree/develop>
[release]: https://github.com/Cacti/cacti/releases/tag/release%2F1.2.31
[videos]: https://www.youtube.com/channel/UC6ROmUGuuLa9BdHWzvGSY1w
[template-docs]: README.md#template-specific-documentation

[users-groups-domains]: Settings-Users-Groups-Domains.md
[existing-snmp-queries]: How-To-Existing-SNMP-Data-Queries.md
[snmp-custom-script]: How-To-SNMP-Custom-Script.md
[poller-interval]: How-To-Poller-5-to-1-min.md
[package-to-source]: convert-from-package-to-source-debian-ubuntu.md

[previous-lamp]: Install-Under-CentOS_LAMP.md
[previous-lemp]: Install-Under-CentOS_LEMP.md

[linux-lamp]: Install-Under-Enterprise-Linux-LAMP.md
[linux-lemp]: Install-Under-Enterprise-Linux-LEMP.md
[ubuntu-lemp]: Installing-Under-Ubuntu-LEMP.md

---

Copyright (c) 2004-2026 The Cacti Group
