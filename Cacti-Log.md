# The Cacti Log Interface

## Summary

Use the Cacti log to connect an error to a device, collector and polling
cycle. Record the affected device ID and the time the graph stopped
updating. Start with a narrow time range, then include the previous
successful run for comparison.

The [Paths settings](Settings-Paths.md) identify the log file. Review
rotation and retention under Paths. A package
may also configure rotation through the operating system.

The viewer can hide selected message types from ordinary users. If an
expected record is missing, ask an administrator to check the raw log in
[Log Administration](System-Utilities.md) before changing the log level.
Save the relevant entries before any purge and remove private details
before sharing them.

![Cacti Log File](images/cacti-log.png)

## Cacti Log Filters

Cacti highlights log entries by severity: normal/statistics lines appear in
green, `WARNING` lines in yellow, and `ERROR` lines in red. Use the filter bar
to narrow the view:

- **File** - The Cacti Log file to view. They are suffixed by a date when they were rotated
  using the following pattern: YYYY-MM-DD.
- **Tail Lines** - The number of lines to view from the selected Cacti Log.
- **Types** - The message types to view. These will be explained below.
- **Display** - The order to display the Log lines, either *Newest First* or *Oldest First*.
- **Refresh** - How often to Auto-refresh the interface.
- **Search** - A Perl compatible Regular Expression to search the log with.
  A second drop-down selects whether to show lines that `Matches` or
  `Does Not Match` the expression.

The Cacti Log **Types** include the following:

- **Stats** - Anything that includes the word **STATS**
- **Warnings** - Anything that includes the word **WARNING**
- **Warnings++** - Anything of each **WARNING**, **ERROR**, **DEBUG**, and **SQL**
  this one is good for debugging, and it will include most important
  errors to the Cacti Administrator.

- **Errors** - Anything that includes the word **ERROR**
- **Errors++** - Anything of each **ERROR**, **DEBUG**, and **SQL**
- **Debug** - Anything that includes the word **DEBUG**
- **SQL Calls** - Anything that includes the word **SQL**
- **AutoM8** - Anything that includes the word **AUTOM8**. These messages come from
              Cacti automation of Devices, Graphs, and Trees
- **Non Stats** - Anything that does not include the word **STATS**.
- **Boost** - Anything that contains the word **BOOST**.
- **Device Up/Down** - Any device Up/Down notification including
                       those that come from *Thold* or *Monitor* Plugins.
- **Recaches** - Any Device Recache Events.
- **Threshold** - If the *Thold* plugin is installed,
                  any of its threshold breach and restoration events.

## Differences between User and Administrative Views

As previously mentioned, the Cacti log has two permission levels,
the User Permission level will not include the *Purge* button,
and can have some information hidden from public view
whereas the Administrative view includes all Log messages and a *Purge* button.

---
Copyright (c) 2004-2026 The Cacti Group
