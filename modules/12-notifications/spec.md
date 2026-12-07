# Notifications (`NTF`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.12 Notifications (`NTF`), and root §10 Notifications in full |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.12](../../spec.md#912-notifications-ntf) and [spec.md §10](../../spec.md#10-notifications). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

To reach the right person, through the right channel, exactly once per event. Who gets what is set out in [root §10](../../spec.md#10-notifications), which this module owns in full.

Today the right people join late, and nobody can quickly tell who should be pulled in; alerts land in several tools and inboxes; stakeholder updates go out late or not at all (root §2.1). At the same time, too many messages make people ignore pages (RK-05, RK-07). This module makes sure every event in IWR reaches exactly the people who need it, on the channels that suit its urgency: inside IWR, by email, and in Google Chat and Microsoft Teams. Urgent events reach people on every channel they have; routine events stay inside IWR. Nobody gets the same message twice because they hold several roles, and nothing about a restricted incident leaks through a notification.

It serves:

- **G-01** (one accountable IC within minutes): new alert-created incidents and acknowledgement escalations reach owners, escalation contacts and Admins at once (N-01, N-02).
- **G-02** (the right people pulled in quickly): paging (N-04) and service-owner awareness (N-03).
- **G-04** (approved updates on a predictable cadence): reminders before and after an update is due (N-09, N-10), delivery of approved updates (N-11) and delivery failures (N-12).
- **G-05** (no agreed action lost): task assignment and overdue reminders (N-13, N-14, N-30).
- **G-06** (postmortems and follow-ups): N-19 to N-24.

## 2. Scope

**In this module**

- In-app notifications that arrive in real time, and the notification centre with its unread count.
- Email notifications, and Google Chat and Microsoft Teams direct messages and posts to spaces or channels.
- The rule of one message per person per channel per event, whatever roles the person holds.
- Urgent notifications that nobody can turn off, and personal choices about non-urgent ones.
- Limiting email and chat messages about restricted incidents to the reference, severity and a link.
- Retrying failed email and chat notifications to people.
- The full event × recipient × channel matrix (N-01 to N-30) and the message catalogue (root §10).

**Not in this module**

| Not here | Where it lives |
|---|---|
| Paging by phone call, SMS or mobile push | Not in this version: NG-02 (Later) |
| Two-way chat: running commands or adding notes from Google Chat or Teams | Not in this version: NG-04 (Later). Chat messages link back to IWR; all actions happen in IWR. |
| Slack | Not in this version: NG-05 (Later) |
| On-call schedules: IWR does not know who is on call | Not in this version: NG-01 (Later) |
| Creating video calls or chat rooms automatically | Not in this version: NG-06 (Later) |
| The content, approval, cadence, delivery status and retries of stakeholder updates (N-11 content, N-12 trigger) | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) (UPD-R-04, UPD-R-06, UPD-R-07, UPD-R-11) |
| Showing approved updates on the status page | [09-status-page](../09-status-page/spec.md) |
| Each person's email address and chat identities | [02-users-and-roles](../02-users-and-roles/spec.md) (USR-06, USR-07, USR-R-08) |
| Service owners, escalation contacts and team chat channels | [03-service-catalog](../03-service-catalog/spec.md) (SVC-02) |
| Stakeholder audiences, their addresses and channels, and reminder timings | [15-system-settings](../15-system-settings/spec.md) (SET-03, SET-06, SET-R-04, SET-R-07) |
| Deciding when each event happens (for example when an acknowledgement timeout passes) | The module that owns the event; see the "Triggered by" column in §12.3 |

## 3. Users and permissions

**Users.** Everyone. Stakeholders receive only approved updates (§9.8).

The root permission table (§5.3) has no notification row of its own: notifications follow from the actions and roles in other modules. The rules that decide who may receive what are:

| ID | Rule (gist) | Effect in this module |
|---|---|---|
| AR-01 | A Member sees incidents that are not restricted, restricted ones they were invited to, and their own notifications. | A person sees only their own notifications in the notification centre. |
| AR-02 | An Admin sees everything. | Admins receive the Admin-addressed notifications (N-01 for unknown services, N-02, N-21 when overdue, N-25, N-26, N-29). |
| AR-03 | A Stakeholder has no account and sees only approved updates. | Stakeholders receive only N-11, by email or through an audience's chat channel, and the status page. Never any other notification. |
| IR-R-08 | Someone who holds several roles gets one notification per channel for any single event, not one per role. | NTF-R-01. |
| IR-R-09 | Everyone who holds an incident role (including Responder) is a participant. | "Participants" in the matrix means everyone holding any incident role in that incident. A Viewer is not a participant. |
| IR-R-10 | Only active Members and Admins can hold incident roles. | NTF-R-05: deactivated users receive nothing. |
| USR-R-08 | No Google Chat or Teams identity means no direct chat messages on that channel; in-app and email still arrive. | NTF-R-04, NTF-E-01. |

Being on a stakeholder audience list gives nobody extra access to IWR (root §5.1). A Member on an audience list receives N-11 as a stakeholder would, through that audience's addresses and channels.

