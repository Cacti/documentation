# Templates

The real strength of Cacti is unleashed by using templates. There are five
different types of templates with the basic Cacti installation:

- **Device Templates** - Define a Collection of **Graph Templates** and **Data
  Queries** that belong to a class of **Devices**

- **Graph Templates** - Define how to paint the Graph, its size, legend, left
  and right Axis and its Canvas

- **Data Templates** - Define how data is to be stored in the RRDfile and how
  often to collect that data

- **Aggregate Templates** - A special class of **Graph Template** that allows
  you to combine elements from multiple **Graphs** of a common Template into one
  **Graph**

- **Color Templates** - A collection of color rotations to use for **Aggregate
  Graphs**

While it is perfectly fine to define all **Data Sources** and **Graphs** without
using Templates at all, the burden of this approach is high.

In most installations, there are hundreds if not thousands of **Devices** of the
same kind. And there are many similar **Graph Templates**, that span multiple
**Device Templates**. For example: Network Traffic information is needed for
almost every **Device**. Therefore, the parameters needed to create a traffic
RRDfile are defined by the **Data Template**, in this case known as "Interface -
Traffic". These definitions are used by all Traffic-related RRDfiles.

The same approach is used for defining **Graph Templates**. This is done only
once. And all parameters defined within such a **Graph Template** are copied to
all **Graphs** that are created using this Template.

The last type of classic Templates are the **Device Templates**. The purpose of
**Device Templates** is to group all **Graph Templates** and **Data Queries**
for a given **Device Type**. Example **Device Types** that you might find a
**Device Template** for include:

- Cisco Router
- Net-SNMP Device
- F5 Load Balancer
- Windows Device
- Local Linux Device
- ...

So you will make up a **Device Template** e.g. for a specific type of router,
switch, host and the like. By assigning the correct **Device Template** to each
new **Device**, you'll never forget to create all needed **Graphs**.

There's no need to create all Templates on your own! Apart from the fact that
many common templates are provided out-of-the-box, there's a very simple
mechanism to **Import Templates** and to **Export Templates** and more recently
to **Import Packages**.

More recent additions to the Cacti family of Templates are the **Aggregate
Template** and **Color Template**. The **Aggregate Template** allows you to
define a **Graph Template** that can aggregate data from many **Graphs** sharing
that Template.

The **Color Template** defines a list of colors that are used in a Round Robin
fashion to change the colors seen on the resulting **Aggregate Graphs** to
better assist the user in interpreting the resulting **Graph**.

In order to best follow the natural course of Template creation, the remainder
of this chapter will explain Templating starting with **Data Templates**, then
the next sections cover **Graph Templates** and then a
walk-through of creating both a **Data Template** and **Graph Template**.

Then the manual explains how to create a **Graph** using that newly created
set of Templates.

## Data Templates

In Cacti, a **Data Template** provides a skeleton for an actual **Data
Source**. If you have many **Data Sources** that share most of their
characteristics, using a **Data Template** makes sense. Saving a template
propagates eligible fields into attached Cacti data-source definitions, subject
to their per-source settings. It does not automatically rewrite existing RRD
files.

Changes to physical RRD structure need a separate migration or repair. RRDtool
1.5 and later can add a data source with `rrdtool tune DS:...`; current Cacti
RRD comparison/repair code can generate those recommendations. Back up the RRD
and inspect the proposed changes before applying them. Changing a sampling step
or archive layout needs a migration suited to that change. See [Data Source
Profiles](Data-Profiles.md).

### Creating a Data Template

To create a new **Data Template**, select **Data Source** under
`Console > Templates` menu selection and then click Add, which in most cases
will be the plus sign in the upper right area of the page.

The first thing you must do is give the template a name. This name has nothing
to do with the **Data Source** name, but is what you will use to identify the
template throughout Cacti.

