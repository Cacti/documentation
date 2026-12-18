# Template Exporting

Open **Console > Import/Export > Export Templates**. Choose the object type
(**Device Template**, **Graph Template**, **Data Template**, or **Data Query**)
and select the object to export. Select **Include Dependencies** when the
recipient needs its referenced objects. Choose one of the output options:

- **Output to the Browser (within Cacti)** shows the XML in the Cacti page.
- **Output to the Browser (raw XML)** shows the raw XML.
- **Save File Locally** downloads the XML as a file.

![Import Template](images/export-template.png)

Each template component has a persistent hash identity. Import uses it to
match objects across installations. The shortened Linux example below shows
the XML structure. Comments mark the omitted parts, so you cannot import it.
Generate a complete export from your own installation instead.

An export with dependencies can include:

1. The device template name and its hash
2. All the Graph Templates and their hashes
3. All the Graph Template inputs and their hashes
4. All the Data Templates and their hashes
5. All the Data Input Methods and their hashes
6. All the GPrint Presets and their hashes
7. All the CDEFs and VDEFs and their hashes
8. All the Data Source Profiles and their hashes

Most fields use XML escaping. Data-input command strings can be
base64-encoded; decode only fields defined that way by the format. For
example, the path placeholder is stored as `&lt;path_cacti&gt;` in XML, not
as an unclosed element.

Template export writes XML. Preserve object hashes when sharing an update: they
identify the objects to update on import. The compatibility prefix is described
in [Determine a Template Version](How-To-Determine-Template-Version.md).

Select **Include Dependencies** when the recipient needs referenced templates,
queries, profiles, CDEFs or VDEFs. Ordinary template XML does not bundle the
external scripts or query XML files; install those separately or use a signed
package workflow. Review the import preview on a separate test installation
before distributing an update that changes existing objects.

```xml
<cacti>
	<hash_0201022d3e47f416738c2d22c87c40218cc55e>
		<name>Local Linux Machine</name>
		<graph_templates>hash_0001029fe8b4da353689d376b99b2ea526cc6b|hash_000102fe5edd777a76d48fc48c11aded5211ef|hash_00010263610139d44d52b195cc375636653ebd|hash_0001026992ed4df4b44f3d5595386b8298f0ec</graph_templates>
		<data_queries>hash_0401028ffa36c1864124b38bcda2ae9bd61f46</data_queries>
	</hash_0201022d3e47f416738c2d22c87c40218cc55e>
	<hash_0001029fe8b4da353689d376b99b2ea526cc6b>
		<name>Unix - Processes</name>
		<graph>
			<t_title></t_title>
			<title>|host_description| - Processes</title>
			<!-- more graph settings -->
		</graph>
		<!-- graph items and graph item inputs -->
	</hash_0001029fe8b4da353689d376b99b2ea526cc6b>
	<hash_0401028ffa36c1864124b38bcda2ae9bd61f46>
		<name>Unix - Get Mounted Partitions</name>
		<description>Queries a list of mounted partitions on a unix-based host with the</description>
		<xml_path>&lt;path_cacti&gt;/resource/script_queries/unix_disk.xml</xml_path>
		<data_input_id>hash_03010280e9e4c4191a5da189ae26d0e237f015</data_input_id>
		<graphs>
			<hash_110102a0b3e7b63c2e66f9e1ea24a16ff245fc>
				<graph_template_id>hash_0001028e7c8a511652fe4a8e65c69f3d34779d</graph_template_id>
				<name>Disk Space</name>
				<!-- more fields and rrd items -->
			</hash_110102a0b3e7b63c2e66f9e1ea24a16ff245fc>
		</graphs>
	</hash_0401028ffa36c1864124b38bcda2ae9bd61f46>
	<hash_03010280e9e4c4191a5da189ae26d0e237f015>
		<name>Get Script Data (Indexed)</name>
		<type_id>4</type_id>
		<input_string></input_string>
		<fields>
			<hash_070102d39556ecad6166701bfb0e28c5a11108>
				<name>Index Type</name>
				<update_rra></update_rra>
				<regexp_match></regexp_match>
				<allow_nulls></allow_nulls>
				<type_code>index_type</type_code>
				<input_output>in</input_output>
				<data_name>index_type</data_name>
			</hash_070102d39556ecad6166701bfb0e28c5a11108>
			<!-- more fields -->
		</fields>
	</hash_03010280e9e4c4191a5da189ae26d0e237f015>
</cacti>
```

---

Copyright (c) 2004-2026 The Cacti Group
