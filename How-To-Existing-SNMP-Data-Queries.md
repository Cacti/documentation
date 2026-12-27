# SNMP Data Queries

## Walkthrough: A New SNMP Data Query

Start with the bundled `resource/snmp_queries/interface.xml`. Check
whether the existing interface query already supplies the counters you
need before creating a separate query. For a new table, see the
[SNMP data query walkthrough](How-To-New-SNMP-Data-Queries.md).

An SNMP query uses an XML file to describe the table. The index identifies
a row. Fields marked `<direction>input</direction>` describe that row.
Fields marked `<direction>output</direction>` provide readings such as
`ifInOctets` and `ifOutOctets` for collection.

Compare the MIB columns with the fields in `interface.xml`.

![Interface table and index](images/snmp-dqw-table1.png)

![Interface description fields](images/snmp-dqw-table2.png)

![Interface counters](images/snmp-dqw-table3.png)

Open **New Graphs** for a device with the interface query attached.

![Select an interface by its descriptive fields](images/r-dq-1.png)

Match **Index** to `ifIndex`, **Status** to `ifOperStatus`, **Description**
to `ifDescr`, **Type** to `ifType` and **Speed** to `ifSpeed`. Select a row
and a graph type. The graph template identifies the required series. The
query's graph association maps those series to the XML output fields.

## Create a Data Query to tell Cacti how to retrieve data

Open **Console > Data Collection > Data Queries** and select the plus (+) icon
to see:

![Add new Data Query](images/r-dq1-0.png)

This walkthrough uses the existing `interface.xml` file. Select **Get SNMP
Data (Indexed)** as **Data Input Method**. Press **Create** to see:

![Fill Data for Data Query](images/r-dq2.png)

See, that Cacti found the XML file. Don't bother with the Associated Graph
Templates at the moment. The success message does not include checking of the
XML file's content. The next definitions follow.

## Create a Data Template to tell Cacti how to store data

This works like the **Data Template** in [How To Create a Data Input
Method](How-To-Create-Data-Input-Method.md). **Data Input Method** must be
selected as **Get SNMP Data (Indexed)**. As this data source is a COUNTER type,
select this as the *Data Source Type*. But after saving the new Data Source
definition, you may want to define a second Data Source to the same **Data
Template**. To do so, select New from the *Data Source Item* heading to see:

![Enter new Data Source Item](images/r-dq-dt1.png)

The name of the internal RRDtool Data Source (ifOutOctets) is not replaced in
the Tab until you save your work. The default *Maximum Value* is `U`, which
means no limit. If you set a lower value, RRDtool stores every reading above it
as NaN. Keep `U`, or set a realistic upper bound, for example the interface
speed. Do not set `0`: Cacti rejects a minimum that is not lower than the
maximum. Do not forget to specify COUNTER! You
will have noticed, that the name of the data source does not match the Name in
the `interface.xml` file. The solution to this is given later on. Before
leaving, pay attention to the bottom of the page:

![Check Indexes for Data Query Data Template](images/r-dq-dt2.png)

This is specific to indexed **Data Queries**. The last three items (*Index
Type*, *Index Value* and *Output Type ID*) are always selected, because indexing
needs them. All other items should be left alone,
their values will be taken from the appropriate device definitions. Now click
**Save** and you're done with this step.

> If you want to edit the mappings of various indexed interfaces
> manually for each **Graph** in the future, you should check the following
> three fields *Index Type*, *Index Value* and *Output Type ID* as shown below.
> Do this for each **Data Template** *Data Source Items* in the **Data
> Template**.

![Force the Indexes to be Hand Editable](images/r-dq-dt3.png)

## Create a Graph Template to tell Cacti how to present the data

Since creating a new **Data Query** based upon an existing Data Query called
*SNMP - Interface Statistics* you do not need to create any **Graph Templates**,
you can use the ones created for the other **Data Query**.

### Add Graph Template to the Data Query

Now return to the **Data Query**. In the first step you left the **Associated
Graph Template** list empty. Open **Console > Data Collection > Data Queries**
and select the new data query. Then select the plus (+) icon
and select *Interface - Traffic (bits/second)* from the drop down as shown
below.  Press **Create** to initialize the association of this **Graph
Template** with the new **Data Query**.

![Add new associated Graph Template](images/r-dq3-0.png)

After you select **Create**, you see an image like the one below. Associate the
*Data Sources* with the XML file columns that retrieve the data using SNMP.
Press the **Save** button to complete the mapping of *Data Sources* to the XML
file *Data Source Output Values*.

![Creating new associated Graph Template](images/r-dq4.png)

In addition, set the *Suggested Values* as the example below shows. For both
*Suggested Values - Graphs* and *Suggested Values - Data Sources*, enter the
name of the field and the *Suggested Value*. The value can include the tag
`|query_xmlcolumn|`, where `xmlcolumn` is the name of a field in the XML file.

![Suggested Values for Associated Graph Template](images/r-dq5.png)

Once the **Associated Graph Template** mappings have been completed, you should
see the image below:

- Mapped the internal **Data Template** *Data Sources* to the XML file *Input
  Data Sources*

- Added any *Suggested Values* for the *Graph Title* or other **Graph** fields

- Added any *Suggested Values* for the *Data Source* name or other **Data
  Source** fields

![Associated Graph Template Completed](images/r-dq6.png)

Once you have confirmed all the values, you can press **Return** to return to
the **Data Query** page for the example **Data Query** as shown below.

![Save Associated Graph Template](images/r-dq7.png)

## Apply the Data Query to your Device

Now go to your **Device** to add the **Associated Data Query**:

![Apply Data Query to your Device](images/r-dq-dev1-0.png)

Select **Add**, then select **Create New Graphs** to see:

![Create Graphs for Data Query](images/r-dq-dev2.png)

Now select the wanted *Interfaces* and press **Create** to generate the Traffic
Graph. As long as there's only one **Associated Graph Template** for that **Data
Query**, there will be no *Associated Graph Type* drop down.  Once you create
more than one **Associated Graph Template** for the **Data Query**, you will see
a drop-down list above the **Create** button showing the available **Graph
Templates** for the **Data Query** in question, like the *SNMP - Interface
Statistics* as shown below.

![Additional Associated Graph Templates Example](images/r-dq-dev3.png)

Pressing the *Set Default* button will set the selected *Graph Type* to be the
default for this **Data Query**.

---

Copyright (c) 2004-2026 The Cacti Group
