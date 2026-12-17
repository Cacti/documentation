# ReportIt

ReportIt builds tabular reports from the RRD files that Cacti already
collects. An administrator defines a report template with variables and
metrics (the calculations). Users create reports from a template, pick the
data sources to analyze and a reporting period, and ReportIt calculates the
minimum, maximum, average, percentile, and similar results for each data
source. Reports can run on a schedule and be sent by email. Use it for
periodic summaries, such as monthly utilization figures, rather than graphs.

This page describes plugin version 4.1, the latest release. It requires Cacti
1.2.32 or later, which includes Cacti 1.3, and PHP 8.1 or later. It is written
for administrators who install the plugin and for report owners who schedule
and mail reports.

## Requirements

- Cacti 1.2.32 or later, and PHP 8.1 or later. On an older PHP, the plugin
  refuses to install, upgrade, or enable, and says why in the Cacti log and
  the web interface.
- No other plugin. The notification list choice on a report's **Email** tab
  appears only when the `plugin_notification_lists` table exists.
- RRDtool, through Cacti's own RRD interface. The calculation reads the RRD
  files of the selected data sources. When Boost is active, the calculation
  runs an on-demand update before it fetches data.
- A working Cacti poller. Scheduled reports start from the poller, as
  described under [Schedules and mail](#schedules-and-mail).
- The PHP binary path in **Console > Configuration > Settings > Paths**. The
  poller uses it to start the report process.
- Mail settings on the **Mail/Reporting/DNS/Proxy** tab of **Settings**, if
  you send reports by email. See [Schedules and mail](#schedules-and-mail).
- Optional: the PHP `yaml` extension. The YAML attachment format is offered
  only when it is loaded.

<a id="installation"></a>
## Install

1. Download the release into the plugins folder under the directory name
   `reportit`, not `plugin_reportit`. Replace `<cacti-root>` with your Cacti
   directory:

   ```bash
   cd <cacti-root>/plugins
   sudo git clone --branch v4.1 --depth 1 \
     https://github.com/Cacti/plugin_reportit.git reportit
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. Do not make them writable by the
   web server.

2. Open **Console > Configuration > Plugins**, then install and enable
   **ReportIt**. See [Plugin Management](Plugins.md).
3. Grant the realms under [Permissions](#permissions).
4. Review the settings on the **Reports** tab of **Console > Configuration >
   Settings**.

The plugin needs no folder that the web server can write to. It creates tables
with the `plugin_reportit_` prefix. On Cacti 1.2, which has no report queue or
scheduler, it also creates its own copies of the queue tables.

On the Cacti 1.3 development line, the **Cancel** buttons on ReportIt forms
need a click binding for the `cactiReturnTo` class in Cacti's
`include/layout.js`. If your release lacks that binding, the [plugin
README][readme] has the snippet.

## Upgrade

1. Back up the Cacti database and the `plugins/reportit` directory.
2. Replace the files with the new release, keeping the directory name
   `reportit` and file permissions that the web server and poller can read.
3. Open **Console > Configuration > Plugins**. For an enabled plugin, the
   database upgrade runs when that page, the console index, or the poller
   script loads.

Version 4.0 gives **ReportIt - Report Viewing** to every user and group that
holds **ReportIt - Create Reports**, so nobody loses access. Archives written
by releases before 3.0 cannot be opened. Release 4.1 removes the archive code.

> **Warning:** Do not uninstall the plugin to upgrade it. Uninstalling drops
> every `plugin_reportit_` table, including all reports, templates, and
> recipients. Back up the database first.

## Permissions

The plugin registers three realms. Grant them on the **Permissions** tab of a
user or group.

| Realm | Allows |
| --- | --- |
| **ReportIt - Report Viewing** | Opens the **ReportIt** tab (`view.php`) to read reports. |
| **ReportIt - Create Reports** | Opens **Console > Management > ReportIt Reports** (`reportit.php`) to create and run reports. |
| **ReportIt - Manage Reports** | Opens **Console > Templates > ReportIt** (`templates.php`) to define templates, and acts as report administrator. |

Cacti also adds `view.php` to the **Normal User** role, `reportit.php` to
**General Administration**, and `templates.php`, `measurands.php`, and
`variables.php` to **System Administration**.

A report owner can run, change, and delete only their own reports. A user with
**ReportIt - Manage Reports** can see every report, change its owner, and use
**Take Ownership**. Exports are available only to users who may view the
report, in a listed format.

Metric formulas are calculated. Anyone who can create or import a template
chooses what the Cacti server calculates, so grant **ReportIt - Manage
Reports** only to administrators.

## Settings

Open **Console > Configuration > Settings** and select the **Reports** tab.
Each user can set the per-user options in their own profile, on the **Report
General Settings** tab of the graph settings.

### General

| Setting | Default | What it changes |
| --- | --- | --- |
| **Maximum Execution Time (in seconds)** | 300 | The longest one calculation may run. It also sets the run timeout of the queued report. |
| **Maximum Record Count Change** | 100 | With **Auto Generated Data Items**, ReportIt leaves a report's data source list unchanged if the record count would change by more than this number. |
| **Time Zones** | Off | Uses time zones for data item setup and report calculation. The server time must then be GMT/UTC. |
| **Show Local Time Zone** | On | Shows the server time zone in the headlines. |
| **Allow Scheduling by Operators** | Off | Lets report owners change the schedule. When off, only administrators can. |
| **SI-Prefixes** | On | Uses correct SI prefixes for binary multiples (IEEE 1541, IEC 60027-2). |

### Auto E-Mailing

| Setting | Default | What it changes |
| --- | --- | --- |
| **Enable** | Off | Shows the **Email** tab on a report. See the note under [Schedules and mail](#schedules-and-mail). |

<a id="per-user-report-options"></a>
### Per-user options

| Setting | Default | What it changes |
| --- | --- | --- |
| **Separate Report View Filter** | On | Keeps an individual filter for each report. |
| **Rows Per Page** | 25 | The number of rows on one page. |
| **CSV Column Separator** | Comma | The separator in CSV exports: comma, semicolon, Tab, or Blank. |
| **CSV Decimal Separator** | Comma | The symbol between the integer and fractional parts: comma or period. |

<a id="using-reportit"></a>
## Use ReportIt

| Location | Page |
| --- | --- |
| **Console > Management > ReportIt Reports** | The report list and report editor. |
| **Console > Templates > ReportIt** | The template list and editor. |
| **ReportIt** tab | The reports a user may view, titled **Public Reports**. |

The screenshot shows the report list with synthetic data: two example reports
with their period, schedule, state, next start, and last runtime.

![Reports list with two synthetic reports][img-reportit-reports]

The list has a search box and a rows selector. For administrators, it also has
owner and template filters. Select reports and choose an action: **Run Now**,
**Delete**, **Disable**, **Duplicate**, **Enable**, or **Take Ownership**. The
**State** column shows Idle, Running, FAILED, or CRASHED.

The next screenshot shows the template list with synthetic data: two templates
with their data template, version, published and locked state, metrics,
variables, and report counts.

![Template list with two synthetic templates][img-reportit-templates]

### Create a report template

You need **ReportIt - Manage Reports**.

1. Go to **Console > Templates > ReportIt** and add a template. The wizard
   asks for the data template that the report uses.
2. On the **General** tab, set the name, description, version, and author.
   **Publish** makes the template available to users. **Locked** blocks any
   change to the template, its metrics, and its variables. Leave a new
   template unpublished while you test it. **Additional Pre-filter** limits
   the data items by description with SQL wildcards (`%` and `_`), not regular
   expressions.
3. On the **Variables** tab, define the values that report owners can set.
   Each has a name, an internal name, a maximum, a minimum, a default, a
   stepping, an input type (**Dropdown** or **Input field**), and options.
4. On the **Metrics** tab, define the calculations. Each metric has an
   abbreviation, a group, a unit, a consolidation function, **Visible** and
   **Separate** flags, and a calculation formula.
5. Clear **Locked** and keep **Publish** on. A template without metrics cannot
   be unlocked, and the page says `Unable to unlock this template without
   defined measurands`.

A formula can hold numbers, operators, brackets, commas, and the functions the
editor lists, such as `f_avg`, `f_max`, `f_min`, `f_sum`, `f_num`, `f_median`,
`f_sd`, `f_xth` (percentile), `f_dot` (duration over threshold), `f_sot` (sum
over threshold), and `f_if`. ReportIt checks the formula when you save it and
again before each run. It refuses `NAN`, `INF`, `NULL`, and the names of the
plugin's variables as a metric abbreviation. A metric that cannot be
calculated shows NA.

Template actions are **Delete**, **Duplicate**, **Lock**, **Unlock**, and
**Export**. **Import** loads a template file. ReportIt checks every formula in
an imported template and removes the template if one is refused. Import only
templates from sources you trust.

### Create a report

You need **ReportIt - Create Reports**.

1. Go to **Console > Management > ReportIt Reports** and add a report. Choose
   an unlocked, published template. If none exists, the page says that no
   unlocked and enabled template is available.
2. On the **General** tab, set the name, **Enabled**, **Public**, **Enable
   Use of Graph Permissions** (on by default), and **Auto Generated Email**.
3. Choose the reporting period. With **Sliding Time Frame**, the period
   follows the time of calculation: pick a value under **Time Frames**, from
   **Today** to **Last 2 Years**, and optionally **Up To The Day of
   Calculation**. Otherwise enter a fixed start and end date as `yyyy-mm-dd`.
4. On the **Data Source Presets** tab, set the working time, working days, and
   time zone. You can limit the data sources with **Site Filter**, **Device
   Template Filter**, and **Data Source Name Filter**. **Auto Generated Data
   Items** adds and removes data items from those filters before each run.
5. On the **Data Sources** tab, add the data items to report on.
6. To run on a schedule, set the **Schedule** fields on the **General** tab,
   then enable the report. See [Schedules and mail](#schedules-and-mail).
7. To mail the report, use the **Email** tab. See the next section.

### View a report

Open the **ReportIt** tab and choose a report. The filter offers **Public
Reports** or **My Reports**. The page shows a table or graph view, a summary,
and filters for metric and data source. Use the export dropdown under the
table to download CSV, raw XML, or MS Excel 2003 XML.

## Schedules and mail

### Schedule

ReportIt runs scheduled reports from the Cacti poller, so the poller must run.
On each cycle, ReportIt checks every enabled report with Cacti's report
scheduler. It queues each report that is due and then starts
`poller_reportit.php --scheduled` in the background. The first poller cycle
after installation only records the time and queues no report.

Set the schedule in the **Schedule** group of the report's **General** tab.
**Schedule Type** is **Manual**, **Hourly**, **Daily**, **Weekly**,
**Monthly**, or **Monthly on Day**. Other fields include **Starting
Date/Time** and **Rerun Every**. A **Manual** report runs only when someone
selects **Run Now**.
Report owners can change the schedule only when **Allow Scheduling by
Operators** is on.

### Mail

ReportIt mails reports through Cacti's report queue and Cacti's mail settings,
so set the mailer first under **Console > Configuration > Settings >
Mail/Reporting/DNS/Proxy**. The sender is the report's own **From** address if
it has one. Otherwise it is **From Email Address** and **From Name** from those
settings.

1. Turn on **Enable** under **Auto E-Mailing** in the **Reports** settings.
   The **Email** tab then appears on each report.
2. On the report's **Email** tab, set the **Subject**, the optional **Body**,
   and the **Attachment** format. The default subject is `Scheduled report -
   |title| - |period|`. The formats are **None**, **Text CSV (.csv)**, **MS
   Excel 2003 XML (.xml)**, **Raw XML (.xml)**, **JSON Data (.json)**, and,
   with the `yaml` extension, **YAML Data (.yaml)**. **None** sends only a
   notice that a report is ready.
3. Choose **Notification List Recipients**, and enter **To Email Address(es)**
   and **BCC Address(es)**, separated by commas. You can also add individual
   recipients with a name.
4. Save the report, then select **Run Now** and confirm that the mail arrives.

**Enable** shows or hides the **Email** tab. The code that builds the mail
list does not check it, so a report that already has recipients or a
notification list can still send mail when **Enable** is off. To be sure no
mail goes out, remove the recipients and the list from the report.

If the mail server refuses a scheduled report on Cacti 1.2, ReportIt sends it
again three times, after 5, 15, and 45 minutes, with the results of the run
whose mail failed. It then waits for the next scheduled run. Saving or running
a report starts the count over. Cacti 1.3 does not say whether a mail was sent,
so there a refused mail waits for the next run.

> **Note, next release:** The development branch adds the names of all reports
> and data items to ReportIt messages in the Cacti log, and links each data
> item to its edit page.

## Background processing

ReportIt hooks into the end of each poller cycle. On each cycle, it:

1. Drops temporary result tables named `plugin_reportit_tmp_*` that have not
   changed within the cache lifetime, which is 300 seconds unless the
   `reportit_arc_lifecycle` setting says otherwise. It removes their rows from
   the `plugin_reportit_cache_*` tables. The plugin adds no settings field for
   the lifetime.
2. Queues every enabled report that is due, and every report whose mail
   retry is due.
3. Starts `poller_reportit.php --scheduled` in the background if it queued
   anything.

Report results go into tables tied to the report ID, so the database grows
with the number of reports and data items. Report errors and warnings go to the
Cacti log with the `REPORTIT` tag. The log viewer links `RIReport[...]` and
`RIDataItem[...]` to their edit pages.

## Command-line tools

`poller_reportit.php` launches reports. Run it as the Cacti poller user.

```text
usage: poller_reportit.php [ --report-id=N ] [ --queue-id=N ] [ --scheduled ] [ --retry=N ] [--verbose] [--debug]

Provide either of the following:
  --report-id=N  Run as specific report now
  --queue-id=N   The queued report id
Optional:
  --debug        Provide debug output
  --scheduled    Run the scheduled reports
  --retry=N      With --report-id, send the stored results of run N again
  --verbose      Provide verbose output
```

The script also accepts `--help` and `--version`. An unknown option prints an
error and the usage text.

## Troubleshooting

| Symptom | Cause | Action |
| --- | --- | --- |
| A report does not start and prints `ERROR: Invalid report ID !`. | The report ID is wrong, or its template is locked. | Use a valid ID, and unlock the template. |
| `Unable to unlock this template without defined measurands`. | The template has no metrics. | Add a metric first. |
| `No data source item selected`, or `Unselected data source items are still in use`. | The data source selection on the template conflicts with the reports. | Adjust the selection. |
| No reports run after the first poller cycle. | The first cycle only records the time. | Wait for the next cycle. |
| Reports run, but no mail arrives. | The Cacti mailer is not set, no recipient is saved, or the mail server refused it. | Check **Mail/Reporting/DNS/Proxy** settings, the **Email** tab, and the Cacti log. |
| The **Email** tab is missing. | **Enable** under **Auto E-Mailing** is off. | Turn it on. |
| The YAML format is missing. | The PHP `yaml` extension is not loaded. | Install it, or choose another format. |
| `Non existing RRD file` for a data item. | The data source has no RRD file. | Check the data source, or remove the item. |
| **Cancel** buttons do nothing. | The Cacti release lacks the `cactiReturnTo` binding. | See the note under [Install](#install). |

## Uninstall

Back up the database. Disable and uninstall the plugin in **Plugin
Management**. Uninstalling drops every `plugin_reportit_` table, including
reports, templates, and recipients. Then delete the `plugins/reportit`
directory.

<a id="more-information"></a>
## Related pages

- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)
- [ReportIt repository](https://github.com/Cacti/plugin_reportit)

[img-reportit-reports]: images/plugin-reportit-reports.png
[img-reportit-templates]: images/plugin-reportit-templates.png
[readme]: https://github.com/Cacti/plugin_reportit/blob/develop/README.md

---

Copyright (c) 2004-2026 The Cacti Group