Second, you will notice a list of **Data Source** / **Data Source Item** field
names with a check box next to each one. The check box has the tooltip "Check
this checkbox if you wish to allow the user to override the value on the right
during Data Source creation." You can choose whether to template each field.
If you leave the check box cleared, every **Data Source** attached to the
**Data Template** inherits its value from the Template. If you select the check
box, every **Data Source** attached to the **Data Template** has its own value
for that field. When you create a real **Data Source**, Cacti prompts you for
the fields that are not templated.

> **NOTE**: If you are using Cacti's **Automation** feature, there is presently
> no way for you to override these values. So, plan accordingly when engineering
> your Cacti deployment.

###### Table 13-1. Data Templates: Field Description of the Data Source Section

| Name                | Description                                                                                                                                                                                                                                                                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Name                | The name of the **Data Source** that will be created by using this Template. You can use the keyword `host_description` enclosed by vertical bars in this field, which will be automatically substituted with the current host description of the **Device**. There are several replacement values available to you when using a Template.      |
| Data Input Method   | Here is where you tell Cacti how it is supposed to fetch data for this **Data Source**. There are several **Data Input Methods** that come with Cacti, and you can add your own by going to `Console > Data Collection > Data Input Methods`. If this RRDfile is being populated outside of Cacti, make sure to leave this field set to "None". |
| Data Source Profile | The **Data Source Profile** will define how often to collect data for the resulting **Data Source**, and how long to keep that data in the RRDfile.                                                                                                                                                                                             |
| Data Source Active  | This is a quick and easy way to tell Cacti to stop gathering data for this **Data Template**. The resulting **Data Source** can still be used on **Graphs**, but no data will be fed to it until it is made active again.                                                                                                                           |

> **NOTE:** For most **Data Templates**, you should not have to select the
> override check box for the name field. The Templating handles it. The Generic
> SNMP OID **Data Template**, however, has this check box selected so that you
> can create Graphs and Data Sources one at a time.

When you are finished filling in values for the **Data Template**, click Create
and you will be presented with a screen similar to the image below.

![Adding a Data Template](images/data-template.png)

#### Data Source Items

Like a **Graph**, a **Data Source** can have more than one item. This is
useful in situations where a script returns more than one piece of data at one
time and both need to appear on the same **Graph**. This also applies to **Data
Queries**, so you can have a single **Data Template** that contains both Inbound
and Outbound Traffic, rather than having to create a separate **Data Template**
for each.

###### Table 13-2. Data source item fields

| Name                      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Internal Data Source Name | This is the name used by RRDtool to identify this particular data source within the RRDfile. The Cacti template editor accepts 1–19 letters, digits, or underscores. Some imported names can contain other RRDtool-valid characters, including hyphens, that this editor rejects. Use underscores for new templates; renaming an existing RRD data source requires a coordinated file and definition change.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Minimum Value             | Here is where you specify the minimum value that is expected for this data source in the RRDfile. If a value lower than the minimum is given, it will be stored as Unknown (U).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Maximum Value             | Here is where you specify the maximum value that is expected for this data source in the RRDfile. If a value higher than the maximum is given, it will be stored as Unknown (U). Note: It often makes sense to define a reasonable maximum value here to avoid spikes in case of a COUNTER wrap                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Data Source Type | Choose a type supported by the collection method and installed RRDtool. See [Data Source Templates](Data-Source-Templates.md) for COUNTER, GAUGE, DERIVE, ABSOLUTE and version-dependent double-precision types, plus the current COMPUTE creation limitation. |
| Heartbeat                 | As defined by RRDtool: "The maximum amount of time that can pass before data is entered as "unknown". This field is usually '600' or 2 data gathering intervals".                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |

#### Custom Data

Assuming you selected a **Data Input Method** on the previous screen, you should
now be presented with a **Custom Data** form. It will show a single line for
every single parameter required for that very **Data Input Method**. This is how
the **Data Source** connects to the **Data Input Method** to provide all run
time parameters.

Each **Custom Data** field is per-field Templatable as all of the other **Data
Source** fields are. Even if you select the override check box,
it might be useful to specify a value that will be used as an "initial value"
for any **Data Source** using the **Data template**.

