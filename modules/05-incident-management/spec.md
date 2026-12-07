# Incident declaration and management (`INC`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.5 Incident declaration and management (`INC`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.5](../../spec.md#95-incident-declaration-and-management-inc). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

Root purpose: *"To make every significant problem an incident with one accountable owner, clear roles and an accurate status, and to manage it through to closure."*

Today nobody is clearly in charge when a production service breaks, two people sometimes work the same problem without knowing it, and the right people join late ([spec.md §2.1](../../spec.md#21-what-happens-today)). This module is where an incident comes into being and is steered to its end. It lets any Member declare an incident in under 30 seconds, guarantees that every incident past Triggered has exactly one accountable Incident Commander (IC), lets the IC hand that role over cleanly, assigns the other incident roles, pulls people in, and moves the incident through the allowed statuses until it is Closed, Cancelled or Merged. It also owns restricted incidents, merging duplicates, reopening, linked incidents and the incident list.

It serves goals **G-01** (exactly one IC within minutes), **G-02** (the right people pulled in quickly, by paging from the service catalog suggestions), **G-04** (restricted incidents never leak to the status page or to audiences nobody chose) and **G-05** (no incident closes with an unresolved task). It is the owner of the incident lifecycle ([§7.1](../../spec.md#71-incident-statuses), [§7.2](../../spec.md#72-allowed-moves)) and of the rules for holding incident roles ([§5.4](../../spec.md#54-holding-several-roles)).

## 2. Scope

**In this module**

- Declaring an incident by hand, the severity chooser with definitions, and the possible-duplicate check at declaration.
- The incident lifecycle: every allowed status move (LC-INC-01 to LC-INC-12) and lifecycle rule (LC-R-01 to LC-R-05), including the moves first triggered from Alert intake (acknowledge, dismiss, merge of a Triggered incident).
- Severity changes, title and description edits, and the unique incident reference.
- Incident roles: assigning, reassigning and removing roles, IC handover and Admin takeover, and the rules for holding several roles (IR-R-01 to IR-R-10).
- Affected services on an incident, paging responders, and joining as a Responder.
- Merging, cancelling, reopening, declaring a linked incident, linking related incidents by hand, and closing.
- Restricted incidents: marking, inviting, removing invited people and lifting the restriction.
- The incident list, its filters and search, and "My incidents".

**Not in this module**

| Adjacent behaviour | Owned by |
|---|---|
| Alerts arriving automatically from a connected monitoring tool, duplicate alerts, flood grouping, acknowledgement timeout and reminders | [04-alert-intake](../04-alert-intake/spec.md) |
| The suggested-responder list (who is suggested, in what order, and why) | [03-service-catalog](../03-service-catalog/spec.md) |
| The war room page, its header, the live timeline and how system events are shown | [06-war-room](../06-war-room/spec.md) |
| Tasks, AI task suggestions, the open-task list at resolve and converting tasks at closure | [10-tasks](../10-tasks/spec.md) |
| Stakeholder updates, cadence, final "resolved" and "false alarm" updates | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) |
| Which incidents appear on the status page | [09-status-page](../09-status-page/spec.md) |
| Postmortems, the postmortem due date and closing on publish | [11-postmortem](../11-postmortem/spec.md) |
| Delivery of notifications and the one-message-per-event rule | [12-notifications](../12-notifications/spec.md) |
| Deactivating users and what happens to their roles | [02-users-and-roles](../02-users-and-roles/spec.md) |
| Severity definitions, cadences and other settings | [15-system-settings](../15-system-settings/spec.md) |
| On-call schedules (NG-01); paging by phone, SMS or push (NG-02); creating video calls or chat rooms (NG-06); the AI changing severity, status or roles (NG-08, Never); more than one organisation (NG-13, Never) | Not in this version |

## 3. Users and permissions

All Members and Admins use this module. ICs and Tech/Ops Leads do most of the management. Stakeholders (AR-03) never see anything in this module.

**Account roles** ([spec.md §5.1](../../spec.md#51-account-roles))

| ID | Role | What it means here |
|---|---|---|
| AR-01 | Member | Declares incidents, acknowledges or dismisses alert-created incidents, joins non-restricted incidents as a Responder, sees every non-restricted incident and restricted incidents they have been invited to, and takes any incident role when assigned. |
| AR-02 | Admin | Everything a Member can do. Sees all restricted incidents. Can take over as IC on any incident, and can resolve, cancel, merge, reopen or close any incident. |
| AR-03 | Stakeholder | No access to this module. |

**Who can do what** (rows of [spec.md §5.3](../../spec.md#53-who-can-do-what-in-an-incident) that this module owns; "Viewer" means a Member who can see the incident but has not joined it; unless a row says otherwise, an Admin can do everything an IC can do)

| Action | IC | Tech/Ops Lead | Comms Lead | Scribe | Responder | Viewer | Admin |
|---|---|---|---|---|---|---|---|
| See the incident | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (not restricted) | ✓ |
| Join as a Responder | – | – | – | – | – | ✓ (not restricted) | ✓ |
| Change severity | ✓ | – | – | – | – | – | ✓ |
| Move between Investigating, Identified and Monitoring | ✓ | ✓ | – | – | – | – | ✓ |
| Resolve, cancel, merge, reopen, close | ✓ | – | – | – | – | – | ✓ |
| Assign and remove roles; hand over IC | ✓ | – | – | – | – | – | ✓ (and take over IC) |
| Mark restricted, invite people to a restricted incident | ✓ | – | – | – | – | – | ✓ |
| Add or remove affected services | ✓ | ✓ | – | – | – | – | ✓ |
| Page responders | ✓ | ✓ | – | – | – | – | ✓ |

Actions that come from the lifecycle rather than the table: any Member or Admin may **declare** an incident (LC-INC-02) or **declare a linked incident** (LC-INC-12); any Member or Admin who can see a Triggered incident may **acknowledge** or **dismiss** it (LC-INC-03, LC-INC-04); only the IC **edits the title and description** (INC-R-20), and an Admin can do so as well under the §5.3 note above.

**Incident roles** ([spec.md §5.2](../../spec.md#52-incident-roles)): IR-01 Incident Commander, IR-02 Tech/Ops Lead, IR-03 Comms Lead, IR-04 Scribe, IR-05 Responder.

**Rules for holding roles** ([spec.md §5.4](../../spec.md#54-holding-several-roles)), owned by this module and copied in full:

| ID | Rule |
|---|---|
| IR-R-01 | **Exactly one IC.** An incident has exactly one IC from the moment it is declared or acknowledged until it reaches a final status (Closed, Cancelled or Merged). A Triggered incident has no IC yet. |
| IR-R-02 | **Who becomes IC.** Whoever declares an incident, or acknowledges an alert-created one, becomes its IC until they hand over. |
| IR-R-03 | **Handover.** The IC hands over by offering the role to another person. The handover happens only when that person accepts it, and it is recorded on the timeline. Until then, the current IC stays IC. An Admin can take over as IC at any time without the current IC accepting. The previous IC is told, and the takeover is recorded. |
| IR-R-04 | **One of each lead role.** An incident has at most one Tech/Ops Lead, one Comms Lead and one Scribe at a time *(proposed, AS-03)*. There can be any number of Responders. |
| IR-R-05 | **Unfilled roles fall to the IC.** While the Tech/Ops Lead, Comms Lead or Scribe role is unfilled, the IC can do what that role does *(extends the brief's rule for Comms Lead approval to every role, AS-04)*. |
| IR-R-06 | **Several roles in one incident.** One person can hold several incident roles in the same incident. In a small SEV3, the IC is often also the Scribe and the Comms Lead. They get each permission from each role they hold. |
| IR-R-07 | **Several incidents.** A person can take part in several incidents at once, with different roles in each. |
| IR-R-08 | **One message per event.** Someone who holds several roles gets one notification per channel for any single event, not one per role (see NTF-R-01). |
| IR-R-09 | **Participants.** Everyone who holds an incident role (including Responder) is a *participant* of that incident. When someone is removed from a lead role, they stay a Responder unless they are removed from the incident. |
| IR-R-10 | **Account status.** Only active Members and Admins can hold incident roles. Deactivating a user follows USR-R-04 and USR-R-05. |

## 4. Terms used

Copied verbatim from [spec.md §6 Glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **Acknowledge** | A person confirming that they have seen an alert-created incident and are taking charge of it. It moves the incident from Triggered to Investigating, and the person becomes IC. |
| **Affected service** | A service from the service catalog that an incident is affecting or might be affecting. |
| **Cancel** | Ending an incident as a false alarm. A reason is required. Cancelled is a final status. |
| **Close** | The final step for an incident that is resolved and has no outstanding required postmortem. Closed is a final status. |
| **Declare** | A person creating an incident by hand. |
| **Dismiss (alert-created incident)** | Ending a Triggered incident as a false alarm without working on it. A reason is required. |
| **Duration** | The time from the start of an incident (when it was declared, or when its first alert arrived) to when it was resolved. |
| **False alarm** | An incident that turns out not to be a real problem. It is cancelled or dismissed with a reason. |
| **Final status** | A status an incident never leaves: Closed, Cancelled or Merged. |
| **Handover** | Passing the IC role from one person to another. It takes effect only when the new IC accepts. |
| **Incident** | An unplanned problem with a production service that needs a coordinated response. Each incident has a short reference such as `INC-0042`. |
| **Incident Commander (IC)** | The single person accountable for an incident while it is open. |
| **Incident role** | What a person does in one incident: IC, Tech/Ops Lead, Comms Lead, Scribe or Responder. |
| **Linked incident** | A new incident connected to an earlier one, for example when a problem returns more than 72 hours after the earlier incident was resolved. |
| **Merge** | Folding a duplicate incident into another incident that covers the same problem. The duplicate ends in the final status Merged. |
| **Open incident** | An incident in Triggered, Investigating, Identified or Monitoring. Resolved incidents are not open, but they are not final either. |
| **Page** | To ask a specific person to join an incident, by notifying them in IWR, by email and in chat. |
| **Participant** | Anyone holding an incident role in an incident, including Responders. |
| **Reopen** | Moving a Resolved incident back to Investigating because the problem has returned. This is possible only within 72 hours of resolution. |
| **Resolve** | Declaring that the impact has ended. The incident moves to Resolved. |
| **Responder** | A participant working on the problem. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Severity** | How serious an incident is, from SEV1 (most serious) to SEV4 (least serious). |
| **Status (incident)** | Where an incident is in its lifecycle: Triggered, Investigating, Identified, Monitoring, Resolved, Closed, Cancelled or Merged. |
| **Time to acknowledge (TTA)** | For an alert-created incident, the time from its first alert to its acknowledgement. |
| **Time to resolve (TTR)** | The same as duration: the time from the start of an incident to its resolution. |
| **Triggered** | The status of an incident created from an alert that nobody has acknowledged yet. |

## 5. Lifecycle

This module owns the incident lifecycle. Copied verbatim from [spec.md §7.1](../../spec.md#71-incident-statuses) and [§7.2](../../spec.md#72-allowed-moves).

**Incident statuses**

| Status | Meaning | Open? | Final? | Shown on status page? |
|---|---|---|---|---|
| **Triggered** | Created from an alert. Nobody has acknowledged it yet, so there is no IC. | Yes | No | No |
| **Investigating** | Someone is in charge and the team is working out what is wrong. | Yes | No | Yes, once a first update is approved (STP-R-02) |
| **Identified** | The cause is believed to be known and a fix is being worked on. | Yes | No | Yes, as above |
| **Monitoring** | A fix or mitigation is in place and the team is watching to confirm it holds. | Yes | No | Yes, as above |
| **Resolved** | The impact has ended. Follow-up and the postmortem may still be in progress. | No | No | Yes, for 7 days after resolution |
| **Closed** | Everything required is done. | No | **Yes** | No |
| **Cancelled** | It was a false alarm. | No | **Yes** | No. If an update was already sent, the final update says so (INC-R-09). |
| **Merged** | It was a duplicate of another incident and has been folded into it. | No | **Yes** | No. The surviving incident is shown instead. |

An incident created by hand starts in **Investigating** with the declarer as IC (AS-01). An incident created from an alert starts in **Triggered**.

**Allowed moves.** Any move not in this table is not allowed. Every move appears on the timeline and is recorded in the audit trail.

| ID | From | To | Who or what triggers it | Conditions and effects |
|---|---|---|---|---|
| LC-INC-01 | *(new)* | Triggered | The system, when an alert arrives | Only when no open incident already covers the same alert (ALR-R-03) |
| LC-INC-02 | *(new)* | Investigating | Any Member or Admin, by declaring | The declarer becomes IC |
| LC-INC-03 | Triggered | Investigating | Any Member or Admin who can see the incident, by acknowledging | The acknowledger becomes IC. Time to acknowledge stops. |
| LC-INC-04 | Triggered | Cancelled | Any Member or Admin who can see the incident, by dismissing | A reason is required. The person dismissing is recorded as the IC for the record (OQ-08). Reminders stop. |
| LC-INC-05 | Triggered | Merged | The IC of an open incident, or an Admin | The Triggered incident is folded into that open incident. This also counts as its acknowledgement. Also happens automatically when alerts are grouped during a flood (ALR-R-07). |
| LC-INC-06 | Investigating, Identified or Monitoring | Any other of these three | IC, Tech/Ops Lead or Admin | Any order. An optional note can be added. |
| LC-INC-07 | Investigating, Identified or Monitoring | Resolved | IC or Admin | Open tasks are listed first (TSK-R-06). The IC is asked for a final update (UPD-R-08). |
| LC-INC-08 | Investigating, Identified or Monitoring | Cancelled | IC or Admin | A reason is required. If any update has been sent, a final "false alarm" update must be approved or explicitly skipped, with a reason, first (INC-R-09). |
| LC-INC-09 | Investigating, Identified or Monitoring | Merged | IC or Admin | The target must be another open incident (INC-R-10, INC-R-11). |
| LC-INC-10 | Resolved | Investigating | IC or Admin (OQ-09) | Only within 72 hours of the latest resolution. A reason is required. The IC stays the same. |
| LC-INC-11 | Resolved | Closed | The IC or an Admin by hand, when no postmortem is required. **Automatically**, when a postmortem is published (PM-R-05). | Open tasks must first be finished, cancelled or turned into follow-up actions (TSK-R-07). |
| LC-INC-12 | Resolved (more than 72 hours ago) | *(new linked incident)* | Any Member or Admin | The earlier incident cannot be reopened. Instead, a new incident is declared and linked to it. The earlier incident is not changed. |

**Lifecycle rules**

| ID | Lifecycle rule |
|---|---|
| LC-R-01 | Closed, Cancelled and Merged are final. A final incident can still be read, its postmortem and follow-up actions continue, and Admins can redact content in it. Nothing else changes. |
| LC-R-02 | Resolving, cancelling, merging, reopening and closing are done only by the IC or an Admin. |
| LC-R-03 | Duration runs from when the incident was declared (or when its first alert arrived) to when it was resolved. If an incident is reopened and resolved again, duration runs to the latest resolution, and reports show how many times it was reopened (AS-06). |
| LC-R-04 | Time to acknowledge runs from the first alert to acknowledgement. It applies only to alert-created incidents. |
| LC-R-05 | Severity can change at any time while the incident is not final. Only the IC or an Admin changes it, and a downgrade requires a reason. |

**Notes**

- Examples of moves that are *not* allowed, because they are not in the table: Triggered directly to Identified, Monitoring or Resolved (INC-E-08); Investigating, Identified or Monitoring directly to Closed; Resolved to Identified, Monitoring, Cancelled or Merged; any move out of Closed, Cancelled or Merged (LC-R-01).
- LC-INC-01, LC-INC-03, LC-INC-04 and the automatic part of LC-INC-05 start in [04-alert-intake](../04-alert-intake/spec.md). The automatic part of LC-INC-11 starts in [11-postmortem](../11-postmortem/spec.md). This module owns the moves themselves and their effects on the incident.
- LC-INC-07 says the IC is asked for a final update; UPD-R-08 says the Comms Lead (or IC) is asked, for SEV1–SEV3. See INC-OQ-11.

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| INC-01 | Declare an incident with a title, severity, short description, affected services (optional at first) and an optional restricted flag. The declarer becomes IC. | Must |
| INC-02 | Show the SEV1–SEV4 definitions at the moment severity is chosen. | Must |
| INC-03 | While someone is declaring, show open incidents that share the affected services, so they can join one instead. | Should *(proposed)* |
| INC-04 | Change severity at any time. A downgrade requires a reason. | Must |
| INC-05 | Move status as allowed in §7.2. | Must |
| INC-06 | Assign, reassign and remove the Tech/Ops Lead, Comms Lead, Scribe and Responders. | Must |
| INC-07 | Hand over the IC role, with the new IC accepting. Admins can take over. | Must |
| INC-08 | Add and remove affected services. | Must |
| INC-09 | Page responders, from the suggestions or by name. | Must |
| INC-10 | Join a non-restricted incident as a Responder. | Must |
| INC-11 | Merge a duplicate incident into another. | Must |
| INC-12 | Cancel an incident as a false alarm, with a reason. | Must |
| INC-13 | Reopen within 72 hours, or declare a linked incident after that. | Must |
| INC-14 | Close an incident. | Must |
| INC-15 | Mark an incident restricted, invite and remove people, and lift the restriction. | Must |
| INC-16 | Incident list with filters (status, severity, service, role, date) and search. | Must |
| INC-17 | "My incidents": the incidents where I hold a role. | Should |
| INC-18 | Link related incidents by hand. | Could *(proposed)* |

## 7. Business rules

| ID | Rule | Default | Configurable? |
|---|---|---|---|
| INC-R-01 | Declaring requires a title, a severity and a short description. Affected services and the restricted flag are optional. Declaring creates the incident in Investigating with the declarer as IC (AS-01). | – | No |
| INC-R-02 | The severity chooser shows each severity's definition (§9.15, SET-R-01). | Draft wording in §9.15 (OQ-01) | Yes, the wording, by Admins (SET-01) |
| INC-R-03 | Only the IC or an Admin changes severity. A downgrade requires a reason. An upgrade does not. Every change appears on the timeline, is sent to participants (N-08) and recalculates when the next update is due (UPD-R-06). | – | No |
| INC-R-04 | The IC or an Admin assigns roles. An assignment takes effect immediately and the person is notified (N-05). Only the IC handover needs acceptance (IR-R-03). Assigning someone to a restricted incident also invites them. | – | No |
| INC-R-05 | Only one IC handover offer can be pending at a time. The IC can withdraw it. A decline is recorded. An offer stays pending until it is accepted, declined or withdrawn, or until an Admin takes over, which withdraws it. | One pending offer | No |
| INC-R-06 | A paged person is notified (N-04), and their response is shown as *Paged*, then *Joined*, *Declined* or *No response*. Paging does not make someone a participant until they join. Paging someone into a restricted incident invites them. | – | No |
| INC-R-07 | Any Member can join a non-restricted incident as a Responder. Joining appears on the timeline. | – | No |
| INC-R-08 | Cancelling requires a reason. | – | No |
| INC-R-09 | If any status update has been sent for an incident, it cannot be cancelled until a final update (for example, "This turned out to be a false alarm") has been approved and sent, or the IC has skipped it and given a reason *(proposed)*. | – | No |
| INC-R-10 | A merge target must be a different, open incident. A restricted incident cannot be merged into a non-restricted one. A non-restricted incident can be merged into a restricted one after a warning that its content becomes restricted *(proposed, OQ-10)*. The IC of the target is notified. | – | No |
| INC-R-11 | **Merge effects.** The merged incident's alerts, affected services and open tasks move to the surviving incident. Its participants join the surviving incident as Responders. Its audiences are added to the surviving incident's next update. Both timelines show the merge with a link. The merged incident's timeline stays readable. Future duplicate alerts go to the surviving incident. The surviving incident's severity is not changed automatically. If the merged incident's severity was higher, the IC is asked to review it. | – | No |
| INC-R-12 | Reopening is possible only within 72 hours of the latest resolution and requires a reason. The incident returns to Investigating with the same IC. It reappears on the status page, the update cadence restarts, and any postmortem in progress is marked out of date (LC-PM-05). | 72 hours | No (fixed by the brief, §9.15) |
| INC-R-13 | After 72 hours, **Declare linked incident** opens the declaration form pre-filled with the earlier incident's title, services and severity. The two incidents are linked both ways. | 72 hours | No (fixed by the brief, §9.15) |
| INC-R-14 | The IC or an Admin closes a Resolved incident that needs no postmortem. An incident whose postmortem is required closes automatically when the postmortem is published and cannot be closed by hand before then. Whether a postmortem is required depends on the highest severity the incident reached (OQ-11). | Required if SEV1 or SEV2 was reached (PM-R-05) | No |
| INC-R-15 | An incident can be marked restricted when it is declared or later. Marking it restricted removes it from the status page at once. Updates already sent cannot be recalled, and the IC is warned of this. Lifting the restriction requires confirmation and is recorded. | Not restricted | No |
| INC-R-16 | A restricted incident is visible only to invited people and Admins. The IC can remove invited people (not themselves), who lose access immediately. | – | No |
| INC-R-17 | The incident list shows open incidents first, ordered by severity and then start time. It can be filtered by status, severity, service, the viewer's role and date range, and searched by reference, title and description. Restricted incidents appear only to people who can see them. | Open first, by severity then start time | No |
| INC-R-18 | **Concurrent changes.** If two people change the same thing (title, severity, status, roles, services) at the same moment, the first change succeeds. The other person is told it changed and is shown the latest state before they try again. Notes from several people at once are never lost (WR-R-05). | – | No |
| INC-R-19 | Each incident has a unique short reference, such as `INC-0042`, that never changes. | – | No |
| INC-R-20 | The IC can edit the title and description. Earlier versions are kept and visible. | – | No |

**Notes**

- The "Default" and "Configurable?" columns are added for this module. The values come from the rule text, [§9.15](../../spec.md#915-system-settings-set) (which fixes the 72-hour reopen window) and PM-R-05. No rule has been changed.
- Closing depends on two conditions together: the postmortem rule (INC-R-14) and the open-task rule (LC-INC-11, TSK-R-07). How they combine when a required postmortem is published while tasks are still open is not stated: see INC-OQ-01.

## 8. AI behaviour

This module has no AI feature. The following principles still constrain it:

| ID | How it applies here |
|---|---|
| AI-P-01 | The AI never changes severity or status, assigns anyone, or closes anything by itself (NG-08). Every severity change, status move, role assignment, page, merge, cancel, reopen and close in this module is done by a named person or, for LC-INC-01, LC-INC-05 (flood) and LC-INC-11 (on publish), by IWR under a rule a person set off. |
| AI-P-06 | Text in alerts, titles, descriptions and notes never causes a status, severity or role change, whatever it says (see ALR-E-06). |
| AI-P-09 | Content of a restricted incident never reaches anyone who cannot see it. After a merge, the merged content belongs to the surviving incident and takes its visibility (INC-R-10, INC-R-11). |

## 9. User stories

**INC-US-01: Declare in under 30 seconds** (INC-01, INC-02, QE-01)
*As Karan, I want to declare an incident in a few seconds so that the response starts immediately.*
- **Given** Karan is signed in, **when** he enters a title, chooses SEV2 after reading its definition, enters one sentence of description and submits, **then** the incident is created in Investigating, he is IC, and he is taken to its war room. The whole thing takes under 30 seconds.
- **Given** he leaves the title empty, **when** he submits, **then** he is told what is missing and nothing is created.

**INC-US-02: Avoid a duplicate response** (INC-03)
- **Given** INC-0041 is open and affects Payment Gateway, **when** Karan selects Payment Gateway while declaring, **then** he sees INC-M-01 and can join INC-0041 or declare anyway.

**INC-US-03: Downgrade with a reason** (INC-04, INC-R-03)
- **Given** Priya is IC of a SEV1, **when** she changes it to SEV2, **then** she must give a reason. The change, with its reason, appears on the timeline, and the next update due time is recalculated.

**INC-US-04: Hand over command** (INC-07, IR-R-03, INC-R-05)
- **Given** Priya offers the IC role to Arjun, **when** Arjun has not yet responded, **then** Priya remains IC and sees INC-M-03.
- **Given** Arjun accepts, **when** the acceptance is recorded, **then** Arjun is IC, Priya becomes a Responder (keeping any other roles), and the timeline shows the handover.
- **Given** Priya is unreachable, **when** Neha (Admin) selects **Take over as IC**, **then** Neha is IC at once, Priya is told (N-07), and the takeover is recorded.

**INC-US-05: Merge a duplicate** (INC-11, INC-R-10, INC-R-11)
- **Given** INC-0043 and INC-0042 describe the same outage, **when** the IC of INC-0043 merges it into INC-0042 and confirms INC-M-04, **then** INC-0043 is Merged, its alerts, services and open tasks are on INC-0042, its participants are Responders on INC-0042, and both timelines show the merge.

**INC-US-06: Cancel after an update was sent** (INC-12, INC-R-09)
- **Given** one update was sent for INC-0050, **when** the IC cancels it as a false alarm, **then** she sees INC-M-05 and must approve a final update or skip it with a reason before the incident becomes Cancelled.

**INC-US-07: Reopen or link** (INC-13, INC-R-12, INC-R-13)
- **Given** INC-0042 was resolved 10 hours ago, **when** the IC reopens it with a reason, **then** it is Investigating again, it is back on the status page and the cadence restarts.
- **Given** it was resolved 80 hours ago, **when** someone tries to reopen it, **then** they see INC-M-06 and can declare a linked incident instead.

**INC-US-08: Keep a security incident restricted** (INC-15, INC-R-15, INC-R-16)
- **Given** Neha declares INC-0060 as restricted and invites two engineers, **when** any other Member searches the incident list, **then** INC-0060 does not appear, and it never appears on the status page.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| INC-E-01 | Two people change severity at the same moment. | The first change wins. The second person sees INC-M-08 (INC-R-18). |
| INC-E-02 | An Admin takes over while a handover offer is pending. | The offer is withdrawn and the person it was offered to is told. |
| INC-E-03 | The merge target is resolved while a merge is being confirmed. | The merge is refused, because the target is no longer open. The IC is shown the target's current status. |
| INC-E-04 | Someone is paged into a restricted incident. | IWR asks the IC to confirm the invitation. The paging message contains no incident details (PRV-07). |
| INC-E-05 | A SEV2 is downgraded to SEV3 just before it is resolved. | A postmortem is still required, because the incident reached SEV2 (INC-R-14, OQ-11). |
| INC-E-06 | Someone declares an incident with no affected services. | This is allowed. The war room asks for them to be added, and no responders are suggested until services are added. |
| INC-E-07 | The IC removes an affected service that was added from an alert. | This is allowed and recorded. Duplicate alerts for that service still join this incident while it is open. |
| INC-E-08 | Someone tries to resolve a Triggered incident directly. | This is not allowed. It must be acknowledged first, or dismissed. |

## 11. Messages

| ID | When | Wording |
|---|---|---|
| INC-M-01 | Possible duplicate at declaration | "Possible duplicate: {INC-ref} '{title}' is open and affects {service}. Join it instead?" Buttons: **Join {INC-ref}** · **Declare anyway** |
| INC-M-02 | Downgrade | "Why are you lowering the severity to {SEV}? This is shown on the timeline." |
| INC-M-03 | Handover pending | "Waiting for {Name} to accept the Incident Commander role. You remain IC until then." |
| INC-M-04 | Merge confirmation | "Merge {INC-ref} into {INC-ref}? Its alerts, services, open tasks and people move across, and {INC-ref} ends as Merged. This can't be undone." |
| INC-M-05 | Cancel after updates were sent | "Stakeholders have received {n} update(s) about this incident. Send a final update saying it was a false alarm, or skip it with a reason." |
| INC-M-06 | Reopen window passed | "This incident was resolved more than 72 hours ago and can't be reopened. Declare a linked incident instead." |
| INC-M-07 | Mark restricted | "Only invited people and Admins will see this incident, and it will leave the status page. Updates already sent can't be recalled." |
| INC-M-08 | Concurrent change | "{Name} changed this a moment ago. Here's the latest. Check it before trying again." |
| INC-M-09 | Close with open tasks | "{n} tasks are still open. Mark each one done, cancel it, or turn it into a follow-up action before closing." |
| INC-M-10 | Close blocked by required postmortem | "{SEV} incidents close when their postmortem is published. Postmortem due {dd MMM yyyy}." |

Messages from other modules that appear during this module's actions: ALR-M-01 (acknowledgement race) and ALR-M-02 (dismiss confirmation) from [04-alert-intake](../04-alert-intake/spec.md); TSK-M-03 (resolving with open tasks) from [10-tasks](../10-tasks/spec.md); SVC-M-02 (reason for a suggestion) from [03-service-catalog](../03-service-catalog/spec.md); NTF-M-02 (restricted-incident email or chat) from [12-notifications](../12-notifications/spec.md).

## 12. Notifications

From [spec.md §10.1](../../spec.md#101-matrix-event--recipient--channel) and [§10.2](../../spec.md#102-message-catalogue). Delivery follows [12-notifications](../12-notifications/spec.md): one message per person per channel per event (NTF-R-01, IR-R-08), urgent notifications always go to every channel the person has (NTF-R-02), and email and chat about a restricted incident carry only the reference, severity and a link (NTF-R-03, PRV-07).

**Triggered by this module**

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Essential content (§10.2) |
|---|---|---|---|---|---|---|---|
| N-03 | Incident declared at SEV1–SEV2 *(proposed)* | Owners of the affected services | ● | ● | – | – | Severity, reference, title, affected service, IC name, link |
| | | Team chat channels of the affected services (not for restricted incidents) | – | – | Ch | Ch | As above |
| N-04 | Paged to join | The paged person | ● | ● | ● | ● | Severity, reference, title, who paged them and why (e.g. "Owner of Payment Gateway"), link with **Join** and **Decline** |
| N-05 | Assigned an incident role | The person | ● | ● | ● | ● | Role, severity, reference, title, who assigned it, link |
| N-06 | Offered the IC role | The proposed IC | ● | ● | ● | ● | Severity, reference, title, offering IC, link with **Accept** and **Decline** |
| N-07 | Handover accepted or declined, or Admin takeover | The previous or offering IC | ● | ● | – | – | Who is IC now, and when |
| N-08 | Severity or status changed | Participants | ● | – | – | – | Old and new value, who changed it, reason if given |
| N-15 | Incident resolved | Participants | ● | – | – | – | New status, who changed it |
| | Incident reopened | Participants | ● | ● | – | – | New status, who changed it, reason (for a reopen) |
| N-16 | Incident cancelled or merged | Participants. For a merge, also the IC of the surviving incident. | ● | ● (merge only, surviving IC) | – | – | Cancelled with reason, or merged into which incident, with a link |
| N-17 | Invited to a restricted incident | The invitee | ● | ● | – | – | Reference, severity and link only (NTF-R-03) |

**Received or related, owned elsewhere**

| ID | Event | Owner | Relevance here |
|---|---|---|---|
| N-01, N-02 | Incident Triggered; not acknowledged in time | [04-alert-intake](../04-alert-intake/spec.md) | Link to the incident page with **Acknowledge** and **Dismiss** (LC-INC-03, LC-INC-04). Reminders stop on acknowledge, dismiss or merge. |
| N-18 | A role became unfilled because the person was deactivated | [02-users-and-roles](../02-users-and-roles/spec.md) | The IC is told and covers the role (IR-R-05, IR-R-10). |

**Notes.** N-06 is urgent (NTF-R-02). An event can match more than one row, for example resolving matches both N-08 (status changed) and N-15; by NTF-R-01 a participant gets one in-app message for it. Which wording is used is INC-OQ-08.

## 13. Data, privacy and retention

**What this module holds:** incident records (reference, title and description with earlier versions, severity and its history with reasons, status and its history, start, acknowledgement and resolution times, restricted flag), affected services and whether each came from an alert, participation (roles held, pages and their responses, handover offers and their outcomes, invitations), merge and link relationships, and cancel, dismiss and reopen reasons. This is "Incident content" and "Participation" in [spec.md §11.1](../../spec.md#111-what-iwr-holds-and-why).

| ID | Rule | How it applies here |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | The declaration form asks only for title, severity, description, services and the restricted flag. |
| PRV-02 | Contact details are used only for IWR's notifications. | Paging uses contact details only to send N-04. |
| PRV-07 | Email and chat messages about a restricted incident contain only its reference, severity and a link (NTF-R-03). | Applies to N-04, N-05, N-06, N-07, N-15, N-16 and N-17 for restricted incidents. N-03 is never posted to team chat channels for a restricted incident. |
| PRV-09 | An export keeps the visibility of its source. Only people who can see a restricted incident can export anything about it, and every export is recorded. | Restricted incidents never appear in any list, search or suggestion for people who cannot see them. |

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-01 | Incidents, with their timelines, summaries, tasks, updates, AI outputs and postmortems | 3 years after the incident reaches a final status | 1–7 years |
| RET-07 | Audit trail | 7 years | 1–10 years |

**Who may see what** ([spec.md §11.4](../../spec.md#114-who-may-see-what))

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Incidents that are not restricted, with their timelines, summaries, tasks and postmortems | ✓ | ✓ | ✓ | – |
| Restricted incidents | Only if invited | ✓ | That incident only | – |
| Other users' contact details | Name, and chat identity for direct contact | ✓ | Same as Member | – |

**Recorded in the audit trail** ([spec.md §9.14](../../spec.md#914-audit-trail-aud), AUD-01, AUD-R-01): declared, created from alert, acknowledged, dismissed, every status and severity change (with reason), title and description edits, services added or removed, restricted on or off, people invited or removed, merged, cancelled, reopened, linked, closed; roles assigned and removed, IC handover offered, accepted, declined or withdrawn, Admin takeover, pages and their responses; and *(proposed)* opening a restricted incident. Each record states who, what, which item and when (IST, to the second), with before and after values for changes.

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-01 | Speed | An engineer can declare an incident in under 30 seconds. | Must | The declaration form asks for three things and lands the declarer in the war room. |
| QE-02 | Speed | Timeline, task, status and role changes appear for everyone viewing within about 3 seconds, with up to 50 people viewing one incident. | Must | Status, severity and role changes made here reach every viewer within about 3 seconds. |
| QE-08 | Speed | Incident list searches and filters respond in about 2 seconds *(proposed)*. | Should | Applies to the incident list and "My incidents". |
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | A half-filled declaration form survives a short interruption. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | Declaration form, severity chooser, role and status controls, incident list. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Declaring and every management action work by keyboard; acknowledge has a shortcut. |
| QE-16 | Accessibility | Severity and status are never shown by colour alone. They always carry a text label. | Must | Incident list, declaration form and every place severity or status is shown. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | Merge (INC-M-04) and cancel confirmations; the linked-incident form is pre-filled (INC-R-13). |
| QE-20 | Learnability | A Member who has never used IWR can declare an incident and add a note without training *(proposed)*. | Should | The declaration half of this expectation. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Start, resolution and handover times, the incident list and the reopen window. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | The incident list with 50 open incidents still meets QE-08. |

## 15. Success metrics

| ID | Metric | Target | How this module feeds it |
|---|---|---|---|
| KPI-01 | Open incidents (past Triggered) with exactly one IC | 100% | IR-R-01, IR-R-03 and the handover rules guarantee it. |
| KPI-02 | Median time to acknowledge, alert-created incidents | SEV1–SEV2: 5 min or less; SEV3–SEV4: 15 min or less | The acknowledgement move (LC-INC-03) stops the clock (LC-R-04). |
| KPI-03 | Median time from incident start to the first owner of an affected service joining, SEV1–SEV2 | 10 min or less | Paging (INC-09) and joining (INC-10) record when owners join. |
| KPI-08 | Tasks with an owner; incidents closed with unresolved tasks | 100%; 0 | Closing is blocked while tasks are open (LC-INC-11). |
| KPI-09 | SEV1–SEV2 incidents with a published postmortem; published on time | 100%; 80% or more | Closing by hand is blocked while a required postmortem is unpublished (INC-R-14). |
| KPI-13 | SEV1–SEV3 incidents run in IWR, three months after launch | 90% or more | Every incident starts here. |
| KPI-14 | Restricted-incident content shown on the status page or sent to audiences nobody chose | 0, always | Restricted marking removes the incident from the status page at once (INC-R-15). |
| KPI-15 | Median time to resolve, SEV1–SEV2 | Falling quarter on quarter against the baseline | Duration is measured from start to the latest resolution (LC-R-03). |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [01-auth](../01-auth/spec.md) | Needs: a signed-in Member or Admin. | AUTH-01 |
| [02-users-and-roles](../02-users-and-roles/spec.md) | Needs: active users to assign and page; the block on deactivating an IC; removal of a deactivated person from lead roles. Gives: who is IC of which open or Resolved incident. | USR-R-04, USR-R-05, IR-R-10, N-18 |
| [03-service-catalog](../03-service-catalog/spec.md) | Needs: services to mark as affected, and suggested responders when services are added. Gives: the affected services of each incident; retired services cannot be newly marked as affected. | SVC-04, SVC-R-03, SVC-R-05, SVC-R-06 |
| [04-alert-intake](../04-alert-intake/spec.md) | Needs: Triggered incidents, duplicate alerts and flood merges. Gives: the acknowledge, dismiss and merge moves; where future duplicate alerts go after a merge. | LC-INC-01, LC-INC-03, LC-INC-04, LC-INC-05, ALR-R-03, ALR-R-07, ALR-R-09 |
| [06-war-room](../06-war-room/spec.md) | Gives: the header contents (reference, title, severity, status, role holders, restricted marker) and the system events for every move, role change, page, join, service change and merge. Needs: the place where people join (WR-M-02). | WR-01, WR-04, WR-R-08 |
| [07-ai-situation-summary](../07-ai-situation-summary/spec.md) | Gives: status and severity changes, which refresh the summary. | SUM-R-02 |
| [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | Gives: severity changes (cadence recalculation), resolve (final update request), reopen (cadence restart), merge (audiences carried over), restricted flag (no default audiences). Needs: whether any update has been sent and the final "false alarm" update for cancelling. | UPD-R-05, UPD-R-06, UPD-R-08, INC-R-09, UPD-E-06, UPD-E-07 |
| [09-status-page](../09-status-page/spec.md) | Gives: status, restricted flag, resolve and reopen. | STP-R-02, STP-R-03, STP-R-05, STP-E-03 |
| [10-tasks](../10-tasks/spec.md) | Needs: the open-task list at resolve and the done/cancel/convert step before closing. Gives: open tasks moving on merge; participants who can own tasks. | TSK-R-03, TSK-R-06, TSK-R-07, TSK-E-04, LC-TSK-07 |
| [11-postmortem](../11-postmortem/spec.md) | Needs: automatic close on publish; whether a postmortem is required. Gives: highest severity reached, resolution time, reopen (marks a postmortem out of date). | PM-R-05, LC-PM-05, LC-PM-06 |
| [12-notifications](../12-notifications/spec.md) | Needs: delivery of N-03 to N-08, N-15 to N-17. | NTF-R-01, NTF-R-02, NTF-R-03 |
| [13-reports](../13-reports/spec.md) | Gives: TTA, duration, reopen counts, cancelled and dismissed incidents, merges. | LC-R-03, LC-R-04, RPT-R-03 |
| [14-audit-trail](../14-audit-trail/spec.md) | Needs: recording of every incident and role event. | AUD-01, AUD-R-01 |
| [15-system-settings](../15-system-settings/spec.md) | Needs: severity definitions shown in the chooser. | SET-01, SET-R-01 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-01 | A declared incident starts in Investigating with the declarer as IC. |
| AS-02 | "Open" means Triggered, Investigating, Identified or Monitoring. Resolved is neither open nor final. |
| AS-03 | At most one Tech/Ops Lead, one Comms Lead and one Scribe at a time. |
| AS-04 | While a lead role is unfilled, the IC can do what it does. |
| AS-05 | The block on deactivating an IC also covers Resolved incidents. |
| AS-06 | For a reopened incident, duration runs to the latest resolution. |
| AS-09 | Publishing an optional postmortem for a Resolved incident also closes it. |
| OQ-01 | Exact wording of the SEV1–SEV4 definitions (draft in §9.15). |
| OQ-08 | Who can dismiss a Triggered incident (default: any Member who can see it, recorded as IC for the record). |
| OQ-09 | Who can reopen (default: the IC or an Admin). |
| OQ-10 | How restricted and non-restricted incidents merge (default: restricted into non-restricted refused; the reverse allowed with a warning). |
| OQ-11 | Postmortem required on final or highest severity (default: highest reached). |
| OQ-27 | Should a Resolved incident with no required postmortem close by itself (default: no; remind the IC 7 days after resolution). |
| RK-01 | IWR affected by the same outage it manages. |
| RK-08 | Only one Admin, unavailable: nobody can take over IC. |
| RK-11 | Restricted information leaks through notifications. |

**New open questions (to be raised in root §14.2)**

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| INC-OQ-01 | LC-INC-11 says an incident closes automatically when its postmortem is published, but also that open tasks must first be finished, cancelled or converted (TSK-R-07). What happens if a required postmortem is published while tasks are still open? | Publishing shows INC-M-09 with the open tasks, and publishing cannot finish until each is done, cancelled or turned into a follow-up action. | SRE manager |
| INC-OQ-02 | OQ-27 proposes reminding the IC 7 days after resolution if an incident that needs no postmortem is still not closed, but no notification in §10.1 covers it. Which recipients and channels? | A new notification row: the IC, in-app and email, once, 7 days after resolution. | SRE manager |
| INC-OQ-03 | An Admin who is not the IC can cancel (LC-INC-08), but §5.3 lets an Admin approve updates "as IC only". Can that Admin skip the final "false alarm" update, or approve it? | The Admin may skip it with a reason. Sending the final update needs the Comms Lead or IC (or the Admin after taking over as IC). | Communications |
| INC-OQ-04 | When a restriction is lifted, does the incident come back on the status page, and with which updates? | It appears only from its next sent update that includes the status page. Updates sent while it was restricted are not shown there. | Communications |
| INC-OQ-05 | When the IC removes a person from an incident (or removes an invited person from a restricted incident), what happens to any lead role they hold and to tasks they own (TSK-R-03 requires owners to be participants)? Can the IC remove the IC? | They lose every role in that incident. Their open tasks are marked for reassignment and the IC is asked to reassign them, as for "Owner deactivated". The IC role can only change by handover or Admin takeover. | SRE manager |
| INC-OQ-06 | After an Admin takeover, what role does the previous IC keep? INC-US-04 says so for a handover only. | Responder, keeping any other roles, as for a handover (IR-R-09). | SRE manager |
| INC-OQ-07 | Can the IC role be offered to someone who is not yet a participant, or to someone not invited to a restricted incident? | Yes, to any active Member or Admin. Accepting makes them a participant. For a restricted incident, the offer also invites them, as for role assignment (INC-R-04). | SRE manager |
| INC-OQ-08 | One event can match two notifications for the same people (resolve: N-08 and N-15; cancel or merge: N-08 and N-16). With one in-app message per event (NTF-R-01), which content is used? | The more specific notification (N-15 or N-16) is sent in place of N-08. | SRE manager |
| INC-OQ-09 | N-03 is sent when an incident is declared at SEV1–SEV2. Is it also sent when a declared incident is later upgraded to SEV1–SEV2, or when a service is added to a SEV1–SEV2 incident? | Yes, once per service owner who has not already been told and is not already a participant. | SRE manager |
| INC-OQ-10 | An incident closed by hand soon after resolution is final and cannot be reopened, and LC-INC-12 offers a linked incident only from Resolved more than 72 hours ago. What if the problem returns after an early close? | **Declare linked incident** is also offered from any Closed incident. | SRE manager |
| INC-OQ-11 | LC-INC-07 says "The IC is asked for a final update"; UPD-R-08 says the Comms Lead (or IC) is asked, and only for SEV1–SEV3. Which applies? | Follow UPD-R-08: the Comms Lead, or the IC if there is none, for SEV1–SEV3 only. | Communications |
| INC-OQ-12 | LC-R-05 lets the IC or an Admin change severity at any time while not final, but ALR-R-09 says a Triggered incident's severity is the highest of its alerts. Can an Admin change the severity of a Triggered incident? | No. While Triggered, severity follows its alerts. Once acknowledged, the IC or an Admin changes it. | SRE manager |
