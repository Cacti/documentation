# Version Specific Release Notes

## Summary

The 1.2.x maintenance branch identifies itself as 1.2.32. Read the
[maintenance changelog][changelog-1232] for the changes in that branch.
For a tagged version, use its [published release notes][releases].

The sections below explain the history of Cacti 1.x and the conventions
used in the changelog.

## Cacti 1.0.0

This was the initial release of Cacti 1.x. With the release of Cacti 1.0.0 many
improvements and enhancements have been made. As part of ongoing efforts to
improve Cacti almost 20 plugins were merged into the core of Cacti eliminating
the need for the plugins. A major refresh of the interface has been started and
will continue to occur as development on Cacti continues.

### Plugins integrated into Cacti Core

The following plugins have been merged into the core Cacti code as of version
1.0.0:

| Plugin     | Description                                              |
| ---------- | -------------------------------------------------------- |
| snmpagent  | An SNMP Agent extension, trap and notification generator |
| clog       | Log viewers for administrators                           |
| settings   | Core plugin providing email and DNS services             |
| boost      | Large system performance boost plugin                    |
| dsstats    | Cacti data source statistics                             |
| watermark  | Watermark graphs                                         |
| ssl        | Force https connection                                   |
| ugroup     | User groups support                                      |
| domains    | Multiple authentication domains                          |
| jqueryskin | User interface skinning                                  |
| secpass    | C3 level password and site security                      |
| logrotate  | Log management                                           |
| realtime   | Realtime graphing                                        |
| rrdclean   | RRDfile maintenance                                      |
| nectar     | Email based graph reporting                              |
| aggregate  | Templating, creation and management of aggregate graphs  |
| autom8     | Graph and Tree creation automation                       |
| discovery  | Network Discovery and Device automation                  |
| spikekill  | Removes spikes from Graphs                               |
| superlinks | Allows administrators to link to additional sites       |

## ChangeLog for All Cacti 1.x Releases

The following shows the naming convention used for issues and features listed in the CHANGELOG for both cacti and its plugins

| Category         | Description                                                                   |
| ---------------- | ----------------------------------------------------------------------------- |
| issue[issue#]    | Normal issues either experienced by a Developer or logged in GitHub and fixed |
| feature[issue#]  | Features either implemented or logged in GitHub and addressed                 |
| security[issue#] | Security vulnerability either fixed or logged in GitHub and addressed         |
| bug[bug#]        | Feature or Bug reported in the old Cacti Mantis system that was addressed.    |

Below are a few examples of the version, type and description that can be found in the CHANGELOG

| Version | Feature/Bug   | Description                                                                                                                      |
| ------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 1.2.17  | issue#3981    | Missing API include leads to runtime errors in Automation                                                                        |
| 1.2.17  | feature#4013  | Allow remote pollers statistics to be cleared                                                                                    |
| 1.2.16  | issue#3704    | When generating a report, the Cascade to Branches function does not as expected                                                  |
| 1.2.16  | issue#3859    | When viewing graphs, automatic refresh so not always work as expected                                                            |
| 1.2.16  | feature       | Update Chart.js to version 2.9.4                                                                                                 |
| 1.2.16  | feature#3923  | Add ability to hide the Graph Drilldown icons                                                                                    |
| 1.2.16  | feature#3943  | Add hooks for plugins to show custom Graph Source and custom Template URL (List View)                                            |
| 1.2.13  | security#3628 | Lack of escaping on template import can lead to XSS exposure                                                                     |
| 1.2.13  | issue#3517    | When generating reports, function looping can occur resulting in 100% cpu usage                                                  |

[releases]: <https://github.com/Cacti/cacti/releases>
[changelog-1232]: <https://github.com/Cacti/cacti/blob/1.2.x/CHANGELOG>

Before installing an update, check the [requirements](Requirements.md) and
[back up the installation](Upgrading-Cacti.md).

---

Copyright (c) 2004-2026 The Cacti Group