### Applying Data Templates to Data Sources

> **NOTE:** When changing parameters of a **Data Template**, existing RRDfiles
> will not be changed automatically. If this is required, you will have to apply
> the `rrdtool tune` command to any related RRDfile manually.

Applying a **Data Template** to a **Data Source** is a very simple process. The
first thing you must do is select the **Data Source** you want to apply the
template to under **Data Sources**. Under the **Data Template** Actions
drop-down, select the **Data Template** that you want to apply to the **Data
Source** and click Save. Though this should be very rare in modern Cacti
instances, it was fairly common before Cacti's Templating system matured.

Once a Template is applied to a Data Source, you will notice that you can only
change values for the fields whose override check box you selected.

> **NOTE:** Eligible template and item fields propagate to attached database
> definitions unless configured per data source. This database propagation is
> separate from changing an existing RRD file. Inspect the actual RRD structure
> and use a backed-up repair or migration when its fields no longer match.

#### How To: Working with Templates

If you go to the following article
[How to Work with Templates](How-To-Work-With-Templates.md), you will find
a step by step guide on how to work with various Cacti Templates in general.

## Graph Templates

In Cacti, a **Graph Template** provides a skeleton for an actual **Graph**. If
you have many **Graphs** that share most of their characteristics, using a
**Graph Template** makes perfect sense. After a **Graph** is attached to a
particular **Graph Template**, all changes made to the **Graph Template** will
propagate out to all of its **Graphs**, unless the override check box of a
field is selected.

### Creating a Graph Template

To create a new **Graph Template**, select **Graph** under `Console > Templates`
menu selection, then click Add, normally the plus sign in the upper right corner
of the **Graph Template** interface.

The first thing you must do is give the **Graph Template** a name. This name has
nothing to do with the graph title, but is what you will use to identify the
**Graph Template** throughout Cacti. Second, you will notice a list of graph
field names with a check box next to each one. You can choose whether to
template each field. If you leave the check box cleared, every **Graph** owned
by the **Graph Template** inherits its value from the Template. If you select
the check box, every **Graph** owned by the **Graph Template** has its own
value for that field.

###### Table 13-3. Field Description: Graph Templates

| Name                                     | Description                                                                                                                                                                                                                                                                                                       |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Title (--title) | The title of the **Graph** within Cacti and the title that will be printed on the actual **Graph** itself. **NOTE**: You can use the keyword `host_description` enclosed by vertical bars in this field, which will be automatically substituted with the current host description.                               |
| Image Format (--imgformat) | Choose whether you would prefer to output your graph images in PNG or SVG.                                                                                                                                                                                                                                        |
| Height (--height) | The height of the Graph Canvas in pixels. This is not the height of the overall Graph, just the Graph Canvas.                                                                                                                                                                                                     |
| Width (--width) | The width of the Graph Canvas in pixels                                                                                                                                                                                                                                                                           |
| Slope Mode (--slope-mode) | RRDtool graphs are composed of staircase curves by default. This is in line with the way RRDtool calculates its data. Some people favor a more "organic" look for their graphs.                                                                                                                                  |
| Auto Scale                               | Enable auto scale for the graph. This option must be checked to use the next two options. Upper/Lower limit values are ignored when using auto-scale since these boundaries are determined automatically.                                                                                                           |
| Auto Scale Options                       | Choose whether you would like to use --alt-autoscale (ignoring given limits), --alt-autoscale-max (accepting a lower limit), --alt-autoscale-min (accepting an upper limit), or --alt-autoscale (accepting both limits, the RRDtool default).                                                                                                                                      |
| Logarithmic Scaling (--logarithmic) | Choose if you want logarithmic y-axis scaling.                                                                                                                                                                                                                                                                    |
| SI Units for Logarithmic Scaling (--units=si) | For linear graphs, scientific units (in magnitudes of k=kilo, M=mega, ...) is default. But for logarithmic graphs, exponential notation is default. Choose if you want logarithmic y-axis scaling and scientific units.                                                                                           |
| Rigid Boundaries Mode (--rigid) | From the RRDtool manual "Normally rrdgraph will automatically expand the lower and upper limit if the graph contains a value outside the valid range. With this option you can disable this behavior".                                                                                                            |
| Auto Padding                             | If you have ever created RRDtool based graphs manually, you may have realized how annoying it can be to get text to line up properly. With this option Cacti will do its best to make the columns on your graph legend line up. This option works best when your graph legend has a consistent number of columns. |
| Upper Limit (--upper-limit) | The maximum value that will be displayed on the y-axis. This value is ignored if auto-scaling is turned on.                                                                                                                                                                                                       |
| Lower Limit (--lower-limit) | The minimum value that will be displayed on the y-axis. This value is ignored if auto-scaling is turned on.                                                                                                                                                                                                       |
| Base Value (--base) | Whether you want to base the y-axis labels on 1000 or 1024. This field will typically be set to 1024 for memory and 1000 for traffic measurements.                                                                                                                                                                |
| Unit Grid Value (--unit/--y-grid) | Sets the unit value for the y-axis (--y-grid). You should probably keep the unit short as to keep it readable.                                                                                                                                                                                                    |
| Unit Exponent Value (--units-exponent) | Sets the 10^e scaling of the y-axis. Valid values for this field are between -18 and 18. For example, you could use 3 to display everything in 'k' (kilo) or -6 to display everything in 'u' (micro).                                                                                                             |
| Vertical Label (--vertical-label) | The text to print on the left edge of the graph. Usually is the units the data on the graph is measured in.                                                                                                                                                                                                       |

