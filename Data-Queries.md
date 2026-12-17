# Data Queries

This page explains what a data query is, how to add one to Cacti, and which
settings the XML file of a data query accepts. It is for administrators who
create or change data queries. You need a device that Cacti can reach, a
Graph Template that uses a Data Template with the input method **Get SNMP
Data (Indexed)**, **Get Script Data (Indexed)**, or **Get Script Server Data
(Indexed)**, and permission to edit templates. The page describes Cacti 1.3.

<a id="overview"></a>

## How a Data Query Works

A data query lists the objects of one kind on a device, for example the
network interfaces, disk partitions, or processors, so that you can choose
which ones to graph. A data query does not create graphs. It returns a table
of rows. Cacti stores that table for each device and uses it when you create
graphs from the **New Graphs** page.

Every row needs a unique value, the index, that Cacti can use like a primary
key in SQL. Examples are `ifIndex` for SNMP network interfaces and the device
name for disk partitions.

Cacti knows three types of data query. They return the same kind of table
and differ in how they collect it.

| Type | How it collects the table |
| ---- | ------------------------- |
| SNMP query | Cacti sends SNMP requests to the device. |
| Script query | Cacti runs an external command for every request. |
| Script server query | Cacti sends the request to a PHP script that stays loaded. See [PHP Script Server](PHP-Script-Server.md). |

A data query has two parts:

- An XML file that defines where each value is and how to get it.
- A definition in Cacti that points to the XML file and connects the query to
  one or more Graph Templates.

<a id="user-interface"></a>

## Data Queries List

Open **Console > Data Collection > Data Queries** to see the data queries.
The table shows the name, the ID, the number of graphs and Graph Templates
that use the query, the Data Input Method, and the last update time. Cacti
does not delete a data query that a Graph uses.

![Data Query Interface](images/data-queries.png)

Select a data query to edit it. The edit page shows the XML Path, the Data
Input Method, and the list of Associated Graph Templates.

![Data Query Edit Interface](images/data-queries-edit1.png)

## Creating a Data Query

