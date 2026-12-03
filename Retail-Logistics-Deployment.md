# Deploy Cacti for retail stores and logistics sites

A store reports that checkout is unavailable. The warehouse can still
reach its order service. Before paging the WAN carrier or the application
team, compare the *same* service from two locations and check the age of
each result. Use one store and one distribution center for the pilot.

## Set up the observations

1. Follow the [multi-site collector guide](Multi-Site-Deployment.md).
   Register a store collector and a distribution-center collector where
   each can use the intended site's DNS, route and certificate trust.
   Record who owns each path. A test running at headquarters describes
   headquarters' path even when its name contains a store number.
2. Graph the store WAN interface from a reachable management point.
   Record which end of the circuit supplies the counters. Pick a second
   store-local target that represents the branch management path. Check
   the collector's last completed poll as well as the latest central
   result. Loss of contact can leave the old result visible.
3. Install [Service Checker](Plugin-Servcheck.md) in `plugins/servcheck`,
   enable it and grant **Service Check Admin** to the check owner. Work
   with application owners to expose read-only synthetic HTTPS endpoints
   for checkout and order dispatch. Use fixed success text. Keep customer,
   payment and shipment records out of the test data and notifications.
4. Under **Management > Service Checker > Tests**, create the four checks
   below. Choose **HTTPS**, set the **Poller**, hostname and path, enable
   certificate checking and set the response search string. Use the same
   target, DNS name and success condition for both origins in each row.

| Synthetic target | Store collector test | Distribution-center collector test | Example expected text |
| --- | --- | --- | --- |
| Checkout availability | Store to checkout | Distribution center to checkout | `checkout-ready` |
| Order dispatch availability | Store to dispatch | Distribution center to dispatch | `dispatch-ready` |

If a site uses a private CA, add the approved CA chain to the test. Set
the check frequency, failure trigger and notification list. Distinguish
retries within one test from failures on successive scheduled tests.
Record four fresh successful results and verify their collector IDs or
names before handing the checks to support.

## Decide who investigates first

| Fresh evidence at the time of the report | First investigation |
| --- | --- |
| The store fails both targets. The distribution center passes both. The store-local target remains reachable. | Send the store's WAN, DNS and routing evidence to branch networking. Check for a recent proxy or firewall change along that path. |
| Both sites fail checkout and pass dispatch. | Send the paired timestamps and endpoint details to the checkout owner. Check shared DNS or certificate failures as well as the application. |
| Both sites pass checkout and fail dispatch. | Route the incident to order-dispatch support. Confirm the warehouse's own application status independently. |
| No new store results reach the main server. Distribution-center results remain fresh. | Record the store's last known good time. Check the store collector and WAN using an independent observation. The old green or red result cannot establish the current state. |

Record the expected polling cadence and time zone on the ticket. A healthy
endpoint response confirms only the function it exercises. Have store or
warehouse support confirm the reported business symptom through its
ordinary incident process.

## Prove routing and recovery

Use a test instance of the endpoints and a test recipient. First, return
unexpected checkout text from the test service while leaving dispatch
healthy. Verify both sites' checkout checks reach the trigger, the dispatch
checks stay healthy, and checkout support receives the test incident.
Restore the expected text and verify recovery from both sites.

For the branch-only case, use a store test path that the network owner
can isolate during a rehearsal. Keep the other observer working. Record
the last store sample before isolation, what the main server could still
observe, and the first new store results after restoration. Reconcile the
reported failure window with the store WAN graph before closing. See
[Test the alert path](Test-Alert-Delivery.md) for delivery checks.

---

Copyright (c) 2004-2026 The Cacti Group
