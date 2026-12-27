# Scheduler Settings

The **Scheduler** tab limits how many scheduled background tasks can run at
once and sets execution timeouts for background maintenance scripts so stalled
jobs do not accumulate.

![Scheduler Settings](images/settings-scheduler.png)

## General

- **Max Running Tasks** - Maximum number of concurrent scheduled tasks allowed
  to run at once (default `2`).
- **Default Maximum Task Runtime** - Maximum runtime before a scheduled task
  logs a timeout error and is terminated (default `5 Minutes`).

## Miscellaneous Task Parallelism and Timeouts

These limits apply to background jobs not managed directly by the Cacti
Scheduler:

- **Data Source Statistics Timeout** - Maximum runtime for `poller_dsstats.php`
  before termination (default `5 Minutes`).
- **RRDChecker Timeout** - Maximum runtime for the RRDfile Check job before
  termination (default `1 Hour`).
- **Poller Commands Timeout** - Maximum runtime for `poller_commands.php`
  (re-indexing and remote collector device pruning) before termination (default
  `5 Minutes`).
- **Poller Command Concurrent Processes** - Maximum concurrent Poller Command
  processes, capped at one concurrent command per device (default `1 Process`).
- **Maintenance Background Generation Timeout** - Maximum runtime for
  `poller_maintenance.php` before termination (default `5 Minutes`).
- **Spikekill Background Generation Timeout** - Maximum runtime for batch
  Spikekill runs before termination (default `1 Hour`).

To check a scheduled delivery, compare the [report schedule and history](Reports-Events.md).

---
Copyright (c) 2004-2026 The Cacti Group
