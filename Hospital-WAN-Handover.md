# Hand over a clinic WAN incident

A healthy application check at the campus can coexist with a clinic WAN
failure. Use a campus and a clinic [Service Checker](Plugin-Servcheck.md)
test against the same synthetic endpoint, a collector heartbeat and a WAN
interface graph. The [hospital deployment guide](Hospital-Deployment.md)
explains how to set up these signals. Use the IT incident channel and the
site's established clinical escalation route for reported care impact.

## Record what each signal actually measures

| Signal | Question for the outgoing shift |
| --- | --- |
| Campus HTTPS check | When did the campus collector last receive the expected body from the shared health endpoint? |
| Clinic HTTPS check | Is there a *fresh failure* from the clinic, or has the main server stopped receiving results? |
| Clinic collector | When did it last contact the main server? Can the local operator see a more recent completed poll? |
| WAN interface | Which end measures it? Is the latest point finite, zero, or missing? Does that end remain reachable from the observer? |
| Site report | Which service and site did the IT contact independently verify? Who owns the next update? |

Use one time zone and identify the observer for each timestamp. Preserve
the last good sample. A flat line caused by old data does not establish
that the circuit is idle. Keep patient identifiers, clinical payloads and
real credentials out of screenshots, check bodies and shift notes.

## Work through a synthetic incident

Assume a five-minute interval, all times in UTC. The endpoint returns
only the word `ready`. Campus and clinic have separate collectors.

| Time | Observation | Operator action |
| --- | --- | --- |
| 14:00 | Both checks return `ready`. The clinic WAN graph has a finite point. | Record the common last-known-good time. |
| 14:05 | The campus check succeeds. The main server has no new clinic result or heartbeat. | Mark clinic visibility stale. Ask the site contact to read the local collector log. |
| 14:10 | The site contact sees a completed local poll at 14:09. The campus-side router reports its clinic link down. | Assign the WAN investigation to network operations. Give the application owner the fresh campus result and its limited scope. |
| 14:25 | The campus-side router reports the link up and the main server receives a new clinic heartbeat. | Keep the case open while checking end-to-end service and sample freshness. |
| 14:30 and 14:35 | Both synthetic checks return `ready` again. New WAN graph points appear. | Ask the clinic IT contact to confirm service from its network and document the monitoring gap. |

If the heartbeat had stayed current and only the clinic HTTPS check had
failed, start with that collector's DNS, route and certificate trust.
If both fresh checks had failed, involve the shared service owner. These
observations guide escalation. A successful health response covers only
the endpoint and path exercised.

## Give the incoming shift a usable record

> **Synthetic handover, 14:15 UTC.** Clinic West cannot reach the shared
> test endpoint from the site according to its IT contact. Campus HTTPS
> passed at 14:10. The main server's last clinic result is 14:00. A local
> poll completed at 14:09. The campus router reports the clinic link down.
> Network operations owns ticket WAN-42. Clinic IT is the site contact.
> Next update is due at 14:25. On restoration, check two clinic results,
> two WAN graph points and confirmation from clinic IT.

Add the last recovery time and the receivers of the recovery notification.
Record any gap remaining in the graphs, the owner of follow-up work, and
the name of the person who accepted the handover. The incoming operator
should be able to open the referenced checks and graphs using their own
account.

---

Copyright (c) 2004-2026 The Cacti Group
