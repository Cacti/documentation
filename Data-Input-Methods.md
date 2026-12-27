# Data Input Methods

Choose a data input method to tell the collector how to retrieve values.
A [data template](Data-Source-Templates.md) maps the method's output fields
to named series in an RRD file. A graph template chooses which series to plot.

For a single SNMP value, try **Get SNMP Data**. For a table of interfaces
or disks, use an indexed method with a [data query](Data-Queries.md).
For a local command, use **Script/Command**. PHP functions that run in the
[script server](PHP-Script-Server.md) can reuse a running interpreter.

## Creating a Data Input Method

Open **Console > Data Collection > Data Input Methods**. Check whether an
existing method supplies the fields you need. To add one, select **Add** (+)
and complete the following fields.

###### Table 11-1. Field Description: Data Input Methods

Name | Description
--- | ---
Name | Give the data input method a name that you will use to identify it
Input Type | Select the type of **Data Input Method** you are trying to create
Input String | This field is only used when the Input Type is set to **Script/Command**

The `Name` specified will be used throughout Cacti to identify the human
readable name given to the **Data Input Method**.  Careful consideration should
be made to identify the **Data Input Method** uniquely. Very similar names
lead to confusion as your Cacti system grows.

Valid options for `Input Type` are **Script/Command** and **Script Server**.
Cacti also provides built-in **Data Input Methods** of the types **SNMP Get**,
**SNMP Query**, **Script Query**, **Script Server Query**, **Stream Data**, and
**Stream Data Query**. You cannot create methods of these types. They are in
the Cacti database but hidden from the list.

When the type is set to `Script/Command`, the `Input String` specifies the full
path to the script including any per **Data Source** input variables.  **Data
Source** input variables must be enclosed in greater than and less than
characters. For instance, if you are passing an IP address to a script, your
input string might look something like: `/path/to/script.pl <ip>` When the user
creates a **Data Source** based on this **Data Input Method**, they will be
prompted for an IP address to pass onto the script.

When you are finished filling in all necessary fields, click the Create button
to continue. Upon saving the new **Data Input Method**, you will be presented
with two new sections to complete.  Those sections will instruct Cacti what to
pass to the Script, known as `Input Fields` otherwise known as `Input
Parameters` and how to handle the output data, which Cacti calls `Output
Fields`.

The `Input Fields` box is used to define any fields that require information
from the user or from various data within the Cacti Database such as the
hostname, ip address, host id, etc. Any input fields referenced in the input
string must be defined here.

The `Output Fields` box is used to define each field that you expect back from
the script and will be eventually stored in both the database and RRDfiles.

*All **Data Input Methods** must have at least one output field defined*, but
may have more than one depending on the type.

### Data Input Fields

To define a new field, click the plus sign (+) next to the input or output field
boxes. You will be presented with some or all of the fields below depending on
whether you are adding an input or output field.

###### Table 11-2. Field Description: Data Input Fields

Name | Description
--- | ---
Field/Field Name | You will be presented a drop down list of the unused braced input fields from the command
Friendly Name | Enter a more descriptive name for this field
Regular Expression Match (Input Only) | Enter a valid regular expression as to how to modify the output
Allow Empty Input (Input Only) | Can the input value of this field be blank or not
Special Type Code (Input Only) | Pull the input data from the Cacti database and don't prompt the user for this input value
Update RRDfile (Output Only) | Checked if you intend this output data to be stored in an RRDfile

The `Field Name` must contain no spaces or other non-alphanumeric characters
(except '-' or '_').

If you want to enforce a certain regular expression pattern when the user enters
a value into `Regular Expression Match (Input Only)` for this Data Input Field,
use a Perl-compatible regular expression (PCRE), as required by PHP's
`preg_*` functions.

If the Data Input Field needs to reference another field internally, you can
enter this into the `Special Type Code`. For instance, if your field requires a
host name from the user, you can enter 'hostname' here and Cacti will fill
this field in with the host name of the selected host.

###### Table 11-3. Special Type Codes

Field Name | Description
--- | ---
hostname | The hostname
host_id | The device id
location | The device location
snmp_community | The SNMP community
snmp_username | The SNMP username
snmp_password | The SNMPv3 authentication password
snmp_auth_protocol | The SNMPv3 authentication protocol
snmp_priv_passphrase | The SNMPv3 privacy passphrase
snmp_priv_protocol | The SNMPv3 privacy protocol
snmp_context | The SNMPv3 context
snmp_engine_id | The SNMPv3 engine id
snmp_version | The SNMP version
snmp_port | The SNMP port
snmp_timeout | The SNMP timeout
snmp_retries | The SNMP retries
external_id | The external id

Plugins can add further codes through the `valid_host_fields` hook.

If you enable the `Update RRDfile`, Cacti will insert the return value from this
field into the RRDfile. This box needs to be checked for at least one output
field per data input source, but can be left blank to have Cacti store the value
only in the database instead.

When you are finished filling in all necessary fields, click the Create button
to continue. You will be redirected back to the **Data Input Method** edit page.
From here you can continue to add additional fields, or click Save on this
screen when finished.

## Making Your Scripts Work With Cacti

Test the command as the collector account on the host that runs the poll.
Use absolute paths and check read and execute permissions. The `scripts/`
directory in your Cacti installation contains examples.

For one output field, print only the value. A process count might look
like this.

```text
67
```

For multiple fields, print one line of space-separated `name:value`
pairs. For example, report the one-, five- and fifteen-minute load averages
using the exact field names from the method.

```text
1min:0.40 5min:0.32 10min:0.01
```

The bundled Linux script `scripts/loadavg_multi.pl` labels the third
value `10min` even though it reads the 15-minute average. Keep the
[existing field name](Visual-Templates.md) when mapping that output.

Keep units and diagnostic messages out of the result. If a graph stays
empty, compare the returned field names with the method, then verify each
output mapping in the data template. Check the poller log for timeouts
and permission errors.

## Walkthrough

Follow [Create a data input method](How-To-Create-Data-Input-Method.md)
to take a script result through the data and graph templates to a device.

---

Copyright (c) 2004-2026 The Cacti Group
