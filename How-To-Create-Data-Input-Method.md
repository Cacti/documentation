# Data Input Methods - From Script Output to Complete Graph

Use a script when the collector needs to run a command to obtain a value.
Start with a single ping result, then follow the second example for a
script that returns several named fields.

## Data Input Method returning a single value

Test the bundled [ping script][ping] from the Cacti directory as the
collector account. Substitute a reachable test host for `127.0.0.1` if
needed. Confirm that Perl and the system ping utility are available.

```sh
perl scripts/ping.pl 127.0.0.1
```

A successful measurement produces a number. If the command returns `U`,
check name resolution, ICMP access and the account's permissions before
building the graph. Validate script arguments and keep device-supplied
values out of shell command strings.

[ping]: https://github.com/Cacti/cacti/blob/3233f58bdfe3b0f128c12e1cacb58c6bc0ca56f5/scripts/ping.pl

Open **Console > Data Collection > Data Input Methods** and select **Add**.

![Add a data input method](images/r-dim1-0.png)

Name the method, select **Script/Command** and enter the command below.
Adjust the Perl path to match the collector. Cacti expands `<path_cacti>`
to the installation directory and uses `<host>` as the input parameter.

```text
/usr/bin/perl <path_cacti>/scripts/ping.pl <host>
```

Select **Create** to define the fields.

![Input and output field lists](images/r-dim2.png)

Under **Input Fields**, select **Add**.

![Define the host parameter](images/r-dim3.png)

Select `host` in **Field [Input]**. Give it a friendly name and set the
special type code to `hostname` so Cacti supplies the device address.
Save the field.

![Saved input field](images/r-dim4.png)

Under **Output Fields**, select **Add**.

![Output field settings](images/r-dim5.png)

Choose a short output name and a descriptive friendly name. Select
**Update RRDfile** to make the result available for storage.

![Saved output field](images/r-dim6-0.png)

Save the method.

## Creating the Data Template

Open **Console > Templates > Data Source** and select **Add**.

![Create a data template](images/r-dt1.png)

Give the template a recognizable name. Include `|host_description|` in the
data source name so each device's source is easy to find. Choose the ping
input method and check that the profile matches your polling schedule.

![Data source item settings](images/r-dt2.png)

Set the internal name to a short identifier such as `ping` and choose
**GAUGE** for a direct reading. Select **Create**.

![Map the output field](images/r-dt3.png)

Select the script's output in **Output Field**. This mapping connects the
reading to the named series in the RRD file. Save the template.

## Creating the Graph Template

Open **Console > Templates > Graph** and select **Add**.

![New graph template](images/r-gt1.png)

Enter the template name and a graph title such as
`|host_description| - Test ping`. Select **Create**.

![Graph template items](images/r-gt2.png)

Under **Graph Template Items**, add the first item.

![Choose the data source and graph item type](images/r-gt3.png)

Select the ping series, choose a color and set **Graph Item Type** to
**AREA**. Enter the legend label in **Text Format** and select **Create**.

![Saved area and corresponding input](images/r-gt4.png)

Check that the corresponding **Graph Item Input** points to the ping
series. Add another item for the legend.

![Choose a legend for the ping series](images/r-gt5.png)

Verify the selected data source, choose **LEGEND** and select **Create**.
Cacti adds three legend items in one step.

![Legend items for the ping graph](images/r-gt6.png)

## Apply the Graph Template to a Device

Open **Console > Management > Devices** and choose a test device. Find
**Associated Graph Templates**.

![Graph templates on the test device](images/r-dev1.png)

Select the ping graph template and add it to the device.

![Template association and graph status](images/r-dev2.png)

Check the status. If automatic graph creation is enabled, the device may
already show **Is Being Graphed**. If it shows **Not Being Graphed**,
select **Create New Graphs**.

![Select the ping graph](images/r-dev3.png)

Select the template and choose **Create**.

![Graph creation result](images/r-dev4.png)