### Auto-scaling Options Explained

Relative to Auto-scale Options, the RRDtool graph manual says:

- Limits `[-u|--upper-limit value] [-l|--lower-limit value] [-r|--rigid]` By
  default the graph will be auto-scaling so that it will adjust the y-axis to
  the range of the data. You can change this behavior by explicitly setting the
  limits. The displayed y-axis will then range at least from lower-limit to
  upper-limit. Auto-scaling will still permit those boundaries to be stretched
  unless the rigid option is set.

- `[-A|--alt-autoscale]` Sometimes the default algorithm for selecting the
  y-axis
  scale is not satisfactory. Normally the scale is selected from a predefined
  set of ranges and this fails miserably when you need to graph something like
  "260 + 0.001 \* sin(x)". This option calculates the minimum and maximum y-axis
  from the actual minimum and maximum data values. The example displays
  slightly less than "260-0.001" to slightly more than "260+0.001".

- `[-J|--alt-autoscale-min]` Where "--alt-autoscale" will modify both the
  absolute
  maximum AND minimum values, this option will only affect the minimum value.
  The maximum value, if not defined on the command line, will be 0. This option
  can be useful when graphing router traffic when the WAN line uses compression,
  and thus the throughput may be higher than the WAN line speed.

- `[-M|--alt-autoscale-max]` Where "--alt-autoscale" will modify both the
  absolute
  maximum AND minimum values, this option will only affect the maximum value.
  The minimum value, if not defined on the command line, will be 0. This option
  can be useful when graphing router traffic when the WAN line uses compression,
  and thus the throughput may be higher than the WAN line speed.

When you are finished filling in values for the **Graph Template**, click Create
and you will be presented with a page similar to the image below. The example
below is from a completed Traffic Graph Template.

In this first image, you can see what elements will be painted on the **Graph**
Canvas. They are represented by **LINEX**, **AREA** and **STACK** elements. The
**Graph Items** listed as **GPRINT** and **COMMENT** appear in the Legend Area
of the **Graph**.

The **Graph Input Items** are the Cacti names for the Data Sources that appear
on the **Graph** as well as other items that can be substituted during **Graph**
Creation.

The `Multiple Instances` field is a parameter to let Cacti know that it should
allow you to create more than one **Graph** per **Device** using the **Graph
Template**.

![Adding a Graph Template](images/graph-template.png)

The **Common Options** are options that most every **Graph Template** includes.
The **Scaling Options** are also very common, but related to **Graph** scaling
only.

