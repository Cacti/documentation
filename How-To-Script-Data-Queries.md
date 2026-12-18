# Script Data Query Walkthrough

This walkthrough shows how to write a **Script Query**: the script, the XML
file, and all needed templates. Use a script query when your target has indexed
readings that are **not** available through SNMP but through another method,
for example HTTP, SSH, or NRPE. A script query works much like an SNMP data
query. You need basic PHP skills and the knowledge of [Data
Queries](Data-Queries.md).

The example gathers interface traffic data. Interface traffic is available
through SNMP and an SNMP query is faster, so use the example to learn the
principles and not for production. The script is written in PHP because you
can reuse Cacti functions and existing PHP scripts. The same principles apply
to other languages.

This walkthrough does not cover a **Script Server Data Query**. See [PHP Script
Server](PHP-Script-Server.md) for it and for the XML tags that it needs.

A script query has a drawback. Cacti starts a PHP instance each time it
fetches a value from the target device, so it is slower than SNMP. Spine does
not change that, because Spine also has to start PHP. The **Script Server Data
Query** avoids this overhead.

The inline code fragments on this page illustrate the query protocol and are
not complete scripts. The downloadable script at the end of the page is the
runnable example.

## Basic Script

The starting point will be some very basic PHP script. Put it into
`<path_cacti>/scripts/query_interface_traffic.php`. It will show interface
indices only for the given target host. The script takes two parameters as
input, the **hostname** of the target and the string **index**. You have to
implement the **index method**, as OO programmers would say. In this case,
there's an “if” clause to process index requests. Output is a list of indices,
each one on a separate line.

```php
<?php

# include some cacti files for ease of use
include(dirname(__FILE__) . '/../include/cli_check.php');
include(dirname(__FILE__) . '/../lib/snmp.php');

# define all OIDs we need for further processing
$oids = array(
    'index' => '.1.3.6.1.2.1.2.2.1.1',
);

$xml_delimiter  =  '!';

# all required input params
$hostname        = $_SERVER['argv'][1];        # hostname/IP@
$cmd             = $_SERVER['argv'][2];        # one of: index/query/get

# put your own community string here
$snmp_community  = 'public';            # community string
$snmp_version    = 1;                # snmp version
$snmp_port       = 161;              # snmp port
$snmp_timeout    = 500;              # snmp timeout
$snmp_retries    = 3;                # snmp retries
$max_oids        = 1;                # max oids for V2/V3 hosts
# required for SNMP V3
$snmp_auth_username       = '';
$snmp_auth_password       = '';
$snmp_auth_protocol       = '';
$snmp_priv_passphrase     = '';
$snmp_priv_protocol       = '';
$snmp_context             = '';

# -------------------------------------------------------------------------
# main code starts here
# -------------------------------------------------------------------------

# -------------------------------------------------------------------------
# script MUST respond to index queries
#       the command for this is defined within the XML file as
#       <arg_index>index</arg_index>
#       you may replace the string 'index' both in the XML and here
# -------------------------------------------------------------------------
#       php -q <script> <params> index
# will list all indices of the target values
# e.g. in case of interfaces
#      it has to respond with the list of interface indices
# -------------------------------------------------------------------------
if ($cmd == 'index') {
    # retrieve all indices from target
    $return_arr = reindex(cacti_snmp_walk($hostname, $snmp_community,
    $oids['index'], $snmp_version, $snmp_auth_username,
    $snmp_auth_password, $snmp_auth_protocol, $snmp_priv_passphrase, $snmp_priv_protocol,
    $snmp_context, $snmp_port, $snmp_timeout, $snmp_retries, $max_oids, SNMP_POLLER));

    # and print each index as a separate line
    for ($i=0;($i<sizeof($return_arr));$i++) {
        print $return_arr[$i] . "\n";
    }
} else {
    print "Invalid use of script query, required parameters:\n\n";
    print "    <hostname> <cmd>\n";
}

function reindex($arr) {
    $return_arr = array();

    for ($i=0;($i<sizeof($arr));$i++) {
        $return_arr[$i] = $arr[$i]['value'];
    }

    return $return_arr;
}
```