**Who may see contact details** (root [§11.4](../../spec.md#114-who-may-see-what)):

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Other users' contact details | Name, and chat identity for direct contact | ✓ | Same as Member | – |

## 4. Terms used

Copied from the root [glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **Acknowledge** | A person confirming that they have seen an alert-created incident and are taking charge of it. It moves the incident from Triggered to Investigating, and the person becomes IC. |
| **Acknowledgement timeout** | How long a Triggered incident can wait without being acknowledged before escalation contacts and Admins are notified. The default is 5 minutes for SEV1–SEV2 and 15 minutes for SEV3–SEV4. |
| **Approval** | A named person's explicit decision that a status update may be sent. Nothing reaches stakeholders without it. |
| **Audience (stakeholder audience)** | A named group of stakeholders set up by an Admin, such as "Leadership" or "Customer Success". It is reached through email addresses and/or a Google Chat space or Microsoft Teams channel. |
| **Correction** | A new status update that corrects an earlier update that was already sent. |
| **Escalation contact** | A person listed against a service who is told when an alert-created incident for that service is not acknowledged in time, and who may be suggested as a responder. |
| **Handover** | Passing the IC role from one person to another. It takes effect only when the new IC accepts. |
| **Incident** | An unplanned problem with a production service that needs a coordinated response. Each incident has a short reference such as `INC-0042`. |
| **IST** | Indian Standard Time, the only time zone IWR uses. |
| **Page** | To ask a specific person to join an incident, by notifying them in IWR, by email and in chat. |
| **Participant** | Anyone holding an incident role in an incident, including Responders. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Service owner** | A person listed as owning a service, who is suggested first as a responder when that service is affected. |
| **Severity** | How serious an incident is, from SEV1 (most serious) to SEV4 (least serious). |
| **Stakeholder** | Someone outside the response who needs to know about the incident, such as leadership, customer support or account managers. Stakeholders do not need an IWR account. |
| **Stakeholder-facing title** | A plain-language title for an incident, used in status updates and on the status page in place of the internal title. |
| **Status page** | IWR's internal, read-only page showing approved updates for incidents that are not restricted. |
| **Status update** | A message to stakeholders about an incident. Before it is sent, it must be approved by a person. |

## 5. Lifecycle

None owned. Notifications are caused by moves in lifecycles owned by other modules. The main ones are:

| Lifecycle move or rule | Notification | Owning module |
|---|---|---|
| LC-INC-01 (alert creates a Triggered incident) | N-01; N-26 when the service is unknown | [04-alert-intake](../04-alert-intake/spec.md) |
| LC-INC-02 (declare) | N-03 for SEV1–SEV2 | [05-incident-management](../05-incident-management/spec.md) |
| LC-INC-06, LC-R-05 (status or severity change) | N-08 | [05-incident-management](../05-incident-management/spec.md) |
| LC-INC-07 (resolve), LC-INC-10 (reopen) | N-15 | [05-incident-management](../05-incident-management/spec.md) |
| LC-INC-04, LC-INC-08 (cancel), LC-INC-05, LC-INC-09 (merge) | N-16 | [05-incident-management](../05-incident-management/spec.md) |
| LC-UPD-03 (approve and send) | N-11 | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) |
| LC-TSK-01, LC-TSK-03 (task created with an owner) | N-13 | [10-tasks](../10-tasks/spec.md) |
| LC-PM-02 (to In review) | N-20 | [11-postmortem](../11-postmortem/spec.md) |
| LC-PM-04 (published) | N-22 | [11-postmortem](../11-postmortem/spec.md) |

The delivery states of a sent stakeholder update (Sending, Delivered, Failed, root §7.3) belong to [08-stakeholder-updates](../08-stakeholder-updates/spec.md).

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| NTF-01 | In-app notifications that arrive in real time. | Must |
| NTF-02 | A notification centre with an unread count. People can mark notifications read, and each one links to its item. | Must |
| NTF-03 | Email notifications. | Must |
| NTF-04 | Google Chat: direct messages to people, and posts to spaces. | Must |
| NTF-05 | Microsoft Teams: direct messages to people, and posts to channels. | Must |
| NTF-06 | One message per channel per event per person. | Must |
| NTF-07 | Personal choices about non-urgent notifications. | Could *(proposed)* |
| NTF-08 | Every email and chat message links to the item in IWR. | Must |

## 7. Business rules

| ID | Rule |
|---|---|
| NTF-R-01 | A person gets one message per channel for any single event, however many roles they hold. |
| NTF-R-02 | Urgent notifications (N-01, N-02, N-04, N-06, N-10) always go to every channel the person has. Nobody can turn them off. |
| NTF-R-03 | For a restricted incident, email and chat messages contain only the incident reference, severity and a link. They never include the title or any details (PRV-07). |
| NTF-R-04 | Direct chat messages go only to people with a chat identity set (USR-R-08). |
| NTF-R-05 | Deactivated users receive nothing. |
| NTF-R-06 | In-app notifications appear within about 3 seconds of the event. |
| NTF-R-07 | A failed email or chat notification to a person is retried and recorded. The in-app notification is always available. |
| NTF-R-08 | Every email and chat message begins with the severity and reference, for example "[SEV1] INC-0042", followed by a short plain-language line. |

**Notes.**

- "Every channel the person has" (NTF-R-02) means in-app, email, and each of Google Chat and Teams for which the person has an identity. A person with both chat identities gets a direct message on both.
- Posts to a service's team channel or an audience's channel ("Ch" in the matrix) are not messages to a person, so NTF-R-04 does not limit them. They are never made for restricted incidents where the matrix says so (N-01, N-03).
- How often a repeating notification repeats is set by the owning rule: N-02 every 5 minutes by default (ALR-R-05, OQ-06), N-10 every 15 minutes by default (UPD-R-07, OQ-15), N-21 each business day when overdue (PM-R-10), N-24 weekly (PM-R-11).

## 8. AI behaviour

This module has no AI feature. These principles still constrain it:

| ID | How it applies here |
|---|---|
| AI-P-01 | The AI never sends a message by itself. No notification is ever sent because of an AI suggestion alone: a suggested task owner is not notified until a person accepts the suggestion and the task is assigned (TSK-R-05). Stakeholders receive an update (N-11) only after a named person approves it (UPD-R-04). |
| AI-P-02 | N-09 links to a ready draft, which carries its "AI draft" label inside IWR. N-11, as received by stakeholders, never carries AI labels (root §10.2). |
| AI-P-09 | Notifications never carry content of a restricted incident outside the people allowed to see it (NTF-R-03). |

## 9. User stories

**NTF-US-01: One message, many roles** (NTF-06, IR-R-08)
- **Given** Priya is both IC and Comms Lead on INC-0070 (SEV2), **when** the next update falls due, **then** she receives exactly one reminder per channel, not two.

**NTF-US-02: Catch up later** (NTF-02)
- **Given** Karan has 4 unread notifications, **when** he opens the notification centre, **then** he sees them newest first with an unread count of 4. Selecting one opens its item and marks it read.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| NTF-E-01 | A person has no chat identity. | They get in-app and email only. |
| NTF-E-02 | A notification relates to a restricted incident. | Email and chat contain only the reference, severity and link (NTF-R-03). |
| NTF-E-03 | Email delivery fails. | It is retried and recorded. The in-app notification is unaffected. |

## 11. Messages

| ID | When | Wording |
|---|---|---|
| NTF-M-01 | Empty notification centre | "You're all caught up." |
| NTF-M-02 | Restricted-incident email or chat | "[{SEV}] {INC-ref}: you have a new notification for a restricted incident. Open IWR to view it." |

## 12. Notifications

This module owns root §10 in full. Both tables below are copied verbatim.

### 12.1 Matrix: event × recipient × channel

**Key:** ● sent to the person directly · **Ch** posted to a chat space or channel (the service's team channel, or an audience's channel) · **SP** shown on the status page · – not used.

"Chat" means Google Chat and Microsoft Teams. A person gets a direct chat message on whichever of the two they have an identity for (USR-R-08). Every rule in §9.12 applies, in particular one message per channel per event (NTF-R-01) and no details for restricted incidents (NTF-R-03).

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Status page |
|---|---|---|---|---|---|---|---|
| N-01 | Incident Triggered from an alert | Owners of the matched service (Admins, if the service is unknown) | ● | ● | ● | ● | – |
| | | Team chat channel of the matched service (not for restricted incidents) | – | – | Ch | Ch | – |
| N-02 | Not acknowledged within the timeout (repeats) | Escalation contacts of the service and all Admins | ● | ● | ● | ● | – |
| N-03 | Incident declared at SEV1–SEV2 *(proposed)* | Owners of the affected services | ● | ● | – | – | – |
| | | Team chat channels of the affected services (not for restricted incidents) | – | – | Ch | Ch | – |
| N-04 | Paged to join | The paged person | ● | ● | ● | ● | – |
| N-05 | Assigned an incident role | The person | ● | ● | ● | ● | – |
| N-06 | Offered the IC role | The proposed IC | ● | ● | ● | ● | – |
| N-07 | Handover accepted or declined, or Admin takeover | The previous or offering IC | ● | ● | – | – | – |
| N-08 | Severity or status changed | Participants | ● | – | – | – | – |
| N-09 | Update due soon (with a ready draft) | Comms Lead, or IC if there is none | ● | ● | ● | ● | – |
| N-10 | Update overdue (repeats) | Comms Lead and IC | ● | ● | ● | ● | – |
| N-11 | Update approved and sent | Chosen audiences | – | ● | Ch | Ch | SP |
| | | Participants | ● | – | – | – | – |
| N-12 | Update delivery failed after retries | Comms Lead and IC | ● | ● | – | – | – |
| N-13 | Task assigned | Task owner | ● | ● | ● | ● | – |
| N-14 | Task overdue | Task owner | ● | – | – | – | – |
| N-15 | Incident resolved | Participants | ● | – | – | – | – |
| | Incident reopened | Participants | ● | ● | – | – | – |
| N-16 | Incident cancelled or merged | Participants. For a merge, also the IC of the surviving incident. | ● | ● (merge only, surviving IC) | – | – | – |
| N-17 | Invited to a restricted incident | The invitee | ● | ● | – | – | – |
| N-18 | A role became unfilled because the person was deactivated | IC | ● | ● | – | – | – |
| N-19 | Made postmortem owner, or draft ready | Postmortem owner | ● | ● | – | – | – |
| N-20 | Postmortem review requested | Reviewers | ● | ● | ● | ● | – |
| N-21 | Postmortem due in 1 business day, or overdue (repeats each business day) | Owner and IC. Admins too when overdue. | ● | ● | – | – | – |
| N-22 | Postmortem published | Participants and owners of the affected services | ● | ● | – | – | – |
| N-23 | Follow-up action assigned | Action owner | ● | ● | – | – | – |
| N-24 | Follow-up action overdue (then weekly) | Action owner and postmortem owner | ● | ● | – | – | – |
| N-25 | Service has no active owner | Admins | ● | ● | – | – | – |
| N-26 | Alert could not be matched to a service | Admins | ● | ● | – | – | – |
| N-27 | Invitation, sign-in link, password reset | The user | – | ● | – | – | – |
| N-28 | Password sign-in locked *(proposed)* | The user | – | ● | – | – | – |
| N-29 | Audit trail integrity problem *(proposed)* | Admins | ● | ● | – | – | – |
| N-30 | Task or follow-up owner deactivated | IC (tasks) or postmortem owner (follow-ups) | ● | – | – | – | – |

### 12.2 Message catalogue

| ID | Purpose | Recipients | Essential content |
|---|---|---|---|
| N-01 | Get someone to take charge of a new alert-created incident | Service owners, team channel (Admins for an unknown service) | Severity, reference, title from the alert, matched service, time of alert, link with **Acknowledge** and **Dismiss** |
| N-02 | Escalate an unowned incident | Escalation contacts, Admins | As N-01, plus how long it has been waiting and that it is escalated |
| N-03 | Make service owners aware of a serious declared incident | Service owners, team channels | Severity, reference, title, affected service, IC name, link |
| N-04 | Ask a specific person to join | Paged person | Severity, reference, title, who paged them and why (e.g. "Owner of Payment Gateway"), link with **Join** and **Decline** |
| N-05 | Tell someone they have a role | Assignee | Role, severity, reference, title, who assigned it, link |
| N-06 | Offer command | Proposed IC | Severity, reference, title, offering IC, link with **Accept** and **Decline** |
| N-07 | Confirm what happened to command | Previous or offering IC | Who is IC now, and when |
| N-08 | Keep participants oriented | Participants | Old and new value, who changed it, reason if given |
| N-09 | Prevent a late update | Comms Lead or IC | Due time, link straight to the ready draft |
| N-10 | Recover a missed update | Comms Lead and IC | Minutes overdue, link to the draft |
| N-11 | Inform stakeholders | Audiences, status page | Stakeholder-facing title, the four template parts (impact, current status, what we are doing, next update time), time sent. "Correction" marker when it is a correction. Never any names, notes or AI labels. |
| N-12 | Fix a failed delivery | Comms Lead and IC | Which audience and channel failed, link to resend |
| N-13 | Give someone a task | Task owner | Task, due time if any, incident reference, who assigned it, source note link |
| N-14 | Chase an overdue task | Task owner | Task, how overdue, link |
| N-15 | Mark the end or return of impact | Participants | New status, who changed it, reason (for a reopen) |
| N-16 | Explain the end of an incident | Participants, surviving IC | Cancelled with reason, or merged into which incident, with a link |
| N-17 | Grant access to a restricted incident | Invitee | Reference, severity and link only (NTF-R-03) |
| N-18 | Fill a gap in the team | IC | Which role is now unfilled, and that the IC now covers it |
| N-19 | Start the postmortem | Postmortem owner | Reference, due date, link |
| N-20 | Get review | Reviewers | Reference, owner, link, requested-by date |
| N-21 | Keep postmortems on time | Owner, IC (Admins when overdue) | Reference, due date, days overdue |
| N-22 | Share learning | Participants, service owners | Title, one-line summary, link |
| N-23 | Assign improvement work | Action owner | Action, due date, postmortem link |
| N-24 | Chase improvement work | Action owner, postmortem owner | Action, due date, days overdue |
| N-25 | Fix the catalog | Admins | Service name, link |
| N-26 | Fix alert matching | Admins | Source, alert summary, incident link |
| N-27 | Account access | User | The link, what it does, when it expires, and "If you didn't request this, ignore this email" |
| N-28 | Warn of possible misuse | User | Lock time, and how to sign in with a link |
| N-29 | Protect the record | Admins | Where the problem was detected, link to the audit trail |
| N-30 | Keep work owned | IC or postmortem owner | The item, its previous owner, link to reassign |

### 12.3 Which module triggers each notification

This table is added for owners of the other modules. It does not change who receives what.

| ID | Urgent (NTF-R-02)? | Triggered by | Related rules |
|---|---|---|---|
| N-01 | Yes | [04-alert-intake](../04-alert-intake/spec.md) | LC-INC-01, ALR-R-06, ALR-R-07, OQ-07 |
| N-02 | Yes | [04-alert-intake](../04-alert-intake/spec.md) | ALR-R-04, ALR-R-05, ALR-R-06, OQ-06 |
| N-03 | No | [05-incident-management](../05-incident-management/spec.md) | INC-01 |
| N-04 | Yes | [05-incident-management](../05-incident-management/spec.md) | INC-09, INC-R-06, INC-E-04 |
| N-05 | No | [05-incident-management](../05-incident-management/spec.md) | INC-R-04 |
| N-06 | Yes | [05-incident-management](../05-incident-management/spec.md) | INC-07, IR-R-03 |
| N-07 | No | [05-incident-management](../05-incident-management/spec.md) | IR-R-03, INC-R-05, INC-E-02 |
| N-08 | No | [05-incident-management](../05-incident-management/spec.md) | INC-R-03, LC-INC-06 |
| N-09 | No | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | UPD-R-07, UPD-M-03 |
| N-10 | Yes | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | UPD-R-07, UPD-M-04 |
| N-11 | No | [08-stakeholder-updates](../08-stakeholder-updates/spec.md), [09-status-page](../09-status-page/spec.md) | UPD-R-04, UPD-R-05, UPD-R-10, STP-R-01 |
| N-12 | No | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | UPD-R-11, UPD-M-05 |
| N-13 | No | [10-tasks](../10-tasks/spec.md) | TSK-05, TSK-R-03, TSK-R-05 |
| N-14 | No | [10-tasks](../10-tasks/spec.md) | TSK-07, TSK-R-08 |
| N-15 | No | [05-incident-management](../05-incident-management/spec.md) | LC-INC-07, LC-INC-10, INC-R-12 |
| N-16 | No | [05-incident-management](../05-incident-management/spec.md) | INC-R-08, INC-R-10, INC-R-11 |
| N-17 | No | [05-incident-management](../05-incident-management/spec.md) | INC-15, INC-R-04, INC-R-06 |
| N-18 | No | [02-users-and-roles](../02-users-and-roles/spec.md) | USR-R-05, USR-E-01, IR-R-05 |
| N-19 | No | [11-postmortem](../11-postmortem/spec.md) | PM-11, PM-R-06 |
| N-20 | No | [11-postmortem](../11-postmortem/spec.md) | PM-R-09 |
| N-21 | No | [11-postmortem](../11-postmortem/spec.md) | PM-R-10, PM-M-07 |
| N-22 | No | [11-postmortem](../11-postmortem/spec.md) | LC-PM-04 |
| N-23 | No | [11-postmortem](../11-postmortem/spec.md) | PM-R-11 |
| N-24 | No | [11-postmortem](../11-postmortem/spec.md) | PM-R-11 |
| N-25 | No | [03-service-catalog](../03-service-catalog/spec.md) | SVC-06, SVC-R-04 |
| N-26 | No | [04-alert-intake](../04-alert-intake/spec.md) | ALR-R-06 |
| N-27 | No | [01-auth](../01-auth/spec.md), [02-users-and-roles](../02-users-and-roles/spec.md) | AUTH-R-03, AUTH-R-04, AUTH-R-05, USR-02, USR-05 |
| N-28 | No | [01-auth](../01-auth/spec.md) | AUTH-R-01, AUTH-R-02 |
| N-29 | No | [14-audit-trail](../14-audit-trail/spec.md) | AUD-05, AUD-M-02 |
| N-30 | No | [02-users-and-roles](../02-users-and-roles/spec.md) (via [10-tasks](../10-tasks/spec.md) and [11-postmortem](../11-postmortem/spec.md)) | USR-R-05, TSK-E-03 |

## 13. Data, privacy and retention

**What this module holds:** in-app notifications and whether each has been read; for each email and chat notification to a person, whether it was delivered, failed or retried. It uses, but does not own, each person's email address and chat identities (USR-06) and each audience's addresses and channels (SET-06).

| ID | Rule | How it applies here |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | Contact details and notifications are held only to reach people. |
| PRV-02 | Contact details are used only for IWR's notifications. | Email addresses and chat identities are used for nothing else. |
| PRV-07 | Email and chat messages about a restricted incident contain only its reference, severity and a link (NTF-R-03). | NTF-R-03, NTF-E-02, NTF-M-02, N-17. |
| PRV-08 | Stakeholders receive only approved updates. AI drafts never include people's names or sensitive detail (UPD-R-02), and the person approving makes the final check. | Stakeholders receive N-11 only. |

The AI assistant never reads people's email addresses or chat identities (root §11.3).

**Retention** (root §11.5, proposed defaults, OQ-22):

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-04 | In-app notifications | 90 days | 30–365 days |
| RET-06 | A deactivated user's chat identities | Removed 90 days after deactivation. Name and email are kept for attribution while referenced. | 30–365 days |
| RET-07 | Audit trail | 7 years | 1–10 years |

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-02 | Speed | Timeline, task, status and role changes appear for everyone viewing within about 3 seconds, with up to 50 people viewing one incident. | Must | In-app notifications for those changes appear within about 3 seconds (NTF-R-06). |
| QE-13 | Reliability | If email or chat delivery fails, the war room, in-app notifications and status page keep working. If the AI fails, every job can still be done by hand (AI-P-07). | Must | A failure on email or chat never stops in-app notifications or the other channel (NTF-R-07). |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | Applies to the notification centre and unread count. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | The notification centre can be opened, read and acted on with the keyboard. |
| QE-16 | Accessibility | Severity and status are never shown by colour alone. They always carry a text label. | Must | Every notification shows severity as text, for example "[SEV1]". |
| QE-18 | Devices | Desktop browsers come first. On a phone browser, responders can read an incident, add notes and update their tasks. | Must | Links in emails and chat messages open the right item on a phone browser. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | Notifications put the action first (for example **Acknowledge**, **Join**, **Accept**) and use plain words. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Times in notifications follow this format and are labelled IST. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | An event with many recipients still reaches each of them once, within the time above. |

## 15. Success metrics

| ID | Metric | Target | Goal | How this module contributes |
|---|---|---|---|---|
| KPI-02 | Median time to acknowledge, alert-created incidents | SEV1–SEV2: 5 min or less; SEV3–SEV4: 15 min or less | G-01 | N-01 and N-02 reach owners, escalation contacts and Admins at once. |
| KPI-03 | Median time from incident start to the first owner of an affected service joining, SEV1–SEV2 | 10 min or less | G-02 | N-03 and N-04 reach service owners quickly. |
| KPI-06 | Due SEV1–SEV2 updates sent on time | 90% or more | G-04 | N-09 and N-10 remind the Comms Lead and IC. |
| KPI-07 | Updates that reached stakeholders without a recorded approval | 0, always | G-04 | N-11 is delivered only after approval. |
| KPI-09 | SEV1–SEV2 incidents with a published postmortem; published on time | 100%; 80% or more | G-06 | N-19 and N-21. |
| KPI-10 | Follow-up actions done by their due date; overdue by more than 30 days | 80% or more; 10% or less | G-06 | N-23 and N-24. |
| KPI-14 | Restricted-incident content shown on the status page or sent to audiences nobody chose | 0, always | G-04 | NTF-R-03; no team-channel posts for restricted incidents. |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [01-auth](../01-auth/spec.md) | Gives: account emails. Needs: the events (invitation, sign-in link, reset, lock). | N-27, N-28 |
| [02-users-and-roles](../02-users-and-roles/spec.md) | Needs: email addresses, chat identities, account status (deactivated receive nothing); deactivation events. | USR-06, USR-R-05, USR-R-08, N-18, N-30, NTF-R-04, NTF-R-05 |
| [03-service-catalog](../03-service-catalog/spec.md) | Needs: owners, escalation contacts and team chat channels of services; the no-active-owner event. | SVC-02, SVC-R-04, N-01, N-02, N-03, N-25 |
| [04-alert-intake](../04-alert-intake/spec.md) | Needs: new alert-created incident, timeout and unmatched-alert events. | N-01, N-02, N-26 |
| [05-incident-management](../05-incident-management/spec.md) | Needs: declaration, paging, roles, handover, status, severity, resolve, reopen, cancel, merge and invitation events, and the participant list. | N-03 to N-08, N-15, N-16, N-17 |
| [06-war-room](../06-war-room/spec.md) | Gives: in-app notifications appear alongside the live war room. | NTF-01, NTF-R-06 |
| [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | Needs: due, overdue, approved-and-sent and delivery-failed events, audiences and their channels. | N-09 to N-12, UPD-R-04, UPD-R-11 |
| [09-status-page](../09-status-page/spec.md) | N-11 is also shown on the status page ("SP"). | N-11, STP-R-01 |
| [10-tasks](../10-tasks/spec.md) | Needs: task assigned and task overdue events. | N-13, N-14, N-30 |
| [11-postmortem](../11-postmortem/spec.md) | Needs: owner, review, due, overdue, published and follow-up events. | N-19 to N-24, N-30 |
| [14-audit-trail](../14-audit-trail/spec.md) | Needs: the integrity-problem event. Gives: records of failed deliveries (see NTF-OQ-05). | N-29, NTF-R-07 |
| [15-system-settings](../15-system-settings/spec.md) | Needs: reminder intervals, audiences, retention of in-app notifications. | SET-R-04, SET-R-07, SET-06, RET-04 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-10 | All staff have a company email address; some teams use Google Chat and some Microsoft Teams. |
| AS-12 | All stakeholders are company staff. |
| OQ-06 | Unacknowledged reminders (N-02) repeat every 5 minutes by default. |
| OQ-07 | N-01 goes to the owners and team chat channel of the matched service, or Admins if the service is unknown (suggested default). |
| OQ-15 | Update reminder 5 minutes before due, overdue repeat every 15 minutes (N-09, N-10). |
| OQ-16 | Failed update deliveries retried for 30 minutes before N-12. |
| OQ-22 | Retention periods, including in-app notifications (RET-04). |
| RK-01 | IWR could be hit by the same outage; email and chat are separate routes for paging. |
| RK-04 | Teams may keep working in chat; every chat message links back to IWR. |
| RK-07 | Notification fatigue; one message per event, urgent-only chat for most events, and personal choices (NTF-07). |
| RK-11 | Restricted information could leak through notifications; NTF-R-03 and KPI-14. |

**New open questions** (to be raised in root §14.2)

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| NTF-OQ-01 | NTF-R-03 says email and chat messages about a restricted incident contain only the reference, severity and a link. Stakeholders cannot open IWR, yet UPD-R-05 lets the Comms Lead send updates for a restricted incident to explicitly chosen audiences (N-11). Does NTF-R-03 apply to N-11? | No. NTF-R-03 covers notifications to staff. An approved update to explicitly chosen audiences carries its approved content, because a named person approved it for exactly those audiences (UPD-R-04, UPD-R-05). | Security, Communications |
| NTF-OQ-02 | Does NTF-R-08 (every email and chat message begins with "[SEV1] INC-0042") apply to stakeholder updates (N-11)? Severity is not shown to stakeholders on the status page (OQ-26). | No. N-11 begins with the stakeholder-facing title and follows the update template (UPD-03). | Communications |
| NTF-OQ-03 | Should people who cannot see a restricted incident receive direct notifications about it, for example owners of an affected service who are not invited (N-03, N-22)? | No. Direct notifications about a restricted incident go only to people who can see it. Team-channel posts are already excluded. | Security |
| NTF-OQ-04 | NTF-R-08 cannot apply to messages that have no incident (N-25, N-27, N-28, N-29). How do they begin? | They begin with "IWR:" and a short plain-language line, for example "IWR: your sign-in link". | Communications |
| NTF-OQ-05 | For how long is a failed email or chat notification to a person retried (NTF-R-07), and where is the failure recorded? | Retried for the update delivery retry period (30 minutes by default, SET-R-08). Each failure, retry and final outcome is recorded in the audit trail, where Admins can see it. | SRE manager |
| NTF-OQ-06 | Which notifications can personal choices (NTF-07) switch off, and on which channels? | Only email and chat for non-urgent incident notifications. Urgent notifications (NTF-R-02), account emails (N-27, N-28) and N-29 cannot be switched off. In-app notifications always reach the notification centre. | SRE manager |
| NTF-OQ-07 | When an alert matches no service, Admins receive N-01 (all channels) and N-26 (in-app and email) for the same alert. Is that one event or two for NTF-R-01? | Two events with different purposes. Admins receive both. | SRE manager |
| NTF-OQ-08 | Is each repeat of a repeating notification (N-02, N-10, N-21 when overdue, N-24) a new event for NTF-R-01? | Yes. Each repeat sends one message per person per channel. | SRE manager |
| NTF-OQ-09 | What does a person see when they open a notification, or a link in an email or chat message, for an item they can no longer see (for example after being removed from a restricted incident)? | IWR says they no longer have access, and shows no title or details. Earlier in-app notifications about that incident show only its reference and severity. | Security |
| NTF-OQ-10 | Is the person who caused an event also notified of it (for example the IC who changes severity, for N-08, or the Comms Lead who sent an update, for N-11 to participants)? | No, except where they are told something they did not do themselves (for example N-27 and N-28 are always sent). | SRE manager |