![Adding a Graph Template Options](images/graph-template-options1.png)

The **Grid Options**, **Axis Options**, and **Legend Options** are much less
common but are available in Cacti should you choose to use them.

![Adding a Graph Template Options](images/graph-template-options2.png)

#### Graph Items

The first thing you should do is create **Graph Items** for a **Graph
Template**, as for a standalone **Graph**. One difference you will
notice is that the **Data Sources** drop-down will contain a list of **Data
Template** items rather than **Data Source Items**. It is important that Cacti
can make this association here, so that Cacti doesn't have to make unnecessary
assumptions later.

###### Table 13-4. Field Description: Graph Template Items

| Name                   | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data Source            | If this graph item is to represent some sort of data, you must select your data source here. Keep in mind that not all graph items have a data source. Graph item types such as COMMENT, VRULE, and HRULE typically do not.                                                                                                                                                                                                                                                                |
| Primary Color          | Depending on the graph item type, you can select a color for the graph item. This field only applies to the graph item types AREA, STACK, LINE1, LINE2, and LINE3.                                                                                                                                                                                                                                                                                                                           |
| Primary Opacity | For a colored graph item, you can select the opacity (alpha channel) of the primary color. |
| Gradient Color | An optional second color for a gradient fill. |
| Gradient Opacity | The opacity of the gradient color. |
| Gradient Height | Sets the height of the gradient. A value above 0 gives a gradient of fixed height that starts at the line and goes down. A value below 0 starts the gradient at a fixed height above the x-axis and goes down to it. 0 runs the gradient from the top of the area fill to the x-axis. |
| Graph Item Type        | This field is important because it defines what kind of graph item this is. Types such as AREA, STACK, LINE1, LINE2, and LINE3 are used to represent data on the graph, while COMMENT and GPRINT are used to put on the legend. The LEGEND type is specific to Cacti only and can be used if you want Cacti to automatically create a GPRINT-LAST/GPRINT-AVERAGE/GPRINT-MAXIMUM graph item for you. Note: You must always put an AREA item before using STACK or your graph will not render. |
| Consolidation Function | This tells RRDtool which consolidation function to use when representing this data on the graph. You will typically use AVERAGE for most things on the graph area, and LAST/MAXIMUM as well for GPRINT items.                                                                                                                                                                                                                                                                                |
| CDEF Function          | If you want to apply a CDEF function to the graph item, select one here. Check out the CDEF section of the manual for more information.                                                                                                                                                                                                                                                                                                                                                      |
| VDEF Function | A VDEF function to apply to this item on the legend. See [VDEFs](VDEFs.md). |
| Value                  | This field is only used with the HRULE/VRULE graph item types. Type any valid integer to draw the line at for HRULE or the time of the day HH:MM for VRULE.                                                                                                                                                                                                                                                                                                                                  |
| Shift Data | Offsets the data on the time axis by the number of seconds in the **Value** field. |
| GPRINT Type            | If this item is a GPRINT, you can choose how you want the number to be formatted. You can add your own in the GPRINT Presets section of Cacti.                                                                                                                                                                                                                                                                                                                                               |
| Text Format            | You can enter text to be displayed on the legend here. This field is applicable for all graph item types except for the virtual LEGEND type.                                                                                                                                                                                                                                                                                                                                                 |
| Insert Hard Return     | Check this box to force graph items onto the next line.                                                                                                                                                                                                                                                                                                                                                                                                                                      |

#### Graph Item Inputs

After creating **Graph Items** for your **Graph Template**, you will need to
create some **Graph Item Inputs**. **Graph Item Inputs** are unique to **Graph
Templates** because of the large number of items they sometimes contain. **Graph
Item Inputs** enable you to take one **Graph Item** field, and associate it with
multiple **Graph Items**. **Graph Item Input** fields are generally created
automatically as you add **Graph Items** associated with a **Data Source**, like
a LINE or AREA or GPRINT.

