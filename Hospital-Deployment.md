# Deploy Cacti for hospital IT infrastructure

Start with an infrastructure service the IT team owns, such as a clinic
WAN link, a synthetic HTTPS health endpoint or an IT rack UPS. Agree with
network, application and facilities owners on the polling source, permitted
queries, frequency, and after-hours contact. This guide covers IT service
availability and capacity. Clinical alarms and patient monitoring remain
with the systems and teams responsible for them.

## Establish a campus and clinic pilot

Follow the [multi-site rollout](Multi-Site-Deployment.md) for the main
campus and one clinic. Poll approved management interfaces through the
designated management network. Add one campus uplink and one clinic WAN
interface, use site-based graph trees, and verify the selected ports with
the network team. Define how the service desk will distinguish a lost
collector from an individual failed device.

Use inventory names, circuit IDs and synthetic test accounts in graphs.
Select endpoints that return a fixed health response. Keep patient names,
record numbers and clinical payloads out of URLs, test responses, logs,
screenshots and alert email. Review access as both a site operator and a
central administrator before publishing a dashboard.

## Check access to a shared application from a clinic

1. Install [Service Checker](Plugin-Servcheck.md) in `plugins/servcheck`.
   Grant **Service Check Admin** to the team that manages tests. Ask the
   application owner for an approved, non-patient HTTPS health endpoint
   and a stable success string, for example `ready`.
2. Under **Console > Management > Service Checker > Tests**, add an HTTPS
   check. Select the clinic collector, host and URL path. Set the response
   search string, certificate verification, failure trigger and notification
   list. For a private CA, add the approved CA chain and select it in the test.
3. Add a second check from the main campus with the same target. Give
   each check a name that identifies its origin. Confirm both show the
   expected response and a recent timestamp. If the clinic alone fails,
   investigate its collector, DNS, route and trust chain first.
4. Use a test endpoint that the application team can switch between
   healthy and unhealthy responses. Confirm the service desk gets a
   failure from the right location and a recovery after restoration.
   Record which application functions the health endpoint actually covers.

## Monitor power for an IT communications room

Install [APC UPS](Plugin-Apcupsd.md) in `plugins/apcupsd` for a supported
UPS or management service. For an SNMP UPS, create the Cacti device with
read-only credentials first. In the plugin's UPS management page, add a
UPS, select **SNMP Based**, the Cacti device, **Poller ID** and **Site
Name**. For an apcupsd or NUT endpoint, use the matching UPS type and
configure the monitored service address instead.

After polling, compare the reported line state, load and battery runtime
with the UPS management display. Ask facilities which conditions should
produce a ticket. Verify alert delivery with an approved test device or a
test data source. Keep power connected to production equipment throughout
the monitoring rehearsal.

## Coordinate a planned clinic network change

Install [Maintenance](Plugin-Maint.md) in `plugins/maint`. Under
**Console > Management > Maintenance Schedules**, create a one-time
schedule with the agreed start and end. Open the saved schedule and use
its **Servcheck** or **Thold Devices** tab to associate the affected items.
Have a second operator verify the scope, time zone and expiry.

Use a short rehearsal on a test service. Confirm the selected test follows
its maintenance behavior, an unrelated test can still alert, and the
selected test runs again after the window. Keep the site contact and the
independent incident-reporting route available during the change. Hand
over a list of scoped checks, the latest successful samples and any
unresolved failures to the next shift.

## Operating procedures

- [Hand over a clinic WAN incident](Hospital-WAN-Handover.md)
- [Test the alert path end to end](Test-Alert-Delivery.md)

## Plugin setup references

- [Service Checker setup][servcheck-setup]
- [APC UPS setup][apcupsd-setup]
- [Maintenance setup][maint-setup]

[servcheck-setup]:
  <https://github.com/Cacti/plugin_servcheck/blob/b267bd2151027c8bd3736fb935665b14a2b5dddb/README.md>
[apcupsd-setup]:
  <https://github.com/Cacti/plugin_apcupsd/blob/a52bc99d81ab4e596085e62532dacd20db3dc802/README.md>
[maint-setup]:
  <https://github.com/Cacti/plugin_maint/blob/5ed4e818c7540091d126a847a9e8e5e414ae4c40/README.md>

---

Copyright (c) 2004-2026 The Cacti Group