It will be called like this:

```shell
php -q query_interface_traffic.php <your target host> index
1
2
3
4
```

In this example the `<target>` has 4 indexes (interfaces).

### Discussion: function_reindex

The script calls `cacti_snmp_walk` for this reason. This function is part of
Cacti itself and eases the use of SNMP. Its output looks like:

```text
Array
(
    [0] => Array
        (
            [oid] => 1.3.6.1.2.1.2.2.1.1.1
            [value] => 1
        )

    [1] => Array
        (
            [oid] => 1.3.6.1.2.1.2.2.1.1.2
            [value] => 2
        )

    [2] => Array
        (
            [oid] => 1.3.6.1.2.1.2.2.1.1.3
            [value] => 3
        )

    [3] => Array
        (
            [oid] => 1.3.6.1.2.1.2.2.1.1.4
            [value] => 4
        )

)
```

The values of interest are stored in `$return_arr[$i] = $arr[$i][“value”];`. The
**function_reindex** gets them all.

## XML File

This given, the first step will be the XML file defining how to access index
values only. So change to your `<path_cacti>/resource/script_queries` directory
and create a file named **ifTraffic.xml**. You can choose your own
name.

```xml
<interface>
    <name>Get Interface Traffic Information</name>
    <script_path>"|path_php_binary|" -q "|path_cacti|/scripts/query_interface_traffic.php"</script_path>
    <arg_prepend>|host_hostname|</arg_prepend>
    <arg_index>index</arg_index>

    <fields>
        <ifIndex>
            <name>Index</name>
            <direction>input</direction>
            <query_name>index</query_name>
        </ifIndex>
    </fields>
</interface>
```

Let's talk about the header elements:

| field       | description                                                                                                                                                                                             |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| name        | Short Name; choose your own one if you want                                                                                                                                                             |
| script_path | Whole command to execute the script from cli. `path_php_binary` is a Cacti builtin variable for `/the/full/path/to/php`. `path_cacti` in turn gives the path of the current Cacti installation directory. |
| arg_prepend | All arguments passed to the script go here. There are some builtin variables, again. `host_hostname` represents the hostname of the device this query will be associated to.                            |
| arg_index   | The string given here will be passed just after all `<arg_prepend>` to the script for indexing requests. Up to now, this is the only method our script will answer to.                                  |
| fields      | All fields will be defined in this section. Up to now, only the index field is defined                                                                                                                  |
| name        | The name of this very field                                                                                                                                                                             |
| query_name  | Name of this field when performing a query or a get request (will be shown later, don't worry now).                                                                                                     |

| direction | Description                                                                                                                                                                               |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| input     | defines all fields that serve as a descriptive information to a specific table index. These values will not be graphed but may be printed in e.g. graph titles by means of `query\_<name>` |
| output    | defines all fields that will yield a number that should be stored in some RRDfile                                                                                                         |

Now save this file and implement it in Cacti. First, go to
**Data Queries** to see

![Script Data Query - Add 01](images/dq-add-01.preview.png)

and **Add** a new one:

![Script Data Query - Add 02](images/dq-add-02.preview.png)

Fill in Short and Long Names at your wish. Enter the file name of the XML file
and do not forget to choose **Get Script Data (Indexed)**. Select **Create** to
see

![Script Data Query - Add 03](images/dq-add-03.preview.png)

It has now **Successfully located XML file**. But this does not mean that there
are no errors. Next, turn to the **Device** you want to
query and add the new **Data Query** as shown:

![Script Data Query - Associate 01](images/dev-dq-01.preview.png)

The re-index method **Index Count** tells Cacti to re-index not only on reboot
but each time the index count changes, for example the number of interfaces.
When done, see the results as

![Script Data Query - Associate 02](images/dev-dq-02.preview.png)

To see your script at work, select **Verbose Query** to see:

![Script Data Query - Associate 03](images/dev-dq-03.preview.png)

## Completing the Script

Now improve the basic script. First, define all the variables
(OIDs) this script should ask for.

```php
<?php

/* do NOT run this script through a web browser */
if (!isset($_SERVER["argv"][0]) || isset($_SERVER['REQUEST_METHOD'])  || isset($_SERVER['REMOTE_ADDR'])) {
    die("<br><strong>This script is only meant to run at the command line.</strong>");
}

# deactivate http headers
$no_http_headers = true;
# include some cacti files for ease of use
include(dirname(__FILE__) . "/../include/global.php");
include(dirname(__FILE__) . "/../lib/snmp.php");

# define all OIDs we need for further processing
$oids = array(
    "index"         => ".1.3.6.1.2.1.2.2.1.1",
    "ifstatus"      => ".1.3.6.1.2.1.2.2.1.8",
    "ifdescription" => ".1.3.6.1.2.1.2.2.1.2",
    "ifname"        => ".1.3.6.1.2.1.31.1.1.1.1",
    "ifalias"       => ".1.3.6.1.2.1.31.1.1.1.18",
    "iftype"        => ".1.3.6.1.2.1.2.2.1.3",
    "ifspeed"       => ".1.3.6.1.2.1.2.2.1.5",
    "ifHWaddress"   => ".1.3.6.1.2.1.2.2.1.6",
    "ifInOctets"    => ".1.3.6.1.2.1.2.2.1.10",
    "ifOutOctets"   => ".1.3.6.1.2.1.2.2.1.16",
    );
$xml_delimiter          =  "!";
```

The next step removes all the builtin “magic strings” and replaces them by
parameters. We'll have to change the XML template for that (see: `<arg_prepend>`
later on). Cacti supports more SNMP parameters since version 0.8.7:

```php
# all required input params
$hostname               = $_SERVER["argv"][1];
$snmp_community         = $_SERVER["argv"][2];
$snmp_version           = $_SERVER["argv"][3];
$snmp_port              = $_SERVER["argv"][4];
$snmp_timeout           = $_SERVER["argv"][5];
$max_oids               = $_SERVER["argv"][6];
# required for SNMP V3
$snmp_auth_username     = $_SERVER["argv"][7];
$snmp_auth_password     = $_SERVER["argv"][8];
$snmp_auth_protocol     = $_SERVER["argv"][9];
$snmp_priv_passphrase   = $_SERVER["argv"][10];
$snmp_priv_protocol     = $_SERVER["argv"][11];
$snmp_context           = $_SERVER["argv"][12];
$cmd                    = $_SERVER["argv"][13];
if (isset($_SERVER["argv"][14])) { $query_field = $_SERVER["argv"][14]; };
if (isset($_SERVER["argv"][15])) { $query_index = $_SERVER["argv"][15]; };

# get number of snmp retries from global settings
$snmp_retries   = read_config_option("snmp_retries");
```

The code responsible for the “index” option is left unchanged:

```php
# -------------------------------------------------------------------------
# script MUST respond to index queries
#       the command for this is defined within the XML file as
#       <arg_index>index</arg_index>
#       you may replace the string "index" both in the XML and here
# -------------------------------------------------------------------------
#       php -q <script> <params> index
# will all indices of the target values
# e.g. in case of interfaces
#      it has to respond with the list of interface indices
# -------------------------------------------------------------------------
if ($cmd == "index") {
    # retrieve all indices from target
    $return_arr = reindex(cacti_snmp_walk($hostname, $snmp_community,
    $oids["index"], $snmp_version, $snmp_auth_username,
    $snmp_auth_password, $snmp_auth_protocol, $snmp_priv_passphrase, $snmp_priv_protocol,
    $snmp_context, $snmp_port, $snmp_timeout, $snmp_retries, $max_oids, SNMP_POLLER));

    # and print each index as a separate line
    for ($i=0;($i<sizeof($return_arr));$i++) {
        print $return_arr[$i] . "\n";
    }
```

The new code implements the **query** function as follows