Create the XML file first. The sections [SNMP Query XML
Syntax](#snmp-query-xml-syntax), [Script Query XML
Syntax](#script-query-xml-syntax), and [Script Server XML
Syntax](#script-server-xml-syntax) describe it. Cacti ships examples in
`resource/snmp_queries/`, `resource/script_queries/`, and
`resource/script_server/`.

1. Open **Console > Data Collection > Data Queries** and select **Add**.
2. Fill in the fields in Table 12-1.
3. Select **Create**. Cacti shows the edit page of the new data query.
4. Read the message above the Associated Graph Templates list. If it says
   **Could not locate XML file.**, correct the **XML Path** and select
   **Save**. Cacti locks the associations until it finds the file.

###### Table 12-1. Field Description: Data Queries

| Name | Description |
| ---- | ----------- |
| Name | A name that identifies the data query in lists throughout Cacti. |
| Description | An optional description. Describe what the query returns and any requirements. |
| XML Path | The full path to the XML file. The default is `<path_cacti>/resource/`. Cacti replaces the tokens `<path_cacti>`, `<path_snmpget>`, and `<path_php_binary>` with the Cacti directory and the configured paths. The file must be inside the Cacti directory. Cacti refuses a path outside it, writes a `SECURITY` entry to the log, and the query returns no data. |
| Data Input Method | How Cacti handles the data from the query. Select **Get SNMP Data (Indexed)** for an SNMP query, **Get Script Data (Indexed)** for a script query, and **Get Script Server Data (Indexed)** for a script server query. |

<a id="associated-graph-templates"></a>

### Associated Graph Templates

Each data query needs at least one association with a Graph Template. The
association decides which kind of graph a user can create from the query. The
interface query, for example, has associations for traffic, errors, and
packets.

1. On the edit page of the data query, select **Add** in the **Associated
   Graph Templates** box.
2. Fill in the fields in Table 12-2 and select **Create**.
3. In **Associated Data Templates**, find each Data Source that the Graph
   Template uses. Choose the XML output field that supplies its value, then
   enable the check box to the right of the field. Cacti does not save the
   mapping of a Data Source whose check box is off.
4. Fill in **Suggested Values - Graphs** and **Suggested Values - Data
   Sources** (described below).
5. Select **Save**.

Repeat these steps for every kind of graph that the data query supports.

###### Table 12-2. Field Description: Associated Graph Templates

| Name | Description |
| ---- | ----------- |
| Name | A name for the kind of graph. A user sees this name as a choice when creating a graph from the data query. |
| Graph Template | The Graph Template for this association. The list contains only Graph Templates whose Data Templates use a data query input method. |

![Data Query Associated Graph Template Edit Interface](images/data-queries-edit2.png)

**Associated Data Templates** maps the Data Sources of the Graph Template to
output fields in the XML file. The XML file can define many output fields,
and a Graph Template needs only some of them.

Cacti does not allow you to remove an association while graphs use it. The
delete icon of an association with graphs is disabled, so that existing graphs
stay renderable.

#### Suggested Values

Suggested Values set the title of new graphs and the field values of new Data
Sources. Each entry has a **Field Name**, for example `title`, and a
**Suggested Value**. The value is text that can contain `|query_<field>|`
variables, where `<field>` is the name of a field in the XML file. For
example, `|query_ifAlias|` inserts the interface alias.

When you give a field several Suggested Values, Cacti tries them in the
order shown and uses the first one in which it can replace every variable.
Use the arrow icons to change the order. If an interface has no `ifAlias`,
Cacti uses the next Suggested Value, and so on. Put the most specific value
first and a value that always resolves last.

Cacti cuts each substituted value to the number of characters set in
**Console > Configuration > Settings > Visual** as **Data Source Field
Length** (default 40).

Suggested Values can also set Data Source settings. In the interface query,
for example, the `rrd_maximum` field takes its value from the interface speed
(`ifSpeed`).

### Verify the Data Query

1. Open **Console > Management > Devices** and edit a device.
2. In **Associated Data Queries**, select **Add Data Query**, choose your data
   query and a re-index method, then select **Add**.
3. Select the **Verbose Query** icon next to the data query.

The output lists each step and each row that Cacti found. If it lists no rows,
check the XML file, the SNMP settings of the device, or the script output.

Next, create graphs from the query on **Console > Create > New Graphs**, and
see [How To Work with Data Queries](How-To-Data-Queries.md).

<a id="snmp-query-xml-syntax"></a>

## SNMP Query XML Syntax

The root element of the file is not significant. Cacti ships its files with
`<interface>` as the root. This example is a shortened version of
`resource/snmp_queries/interface.xml`:

```xml
<interface>
   <name>Get SNMP Interfaces</name>
   <description>Queries a host for a list of monitorable interfaces</description>
   <oid_index>.1.3.6.1.2.1.2.2.1.1</oid_index>
   <oid_num_indexes>.1.3.6.1.2.1.2.1.0</oid_num_indexes>
   <index_order>ifName:ifDescr:ifHwAddr:ifIndex</index_order>
   <index_order_type>numeric</index_order_type>
   <index_title_format>|chosen_order_field|</index_title_format>

   <fields>
      <ifIndex>
         <name>Index</name>
         <method>walk</method>
         <source>value</source>
         <direction>input</direction>
         <oid>.1.3.6.1.2.1.2.2.1.1</oid>
      </ifIndex>
   </fields>
</interface>
```

###### Table 12-3. SNMP Query XML Settings Reference

| Field | Description |
| ----- | ----------- |
| name | Optional. A name for the SNMP query. Cacti does not use it. |
| description | Optional. A description of the SNMP query. Cacti does not use it. |
| oid_uptime | An OID that holds the uptime of the monitored object in ticks, for example for a Java virtual machine. When the device uses the re-index method **Uptime**, Cacti reads this OID instead of the standard SNMP uptime OID to decide whether to re-index. The alias `uptime_oid` also works. |
| oid_index | Required. An OID that Cacti walks to get the index values. Every row of a query needs a unique index. In the example, `oid_index` is the OID of `ifIndex`. When you parse the index from the OID with `oid_index_parse`, you still must give an OID that Cacti can walk, because Cacti discards the returned values. Any OID of an input field works. |
| index_type | Set to `nonunique` to let Cacti accept an index field whose values are not unique. By default Cacti skips such a field when it chooses the field to index on. |
| oid_index_parse | Use this only to parse the index from the OID itself. Cacti walks `oid_index`, applies the regular expression to each returned OID, and uses the first captured group as the index. Write it as `OID/REGEXP:` followed by the expression. |
| value_index_parse | Restricts the rows to those whose value from the `oid_index` walk matches a regular expression. Write it as `VALUE/REGEXP:` followed by the expression. For example, `<oid_index>.1.3.6.1.2.1.2.2.1.8</oid_index>` with `<value_index_parse>VALUE/REGEXP:^1$</value_index_parse>` keeps only the interfaces whose status is up. Combine it with `oid_index_parse` to get the index from the OID: `<oid_index_parse>OID/REGEXP:.*\.([0-9]+)$</oid_index_parse>`. |
| oid_num_indexes | An OID that returns the number of rows. The re-index method **Index Count** reads it to decide when to rebuild the table. Without it, Cacti counts the rows that the walk of `oid_index` returns. |
| index_order | A colon-separated list of fields. Cacti picks the first field in the list whose values are unique and not empty and uses it as the index. List only fields with the direction `input` or `input-output`. If you omit the setting, Cacti uses the first field whose `source` is `index`. |
| index_transient | Set to `true` to keep graphing an index that disappears from the device cache after a re-index. Use it for indexes that come and go, for example PPPoE or user sessions. |
| index_orphan_removal | Set to `true` to let Cacti delete the poller items of data sources whose index no longer exists after a re-index. Cacti keeps them when the setting is absent. |
| index_order_type | How **New Graphs** sorts the rows. `numeric` sorts 1, 2, 3, 10, 20, 31. `alphabetic` sorts 1, 10, 2, 20, 3, 31. `natural` sorts the index as an IPv4 address, but a reindex logs it as an unknown type. `alpha` and `alphanumeric` are accepted without a warning but do not sort. Cacti logs a warning for any other value. |
| index_title_format | The title that Cacti shows for a row. Write an input field as `query_` plus its name between vertical bars, for example `\|query_ifDescr\|`. The variable `\|chosen_order_field\|` stands for the field that Cacti chose from `index_order`. |

###### Table 12-4. SNMP Query XML Field Settings Reference

Define each field of the query inside the `<fields>` element, as the example
shows. The element name of a field is its identifier. Use a name that is
unique in the query and has only letters and digits.

| Field | Description |
| ----- | ----------- |
| name | A name that Cacti shows to the user for this field. |
| method | How Cacti collects the field. `get` sends an SNMP get for the field OID followed by the index. `walk` walks the field OID. Both return the same values when all OIDs belong to one SNMP table, and `walk` is usually faster. |
| source | How Cacti derives the value of each row. `value` uses the value that SNMP returns. `index` uses the index of the row. Use it with `oid_index_parse`, and omit `<oid>`. `OID/REGEXP:` applies a regular expression to the OID and uses the first captured group. The IP address of an interface in `interface.xml` uses it. `VALUE/REGEXP:` applies a regular expression to the value and uses the first captured group. `OIDVALUE/REGEXP:` takes the form `OIDVALUE/REGEXP:<pattern>:<replacement>`, and Cacti applies it to the OID. `OID2HEX/REGEXP:` parses the OID to extract values such as IPv6 addresses and also honors `oid_index_parse`. The next three forms work with the `walk` method only. `VALUE/TEST:<value>:<then>:<else>` returns `<then>` when the SNMP value equals `<value>`, otherwise `<else>`. `VALUE/TABLE:<key>:<text>[:<key>:<text>...]` translates a value through a table and returns `N/A` for a value that is not in the table. `VALUE/HEX2IP:<start>:<length>` converts a hexadecimal value to a dotted IP address. |
| direction | `input` fields are the known, mostly static values that identify a row. When a user creates a graph, Cacti asks the user to choose among the input values. `output` fields are the values that Cacti graphs, for example bytes or errors for an interface. `input-output` fields are both. |
| oid | The OID of the field. Cacti reads the value of a row at `oid.<index>`. |
| oid_rewrite_pattern | A regular expression, written as `OID/REGEXP:` followed by the expression. Cacti replaces each match in the OID with `oid_rewrite_replacement`. |
| oid_rewrite_replacement | The replacement text for `oid_rewrite_pattern`. The rewrite takes place only when you set both settings. |
| oid_suffix | A suffix that Cacti appends to each OID of the get or walk. Cacti applies it before the OID rewrite. For an input field, Cacti then collects the values with an SNMP get. |
| rewrite_index | Builds the index of an input field from the values of other fields. The text is a dotted number in which `\|query_<field>\|` stands for the numeric value of another field and `\|index\|` for the row index, for example `\|query_ifIndex\|.1`. The result must contain only digits and dots, and the fields that it uses must already be processed. For an input field, Cacti then collects the values with an SNMP get. |
| rewrite_value | A translation map of one or more entries with `<match>` and `<replace>` elements. Cacti replaces a value that equals a `<match>` with the `<replace>` text. Use it to turn codes into words. |
| output_format | How Cacti asks for the value: `ascii` or `hex`. Any other value, or none, lets SNMP choose the format. |

<a id="script-query-xml-syntax"></a>

## Script Query XML Syntax

This example is a shortened version of `resource/script_queries/unix_disk.xml`:

```xml
<interface>
   <name>Get Unix Mounted Partitions</name>
   <description>Queries a list of mounted partitions on a unix-based host with the 'df' command.</description>
   <script_path>perl |path_cacti|/scripts/query_unix_partitions.pl</script_path>
   <arg_index>index</arg_index>
   <arg_query>query</arg_query>
   <arg_get>get</arg_get>
   <arg_num_indexes>num_indexes</arg_num_indexes>
   <output_delimiter>:</output_delimiter>
   <index_order>dskDevice</index_order>
   <index_order_type>alphabetic</index_order_type>
   <index_title_format>|chosen_order_field|</index_title_format>

   <fields>
      <dskDevice>
         <name>Device Name</name>
         <direction>input</direction>
         <query_name>device</query_name>
      </dskDevice>
   </fields>
</interface>
```

The script receives these arguments:

- `<arg_index>`: print one index per line.
- `<arg_query> <query_name>`: print one `index<delimiter>value` line for every
  row.
- `<arg_get> <query_name> <index>`: print the value for one row.
- `<arg_num_indexes>`: print the number of rows.

###### Table 12-5. Script Query XML Settings

| Field | Description |
| ----- | ----------- |
| name | Optional. A name for the script query. Cacti does not use it. |
| description | Optional. A description of the script query. Cacti does not use it. |
| script_path | The command that handles the query. Cacti replaces `\|path_cacti\|` and `\|path_php_binary\|` in this setting and no other path tokens. Use full paths for programs: a bare name, such as `perl` in the example, works only if the poller's `PATH` finds it. Cacti refuses a path that contains `..` or a control character. On Windows it also refuses a path that contains any of `& \| < > ^ % ; $ # * ? [ ] { }`, a backtick, or an unpaired double quote; on other systems it escapes shell characters. |
| arg_prepend | Optional. A list of device variables, for example `\|host_hostname\|`, that Cacti puts in front of the other arguments. Cacti splits the list at spaces and commas, keeps a quoted string together as one item, and quotes each item as one argument. |
| arg_index | The argument that makes the script return the list of indexes. |
| arg_query | The argument that makes the script return the values of one field for all indexes. Cacti adds the `query_name` of the field. |
| arg_get | The argument that makes the script return one value. Cacti adds the `query_name` of the field and the index. |
| arg_num_indexes | The argument that makes the script return the number of rows. The re-index method **Index Count** uses it to decide when to rebuild the table. Without it, Cacti counts the rows that `arg_index` returns. |
| output_delimiter | The one-character delimiter between index and value in the output of `arg_query`. Cacti also accepts the old misspelling `output_delimeter`. |
| index_order | A colon-separated list of input fields, for example `dskDevice:dskMount`. Cacti picks the first field whose values are unique and not empty. List only fields with the direction `input` or `input-output`. |
| index_transient | Set to `true` to keep graphing an index that disappears from the device cache after a re-index. |
| index_order_type | `numeric`, `alphabetic`, or `natural`. See Table 12-3. |
| index_title_format | The title that Cacti shows for a row. Use `\|query_<field>\|` and `\|chosen_order_field\|`. See Table 12-3. |

###### Table 12-6. Script Query XML Field Settings

Define each field of the query inside the `<fields>` element. Use a unique
name that has only letters and digits for each field.

| Field | Description |
| ----- | ----------- |
| name | A name that Cacti shows to the user for this field. |
| direction | `input`, `output`, or `input-output`. Input fields are the values that identify a row. A user chooses among them when creating a graph. Output fields are the values that Cacti graphs, for example the free space of a partition. |
| query_name | The name that Cacti passes to the script to ask for this field. For example, the command `<script> query <query_name>` must return the values. |

<a id="script-server-xml-syntax"></a>

## Script Server XML Syntax

A script server query uses the same settings as a script query, plus two that
select the PHP function and the script server. This example is a shortened
version of `resource/script_server/host_cpu.xml`:

```xml
<interface>
    <name>Get Host MIB CPUs</name>
    <script_path>|path_cacti|/scripts/ss_host_cpu.php</script_path>
    <script_function>ss_host_cpu</script_function>
    <script_server>php</script_server>
    <arg_prepend>|host_hostname| |host_id| |host_snmp_version|:|host_snmp_port|:|host_snmp_timeout|:|host_ping_retries|:|host_max_oids|</arg_prepend>
    <arg_index>index</arg_index>
    <arg_query>query</arg_query>
    <arg_get>get</arg_get>
    <arg_num_indexes>num_indexes</arg_num_indexes>
    <output_delimiter>!</output_delimiter>
    <index_order>hrProcessorFrwID</index_order>
    <index_order_type>numeric</index_order_type>
    <index_title_format>CPU#|chosen_order_field|</index_title_format>

    <fields>
        <hrProcessorFrwID>
            <name>Processor Index Number</name>
            <direction>input</direction>
            <query_name>index</query_name>
        </hrProcessorFrwID>

        <hrProcessorLoad>
            <name>Processor Usage</name>
            <direction>output</direction>
            <query_name>usage</query_name>
        </hrProcessorLoad>
    </fields>
</interface>
```

###### Table 12-7. Script Server XML Settings

| Field | Description |
| ----- | ----------- |
| name | Optional. A name for the query. Cacti does not use it. |
| description | Optional. A description of the query. Cacti does not use it. |
| script_path | The path of the PHP script. Cacti starts it with the PHP binary that is set in **Console > Configuration > Settings > Paths** and replaces `\|path_cacti\|` and `\|path_php_binary\|`. |
| script_function | The function in the script that Cacti calls. One script can hold the functions of several data queries. |
| script_server | The script server that runs the script. The shipped file uses `php`. |
| arg_prepend | A list of device variables that Cacti passes after the function name. The script uses them to identify the device and to read its SNMP settings. Cacti puts the values on the command line, so any user on the Cacti server can see them in the process list while the script runs. Use only the variables that the script needs. See the note after this table. |
| arg_index | The argument that makes the script return the list of indexes. |
| arg_query | The argument that makes the script return the values of one field for all indexes. |
| arg_get | The argument that makes the script return one value for a field and an index. |
| arg_num_indexes | The argument that makes the script return the number of rows. |
| output_delimiter | The one-character delimiter between index and value in the output of `arg_query`. |
| index_order | A colon-separated list of input fields. Cacti picks the first field whose values are unique and not empty. |
| index_transient | Set to `true` to keep graphing an index that disappears after a re-index. |
| index_order_type | `numeric`, `alphabetic`, or `natural`. See Table 12-3. |
| index_title_format | The title that Cacti shows for a row. Use `\|query_<field>\|` and `\|chosen_order_field\|`. See Table 12-3. |

Variables such as `|host_snmp_community|`, `|host_snmp_password|`, and
`|host_snmp_priv_passphrase|` are valid in `arg_prepend`. Cacti escapes them,
but a script that receives credentials as arguments shows them in the process
list. Prefer to read the credentials of a device from the Cacti database in
the script.

###### Table 12-8. Script Server XML Field Settings

Script server fields use the same settings as the script query fields in
Table 12-6.

| Field | Description |
| ----- | ----------- |
| name | A name that Cacti shows to the user for this field. |
| direction | `input`, `output`, or `input-output`, as in Table 12-6. |
| query_name | The name that Cacti passes to the script to ask for this field. |

---

Copyright (c) 2004-2026 The Cacti Group