To create a new **Graph Item Input** manually, click Add on the right of the
**Graph Item Inputs** form. There are various fields that must be filled in for
every graph item input:

###### Table 13-5. Field Description: Graph Template Items

| Name                   | Description                                                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Name                   | This will be the name used to identify the **Graph Item Input** on both the **Graph Template** and **Graph** edit pages.                                                                         |
| Description            | (Optional) This description will be displayed on the **Graph** edit page of any **Graph** using this **Graph Template** if specified.                                                            |
| Field Type             | You must choose the field that you are going to associate with one or more **Graph Items**.                                                                                                       |
| Associated Graph Items | Choose one or more **Graph Items** to associate with the field selected for "Field Type". When the user specifies a value for the field, it will be applied to all of the items you select here. |

### Applying Graph Templates to Graphs

Applying a **Graph Template** to an existing **Graph** is a very simple process,
though very uncommon in a modern Cacti install. The first thing you must do is
select the **Graph** you want to apply the template to under **Graph
Management**. Under the **Graph Template** Action drop-down, select the **Graph
Template** that you want to apply to the **Graph** and click Save. If this is a
new **Graph** or the **Graph** and **Graph Template** contain an equal number of
**Graph Items**, the **Graph Template** will be automatically applied. If the
number of **Graph Items** varies from the **Graph** to the target
**Graph Template**, you will be prompted with a warning that your **Graph**
will be changed, and not always for the better.

Once the **Graph Template** is applied to the existing **Graph**, you will
notice that you can only change values for the fields whose override check
box you selected. You will also notice a new box, called **Graph Item
Inputs**. This is where you can specify values for the **Graph Item Inputs**
that you defined in the **Graph Template**. The values specified here will be
applied to each **Graph Item** tied to the **Graph Item Input**.

> **NOTE:** Any time a change is made to the **Graph Template**, it will be
> automatically propagated to the **Graphs** associated to it.

## Device Templates

**Device Templates** in Cacti, often referred to as Host Templates, serve
as a way to group a set of common **Graph Templates** and **Data Queries** to
**Devices** of a certain class, say a Cisco Router or Linux host using Net-SNMP.
It really accelerates the deployment of a Cacti system across an enterprise of
Devices.

### Adding a Device Template

To create a new **Device Template** in Cacti, select the **Device** option under
the `Console > Templates` menu selection. Once on that page, click Add on the
right. Type a unique name for the **Device Template** and click the Create
button. You will be redirected back to the edit page with the
`Associated Graph Templates` and `Associated Data Queries` forms empty. These
two forms allow you to associate **Graph Templates** and/or **Data Queries**
with the **Device Template**. Select something from the drop-down menu
and click Add to associate it with your **Device Template**.

The image below shows the Net-SNMP **Device Template**. The list shows a
variety of Graph Templates and Data Queries available for this Class of
**Devices**.

![Adding a Host Template](images/device-template.png)

## Import Templates

You can import templates from an XML file or from a signed package. Use
**Import Templates** for a single template XML file and **Import Packages**
for a signed package. A package can also carry the scripts and resource files
that a template needs. After you import plain template XML, copy any script
that the template needs to the `scripts` directory and any data query XML file
to the `resource` directory of your Cacti installation.

Review the preview before you import. Select **Remove Orphaned Graph Items**
only when you want to delete items that the incoming template does not
contain. See [Import Template](Import-Template.md) for the selections and
overrides, [Import Packages](Import-Packages.md) for packages, and
[Determine a Template Version](How-To-Determine-Template-Version.md) for
compatibility errors. Do not change hash prefixes to force an import.

![Import Templates](images/import-template.png)

## Export Templates

Open **Console > Import/Export > Export Templates**, choose a **Device
Template**,
**Graph Template**, **Data Template**, or **Data Query**, and select
**Include Dependencies** to export the templates that it needs. Cacti can show
the XML in the browser, show the raw XML, or save a file. See [Export
Template](Export-Template.md).

![Export Templates](images/export-template.png)

---

Copyright (c) 2004-2026 The Cacti Group