```php
#
# -------------------------------------------------------------------------
# script MUST respond to query requests
#       the command for this is defined within the XML file as
#       <arg_query>query</arg_query>
#       you may replace the string "query" both in the XML and here
# -------------------------------------------------------------------------
#       php -q <script> <params> query <function>
# where <function> is a parameter that tells this script,
# which target value should be retrieved
# e.g. in case of interfaces, <function> = ifdescription
#      it has to respond with the list of
#      interface indices along with the description of the interface
# -------------------------------------------------------------------------
} elseif ($cmd == "query" && isset($query_field)) {
    $rows = cacti_snmp_walk($hostname, $snmp_community,
        $oids[$query_field], $snmp_version, $snmp_auth_username,
        $snmp_auth_password, $snmp_auth_protocol, $snmp_priv_passphrase,
        $snmp_priv_protocol, $snmp_context, $snmp_port, $snmp_timeout,
        $snmp_retries, $max_oids, SNMP_POLLER);

    foreach ($rows as $row) {
        $index = substr($row['oid'], strrpos($row['oid'], '.') + 1);
        if (ctype_digit($index)) {
            print $index . $xml_delimiter . $row['value'] . "\n";
        }
    }
```

The last option is the **get** function

```php
#
# -------------------------------------------------------------------------
# script MUST respond to get requests
#       the command for this is defined within the XML file as
#       <arg_get>get</arg_get>
#       you may replace the string "get" both in the XML and here
# -------------------------------------------------------------------------
#       php -q <script> <params> get <function> <index>
# where <function> is a parameter that tells this script,
# which target value should be retrieved
# and   <index>    is the index that should be queried
# e.g. in case of interfaces, <function> = ifdescription
#                             <index>    = 1
#      it has to respond with
#      the description of the interface for interface #1
# -------------------------------------------------------------------------
} elseif ($cmd == "get" && isset($query_field) && isset($query_index)) {
    print (cacti_snmp_get($hostname, $snmp_community,
        $oids[$query_field] . ".$query_index", $snmp_version, $snmp_auth_username,
        $snmp_auth_password, $snmp_auth_protocol, $snmp_priv_passphrase, $snmp_priv_protocol,
        $snmp_context, $snmp_port, $snmp_timeout, $snmp_retries, SNMP_POLLER));
```

The rest of it is left unchanged. For completeness, the rest is repeated here

```php
# -------------------------------------------------------------------------
# -------------------------------------------------------------------------
} else {
    print "Invalid use of script query, required parameters:\n\n";
    print "    <hostname> <community> <version> <snmp_port> <timeout>
        <max_oids> <auth_user> <auth_passphrase> <auth_proto>
        <priv_passphrase> <priv_proto> <context> <cmd>\n";
}

function reindex($arr) {
    $return_arr = array();

    for ($i=0;($i<sizeof($arr));$i++) {
        $return_arr[$i] = $arr[$i]["value"];
    }

    return $return_arr;
}

?>
```

You may want to copy all those fragments together and replace the basic script.
Now try the command line. The “index” option was already
shown, but is repeated here

```console
[me@gandalf scripts]$ php -q query_interface_traffic.php <target> <community> 1 161 500 "" "" "" "" "" "" "" index
1
2
3
4
```

### The Complete XML File

