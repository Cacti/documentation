# Logging Settings

The **Logging** tab controls where Cacti writes operational and debug logs,
which files or devices emit verbose output, and how rotated log files are
retained.

![Logging Settings](images/settings-logging.png)

## Log Settings

- **Log Destination** - Choose where Cacti sends log output:
  - **Logfile Only** - Write events only to the Cacti log file.
  - **Logfile and Syslog** - Write events to both the Cacti log file and the
    system syslog/event log facility.
  - **Syslog Only** - Send selected events only to the system syslog/event log
    facility.
- **Log Actions** - Actions allowed from the Cacti log viewer (`Purge`,
  `Rotate`, or `Purge and Rotate`).
- **Generic Log Level** - Baseline verbosity for core logging:
  - **NONE** - Disable generic logging (not recommended).
  - **LOW** - Statistics and errors.
  - **MEDIUM** - Statistics, errors, and polling results.
  - **HIGH** - Statistics, errors, results, and major I/O events.
  - **DEBUG** - Full program flow and I/O diagnostics.
  - **DEVEL** - Developer-level messages, primarily SQL queries.
- **Expand log details** - Controls whether host/graph/data-source IDs are
  expanded in log lines (`NONE`, `DISPLAY`, or `FULL - Display and search expansion`).
- **Log Input Validation Issues** - Developer option to log unvalidated request
  variables.
- **Data Source Tracing** - Log detailed program flow around Data Source
  creation.
- **Log Ignored General Errors** - Record errors that Cacti normally suppresses
  to keep plugins from failing silently.
- **Selective File Debug** - Enable debug logging only for selected core PHP
  files.
- **Selective Plugin Debug** - Enable debug logging only for selected plugins.
- **Selective Device Debug** - Comma-delimited list of `device_id` values to
  debug during data collection.
- **Syslog/Eventlog Item Selection** - Event classes (`Statistics`, `Warnings`,
  `Errors`) forwarded to syslog/event log.

## Log Rotation

- **Rotate the Cacti Log** - Enable scheduled rotation of `cacti.log`.
- **Rotation Frequency** - Rotate logs `Daily`, `Weekly`, or `Monthly`.
- **Log Retention** - Number of rotated log files to keep (`0`–`365`; `0` keeps
  all files).

## Defaults

| Setting                        | Default                             |
| ------------------------------ | ----------------------------------- |
| Log Destination                | Logfile Only                        |
| Log Actions                    | Purge                               |
| Generic Log Level              | LOW - Statistics and Errors         |
| Expand log details             | FULL - Display and search expansion |
| Log Input Validation Issues    | NONE - No reporting                 |
| Data Source Tracing            | Unchecked                           |
| Log Ignored General Errors     | Unchecked                           |
| Selective File Debug           | No files selected                   |
| Selective Plugin Debug         | No plugins selected                 |
| Selective Device Debug         | Empty                               |
| Syslog/Eventlog Item Selection | Errors only                         |
| Rotate the Cacti Log           | Checked                             |
| Rotation Frequency             | Daily                               |
| Log Retention                  | 7                                   |

[Check the Cacti log](Cacti-Log.md) after the next rotation and verify that
the collector can still write to it.

---
Copyright (c) 2004-2026 The Cacti Group
