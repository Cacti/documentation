# Cacti (tm) Documentation

![Cacti](images/logo.svg)

Cacti collects measurements from network devices, servers, and applications
and uses RRDtool to store time-series data and display graphs. Use this manual
to install Cacti, configure monitoring, and keep your installation running.

**Version:** This manual follows **develop**, the unreleased Cacti 1.3 series.
For released Cacti 1.2 installations, use the [1.2.x manual][manual-1.2] and
the requirements supplied with your installed version.

![Cacti device list in the Emerald theme](images/theme-overview.png)

The device list of a Cacti 1.3 development server in the Emerald theme. See
[themes and plugin appearance](Themes.md) for settings and troubleshooting.

## Getting Started

[Browse the illustrated guides](Visual-Guide.md) to follow a device from
setup to its first graph, compare measurements and check access.

Follow this sequence for a new installation:

1. [Check requirements](Requirements.md).
2. [Install Cacti](General-Installing-Instructions.md) for your platform.
3. [Add a device and create its graphs](How-to-Graph-Your-Network.md).
4. [Verify data collection](Data-Debug.md) and check the
   [Cacti log](Cacti-Log.md).
5. [Secure the installation](Hardening-Cacti-Installation.md) before making
   it available to other users.

For the concepts behind these steps, read
[Principles of Operation](Principles-of-Operation.md). To find your way around
Cacti, use [Navigating the User Interface](Navigating-The-User-Interface.md).

[Current editions and contributed archives](Other-Manuals.md) include PDF,
text, localized installation guides, and the development schema reference.

Choose a [deployment guide](Manual-Index.md#deployment-guides) for your
industry or a shared multi-site network.
For restore drills, collector sizing and incident response, see
[Operating Cacti](Manual-Index.md#operating-cacti).

## What Do You Want to Do

<a id="cacti-installation"></a>

- **[Get started](Manual-Index.md#get-started)**:
  Check requirements, install Cacti on your platform, and create your first
  graphs.

<a id="cacti-overview"></a>

- **[Use Cacti](Manual-Index.md#use-cacti)**:
  View graphs, set personal preferences and themes, and schedule reports.
- **[Administer Cacti](Manual-Index.md#administer-cacti)**:
  Organize devices, graphs, and trees, automate discovery, and manage users,
  access, and security.

<a id="advanced-operations"></a>

- **[Operate Cacti](Manual-Index.md#operate-cacti)**:
  Troubleshoot, upgrade, tune data collection, and plan for recovery.
- **[Build templates and data queries][build]**:
  Collect new measurements and share them as packages.
- **[Look something up](Manual-Index.md#reference)**:
  Find a setting, command, variable, or graph expression.
- **[Use plugins](Manual-Index.md#plugins)**:
  Install and manage plugins, or read the guide for one.
- **[Develop and contribute](Manual-Index.md#develop-and-contribute)**:
  Write plugins, change Cacti, or improve this manual.

## Troubleshoot a Problem

- **[Graphs are empty, stale, or wrong](Debugging.md)**: Find where the problem
  is and follow a sample from the device to the graph.
- **[Check a data source](Data-Debug.md)**: Let Cacti run its own checks on
  polling and RRD updates.
- **[Find errors in the log](Cacti-Log.md)**: Inspect collection and system
  logs.
- **[Common questions and polling problems](Frequently-Asked-Questions.md)**:
  Find answers about SNMP, scheduling, password recovery, and graph errors.

<a id="known-issues"></a>

- **[Known issues](Known-Issues.md)**: Check documented limitations and where
  to report a problem.

## Manual and Reference

<a id="table-of-contents"></a>
<a id="how-tos"></a>
<a id="hot-tos"></a>
<a id="template-specific-documentation"></a>
<a id="device-template-specific-documentation"></a>

Browse the **[complete manual index](Manual-Index.md)** for every guide,
including procedures grouped with their related subjects.

For offline reading and runnable query examples, see
[PDF manuals and example downloads](Downloads.md).

Use the [settings reference](Manual-Index.md#settings-reference),
[command-line scripts](Command-Line-Scripts.md), and
[graph and data reference](Manual-Index.md#graph-and-data-reference) when you
need a particular option, command, variable, or graph expression. Check
[release notes](Version-Specific-Release-Notes.md) for version-specific changes.

## Extend and Contribute

<a id="plugins"></a>
<a id="plugin-development"></a>

- **[Use and develop plugins](Manual-Index.md#plugins)**: Install extensions or
  find plugin guidelines, hooks, and references.
- [Build a filterable plugin page](Plugin-Filterable-Page.md)
- [Upgrade a plugin with existing data](Plugin-Schema-Upgrades.md)
- [Test a plugin through the browser](Plugin-Browser-Testing.md)
- [Handle poller output on a remote collector](Plugin-Remote-Collection.md)
- [Send notifications and add plugin channels][notify]

[notify]: https://github.com/Cacti/cacti/blob/develop/docs/notification-api.md

<a id="contributing"></a>

- **[Contribute to Cacti](Contributing.md)**: Report bugs, improve code or
  documentation, and [help translate Cacti](Contributing-Translations.md).

<a id="development-standards"></a>

- **[Development and testing](Development-and-Testing.md)**: Find source
  checkouts, automated checks, browser evidence, and contribution workflows.
- **[HTML manual content and publication](resources/build/HTML-Manual.md)**:
  Build all chapters and preserve links from the archived HTML manual.
- **[Development standards](Manual-Index.md#development-standards)**: Follow
  the documentation, PHP, SQL, and security conventions for your target branch.

<a id="architecture-decisions"></a>

- **[Architecture decisions](Architecture-Decisions.md)**: Read proposals and
  accepted decisions guiding development.

<a id="video-tutorials"></a>

- **[Video tutorials][videos]**: Watch tutorials on the official Cacti channel.
  Check the demonstrated version against your installation.

## Project Information

<a id="core-developers---both-active-and-emeritus"></a>
<a id="active-developers"></a>
<a id="contributors"></a>
<a id="emeritus-members"></a>
<a id="thanks"></a>

See [project credits, acknowledgments, and licensing](Project-Information.md).
For downloads and news, visit the [Cacti website](https://www.cacti.net/).
For community support, use the [Cacti Forums](https://forums.cacti.net/).

[manual-1.2]: https://github.com/Cacti/documentation/tree/1.2.x
[build]: Manual-Index.md#build-templates-and-data-queries
[videos]: https://www.youtube.com/channel/UC6ROmUGuuLa9BdHWzvGSY1w

---

Copyright (c) 2004-2026 The Cacti Group
