# Complete Manual Index

[Return to the documentation front page](README.md).

This index follows **develop**, the unreleased Cacti 1.3 series. For released
Cacti 1.2 installations, use the [1.2.x manual][manual-1.2]. Menu visibility
also depends on permissions, enabled features, and plugins. Screenshots can
show an earlier release or a different theme.

[Current editions and contributed archives](Other-Manuals.md) include PDF,
text, localized installation guides, and the development schema reference.

Browse by task: [get started](#get-started), [use Cacti](#use-cacti),
[administer](#administer-cacti), [operate](#operate-cacti),
[build templates and queries](#build-templates-and-data-queries),
[reference](#reference), [plugins](#plugins),
[develop and contribute](#develop-and-contribute), or
[downloads and community](#downloads-and-community).

## Get Started

- [Visual guide to Cacti](Visual-Guide.md)
  - [Choose a device and collector](Visual-Devices.md)
  - [Create graphs and publish a tree](Visual-Graphs.md)
  - [Read and compare measurements](Visual-Viewing.md)
  - [Trace data sources and retention](Visual-Storage.md)
  - [Map inputs to graph values](Visual-Inputs.md)
  - [Trace a template change](Visual-Templates.md)
  - [Check calculations and legends](Visual-Presets.md)
  - [Plan discovery and check results](Visual-Automation.md)
  - [Check access and reporting](Visual-Access.md)
  - [Check system settings](Visual-Settings.md)

<a id="start-here"></a>

Install Cacti, learn how it works, and create the first graphs.

### Install Cacti

<a id="install-or-upgrade-cacti"></a>

Choose the guide for your operating system and installation method. To
upgrade, see [Upgrade or convert an installation][upgrade].
Earlier [LAMP][previous-lamp] and [LEMP][previous-lemp] guide URLs point to
the maintained Enterprise Linux instructions.

- [Requirements](Requirements.md)
- [General Installing Instructions](General-Installing-Instructions.md)
- [Enterprise Linux with Apache (LAMP)](Install-Under-Enterprise-Linux-LAMP.md)
- [Rocky Linux 9 and 10 with Nginx (LEMP)][rocky-lemp]
- [Ubuntu/Debian with Apache (LAMP)](Installing-Under-Ubuntu-Debian.md)
- [Ubuntu Server 26.04 LTS and 26.10 with Nginx (LEMP)][ubuntu-lemp]
- [Installing Under Windows](Installing-Under-Windows.md)

### Create Your First Graphs

Start with the interface and concepts, then add a device and its graphs.

- [Navigating the Cacti User Interface](Navigating-The-User-Interface.md)
- [Principles of Operation](Principles-of-Operation.md)
- [How to Graph Your Network](How-to-Graph-Your-Network.md)
- [Creating a Graph for a Single SNMP OID](Graph-a-Single-SNMP-OID.md)

## Use Cacti

View graphs, set personal preferences, and schedule reports.

- [Viewing Graphs](Viewing-Graphs.md)
- [User Profile](User-Profile.md)
- [Themes and Plugin Appearance](Themes.md)
- [Create and send a report](Reports-User.md)
- [Report Items](Reports-Items.md)
- [Report Preview](Reports-Preview.md)
- [Check the schedule and report history](Reports-Events.md)
- [Add graphs or devices to a report](Reports-Other-Options.md)

## Administer Cacti

<a id="monitor-and-operate"></a>
<a id="manage-your-installation"></a>

Organize monitoring, automate discovery, and manage access.

### Devices, Graphs, and Trees

- [Device Management](Devices.md)
- [Site Management](Sites.md)
- [Graph Overview](Graph-Overview.md)
- [Graph Management](Graphs.md)
- [Data Source Management](Data-Sources.md)
- [Aggregate Graphs](Aggregates.md)
- [Cacti Trees](Trees.md)

### Automation

- [Automation Networks](Automation-Networks.md)
- [Automation Discovered Devices](Discovered-Devices.md)
- [Automation Device Rules](Device-Rules.md)
- [Automation Graph Rules](Graph-Rules.md)
- [Automation Tree Rules](Tree-Rules.md)
- [Automation SNMP Options](SNMP-Options.md)

### Users and Access

The [settings reference](#settings-reference) lists the options for each
authentication method.

- [User Management](User-Management.md)
- [User Group Management](User-Group-Management.md)
- [Permission Model](Permission-Model.md)
- [Login Providers](Login-Providers.md)
- [Single Sign-On](Single-Sign-On.md)
- [User Domains (1.2)](User-Domains.md)

### Security

- [Hardening a Cacti Installation](Hardening-Cacti-Installation.md)
- [Configuring SSL for Cacti](Cacti-SSL-Configuration.md)

### Reports and Notifications

- [Manage reports and ownership](Reports-Admin.md)
- [Admin Notifications](Admin-Notifications.md)
- [SNMP Agent and Notification Receivers](SNMP-Agent.md)

## Operate Cacti

Keep a running installation healthy, current, and recoverable.

### Troubleshoot a Problem

Start with [missing or incorrect graphs](Debugging.md). The earlier
[stale graph guide][previous-stale] URL points to the same page.

- [Troubleshoot missing or incorrect graphs](Debugging.md)
- [Data Source Debugging](Data-Debug.md)
- [The Cacti Log Interface](Cacti-Log.md)
- [Spikekill](Spikekill.md)
- [Frequently Asked Questions](Frequently-Asked-Questions.md)
- [Known Issues](Known-Issues.md)

### Upgrade or Convert an Installation

- [Upgrading Cacti Under UNIX Compatible Operating Systems](Upgrading-Cacti.md)
- [Upgrading Cacti Under Windows](Upgrading-Cacti-Under-Windows.md)
- [Upgrading Cacti Under FreeBSD](Upgrading-Cacti-Under-FreeBSD.md)
- [Convert a Debian/Ubuntu package install to source][guide-1]
- [Version Specific Release Notes](Version-Specific-Release-Notes.md)

### Configure Data Collection

Configure local and remote collection and diagnose performance constraints.

- [Data Collectors](Data-Collectors.md)
- [Spine](Spine.md)
- [Poller Settings](Settings-Poller.md)
- [PHP Script Server](PHP-Script-Server.md)
- [Performance Boosting Settings](Boost.md)
- [rrdproxy](RRDproxy.md)
- [Remote Poller Setup](How-To-Setup-Remote-Pollers.md)
- [Change the polling interval](How-To-Poller-5-to-1-min.md)
- [SSH tunnels for remote Unix monitoring](How-To-SSH-Tunnels.md)
- [How To Extend snmpd with custom script/data](How-To-SNMP-Custom-Script.md)

### Maintain and Recover

<a id="operating-cacti"></a>

- [System Utilities](System-Utilities.md)
- [Restore Cacti on a replacement server](Restore-Cacti.md)
- [Database High Availability](Database-High-Availability.md)
- [Measure and size a collector](Size-a-Collector.md)
- [Test the alert path end to end](Test-Alert-Delivery.md)
- [Accept and report on an ISP circuit](ISP-Circuit-Acceptance.md)
- [Hand over a clinic WAN incident](Hospital-WAN-Handover.md)

### Deployment Guides

Plan Cacti for an industry or for several sites.

- [Deploy Cacti across multiple sites](Multi-Site-Deployment.md)
- [Telecommunications and Internet service providers](ISP-Deployment.md)
- [Hospital IT infrastructure](Hospital-Deployment.md)
- [Higher education and campus networks](Campus-Deployment.md)
- [Manufacturing plants](Manufacturing-Deployment.md)
- [Retail stores and logistics sites](Retail-Logistics-Deployment.md)
- [Data centers and colocation providers](Colocation-Deployment.md)

## Build Templates and Data Queries

<a id="customize-and-extend"></a>
<a id="create-and-reuse-templates"></a>

Collect new measurements and package them for reuse.

### Templates

- [Templates](Templates.md)
- [How To Work with Templates](How-To-Work-With-Templates.md)
- [Device Templates](Device-Templates.md)
- [Graph Templates](Graph-Templates.md)
- [Data Source Templates](Data-Source-Templates.md)
- [Aggregate Templates](Aggregate-Templates.md)
- [Color Templates](Color-Templates.md)
- [Determine a template version](How-To-Determine-Template-Version.md)

### Data Input Methods and Data Queries

- [Data Input Methods](Data-Input-Methods.md)
- [Create a data input method](How-To-Create-Data-Input-Method.md)
- [Data Queries](Data-Queries.md)
- [How To Work with Data Queries](How-To-Data-Queries.md)
- [SNMP Data Queries](How-To-Existing-SNMP-Data-Queries.md)
- [SNMP Data Query Walkthrough](How-To-New-SNMP-Data-Queries.md)
- [Script Data Query Walkthrough](How-To-Script-Data-Queries.md)

### Import, Export, and Packages

- [Import Packages](Import-Packages.md)
- [Template Import](Import-Template.md)
- [Template Exporting](Export-Template.md)
- [Create Packages](Create-Packages.md)
- [Package Repositories](Package-Repositories.md)
- [Package Public Keys](Public-Keys.md)

### Device-Specific Templates

- [Apache Template Config](template_apache_config.md)
- [ESXi/VMware Template](template_esxi_config.md)
- [Proxmox - external storage usage](device-template-specific-proxmox.md)

## Reference

<a id="troubleshooting-and-reference"></a>

Look up an option, command, variable, or expression.

### Settings Reference

Use the settings for your branch. Development and 1.2 authentication differ.

- [Settings](Settings.md)
- [General Settings](Settings-General.md)
- [Path Settings](Settings-Paths.md)
- [Logging Settings](Settings-Logging.md)
- [Device Default Settings](Settings-Device-Defaults.md)
- [Poller Settings](Settings-Poller.md)
- [Queue Settings](Settings-Queue.md)
- [Scheduler Settings](Settings-Scheduler.md)
- [Data Settings](Settings-Data.md)
- [Visual Settings](Settings-Visual.md)
- [Performance Settings (Boost)](Settings-Performance.md)
- [Spike Kill](Settings-Spikes.md)
- [Mail/Reporting/DNS Settings/Proxy](Settings-Mail-Reporting-DNS.md)
- [Authentication](Settings-Auth.md)
- [Local Authentication](Settings-Auth-Local.md)
- [LDAP Authentication](Settings-Auth-LDAP.md)
- [Basic Authentication](Settings-Auth-Basic.md)
- [Multiple LDAP/AD Domains (1.2)](Settings-Domains.md)
- [Users, groups, and login providers](Settings-Users-Groups-Domains.md)

### Graph and Data Reference

- [Data Source Profiles](Data-Profiles.md)
- [CDEFs](CDEFs.md)
- [VDEFs](VDEFs.md)
- [Colors](Colors.md)
- [GPRINT Presets](GPRINTs.md)
- [Variables](Variables.md)
- [RRDtool Specific Features](RRDtool-Specific-Features.md)
- [Command Line Scripts (CLI)](Command-Line-Scripts.md)

## Plugins

Install and manage plugins, or read the guide for one. To write a plugin, see
[Develop Plugins](#develop-plugins).

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)

### Plugin Guides

- [syslog](Plugin-Syslog.md)
- [MacTrack](Plugin-Mactrack.md)
- [Alarm Manager](Plugin-Alarmmanager.md)
- [APC UPS](Plugin-Apcupsd.md)
- [Audit](Plugin-Audit.md)
- [Credentials](Plugin-Credentials.md)
- [Cycle](Plugin-Cycle.md)
- [Data Streams](Plugin-Stream.md)
- [Evidence](Plugin-Evidence.md)
- [FlowView](Plugin-Flowview.md)
- [GPSMap](Plugin-Gpsmap.md)
- [Graph Export](Plugin-Gexport.md)
- [Host MIB](Plugin-Hmib.md)
- [Intropage](Plugin-Intropage.md)
- [Maintenance](Plugin-Maint.md)
- [MikroTik](Plugin-Mikrotik.md)
- [Monitor](Plugin-Monitor.md)
- [Nagios Plugin for Cacti](Plugin-Npc.md)
- [QuickTree](Plugin-Quicktree.md)
- [ReportIt](Plugin-Reportit.md)
- [REST API](Plugin-Restapi.md)
- [Router Configs](Plugin-Routerconfigs.md)
- [Service Check](Plugin-Servcheck.md)
- [Slowlog](Plugin-Slowlog.md)
- [Tags](Plugin-Tags.md)
- [Thold](Plugin-Thold.md)
- [TopX](Plugin-Topx.md)
- [Weathermap](Plugin-Weathermap.md)
- [Webseer](Plugin-Webseer.md)
- [WMI](Plugin-Wmi.md)
- [ReportIt 3.0 development manual (PDF)](resource/pdf/manual_reportit_3.0.pdf)
- [ReportIt plugin manual (historical PDF)](resource/pdf/manual_reportit.pdf)

## Develop and Contribute

<a id="contribute-and-develop"></a>

Write plugins, change Cacti, or improve this manual.

### Develop Plugins

- [Plugin Development](Plugin-Development.md)
- [Plugin Guidelines](Plugin-Guidelines.md)
- [Creating a plugin](Plugin-Creating-Plugins.md)
- [Reference Plugins](Plugin-Reference.md)
- [Plugin Hook API Reference](Plugin-Hook-API-Ref.md)
- [Build a filterable plugin page](Plugin-Filterable-Page.md)
- [Upgrade a plugin with existing data](Plugin-Schema-Upgrades.md)
- [Test a plugin through the browser](Plugin-Browser-Testing.md)
- [Handle poller output on a remote collector](Plugin-Remote-Collection.md)
- [Card API Developer Guide](Card-API.md)
- [Card API Chart Reference](Card-API-Charts.md)

### Contributing

Contribute code, documentation, translations, and support.

- [Contributing](Contributing.md)
- [Development and Testing](Development-and-Testing.md)
- [Creating Translations](Contributing-Translations.md)

### Development Standards

Follow the target branch's contributor instructions and checks.

- [Documentation Standards](Standards-Documentation.md)
- [Formatting Guidelines](Standards-Code-Formatting.md)
- [PHP Specific Constructs](Standards-PHP-Spec-Constructs.md)
- [File System Layout](Standards-FileSystem-Layout.md)
- [Patch Creation](Standards-Patch-Creation.md)
- [SQL Standards](Standards-SQL.md)
- [Security](Standards-Security.md)

### Architecture Decisions

Read the decision index for the status of each proposal.

- [Architecture Decision Records](Architecture-Decisions.md)
- [ADR-0001: Bounded contexts](Architecture/0001-bounded-contexts.md)
- [ADR-0002: Durable install runs](Architecture/0002-durable-install-runs.md)
- [ADR-0003: Plugin extension boundary][guide-2]
- [ADR-0004: Workflow storage and observability][guide-3]

## Downloads and Community

### Project and Community

Find project credits, licensing, support, and additional resources.

- [Manual and Example Downloads](Downloads.md)
- [Project Credits and Licensing](Project-Information.md)
- [External Links](External-Links.md)
- [Official video tutorials][videos]
- [Cacti Forums](https://forums.cacti.net/)

[guide-1]: convert-from-package-to-source-debian-ubuntu.md
[guide-2]: Architecture/0003-plugin-extension-boundary.md
[guide-3]: Architecture/0004-workflow-storage-and-observability.md
[manual-1.2]: https://github.com/Cacti/documentation/tree/1.2.x
[videos]: https://www.youtube.com/channel/UC6ROmUGuuLa9BdHWzvGSY1w

[rocky-lemp]: Install-Under-Enterprise-Linux-LEMP.md
[ubuntu-lemp]: Installing-Under-Ubuntu-LEMP.md
[previous-lamp]: Install-Under-CentOS_LAMP.md
[previous-lemp]: Install-Under-CentOS_LEMP.md
[previous-stale]: Diagnose-Stale-Graphs.md
[upgrade]: #upgrade-or-convert-an-installation

---

Copyright (c) 2004-2026 The Cacti Group
