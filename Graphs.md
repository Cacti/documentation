# Graph Management

Open **Console > Management > Graphs** and filter by device. Compare
**Source Type** and **Source Name**. In the example, **Load Average** comes
from a graph template. **Available Disk Space** comes from a query row.

![Graphs created for Core Linux](images/graph-management.png)

## Check the graph inputs

Open **Core Linux - Load Average**. Check that the one-, five- and
fifteen-minute inputs refer to the matching series. If the graph is blank,
check [the data source](Data-Sources.md) before editing the template.

![Load Average inputs and rendered graph](images/graph-management-graph.png)

## Modifying the graph template

A graph inherits shared settings from its template. To change one graph,
check which fields allow a per-graph value. To change the shared definition,
open **Console > Templates > Graph** and review the affected graphs before
saving. See [the template examples](Visual-Templates.md).

![Drawing and legend items in the load template](images/graph-template-options.png)

## Graphs per page and PHP input limits

The **Graphs** list includes predefined page sizes through 5,000. Cacti removes
any size greater than PHP's effective `max_input_vars` value minus 20. The
20-variable reserve leaves room for the filter and action controls submitted
with the graph selections.

With PHP's default `max_input_vars = 1000`, the largest predefined value that
fits below the resulting 980-variable limit is 750. This protects bulk graph
actions: PHP emits a warning and truncates later request variables when a form
submits more values than the configured limit.

To make the 1,000 through 5,000 choices available, increase `max_input_vars` in
the configuration used by the web PHP SAPI. For example, the following value
exposes the 5,000 option while retaining Cacti's reserve:

```ini
max_input_vars = 5100
```

The CLI and web server can load different `php.ini` files. Change the
configuration used by PHP-FPM or the Apache PHP module, then restart that
service. The setting cannot be changed at runtime with `ini_set()` because PHP
classifies it as `INI_PERDIR`. Increase it only as far as the installation
requires because it also bounds how many GET, POST, and cookie variables PHP
accepts. See [PHP's `max_input_vars` documentation][ref-1].

[ref-1]: https://www.php.net/manual/en/info.configuration.php#ini.max-input-vars

---

Copyright (c) 2004-2026 The Cacti Group
