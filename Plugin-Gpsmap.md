# GPSMap

The Maps plugin (directory `gpsmap`) plots Cacti devices on a Google map by
latitude and longitude and colors each marker by device status. It can also
draw coverage areas around access points. It suits networks whose devices are
spread across real geography, such as wireless, campus and metro networks,
where an operator needs to see where a fault is and not only which device is
down.

Use this page to install the plugin, show your first device on the map, and
find the cause when the map is blank. It describes plugin version 3.0.

## Requirements

- Cacti 1.2.29 or later, as `INFO` declares. No other plugin is required. When
  the **thold** plugin is enabled, the map also uses its threshold state.
- A Google Maps API key. The plugin README states that nothing renders without
  a key, and Google requires a billing account for it. The setting itself
  describes the key as highly recommended.
- A browser that can reach `maps.googleapis.com`, and a Content Security Policy
  that allows the Google Maps resources. See [Allow Google Maps in the Content
  Security Policy](#allow-google-maps-in-the-content-security-policy).
- Write access for the poller user to `plugins/gpsmap/XML`.
- A valid **PHP Binary Path** under **Console > Configuration > Settings >
  Paths**. The poller uses it to refresh host name lookups in the background.
  If it is empty, the plugin logs a warning and skips the refresh.

## Installation

1. Place the plugin in the `plugins` folder of Cacti, in a directory named
   `gpsmap`. Replace the path if
   Cacti is elsewhere:

   ```sh
   cd /var/www/html/cacti/plugins
   sudo git clone --branch v3.0 --depth 1 \
     https://github.com/Cacti/plugin_gpsmap.git gpsmap
   ```

   Make the files readable by the web server and the poller user, as
   [Plugin Management](Plugins.md) describes. The web server does not need
   to write to them.
   The poller user also needs write access to `plugins/gpsmap/XML`, as
   the next step describes.

2. Make sure the poller user can write to `plugins/gpsmap/XML`. The directory
   name is uppercase, which matters on case-sensitive file systems. Under
   SELinux, the directory also needs a context that both the web server and the
   poller can write. If the poller runs as a different account than the web
   server, give that account write access to this directory only.
3. **Do not let the web server serve `plugins/gpsmap/XML` directly.** The files
   list the name, address, and status of every mapped device. The plugin serves
   them itself after it checks the viewer's permissions. Apache uses the shipped
   `XML/.htaccess` when `AllowOverride` permits it. For nginx, add a rule such
   as this one, with the path of your Cacti URL:

   ```nginx
   location ^~ /cacti/plugins/gpsmap/XML/ {
       deny all;
   }
   ```

4. Install and enable **Maps** in **Console > Configuration > Plugins**.
5. Grant the realms in the next section to your users.

Installation adds seven columns to the Cacti `host` table (`latitude`,
`longitude`, `GPScoverage`, `start`, `stop`, `groupnum`, `rdistance`) and
creates the `gpsmap_templates` and `plugin_gpsmap_dns_cache` tables.

To verify the installation, follow [Show a Device on the
Map](#show-a-device-on-the-map).

## Upgrading

Replace the plugin files. On the next page load the plugin re-registers its
realms, keeps your user and group grants, and removes files that the new
version no longer ships. If a realm was not stored, the upgrade leaves the
version unrecorded and retries. Version 3.0 renames `print.php` to
`gpsmap_print.php`, and it removes the **Geolocation URL** setting and its
stored value. It also moves map downloads behind `gpsmap.php`, so add the nginx
rule above if you use nginx.

## Permissions

| Realm | Pages |
| --- | --- |
| **Configure Maps** | `gpstemplates.php`, `gpstemplates_add.php` |
| **View Maps** | `gpsmap.php`, `gpsmap_print.php` |

Users need **View Maps** to see the **Maps** tab, open the map, and use the
**Print** button. Users who manage Map Templates need **Configure Maps**. A
user sees only the devices that the user's device permissions allow.

## Settings

Settings are on the **Maps** tab of **Console > Configuration > Settings**.
The first group, headed **Maps**, locates and centers the map.

| Setting | Default | Purpose |
| --- | --- | --- |
| Google API Key | none | Google Maps API key. |
| Initial Latitude | `33.8734` | Centers the map. |
| Initial Longitude | `-115.901` | Centers the map. |
| Initial Elevation | `9` | Starting zoom of the map, from 0 to 12. |

If the initial latitude or longitude is empty, the Maps page shows a message
asking you to configure the plugin under **Settings > Maps** instead of a map.

Section **Display Settings**:

| Setting | Default | Purpose |
| --- | --- | --- |
| Display Disabled Devices | off | Allow disabled devices on the map. |
| Coverage Overlay | off | Draw a transparent circle around an access point with a radius equal to the furthest node in the same group. |
| Map Refresh | `5` | Reload the map after this many minutes. Set it to the poller interval, or 0 to disable. |

Section **Overlay Settings**:

| Setting | Default | Purpose |
| --- | --- | --- |
| Tab Radius (Required) | `.0003` | Radius, in degrees of latitude, within which nearby points combine into one marker. The default is about 33 meters. |
| Fill Color | `005D57` | Fill color of the overlay circle. |
| Ring Color | `005D57` | Color of the outer rim. |
| Ring Width | `2` | Width of the outer ring. |
| Fill Opacity | `.2` | Fill opacity, between 0 and 1. |
| Ring Opacity | `.8` | Ring opacity, between 0 and 1. |
| Quality | `15` | Number of divisions in a circle. Preferably above 15; larger numbers can slow the browser. |

### Allow Google Maps in the Content Security Policy

Cacti's default policy permits scripts only from the Cacti web server. Until
you allow the Google Maps resources, the **Maps** tab is blank, and the browser
console shows `Refused to load the script`. Open **Console > Configuration >
Settings > General** and add the Google Maps hosts to **Content-Security
Alternate Sources**. The script hosts are `https://maps.googleapis.com` and
`https://maps.gstatic.com`. Images, fonts, and API connections can need more
directives, so check the [Google Maps CSP
guide](https://developers.google.com/maps/documentation/javascript/content-security-policy).

Add only the hosts that Google lists. Do not weaken the policy more than that.
Version 3.0 adds the Cacti nonce to its inline scripts and to the Google Maps
loader when the Cacti release has the nonce helper, so those releases do not
need non-nonced inline JavaScript. A Cacti release without the helper leaves
the nonce empty. It still needs the broader setting **Allow both unsafe-eval
and Non-Nonced Inline JavaScript**, which weakens the policy, so upgrade Cacti
where you can. If a reverse proxy
adds its own `Content-Security-Policy` header, the browser enforces both
policies, so allow the map resources in each of them.

<a id="using-gpsmap"></a>
## Use GPSMap

Three things must be in place before a device appears on the map: a Map
Template for its device template, coordinates on the device, and a completed
poller cycle. A device with a latitude or longitude of `0.000` counts as
unplaced and is skipped.

### Map Templates

Open **Console > Templates > Map** to list the Map Templates. The page is
titled **Map Templates** and has the columns **Host Template**, **Up Image**,
**Recovering Image**, **Down Image** and **Is AP**. Use the plus icon to add
one, or select rows and choose **Delete** from the action list.

The screenshot below shows the Map Templates list with four synthetic device
templates and their marker icons.

![Map Templates list with four synthetic templates][img-1]

A Map Template has these fields:

- **Device Template**: the device template that this Map Template applies to.
- **Up Image**, **Recovering Image**, **Down Image**: the marker icon for each
  state.
- **Access Point**: whether the device template represents an access point
  (**Yes** or **No**).

A device whose device template has no Map Template is not drawn. Icon images
are read from `plugins/gpsmap/images/icons`.

### Device coordinates

Edit a device in **Console > Management > Devices**. The plugin adds a
**Map Settings** section after the **Disabled** field:

| Field | Default | Purpose |
| --- | --- | --- |
| Overlay Inclusion | on | Disable to plot the device only, not include it in the coverage overlay. |
| Latitude | empty | Latitude of the device. |
| Longitude | empty | Longitude of the device. |
| Starting Degree | `0` | Start of a directional coverage area, 0 to 360. Shown only for access points. |
| Stopping Degree | `360` | End of the directional area, must be greater than the starting degree. Access points only. |
| Specify Radius | `0` | Manual radius for an access point. 0 derives the radius from grouped devices. Access points only. |
| Group ID | `0` | Group that decides which devices belong to an access point's coverage overlay. 0 disables. |

Starting Degree, Stopping Degree and Specify Radius appear only when the
device's device template is marked as an access point.

### Show a Device on the Map

1. Create a Map Template for its device template under **Console > Templates
   > Map**.
2. Edit the device and enter **Latitude** and **Longitude** under **Map
   Settings**, then save.
3. Wait for the next poller cycle to finish, then open the **Maps** tab.

### Viewing the map

Open the **Maps** tab. The map shows each device as a marker whose icon depends
on its state: up, recovering, down, disabled or undefined. When the thold
plugin is enabled and an otherwise up device has an enabled threshold in an
alert state, the marker is drawn in the alert state instead. The map page
also lists drill-down links by subnet, each with links to the XML and KML files
of that subnet, and has a **Print** button. The downloads come through
`gpsmap.php?action=artifact`. It requires **View Maps** and removes the devices
that the viewer's permissions do not allow.

## Background Processing

The map is generated by the poller, not on each page view. The plugin registers
the `poller_bottom` hook. In each cycle it:

1. Loads every device whose device template has a Map Template and that has
   coordinates. Devices with a literal IP address are used directly. Devices
   with a host name use the address stored in `plugin_gpsmap_dns_cache`.
2. Writes the full map to `plugins/gpsmap/XML` (`all.xml` and
   `all-top.html`), then one set of files for each subnet prefix in use. The
   `.kml` files for the subnet downloads are also produced there.
3. Starts a background PHP process that refreshes host name lookups. A newly
   added host name can therefore appear one poll later. If a lookup fails, the
   last known address is kept.
4. Removes generated files that were not refreshed for three poller intervals,
   but only after all files were published successfully.
5. Writes a summary line to the Cacti log, for example
   `GPSMAP STATS: Mapped:12 Towers:2 Subnets:3 Pruned:0 Time:0.12`.

The Maps page reads the prebuilt files, so nothing appears until a poller cycle
has completed after you configure a device.

## Troubleshooting

Messages are written to the Cacti log with the `GPSMAP` tag.

- Log message `NOTICE: gpsmap has no Devices to map.`: no device qualified.
  Check that its device template is listed under **Templates > Map** and that
  the device has coordinates.
- Log message `Unable to write to: <file>. Please verify that the Data
  Collector has write access to this location.`: fix ownership and permissions
  on `plugins/gpsmap/XML`.
- Log message `gpsmap has N hostname(s) without a cached address`: the
  background lookup has not resolved those names yet. The last known markers
  are kept.
- Log message `gpsmap omitted N hostname(s) after repeated DNS failures`: the
  named devices are left off the map until the lookup succeeds.
- Log message `gpsmap DNS refresh was not scheduled because the PHP binary path
  is not configured`: set the PHP binary path in the Cacti settings.
- The Maps page shows a configuration message instead of a map: set **Initial
  Latitude** and **Initial Longitude** under **Settings > Maps**.
- The page is blank and the browser console reports a blocked script: the
  Content Security Policy did not allow the Google Maps script. See [Allow
  Google Maps in the Content Security
  Policy](#allow-google-maps-in-the-content-security-policy).
- A chosen icon does not appear: the map skips icon files whose base name is
  not a plain identifier, such as `my-icon.png` or `2fast.png`. Rename the file
  so that it starts with a letter or underscore and uses only letters, digits,
  and underscores.
- Markers overlap: raise **Tab Radius** so that nearby devices combine into one
  marker.
- A device is missing: it has no coordinates, its host name has no cached
  address yet, its device template has no Map Template, it is disabled while
  **Display Disabled Devices** is off, or the viewer's device permissions do
  not include it.
- An up device is drawn in the alert state: the thold plugin is enabled and the
  device has an enabled threshold in an alert state.

## Uninstall

Select **Uninstall** in **Console > Configuration > Plugins**. The uninstall
does nothing to the database. The `gpsmap_templates` and
`plugin_gpsmap_dns_cache` tables and the seven `host` columns stay, so
coordinates survive an accidental removal. To remove them, drop the tables and
columns yourself after you back up the database. Delete the generated files in
`plugins/gpsmap/XML` when you remove the plugin directory.

## More Information

- [Plugin repository](https://github.com/Cacti/plugin_gpsmap)
- [README](https://github.com/Cacti/plugin_gpsmap/blob/develop/README.md)
- [Plugin Management](Plugins.md)
- [Supported plugins](supported-plugins.md)

[img-1]: images/plugin-gpsmap-templates.png

---

Copyright (c) 2004-2026 The Cacti Group