Next, complete the XML file given in the
[XML File](#xml-file) section. Find it at
`<path_cacti>/resource/script_queries/ifTraffic.xml`.

```xml
<interface>
    <name>Get Interface Traffic Information</name>
    <script_path>"|path_php_binary|" -q "|path_cacti|/scripts/query_interface_traffic.php"</script_path>
    <arg_prepend>|host_hostname| |host_snmp_community| |host_snmp_version| |host_snmp_port| |host_snmp_timeout| |host_max_oids| "|host_snmp_username|" "|host_snmp_password|" "|host_snmp_auth_protocol|" "|host_snmp_priv_passphrase|" "|host_snmp_priv_protocol|" "|host_snmp_context|"</arg_prepend>
    <arg_index>index</arg_index>
    <arg_query>query</arg_query>
    <arg_get>get</arg_get>
    <output_delimiter>!</output_delimiter>
    <index_order>ifIndex</index_order>
    <index_order_type>numeric</index_order_type>
    <index_title_format>|chosen_order_field|</index_title_format>
```

Let's discuss the changes

| Field                         | Description                                                                                                                                                                                                                                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| arg_prepend                   | Cacti adds the parameters that the script needs. They are position-dependent. The SNMP version 3 parameters, for example `host_snmp_username` and `host_snmp_password`, are quoted. Without the quotes, the script would receive too few parameters when you do not use SNMP version 3. Cacti escapes every value that it puts on the command line. See the note below about credentials. |
| arg_query                     | The string passed to the query to perform query requests is given here. So you may modify it to your liking (in this case, the script has to be modified accordingly).                                                                                                                                                                            |
| arg_get                       | Same as above for get requests                                                                                                                                                                                                                                                                                                                    |
| output_delimiter              | The delimiter used for query requests to separate index and value                                                                                                                                                                                                                                                                                 |
| index_order (optional)        | Cacti will attempt to find the best field to index off of based on whether each row in the query is unique and non-null. If specified, Cacti will perform this check on the fields listed here in the order specified. Only input fields can be specified and multiple fields should be delimited with a comma.                                   |
| index_title_format (optional) | Specify the title format to use when representing an index to the user. Any input field name can be used as a variable if enclosed in pipes ( ). The variable `chosen_order_field` will be substituted with the field chosen by Cacti to index off of (see index_order above). Text constants are allowed as well                                 |
| index_order_type (optional)   | For sorting purposes, specify whether the index is numeric or alphanumeric.                                                                                                                                                                                                                                                                       |

> **WARNING**: This `arg_prepend` passes the SNMP community and the SNMP
> version 3 credentials to the script as command-line arguments. Any user on the
> Cacti server can read them in the process list while the script runs. Cacti
> escapes each value, but escaping does not hide it. Pass only the values that
> the script needs. For SNMP version 1 or 2c, drop the version 3 parameters.
> Never build a shell command from these arguments in your script. Call the
> Cacti SNMP functions, as the example does.

| Type       | Description                                                                        |
| ---------- | ---------------------------------------------------------------------------------- |
| numeric    | The indexes in this script query are to be sorted numerically (ie. 1,2,3,10,20,31) |
| alphabetic | The indexes in this script query are to be sorted alphabetically (1,10,2,20,3,31)  |

Now the fields section:

```xml
    ....
    <fields>
        <ifIndex>
            <name>Index</name>
            <direction>input</direction>
            <query_name>index</query_name>
        </ifIndex>

        <ifstatus>
            <name>Status</name>
            <direction>input</direction>
            <query_name>ifstatus</query_name>
        </ifstatus>

        <ifdescription>
            <name>Description</name>
            <direction>input</direction>
            <query_name>ifdescription</query_name>
        </ifdescription>

        <ifname>
            <name>Name</name>
            <direction>input</direction>
            <query_name>ifname</query_name>
        </ifname>

        <ifalias>
            <name>Alias</name>
            <direction>input</direction>
            <query_name>ifalias</query_name>
        </ifalias>

        <iftype>
            <name>Type</name>
            <direction>input</direction>
            <query_name>iftype</query_name>
        </iftype>

        <ifspeed>
            <name>Speed</name>
            <direction>input</direction>
            <query_name>ifspeed</query_name>
        </ifspeed>

        <ifHWaddress>
            <name>HWaddress</name>
            <direction>input</direction>
            <query_name>ifHWaddress</query_name>
        </ifHWaddress>

        <ifInOctets>
            <name>InOctets</name>
            <direction>output</direction>
            <query_name>ifInOctets</query_name>
        </ifInOctets>

        <ifOutOctets>
            <name>OutOctets</name>
            <direction>output</direction>
            <query_name>ifOutOctets</query_name>
        </ifOutOctets>
    </fields>
</interface>
```

These fields are related to the **OID** array of the script. The **query_name**
strings must match the OID names **exactly**. All but the last two fields use
**direction input**. All variables representing
numeric values to be graphed must be defined as **direction output** instead.

Now test the “query” option. The keyword “query” must be given along with
the variable that should be queried. The script now will scan all indices and
report the contents of the given variable as follows:

```console
[me@gandalf scripts]$ php -q query_interface_traffic.php <target> <community> 1 161 500 "" "" "" "" "" "" "" query iftype
1!ethernetCsmacd(6)
2!0
3!0
4!ethernetCsmacd(6)
```

The output reports the index, followed by the chosen delimiter. Then, the
content of the requested variable is printed.

Last, the “get” option is shown. The keyword “get” is required, followed again
by the variable (see above). The last needed option is the index, for which the
“get” should be performed. Contrary to the “query” option, only one index is
scanned. So the index number is not required and will not be printed.

```console
[me@gandalf scripts]$ php -q query_interface_traffic.php <target> <community> 1 161 500 "" "" "" "" "" "" "" get iftype 1
ethernetCsmacd(6)
```

The output is not followed by a “newline”!

## See it at work

Return to the **Device** and select **Verbose Query** again. The following
output is abbreviated and comes from an older release. Current releases word
some lines differently and add a time stamp to each line:

```console
+ Running data query [21].
+ Found type = '4 '[script query].
+ Found data query XML file at '/var/www/html/cacti/resource/script_queries/ifTraffic.xml'
+ XML file parsed ok.
+ Executing script for list of indexes '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" index'
+ Executing script query '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" query index'
+ Found item [ifIndex='1'] index: 1
+ Found item [ifIndex='2'] index: 2
+ Found item [ifIndex='3'] index: 3
+ Found item [ifIndex='4'] index: 4
+ Executing script query '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" query ifstatus'
+ Found item [ifstatus='up(1)'] index: 1
+ Found item [ifstatus='up(1)'] index: 2
+ Found item [ifstatus='up(1)'] index: 3
+ Found item [ifstatus='up(1)'] index: 4
+ Executing script query '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" query ifdescription'
+ Found item [ifdescription='Ethernet0'] index: 1
+ Found item [ifdescription=''] index: 2
+ Found item [ifdescription=''] index: 3
+ Found item [ifdescription='Ethernet1'] index: 4
+ Executing script query '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" query ifname'
+ Found item [ifname=''] index: 1
+ Found item [ifname=''] index: 2
+ Found item [ifname=''] index: 3
+ Found item [ifname=''] index: 4
+ Executing script query '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" query ifalias'
+ Found item [ifalias=''] index: 1
+ Found item [ifalias=''] index: 2
+ Found item [ifalias=''] index: 3
+ Found item [ifalias=''] index: 4
+ Executing script query '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" query iftype'
+ Found item [iftype='ethernetCsmacd(6)'] index: 1
+ Found item [iftype='0'] index: 2
+ Found item [iftype='0'] index: 3
+ Found item [iftype='ethernetCsmacd(6)'] index: 4
+ Executing script query '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" query ifspeed'
+ Found item [ifspeed='100000000'] index: 1
+ Found item [ifspeed='0'] index: 2
+ Found item [ifspeed='0'] index: 3
+ Found item [ifspeed='10000000'] index: 4
+ Executing script query '/usr/bin/php -q /var/www/html/cacti/scripts/query_interface_traffic.php router snmp-get 1 161 600 10 "admin" "admin" "MD5" "" "DES" "" query ifHWaddress'
+ Found item [ifHWaddress='00:30:30:2E:35:30:2E:37:46:2E:30:43:2E:30:30:2E:44:16:00:00:00:01:00'] index: 1
+ Found item [ifHWaddress=''] index: 2
+ Found item [ifHWaddress=''] index: 3
+ Found item [ifHWaddress=''] index: 4
+ Found data query XML file at '/var/www/html/cacti/resource/script_queries/ifTraffic.xml'
+ Found data query XML file at '/var/www/html/cacti/resource/script_queries/ifTraffic.xml'
+ Found data query XML file at '/var/www/html/cacti/resource/script_queries/ifTraffic.xml'
```

The SNMP user name, password, and other values may differ from your installation
defaults. The output shows that Cacti scanned all XML **fields** with the
**direction input**. The **direction output** fields are missing on purpose,
because they do not make sense as header fields. Cacti writes them to RRD
files.

## Create the Data Template

As usual, the next step is to create the **Data Template**. Select that menu
item and **Add**:

![Script Data Query - Data Template 01](images/dev-dt-01.preview.png)

and find:

![Script Data Query - Data Template 02](images/dev-dt-02.preview.png)

Fill in **Data Template Name**, **Data Source Name**, and, most important,
select **Data Input Method** to read **Get Script Data (Indexed)**, and **Data
Source Profile**.

When you create the **Data Template** and **Graph Template**, select the
override check box next to the name and title fields. When you first create
graphs with the data query, Cacti uses the `Suggested Values` to name them. If
you later edit the templates and leave the override check box cleared, saving
overwrites all the data source and graph names.

Before you select **Create**, go to the lower half of the form and complete the
first RRD file Data Source. Enter the **Internal Data Source Name**. You can
choose this name freely, but it is limited to 19 characters and spaces are not
allowed. There's no need to
match it to any of the XML field names. As the OID is a **COUNTER**, the **Data
Source Type** must be selected appropriately. `Create`.

![Script Data Query - Data Template 04](images/dev-dt-04.preview.png)

For the second data source item, select **New**.

![Script Data Query - Data Template 05](images/dev-dt-05.png)

Again, fill in the Data Source Name. Set the maximum value to `U` (no limit) to
avoid clipping the values when Cacti updates the RRD file. COUNTER has to be
set as done above. **Important!** You have to select the marked Index fields!
Now, save again and you're done.

## Create the Graph Template

Next, create the **Graph Template**. Select this menu item and **Add**.

![Script Data Query - Graph Template 01](images/dev-gt-01.preview.png)

and fill in the values as usual:

![Script Data Query - Graph Template 02](images/dev-gt-02.png)

Now **Save**. Next, fill in the **Graph Items**

![Script Data Query - Graph Template 04](images/dev-gt-04-0.preview.png)

Select the Data Source from the Data Template, take the color and select AREA,
enter some text

![Script Data Query - Graph Template 05](images/dev-gt-05.preview.png)

Save and add the next graph item. Use the “LEGEND” time saver again:

![Script Data Query - Graph Template 06](images/dev-gt-06.preview.png)

For the next step, it's necessary to remove the newline added with the last
action. Select the 4th item as follows

![Script Data Query - Graph Template 07](images/dev-gt-07.png)

and remove the newline by deselecting the checkbox

![Script Data Query - Graph Template 08](images/dev-gt-08.png)

Now add the same data source again, but as a LINE1, MAXimum with a
slightly changed color. Newline is checked this time.

![Script Data Query - Graph Template 09](images/dev-gt-09.preview.png)

Apply the same procedure for the **Outgoing Traffic**. This example shows the
outgoing traffic on the negative y-axis, so you must apply a CDEF to some
items:

![Script Data Query - Graph Template 10](images/dev-gt-10.preview.png)

When you add the “LEGEND” items, do not apply a CDEF. Otherwise, the legend
shows negative values.

![Script Data Query - Graph Template 11](images/dev-gt-11.preview.png)

Again, select last legend item

![Script Data Query - Graph Template 12](images/dev-gt-12.png)

to remove the newline

![Script Data Query - Graph Template 13](images/dev-gt-13.png)

and add a new LINE1, MAXimum, “Make Stack Negative” CDEF with some text and a
newline

![Script Data Query - Graph Template 14](images/dev-gt-14.preview.png)

Check all the steps, then **Save** your work.

## Associate Graph Template with Data Query

The names of the data source items in the **Data Template** were chosen freely.
The Graph Items were associated with those data source items, but those in turn
were not related to anything in the XML file. Not related? Not yet. Revisit the
**Data Query**. Remember the lower part on **Associated Graph
Templates**. Click **Add**

![Script Data Query - Graph Template 15](images/dev-dq-20.preview.png)

fill in a name of your choice and select the Graph Template that you have
created in the last step.

![Script Data Query - Graph Template 16](images/dev-dq-21.preview.png)

**Create** to see

![Script Data Query - Graph Template 17](images/dev-dq-22.preview.png)

First, look at the upper half of the screen. The red box to the left shows the
**Internal Data Source Names** taken from the **Data Template** that is
associated with the **Graph template** that you just added. The red box to the
middle has a dropdown for each data source item. The dropdown list contains all
**output** fields taken from the XML file. In this case, there are only two of
them. The red box to the right must be checked on each line, to make the
association valid. Now look at the lower half of the screen, denoted
**Suggested Values**

![Script Data Query - Suggested Value 01](images/dev-dq-23.png)

The example shows `|host_description| - Traffic - |query_ifdescription|` entered
both for **name** of the Data Template and **title** of the Graph Template.
Click **Add**, one by one

![Script Data Query - Suggested Value 02](images/dev-dq-24.preview.png)

The example adds a second **title**. If more than one entry is present, Cacti
applies them from top to bottom until one matches. A match means that Cacti can
fill all variables of the entry. You can use more than one variable from the
XML file, but not all devices return a value for every variable. You can use
all **input** variables listed in the XML file. A `<variable>` may be listed as
`|query_<variable>|`, e.g. for ifalias write `|query_ifalias|` and so forth.

Click **Save**, and find the new Graph Template added to the list of
**Associated Graph Templates**.

![Script Data Query - Suggested Value 03](images/dev-dq-25.preview.png)

You may continue to add more **Graph Templates**, each of them may be related
to another output field of the XML file. Find, as an example, lots of graph
templates associated to the standard `Interface Statistics` Data Query.

![Script Data Query - Edit](images/dev-dq-26.preview.png)

The first two entries in the image are custom associations.

## Creating the Images

Return to the **Device** that you used for this Data Query and select **Create
New Graphs**:

![Script Data Query - Devices 01](images/dev-dev-10.preview.png)

to see

![Script Data Query - Devices 02](images/dev-dev-11-0.preview.png)

The screenshot keeps the standard Interface Statistics so that you can compare
both queries. The PHP Interface Traffic query has two more header items,
Name and Alias. But all data seen equals the standard SNMP Data Query; not that
bad, eh?

Now, select one item

![Script Data Query - Devices 03](images/dev-dev-12.preview.png)

and **Create**

![Script Data Query - Devices 04](images/dev-dev-13.png)

Wait at least two polling cycles. Then the new graph shows some data. The next
image shows the new graph (the first one) and a standard interface traffic
graph. The standard graph holds more data in this example.

![Script Data Query - Devices 05](images/dev-dev-14.png)

The y-axis of the two graphs differs in magnitude. Compare the units used. The
first graph uses **Bytes**, the latter one uses **Bits**. For comparison, it
would be necessary to multiply the first one by 8. This may be done using a
CDEF Turn Bytes into Bits, applied to all items of the **Graph Template**. This
task is left to you.

The downloadable script below is the runnable example for the current SNMP
API. It validates operations and fields, reads the configured retry count,
and preserves interface indices when an agent returns sparse or reordered
walk results. Earlier fragments on this page illustrate the query protocol.

The example resource, script, and Data Query follow. Save
`ifTraffic.xml` into `./resource/script_queries`, and
`query_interface_traffic.php` into the `./scripts` directory and import the Data
Query `cacti_data_query_php_interface_traffic.xml`.

[Cacti Data Query for PHP Interface Traffic](resource/xml/cacti_data_query_php_interface_traffic.xml)

[ifTraffic.xml](resource/xml/ifTraffic.xml) download and store into
`resource/script_queries`.

[query_interface_traffic.php](resource/xml/query_interface_traffic.php) download
and store into `scripts`.

---

Copyright (c) 2004-2026 The Cacti Group