Check the resulting name. For a device described as `router`, Cacti expands
`|host_description| - Test ping` to `router - Test ping`. Verify the source
in **Data Sources** and the collection command in the poller cache.

After two polling cycles, open **Console > Management > Graphs** and filter
by device. If the graph stays blank, repeat the script test as the collector
account with that device's actual hostname and inspect the poller log.

![Ping readings after several polling cycles](images/router-ping-graph.png)

## Walkthrough: Script with more Output Parameters

The script below is written in Perl. Cacti can run a command in any language,
for example Perl, Python, PHP, or Bash.

```perl
#!/usr/bin/perl -w

# --------------------------------------------------
# ARGV[0] = &lt;hostname&gt;     required
# ARGV[1] = &lt;snmp port&gt;    required
# ARGV[2] = &lt;community&gt;    required
# ARGV[3] = &lt;version&gt;      required
# --------------------------------------------------
use Net::SNMP;

# verify input parameters
my $in_hostname         = $ARGV[0] if defined $ARGV[0];
my $in_port             = $ARGV[1] if defined $ARGV[1];
my $in_community        = $ARGV[2] if defined $ARGV[2];
my $in_version          = $ARGV[3] if defined $ARGV[3];

# usage notes
if (
    ( ! defined $in_hostname ) ||
    ( ! defined $in_port ) ||
    ( ! defined $in_community ) ||
    ( ! defined $in_version )
) {
    print "usage:\n\n
        $0 &lt;host&gt; &lt;port&gt; &lt;community&gt; &lt;version&gt;\n\n";
    exit;
}

# list all OIDs to be queried
my $udpInDatagrams      = ".1.3.6.1.2.1.7.1.0";
my $udpOutDatagrams     = ".1.3.6.1.2.1.7.4.0";

# get information via SNMP
# create session object
my ($session, $error) = Net::SNMP->session(
    -hostname      => $in_hostname,
    -port          => $in_port,
    -version       => $in_version,
    -community     => $in_community,
    # add more parameters if there's a need for them:
    #   [-localaddr     => $localaddr,]
    #   [-localport     => $localport,]
    #   [-nonblocking   => $boolean,]
    #   [-domain        => $domain,]
    #   [-timeout       => $seconds,]
    #   [-retries       => $count,]
    #   [-maxmsgsize    => $octets,]
    #   [-translate     => $translate,]
    #   [-debug         => $bitmask,]
    #   [-username      => $username,]    # v3
    #   [-authkey       => $authkey,]     # v3
    #   [-authpassword  => $authpasswd,]  # v3
    #   [-authprotocol  => $authproto,]   # v3
    #   [-privkey       => $privkey,]     # v3
    #   [-privpassword  => $privpasswd,]  # v3
    #   [-privprotocol  => $privproto,]   # v3
);

# on error: exit
if (!defined($session)) {
    printf("ERROR: %s.\n", $error);
    exit 1;
}

# perform get requests for all wanted OIDs
my $result = $session->get_request(
    -varbindlist      => [$udpInDatagrams, $udpOutDatagrams]
);

# on error: exit
if (!defined($result)) {
    printf("ERROR: %s.\n", $session->error);
    $session->close;
    exit 1;
}

# print results
printf("udpInDatagrams:%s udpOutDatagrams:%s", # <<< cacti requires this format!
    $result->{$udpInDatagrams},
    $result->{$udpOutDatagrams},
);

$session->close;
```

The script takes a host, port, community and version in that order. Use
test credentials in an isolated environment. Command arguments may appear
in process listings. For routine UDP monitoring, use the built-in SNMP
method in [How to work with templates](How-To-Work-With-Templates.md).

The script must return one line of space-separated `name:value` pairs.
For example, these are two cumulative counts.

```text
udpInDatagrams:10121 udpOutDatagrams:11102
```

## The Data Input Method

To define this script as a **Data Input Method** to Cacti go to **Data Input
Methods** and click the plus (+) glyph.

![More Scripts dim 1](images/dim-add01.preview.png)

