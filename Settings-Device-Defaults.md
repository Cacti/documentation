# Device Default Settings

Cacti has multiple ways to create **Devices**. Those methods include:

- **Manual** - Create Devices one at a time through the User Interface
- **CLI** - Through Cacti's Command Line Interfaces (CLIs)
- **Automation** - Through Cacti's Network Discovery

When using any of these methods, Cacti needs a way to apply a default for a new
**Device** if the user does not specify one, be it any of the three methods
above. That is what this settings sub-tab is for.

## General Defaults

In the image below, you can see the **General Defaults**. These settings cover a
number of **Device** attributes.

![General Defaults](images/settings-device-defaults-general.png)

Those settings include:

- **Template** - The default **Device Template**. You might select `Net-SNMP`
  device if you are monitoring all Linux devices for example.

- **Site** - The default physical location of the **Device**

- **Poller** - The default **Data Collector** to assign new **Devices** to

- **Device Threads** - The default number of Device Threads to assign to a new
  **Device**

- **Re-index Method for Data Queries** - The default **Re-index** method for new
  **Device Data Queries**

- **Default Interface Speed** - If the **Device** does not include `ifHighSpeed`
  what should the maximum speed of the interface be set to.

> **NOTE**: **Device Threads** is only applicable when using the spine binary

## SNMP Defaults

Similar to the `General Defaults`, the `SNMP Defaults` control what SNMP
settings to use for new **Devices** if the user does not specify any. The image
below shows the settings when using first SNMP v2 and then SNMP v3. If you are
using SNMP v1 or v2, you will have far fewer required settings.

![SNMP Defaults](images/settings-device-defaults-snmp-defaults-v1v2.png)

![SNMP Defaults](images/settings-device-defaults-snmp-defaults-v3.png)

Those settings include:

- **Version** - The default SNMP version to query using (v1, v2, v3)

- **Community** - The default SNMP password to access the device (SNMP v1, v2)

- **Port Number** - The default SNMP port number to poll (SNMP v1, v2, v3)

- **Timeout** - The default SNMP Timeout (SNMP v1, v2, v3)

- **Retries** - The default number of times to retry a query if SNMP times out
  (SNMP v1, v2, v3)

- **Security Level** - The default Security Level (SNMP v3)

- **Auth Protocol** - The default Authentication Protocol to use (SNMP v3)

- **Auth User** - The default Authentication User to use (SNMP v3)

- **Auth Passphrase (v3)** - The default Authentication Passphrase to use (SNMP v3)

- **Privacy Protocol** - The default Privacy Protocol to use (SNMP v3)

- **Privacy Passphrase (v3)** - The default Privacy Passphrase to use (SNMP v3)

- **SNMP Context** - The default SNMP Context to use (SNMP v3)

- **SNMP Engine ID** - The default SNMP Engine ID to use (SNMP v3)

## SNMP Behavior

The `SNMP Behavior` settings control how Cacti handles SNMP for all **Devices**.
They are global, and do not only apply to new **Devices**.

Those settings include:

- **SNMP Agent Support Enabled** - If checked, Cacti populates the SNMP Agent
  tables with Cacti **Device** and system information.  It does not enable the
  SNMP Agent itself.  On by default.

- **Enable MD5 and DES for SNMPv3** - The MD5 authentication and DES privacy
  algorithms are legacy, weak, and unavailable on hardened (FIPS) PHP and
  Net-SNMP builds.  When this is disabled, which is the default, MD5 and DES are
  removed from the SNMPv3 Authentication and Privacy Protocol dropdowns shown
  when editing a **Device** and in the **Automation** SNMP Options, leaving only
  the stronger SHA and AES algorithms.

- **Enable Credential Cache** - Pre-hardens and caches SNMPv3 credential
  arguments once per credential change, so each poller process reuses them
  instead of rebuilding them on every request.  This yields a marginal savings
  when collecting with SNMPv3 credentials through the Net-SNMP binaries.  Off by
  default.

- **Max OID Limit** - The default maximum number of SNMP Get OIDs to issue per
  `snmpget` request.  For **Devices**, this setting is controlled at the
  **Device** level.  You should only use this setting when using Cacti's SNMP
  API natively in your scripts or plugins.  The default is `10`.

- **Bulkwalk Fetch Size** - How many OIDs should be returned per `snmpbulkwalk`
  request.  For **Devices** with large SNMP trees, increasing this size will
  increase re-index performance over a WAN.  The default is `10`.

- **Disable increasing OID Check** - Controls disabling the check for an
  increasing OID while walking the OID tree.  This is useful for **Data Query**
  `Re-index` activities on tables whose OIDs are not returned in increasing
  order.  Off by default.

- **Downed Device SNMP Recovery Options Set** - SNMP options set applied when
  attempting recovery on a downed device.

- **Downed Device SNMP Recovery Options Retry Frequency** - Interval between
  SNMP recovery option retries for downed devices.

## Availability / Reachability

Cacti's `Availability / Reachability` define how to perform initial checks prior
to polling to see if the **Device** is alive or not. Attempting to gather large
amounts of data from a **Device** that is down is counter-productive.

Availability / Reachability is generally performed using a `ping`. These
`pings` come in many formats, and Cacti supports all of the reasonable ones. In
the image below, you can see the settings for one of the combination cases.
Depending on your `ping` method, you may receive fewer options.

![SNMP Defaults](images/settings-device-defaults-availability.png)

Those options include:

- **Downed Device Detection** - The method by which Cacti should `ping` the
  **Device**; SNMP `pings` involve querying a specific OID. Options include:

  - **None** - Only used for devices having their data collected through a
    back-end agent
  - **Ping and SNMP uptime** - Perform a TCP/UDP/ICMP ping and then check uptime
    through SNMP. Both methods must work for the device to be **Up**
  - **Ping or SNMP Uptime** - If either method works, consider the **Device Up**
  - **SNMP Uptime** - Only check the SNMP sysUptimeInstance of the **Device**
  - **SNMP Desc** - Only check the SNMP `sysDescr` of the **Device**
  - **SNMP getNext** - Only perform a basic `getnext` query for the **Device**
  - **Ping** - Either TCP, UDP, or ICMP pings
  - **Stream Device** - Uptime and polling statistics are not tracked for the
    **Device**, and show as `N/A` in the **Device** list

- **Ping Type** - When using an option that leverages **Ping** above, which
  method.  Options include `ICMP Ping`, `TCP Ping`, `TCP Ping Closed` and
  `UDP Ping`.  With `TCP Ping Closed`, a refused connection to the port is
  also treated as a successful ping

- **Ping Port** - When using TCP or UDP ping, the port to ping

- **Ping Timeout Value** - The ping timeout value in Milliseconds

- **Ping Retry Count** - The number of times to retry the ping if it fails

- **Exclude Lost Probes from Advanced Ping Times** - Affects the Advanced Ping
  script, `scripts/ss_fping.php`.  When checked, a probe that times out or
  fails counts only toward packet loss, and the minimum, average, maximum and
  deviation describe answered probes alone.  When unchecked, the default, a
  failed probe also adds its elapsed time to those values, as in earlier
  releases.  This setting is part of the development source.

## Up / Down Settings

The Up / Down Settings define how many polling cycles that a Device must not
respond to be considered truly `Down`, and when a device is returning from
`Down`, how many polling cycles to keep a device in `Recovering` state before
returning it to `Up`. The image below shows the two settings for the **Device**.
There is really no reason to explain these two settings in any additional
detail.

![SNMP Defaults](images/settings-device-defaults-updown.png)

---

Copyright (c) 2004-2026 The Cacti Group
