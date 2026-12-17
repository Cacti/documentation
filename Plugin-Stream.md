# Data Streams

The Data Streams plugin (`stream`) stores telemetry that other systems send to
Cacti, so Cacti does not have to poll for it. It accepts data from Telegraf,
collectd, StatsD, Internet of Things (IoT) devices, and Cisco routers and
switches. It creates a device for each sender, creates the graphs its data
needs, and writes the values through Boost.

Use this page to install the plugin, receive data from a first Telegraf host,
and find the cause when data does not arrive. It describes plugin version 1.3.

## Requirements

- Cacti 1.2.32 or later, with Boost enabled: **Enable On-demand RRD
  Updating** under **Console > Configuration > Settings > Boost**. It is off
  by default. Without it, senders get no error, but no values are stored.
- For HTTPS senders, nothing else is required. On a Data Collector that
  receives from many senders, also install the APCu extension for PHP. It lets
  web server processes share their lookups.
- For MQTT, AMQP, and UDP senders, the [receiver
  service](#install-the-receiver-service).
- For AMQP senders, the `php-amqplib/php-amqplib` library, which Cacti does not
  include. See **Requirements** in the
  [plugin README][readme].
- To use **Stream Availability** on polled devices, Spine of the same release
  as Cacti if you poll with Spine.

## Before You Install

The plugin changes Cacti when you install it and when the first data arrives:

- **Device creation is on.** Each new sender becomes a Cacti device as soon as
  an enabled receiver accepts its data.
- **Senders can attach to devices you already poll.** The **Default Device
  Rule** attaches a sender to a device whose hostname, description, or SNMP
  system name equals the sender name, or starts with it followed by a dot.
  This also sets **Stream Availability** to **And** on that device, so Cacti
  marks the device down when its telemetry stops, even while SNMP still
  answers. To prevent this, disable the rule in **Console > Data Streams >
  Device Rules** before you enable a receiver. A disabled rule stops applying
  within one minute.
- **Nothing is accepted yet.** All built-in receivers are disabled and have no
  credentials.

## Installation

1. Follow [Plugin Management](Plugins.md) to install and enable the plugin. The
   directory must be named `stream`.
2. Wait until the device templates are imported. This runs in the background
   and writes a `STREAM IMPORT` line to the Cacti log when it ends. If a
   message says that the templates were not imported, set **PHP Binary Path**
   under **Console > Configuration > Settings > Paths**, then run the import
   command under [Upgrading](#upgrading).
3. If a message says that the Stream Data Query files could not be copied,
   copy them as described under **Stream Data Queries** in the [template
   guide][tpl].

<a id="receive-data-from-telegraf"></a>
## Receive Data from a Telegraf Host

A **provider** is a kind of sender and the transport it uses, such as
**Telegraf HTTP/HTTPS**. A **receiver** defines where Cacti accepts that data,
how senders sign in, and which senders are allowed. Both must be enabled.

1. Open **Console > Data Streams > Providers** and clear **In Use**, which
   hides providers that nothing uses yet. Select **Telegraf HTTP/HTTPS**,
   choose **Enable** from the actions list, and select **Go**.
2. Open **Console > Data Streams > API Keys**, add a key, and select the
   **Telegraf HTTP/HTTPS** receiver. Copy the key when you save it. Cacti keeps
   only a hash and cannot show the key again.
3. Open **Console > Data Streams > Receivers**, clear **In Use**, and edit
   **Telegraf HTTP/HTTPS**. In **Allowed Devices**, enter the sender names:
   the Telegraf `host` tag, which is the host name by default. In **Allowed
   Networks**, enter the networks they send from, such as `192.0.2.0/24`.
   Anyone who has the key can otherwise report data for any device name. Data
   from a name that is not allowed is dropped, and only the Cacti log says so.
4. Enable the receiver. Its **Status** changes to **Up**.
5. On the Telegraf host, add this output to the Telegraf configuration. Replace
   the host name, the path if Cacti is not in `/cacti`, and `YOUR_API_KEY`:

   ```toml
   [[outputs.http]]
     url = "https://cacti.example.com/cacti/plugins/stream/stream.php"
     data_format = "json"
     [outputs.http.headers]
       Authorization = "Bearer YOUR_API_KEY"
   ```

6. Restart Telegraf, then open **Console > Data Streams > Devices**. The host
   is listed within one polling cycle, and its graphs follow as data arrives.

![Senders with their receiver, state, and number of metrics][stream-devices]

The screenshots on this page come from plugin version 1.2.3, so their menu does
not show the newer **Dashboard** page.

## Receive Data from Other Senders

The steps are the same for every sender: enable the provider, configure its
receiver, and enable the receiver. The settings for each sender are in the
plugin's [receiver guide][rx]:

| Sender | Transport | Section of the guide |
| --- | --- | --- |
| Telegraf, collectd | HTTPS, MQTT, AMQP | HTTPS, MQTT, AMQP |
| StatsD | UDP, HTTPS, MQTT, AMQP | StatsD |
| Tasmota, Shelly, Zigbee2MQTT, ESPHome, Sparkplug B | MQTT | IoT devices over MQTT |
| Cisco IOS XE, IOS XR, and NX-OS | Through Telegraf | Cisco model-driven telemetry |

**Security:**

- The built-in MQTT and AMQP receivers connect to a broker on `localhost`
  without TLS. Enable **Use TLS** before you use a broker on another host.
  Otherwise, the credentials cross the network in clear text.
- StatsD over UDP cannot authenticate senders. It listens on `127.0.0.1` port
  8125 by default. Use a wider address only on a network you trust.

<a id="install-the-receiver-service"></a>
### Install the Receiver Service

MQTT, AMQP, and UDP receivers run in a separate service on each Data Collector
that receives this data. On a system with systemd:

1. Copy `service/stream-receiver.service` from the plugin directory to
   `/etc/systemd/system/`.
2. Edit the copy. Set `User=` and `Group=` to the account of your web server:
   `apache` on Enterprise Linux, `www-data` on Debian and Ubuntu. Correct the
   path to `stream-receiver` in the `ExecStart`, `ExecStop`, and `ExecReload`
   lines if Cacti is not in `/var/www/html/cacti`.
3. Start the service as `root`:

   ```sh
   systemctl daemon-reload
   systemctl enable --now stream-receiver
   systemctl status stream-receiver
   ```

4. Enable the receiver. Its **Status** changes from **Not Running** to
   **Running** within two minutes.

The [service README][service] covers init.d systems and FreeBSD.

## Pages

| Page under **Console > Data Streams** | Use it to |
| --- | --- |
| **Dashboard** | See the state of senders, receivers, and data sources, with trends. |
| **Providers** | Enable or disable a kind of sender. |
| **Receivers** | Set where data is accepted, how senders sign in, and which are allowed. |
| **Devices** | Find each sender and its device, and link or detach a polled device. |
| **Data Sources** | Find data sources that no longer receive data. |
| **Templates** | Choose which graph templates create graphs for a provider. |
| **Device Rules** | Set the template, site, and location of new devices, or ignore a sender. |
| **Device Metrics** | See each metric of a sender and whether a graph uses it. |
| **All Metrics** | See each metric once, and ignore those you do not want to graph. |
| **API Keys** | Create, replace, and delete keys for HTTPS receivers. |

![Metrics of one sender, and whether a graph template uses them][stream-metrics]

## Permissions

| Realm | Pages |
| --- | --- |
| **Data Stream Administration** | All pages under **Console > Data Streams** |

The plugin adds this realm to Cacti's **System Administration** role.

## Settings

Open **Console > Configuration > Settings** and select the **Stream** tab.

| Setting | Default | Purpose |
| --- | --- | --- |
| **Enable Device Automation** | on | Creates a device for each new sender. |
| **Maximum New Devices per Hour** | 0 | Limits how many devices are created. 0 means no limit. |
| **Create Graphs from Stream Data** | on | Creates a graph when its data arrives. |
| **Keep Latest Metric Values** | 1 day | How long the last value of a metric that stopped arriving is kept. |
| **Pass Stream Values to Threshold Plugins** | on | Lets Thold check the received values. |
| **Stream Device Down Timeout** | 5 minutes | How long a device can be silent before it is down. Use more than the sender's interval. |
| **Attach to Existing Devices** | Never, Only Stream Devices | How a new sender finds a polled device. Device rules apply whatever you choose here. |
| **Create Duplicate Interface Graphs** | off | Also creates interface graphs on devices that have them from SNMP. |
| **Move Stream Devices Automatically** | on | Moves a device to the Data Collector that receives its data. |
| **Moves per Day** | 3 | Stops moving a device that changes collectors more often. |
| **Escalation Email** | | Addresses that are told about senders that need attention. |

<a id="stream-availability"></a>
### Stream Availability on Polled Devices

A polled device with an attached sender has a **Stream Availability** field on
its edit page. It combines the normal availability check with the telemetry:

| Value | The device is |
| --- | --- |
| **And - Down when its Stream data is silent** | Down when its own check fails or its telemetry stops. |
| **Or - Up while its Stream data arrives** | Up while its own check passes or its telemetry arrives. |
| **None** | Up or down by its own check only. |

## Upgrading

After you copy the new plugin files, restart the receiver service so that it
runs the new code:

```sh
systemctl restart stream-receiver
```

To import new or changed device templates, run this command from the Cacti
directory as the web server account:

```sh
php plugins/stream/stream_import_templates.php
```

For AMQP receivers, add the `php-amqplib` library again after each Cacti
upgrade, because the upgrade replaces `include/vendor`.

## Troubleshooting

- **The receiver shows Blocked:** it lost its API key or credentials. Point
  to the status to see what is missing.
- **The receiver shows Provider Disabled:** enable its provider too.
- **The receiver shows Not Running:** check the receiver service and the Cacti
  log. HTTPS receivers do not use this service.
- **Requests get HTTP 401 although the key is correct:** if PHP runs through
  PHP-FPM or CGI, Apache does not pass the `Authorization` header to PHP. Add
  `CGIPassAuth On` to the `<Directory>` section of the Cacti directory, and
  reload Apache. Also check **Allowed
  Networks**.
- **A sender has no graphs:** open **Device Metrics** and select the sender.
  **No Graph Template** means that no template uses that metric. Graphs start
  with the first value that arrives after they are created.
- **A sender shows Several Devices Match:** its data is not stored. Link it to
  the correct device on the **Devices** page, or give the devices unique names.
- **A polled device is down although SNMP works:** its telemetry stopped and
  [Stream Availability](#stream-availability) is **And**. Restore the telemetry
  or select **None**.

## More Information

- [Receivers for each kind of sender][rx]
- [Device rules and device status][devices]
- [Device templates and graphs][tpl]
- [Thresholds, remote Data Collectors, and performance][ops]
- [Known limitations, in the README][readme]
- [Data Streams plugin repository](https://github.com/Cacti/plugin_stream)

[stream-devices]: images/plugin-stream-devices.png
[stream-metrics]: images/plugin-stream-metrics.png
[readme]: https://github.com/Cacti/plugin_stream/blob/develop/README.md
[rx]: https://github.com/Cacti/plugin_stream/blob/develop/docs/RECEIVERS.md
[devices]: https://github.com/Cacti/plugin_stream/blob/develop/docs/DEVICES.md
[tpl]: https://github.com/Cacti/plugin_stream/blob/develop/docs/TEMPLATES.md
[ops]: https://github.com/Cacti/plugin_stream/blob/develop/docs/OPERATIONS.md
[service]: https://github.com/Cacti/plugin_stream/blob/develop/service/README.md

---

Copyright (c) 2004-2026 The Cacti Group