You should see:

![More Scripts dim 2](images/dim-add02.preview.png)

Enter the name of the new **Data Input Method**, select **Script/Command** and
type in the command to call the script. Use the **full path to the
command interpreter**. Instead of entering the specific parameters, type
`<symbolic variable name>` for each parameter the script needs. **Save**:

![More Scripts dim 3](images/dim-add03.preview.png)

Now add each of the input parameters in the **Input Fields** section, one after
the other. All of them are listed in sequence, starting with `<host>`:

![More Scripts dim 4](images/dim-add04.png)

`<port>`

![More Scripts dim 5](images/dim-add05.png)

`<community>`

![More Scripts dim 6](images/dim-add06.preview.png)

`<version>`

![More Scripts dim 7](images/dim-add07.png)

This example uses some of the built-in Cacti parameters. When you apply the
method to a device, Cacti replaces those variables with the actual settings of
the device. Then, this command will
be stored in the `poller_item` table. Now **Save** your work to see

![More Scripts dim 8](images/dim-add08.preview.png)

> **NOTE**: The command line contains the SNMP community. Any user on the Cacti
> server can read it in the process list while the script runs. Use this
> pattern only where that is acceptable, or use an SNMP version 3 account that
> is limited to the data that the script reads.

After having entered all **Input Fields**, add the **Output
Fields**. Add the first one, udpInDatagrams:

![More Scripts dim 9](images/dim-add09.preview.png)

Now udpOutDatagrams:

![More Scripts dim 10](images/dim-add10.preview.png)

Be careful to avoid typos. The strings entered here must **exactly** match those
spitted out by the script. **Double check Output Fields**! Now, results should
be like

![More Scripts dim 11](images/dim-add11.preview.png)

Finally Save and be proud!

![More Scripts dim 12](images/dim-add12.preview.png)

## The Data Template

The previous step explained how to call the script that retrieves the data. Now
it's time to tell Cacti, how to store them in RRDfiles. You will need a single
**Data Template** only, even if two different output fields will be stored. RRD
files are able to store more than one output fields; RRDtool's name for those is
**Data Source**. So you create

1. One single **Data Template** representing one RRDfile

2. Two output fields/data sources

The first step is quite the same as Create the **Data Template** for a simple
**Data Input Method**. Use a different name, **Example - UDP
Packets**. Now enter the first **Data Source**. It works as above,
but use the name **udpInPackets**. The data source name is free and
does not have to match the output field name **udpInDatagrams**. Enter a
**Maximum value** of 100,000 and select the **Data Source Type** of COUNTER.

![Data Template - Two DS, Step1](images/dim-add13.preview.png)

Then save and find with the exception that the _Output Field_ will be set to
_None Selected_. Therefore, before adding the second _Data Source Item_, make
sure you select the _Output Field_ of _udpInDatagrams_ and press the Save button
to create the association.

![Data Template - Two DS, Step2](images/dim-add14.preview.png)

Then, add the second **Data Source** by pressing the plus (+) glyph and
providing data for _udpOutPackets_. Pay attention to select the correct _Output
Field_ defined by the **Data Input Method** as for _udpInDatagrams_.

![Data Template - Two DS, Step3](images/dim-add15.preview.png)

To deactivate maximum checking, enter 'U', else the desired number. Do not
forget to select the correct _Data Source Type_ and the _Output Field_ as
before.

## The Graph Template

Most of this task of creating a **Graph Template** has already been covered in
the example. Create a new **Graph Template**, provide a
_Line_ or an _Area Fill_ followed by a _Legend_ for both the _udpInDatagrams_
and _udpOutDatagrams_. The result of those actions will be the image below:

![Graph Template - Two DS, Step4](images/dim-add16.preview.png)

After you have created your **Graph Template** you can proceed to Add the
**Graph Template** to your **Device**, and either allow the automation to create
the **Graph** for you, or to manually add it from the **New Graphs** menu pick.

---

Copyright (c) 2004-2026 The Cacti Group
