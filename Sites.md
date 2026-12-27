# Site Management

Use a site to group devices by location, such as a branch office, a campus
or a customer facility. A site identifies where a device belongs. The
[data collector](Data-Collectors.md) determines where polling runs.

![Configured sites and associated devices](images/sites.png)

## Create a site

Open **Console > Management > Sites** and choose **Add**. Use a name
operators can distinguish in a filter. Enter the location details and
select **Create**.

![Site name and location fields](images/add-site.png)

## Assign devices

For an existing device, open [Devices](Devices.md), select the device,
choose its site and save. Return to the device list and filter by site
to verify the assignment.

![Site selection on the device form](images/add-device-site.png)

For new devices added by discovery, select the associated site on the
[automation network](Automation-Networks.md). After the next run, check
the site and collector on one newly added device.

![Site associated with a discovery network](images/site-automation.png)

---

Copyright (c) 2004-2026 The Cacti Group
