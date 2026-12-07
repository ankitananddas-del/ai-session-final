# Service catalog (`SVC`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.3 Service catalog (`SVC`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.3](../../spec.md#93-service-catalog-svc). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

Root purpose: *"To turn 'what's broken' into 'who should we pull in' within seconds."*

Today nobody can quickly tell who owns an affected service or who else should be pulled in, so the right people join late ([§2.1](../../spec.md#21-what-happens-today), "The right people join late"). The service catalog is IWR's list of the services the company runs, each with its owners, escalation contacts, team chat channel, tier and dependencies. When a service is marked as affected by an incident, the catalog suggests who to pull in and why, so the Incident Commander (IC) or Tech/Ops Lead can page the right people in one step instead of asking around. The same catalog tells alert intake whom to notify when an alert fires for a service, and who to escalate to when nobody acknowledges it.

The module serves:

- **G-02**: the right people are pulled in quickly, guided by the service catalog (KPI-03).
- **G-01**: alert-created incidents reach the owners of the matched service, and escalate to its escalation contacts, so someone takes charge within minutes (KPI-01, KPI-02, through [04-alert-intake](../04-alert-intake/spec.md)).

## 2. Scope

**In this module**

- Creating, editing and retiring services, and recording each service's details (SVC-01, SVC-02).
- Browsing and searching the catalog (SVC-03).
- Suggesting responders from the owners and escalation contacts of affected services and of their direct dependencies (SVC-04, SVC-05).
- Flagging services with no active owner (SVC-06) and telling Admins (N-25).
- Showing each service's open and recent incidents, and the services that depend on it (SVC-07, SVC-09).
- Letting service owners keep their own services' description and contacts current (SVC-08).

**Not in this module**

| Not here | Where it lives |
|---|---|
| Knowing who is on call; schedules and rotations | Not in this version (NG-01, Later). IWR suggests people from the catalog only. |
| Marking services as affected on an incident, and paging people | [05-incident-management](../05-incident-management/spec.md) (INC-08, INC-09). This module supplies the suggestions. |
| Notifying owners and the team channel when an alert fires; escalation after the acknowledgement timeout | [04-alert-intake](../04-alert-intake/spec.md) (ALR-12, ALR-R-04) and [12-notifications](../12-notifications/spec.md). This module supplies the people and channels. |
| Mapping an alert to a service | [04-alert-intake](../04-alert-intake/spec.md) (ALR-09, ALR-R-01). |
| Audiences that follow a service for stakeholder updates | [15-system-settings](../15-system-settings/spec.md) (SET-06). |
| Managing users, their chat identities and deactivation | [02-users-and-roles](../02-users-and-roles/spec.md) (USR-04, USR-06, USR-R-05). |
| Links to ticketing tools | Not in this version (NG-09, Later). |
| Detecting problems in services | Never (NG-14). IWR receives alerts; it does not watch systems. |

## 3. Users and permissions

**Users.** Admins maintain the catalog. Every Member browses it. The IC and Tech/Ops Lead act on its suggestions.

Being a **service owner** or **escalation contact** is not a role. It is a relationship between a person and a service, used to suggest who to pull in ([§5](../../spec.md#5-users-and-roles)).

**Catalog actions by account role** (from AR-01, AR-02 and [§11.4](../../spec.md#114-who-may-see-what))

| Action | Member | Admin | Invited to a restricted incident | Stakeholder | Source |
|---|---|---|---|---|---|
| Browse and search the catalog | ✓ | ✓ | ✓ | – | SVC-03, §11.4 |
| Create, edit and retire services | – | ✓ | – | – | SVC-01, AR-02 |
| Edit the description and contacts of a service they own | ✓ (own services only) | ✓ | – | – | SVC-08 (Could) |
| Receive the "no active owner" notification (N-25) | – | ✓ | – | – | SVC-06, SVC-R-04 |
| See other users' contact details in the catalog | Name, and chat identity for direct contact | ✓ (all) | Same as Member | – | §11.4 |
| See a restricted incident in a service's incident list | Only if invited | ✓ | That incident only | – | SVC-R-08 |

**Rows of the [§5.3 permission table](../../spec.md#53-who-can-do-what-in-an-incident) that use this module**

| Action | IC | Tech/Ops Lead | Comms Lead | Scribe | Responder | Viewer | Admin |
|---|---|---|---|---|---|---|---|
| See the incident | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (not restricted) | ✓ |
| Add or remove affected services | ✓ | ✓ | – | – | – | – | ✓ |
| Page responders | ✓ | ✓ | – | – | – | – | ✓ |

**Role rules that apply here**

| ID | Rule (as in root) | How it applies here |
|---|---|---|
| AR-01 | Member: sees the service catalog. | Every Member can browse the catalog. |
| AR-02 | Admin: manages the service catalog. | Only Admins create, edit and retire services (except SVC-08). |
| IR-R-05 | Unfilled roles fall to the IC. | While there is no Tech/Ops Lead, the IC acts on suggestions alone. |
| IR-R-09 | Everyone who holds an incident role (including Responder) is a participant. | Participants are left out of suggestions (SVC-R-03). |
| IR-R-10 | Only active Members and Admins can hold incident roles. | Deactivated users are left out of suggestions (SVC-R-03). |

## 4. Terms used

Copied verbatim from the [root glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **Affected service** | A service from the service catalog that an incident is affecting or might be affecting. |
| **Dependency** | A service that another service relies on. If service A depends on service B, then B is a dependency of A. |
| **Escalation contact** | A person listed against a service who is told when an alert-created incident for that service is not acknowledged in time, and who may be suggested as a responder. |
| **Open incident** | An incident in Triggered, Investigating, Identified or Monitoring. Resolved incidents are not open, but they are not final either. |
| **Page** | To ask a specific person to join an incident, by notifying them in IWR, by email and in chat. |
| **Participant** | Anyone holding an incident role in an incident, including Responders. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Service** | A system or product component that the company runs. Each service is listed in the service catalog. |
| **Service catalog** | The list of services IWR knows about, with each one's owners, escalation contacts, team chat channel, tier and dependencies. |
| **Service owner** | A person listed as owning a service, who is suggested first as a responder when that service is affected. |
| **Service tier** | How important a service is: critical, important or standard. |

## 5. Lifecycle

None owned. The module does not own or drive any lifecycle in [§7](../../spec.md#7-the-incident-lifecycle). A service is either in use or retired (SVC-01, SVC-R-06); this is not a §7 lifecycle. Marking services affected happens on incidents, whose lifecycle is owned by [05-incident-management](../05-incident-management/spec.md).

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| SVC-01 | Create, edit and retire services. | Must |
| SVC-02 | Record for each service: name, description, tier (critical / important / standard), owning team, one or more owners, escalation contacts, team chat channel (Google Chat space or Teams channel), and the services it depends on. | Must |
| SVC-03 | Browse and search the catalog. | Must |
| SVC-04 | When services are marked as affected, suggest responders: the owners and escalation contacts of those services. | Must |
| SVC-05 | Also suggest the owners and escalation contacts of the affected services' direct dependencies. | Should |
| SVC-06 | Flag services with no active owner to Admins. | Must |
| SVC-07 | Show each service's open incidents and incidents from the last 90 days. | Should *(proposed)* |
| SVC-08 | Let service owners edit the description and contacts of the services they own. | Could *(proposed)* |
| SVC-09 | Show the services that depend on an affected service, as possible wider impact. | Could *(proposed)* |

## 7. Business rules

| ID | Rule |
|---|---|
| SVC-R-01 | Service names are unique. Every service must have at least one owner when it is created. |
| SVC-R-02 | Tier is one of: critical, important, standard. |
| SVC-R-03 | Suggested responders are listed in this order: owners of affected services, then escalation contacts of affected services, then (SVC-05) owners and escalation contacts of their direct dependencies. Each person appears once, with every reason they were suggested. People who are already participants, and deactivated users, are left out. |
| SVC-R-04 | When a service has no active owner, it is flagged in the catalog and Admins are notified once (N-25). It stays flagged until an active owner is added. |
| SVC-R-05 | Suggestions never page anyone by themselves. The IC or Tech/Ops Lead chooses whom to page (INC-09). |
| SVC-R-06 | A service listed as affected by an open incident cannot be retired until no open incident lists it. A retired service cannot be newly marked as affected, but it still appears in past incidents. |
| SVC-R-07 | A service cannot depend on itself. Circular dependencies are allowed, because only direct dependencies are used. |
| SVC-R-08 | A service's incident list shows restricted incidents only to people who can see them. |

**Notes**

- "Open" follows the glossary: a Resolved incident is not open, so SVC-R-06 does not block retiring a service that only Resolved or final incidents list (see SVC-OQ-07).
- "Only direct dependencies are used" (SVC-R-07) means that if A depends on B and B depends on C, marking A affected suggests the people of B, never of C.
- A service can become ownerless when its only owner is deactivated: USR-R-05 keeps the ownership but shows it as inactive, which triggers SVC-R-04 (USR-E-04).
- Retired services are also handled by alert intake: an alert naming a retired service creates a "Service unknown" incident (ALR-E-02).

## 8. AI behaviour

This module has no AI feature.

Principles that still constrain it:

| ID | How it applies here |
|---|---|
| AI-P-03 | The AI may use the service catalog entries for an incident's affected services, and nothing else from the catalog, as part of an incident's content. |
| AI-P-09 | A service's incident list, and anything the AI uses, never exposes a restricted incident to someone who cannot see it (SVC-R-08). |
| AI-F-03 | Task suggestions (owned by [10-tasks](../10-tasks/spec.md)) use the service owners of affected services to suggest a task owner. The catalog supplies those names; it does not make suggestions itself. |

Per [§11.3](../../spec.md#113-what-the-ai-assistant-reads-and-never-reads), the AI reads "catalog details of the affected services, including owners' names", and never reads people's email addresses or chat identities.

## 9. User stories

**SVC-US-01: Add a service** (SVC-01, SVC-02)
- **Given** Neha enters a unique name, a tier, an owning team, two owners, one escalation contact, a Teams channel and two dependencies, **when** she saves, **then** the service appears in the catalog and can be marked as affected.
- **Given** she leaves the owners empty, **when** she saves, **then** she is told at least one owner is required.

**SVC-US-02: See who to pull in** (SVC-04, SVC-05, SVC-R-03)
*As Priya (IC), I want IWR to tell me who knows the broken service so that I don't have to ask around.*
- **Given** Priya marks "Payment Gateway" as affected, **when** the suggestions appear, **then** they list its owners first, then its escalation contacts, then the owners of its dependency "Ledger", each with SVC-M-02.
- **Given** an owner is already a Responder, **when** the suggestions appear, **then** that owner is not listed.

**SVC-US-03: Orphaned service is flagged** (SVC-06, SVC-R-04)
- **Given** the only owner of "Search" is deactivated, **when** the deactivation completes, **then** "Search" shows SVC-M-01 in the catalog and Admins receive N-25 once.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| SVC-E-01 | An affected service has no active owner. | Its escalation contacts are still suggested, and the suggestions show "No active owner". |
| SVC-E-02 | A suggested person is already in another open incident. | They are still suggested, with a note such as "Also in INC-0043 as Responder" *(proposed)*. |
| SVC-E-03 | A service has no team chat channel. | Nothing is posted to a team channel for it. Admins see this marked as missing in the catalog. |
| SVC-E-04 | A dependency is retired. | It is no longer used for suggestions. Admins see it marked as retired in the dependency list. |
| SVC-E-05 | The same person owns several affected services. | They are listed once, with every reason they were suggested. |

Related edge cases owned elsewhere: USR-E-04 (a deactivated user is the only owner of a service), INC-E-06 (no affected services means no suggestions), ALR-E-02 (an alert names a retired service).

## 11. Messages

| ID | When | Wording |
|---|---|---|
| SVC-M-01 | No active owner | "{Service} has no active owner. Add one so IWR can suggest the right people." |
| SVC-M-02 | Reason for a suggestion | "Suggested because: {Owner / Escalation contact} of {Service}" |
| SVC-M-03 | Retire blocked | "{Service} is affected by open incident {INC-ref}. You can retire it once no open incident lists it." |

## 12. Notifications

**Owned by this module** ([§10.1](../../spec.md#101-matrix-event--recipient--channel), [§10.2](../../spec.md#102-message-catalogue))

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Status page | Essential content |
|---|---|---|---|---|---|---|---|---|
| N-25 | Service has no active owner | Admins | ● | ● | – | – | – | Service name, link |

**Recipients and channels supplied by this module to other modules' notifications**

| ID | Event | What the catalog supplies |
|---|---|---|
| N-01 | Incident Triggered from an alert | The owners of the matched service, and its team chat channel (not for restricted incidents). |
| N-02 | Not acknowledged within the timeout (repeats) | The escalation contacts of the service. |
| N-03 | Incident declared at SEV1–SEV2 *(proposed)* | The owners of the affected services, and their team chat channels (not for restricted incidents). |
| N-04 | Paged to join | The reason the person was suggested, for example "Owner of Payment Gateway". |
| N-22 | Postmortem published | The owners of the affected services. |

All §9.12 rules apply, in particular one message per person per channel per event (NTF-R-01), no details for restricted incidents (NTF-R-03), and direct chat messages only to people with a chat identity (NTF-R-04, USR-R-08).

## 13. Data, privacy and retention

**What this module holds:** each service's name, description, tier, owning team, owners, escalation contacts, team chat channel, dependencies and whether it is retired. Owners and escalation contacts are staff accounts; their contact details belong to [02-users-and-roles](../02-users-and-roles/spec.md).

| ID | Rule (as in root) | How it applies here |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | The catalog holds only the service details listed in SVC-02. |
| PRV-02 | Contact details are used only for IWR's notifications. | Owners' and escalation contacts' details are used only to suggest and notify them, and team chat channels only to post notifications. |
| PRV-06 | The AI assistant reads only what §11.3 allows. | The AI reads catalog details of an incident's affected services, including owners' names, never email addresses or chat identities. |
| PRV-07 | Email and chat messages about a restricted incident contain only its reference, severity and a link (NTF-R-03). | Applies to every catalog-driven notification for a restricted incident. Team channels are not posted to for restricted incidents. |

**Who may see what** ([§11.4](../../spec.md#114-who-may-see-what))

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Service catalog | ✓ | ✓ (and edits it) | ✓ | – |
| Other users' contact details | Name, and chat identity for direct contact | ✓ | Same as Member | – |

**Retention.** No retention period in [§11.5](../../spec.md#115-retention) covers catalog entries themselves (see SVC-OQ-09). Related periods:

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-06 | A deactivated user's chat identities | Removed 90 days after deactivation. Name and email are kept for attribution while referenced. | 30–365 days |
| RET-07 | Audit trail | 7 years | 1–10 years |

**Recorded actions:** every change to the service catalog, with before and after values (AUD-01, "Administration").

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-02 | Speed | Timeline, task, status and role changes appear for everyone viewing within about 3 seconds, with up to 50 people viewing one incident. | Must | A service added as affected, and the resulting suggestions, appear for everyone viewing within about 3 seconds. |
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | A saved service is never lost; a half-entered service survives a short interruption. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | The catalog pages and suggestion list meet WCAG 2.1 AA. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Creating a service and paging from suggestions can be done with the keyboard alone. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | Paging from a suggestion carries its reason without asking again; suggestions are visible without scrolling once services are marked. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Dates in a service's incident list use the IST format. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | Suggestions and catalog search still respond as above with 3,000 users. |

## 15. Success metrics

| ID | Metric | Target | Goal | How this module feeds it |
|---|---|---|---|---|
| KPI-03 | Median time from incident start to the first owner of an affected service joining, SEV1–SEV2 | 10 min or less | G-02 | Owners are identified by the catalog and suggested first. |
| KPI-02 | Median time to acknowledge, alert-created incidents | SEV1–SEV2: 5 min or less; SEV3–SEV4: 15 min or less | G-01 | N-01 and N-02 reach the owners and escalation contacts listed here. |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [02-users-and-roles](../02-users-and-roles/spec.md) | Needs: the list of active users to pick owners and escalation contacts from; deactivation marks ownerships inactive. | USR-R-05, USR-E-04, USR-08 |
| [04-alert-intake](../04-alert-intake/spec.md) | Gives: services to match alerts to, owners and team channel for N-01, escalation contacts for N-02. Retired services are not matched (ALR-E-02). | ALR-01, ALR-R-01, ALR-R-04, ALR-R-06, ALR-12, ALR-R-13 |
| [05-incident-management](../05-incident-management/spec.md) | Needs: services marked as affected, and the participant list. Gives: suggestions used for paging. | INC-08, INC-09, INC-E-06, INC-E-07 |
| [06-war-room](../06-war-room/spec.md) | Gives: suggestions shown in the war room. | WR-01 |
| [07-ai-situation-summary](../07-ai-situation-summary/spec.md) | Gives: catalog details of affected services as summary input. | SUM-R-01, AI-P-03 |
| [10-tasks](../10-tasks/spec.md) | Gives: service owners used for AI task-owner suggestions. | AI-F-03, TSK-E-01 |
| [11-postmortem](../11-postmortem/spec.md) | Gives: owners of affected services, who receive N-22. | N-22 |
| [12-notifications](../12-notifications/spec.md) | Needs: delivery of N-25; gives recipients and channels for N-01 to N-04 and N-22. | NTF-R-01, NTF-R-03, NTF-R-04 |
| [14-audit-trail](../14-audit-trail/spec.md) | Needs: every catalog change recorded with before and after values. | AUD-01 |
| [15-system-settings](../15-system-settings/spec.md) | Gives: services that audiences can follow. | SET-06, UPD-R-05 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-07 | One alert source can carry alerts for several services; matching rules can pick a service from the alert itself. |
| AS-10 | Some teams use Google Chat and some use Microsoft Teams, so a team chat channel may be either. |
| OQ-07 | Who is told when an alert-created incident is Triggered: suggested default is the owners and team chat channel of the matched service. |
| OQ-20 | Members do not see reports in this version (relevant to SVC-07, which is a catalog view, not a report). |
| NG-01 | No on-call schedules: suggestions come only from the catalog. |
| RK-06 | The service catalog goes stale: answered by SVC-06 flags, visible ownership on every suggestion, and periodic review by Admins. |

**New open questions** (to be raised in root §14.2)

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| SVC-OQ-01 | Are service names unique regardless of capital letters, and does a retired service keep its name reserved? | Unique ignoring capital letters and surrounding spaces, including retired services, so past incidents stay unambiguous. | SRE manager |
| SVC-OQ-02 | SVC-R-01 requires an owner "when it is created". Can a service later be edited so that it lists no owners at all? | No. At least one owner must stay listed. A service whose listed owners are all inactive is flagged under SVC-R-04. | SRE manager |
| SVC-OQ-03 | Can a retired service be brought back into use? | Yes. An Admin can restore it, and the restore is recorded like any catalog change. | SRE manager |
| SVC-OQ-04 | Can a deactivated or not-yet-active (invited) user be added as an owner or escalation contact? | Only active Members and Admins can be added. | SRE manager |
| SVC-OQ-05 | SVC-R-04 says Admins are notified "once". If a service gets an active owner and later loses it again, are Admins notified again? | Yes: once each time the service becomes ownerless. | SRE manager |
| SVC-OQ-06 | Under SVC-08, which "contacts" can a service owner edit? | The description, escalation contacts and team chat channel. The owners list, name, tier, owning team, dependencies and retiring stay with Admins. | SRE manager |
| SVC-OQ-07 | SVC-R-06 checks only open incidents, so a service can be retired while a Resolved incident lists it. What happens if that incident is reopened? | The retired service stays listed on the reopened incident, marked retired, and is not used for suggestions (as SVC-E-04). | SRE manager |
| SVC-OQ-08 | When a service is retired, what happens to other places that name it: dependency lists, alert sources' default service and matching rules, and audiences that follow it? | It stays listed in each place, marked retired, so Admins can fix it. It is not used for suggestions (SVC-E-04), and alerts that map to it create "Service unknown" incidents (ALR-E-02). | SRE manager |
| SVC-OQ-09 | How long are catalog entries kept? No period in §11.5 covers them. | Services are never deleted, only retired, for as long as any incident that lists them is kept (RET-01). | Legal, Security |
| SVC-OQ-10 | How quickly must suggestions appear after a service is marked affected? The purpose says "within seconds". | Within about 3 seconds, the same as other war room changes (QE-02). | SRE manager |
| SVC-OQ-11 | What happens when two Admins edit the same service at the same moment? | The first save wins. The second Admin is told the service changed and is shown the latest details (as USR-E-03, INC-R-18). | SRE manager |
| SVC-OQ-12 | Can Members see the "no active owner" flag in the catalog, or only Admins (SVC-06 says "to Admins"; SVC-R-04 says "flagged in the catalog")? | Everyone who browses the catalog sees the flag, so ownership gaps get noticed (RK-06). Only Admins receive N-25. | SRE manager |
| SVC-OQ-13 | SVC-R-03 lists each person once, in a fixed order of groups. Where is a person listed when they qualify for more than one group (for example, escalation contact of one affected service and owner of another)? | In the earliest group they qualify for, with every reason shown. | SRE manager |
