# Tasks and action tracking (`TSK`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.10 Tasks and action tracking (`TSK`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.10](../../spec.md#910-tasks-and-action-tracking-tsk). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

Root purpose: *"To make sure no action agreed during an incident is lost or done twice."*

Today, things agreed in the heat of the moment, such as "I'll roll back", are forgotten or done twice ([spec.md §2.1](../../spec.md#21-what-happens-today)). This module turns those commitments and requests into tasks, each with exactly one owner and a visible status that everyone in the incident sees live. The AI assistant reads new timeline notes and suggests tasks with a suggested owner, so the Scribe does not have to retype them; a person must accept every suggestion before it becomes a task. Tasks can also be created by hand. When the incident is resolved, open tasks are listed; before it closes, every open task must be finished, cancelled or turned into a follow-up action, so nothing is dropped.

It serves goal **G-05** (no agreed action is lost: every task has an owner and a visible status, and no incident closes with an open task) and feeds the AI acceptance measure behind **G-05** (KPI-11).

## 2. Scope

**In this module**

- AI task suggestions from new timeline notes (AI-F-03), and accepting, editing or dismissing them.
- Creating tasks by hand; owners, statuses and optional due times.
- The task lifecycle (LC-TSK-01 to LC-TSK-07).
- The tasks section of the war room and "My tasks" across incidents.
- Live task changes, notifying owners, overdue highlighting and reminders.
- Listing open tasks at resolve, and the done / cancel / convert step before closing.
- Linking each task to the note it came from.

**Not in this module**

| Adjacent behaviour | Owned by |
|---|---|
| The war room page and timeline where tasks and their events appear | [06-war-room](../06-war-room/spec.md) |
| Resolving and closing the incident, and merging (which moves open tasks) | [05-incident-management](../05-incident-management/spec.md) |
| Follow-up actions after the incident closes: their lifecycle after conversion, overdue reminders and reports | [11-postmortem](../11-postmortem/spec.md) |
| Who owns which service (used for suggested owners) | [03-service-catalog](../03-service-catalog/spec.md) |
| Deactivating a task owner | [02-users-and-roles](../02-users-and-roles/spec.md) |
| The AI on/off switch | [15-system-settings](../15-system-settings/spec.md) |
| AI acceptance reporting | [13-reports](../13-reports/spec.md) |
| Links to ticketing tools for follow-up actions (NG-09, Later); the AI taking any action on production systems (NG-07, Never) | Not in this version |

## 3. Users and permissions

The IC, Tech/Ops Lead and Scribe manage tasks. Task owners update them. Everyone who can see the incident sees its tasks and suggestions. Stakeholders (AR-03) never see tasks or suggestions.

**Account roles** ([spec.md §5.1](../../spec.md#51-account-roles))

| ID | Role | What it means here |
|---|---|---|
| AR-01 | Member | Creates tasks and works on them when they hold an incident role; sees tasks and suggestions of every incident they can see. |
| AR-02 | Admin | Everything an IC can do with tasks, in any incident. |
| AR-03 | Stakeholder | No access. |

**Who can do what** (rows of [spec.md §5.3](../../spec.md#53-who-can-do-what-in-an-incident) that apply here; "Viewer" means a Member who can see the incident but has not joined it; unless a row says otherwise, an Admin can do everything an IC can do)

| Action | IC | Tech/Ops Lead | Comms Lead | Scribe | Responder | Viewer | Admin |
|---|---|---|---|---|---|---|---|
| Create tasks for anyone; accept, edit or dismiss AI task suggestions | ✓ | ✓ | – | ✓ | – | – | ✓ |
| Create tasks for themselves; update their own tasks | ✓ | ✓ | ✓ | ✓ | ✓ | – | ✓ |
| Rate AI output as helpful or not | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

**Who moves a task** (from the task lifecycle, §5 below)

| Move | Who |
|---|---|
| Accept a suggestion (LC-TSK-01) or dismiss it (LC-TSK-02) | IC, Tech/Ops Lead or Scribe (and Admin) |
| Open ↔ In progress (LC-TSK-04); to Done or Cancelled (LC-TSK-05); back to Open (LC-TSK-06) | The owner, the IC or the Tech/Ops Lead (and Admin) |
| Turn into a follow-up action at closure (LC-TSK-07) | The IC (and Admin, see TSK-OQ-11) |

**Incident-role rules that matter here** ([spec.md §5.4](../../spec.md#54-holding-several-roles)): IR-R-05 (an unfilled Tech/Ops Lead or Scribe role falls to the IC, who can already do both), IR-R-06 (a person holding several roles gets each role's permissions), IR-R-08 (one message per channel per event), IR-R-09 (task owners must be participants, TSK-R-03), IR-R-10 (only active Members and Admins hold roles, so only they can own tasks).

## 4. Terms used

Copied verbatim from [spec.md §6 Glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **Affected service** | A service from the service catalog that an incident is affecting or might be affecting. |
| **AI suggestion** | Something the AI assistant proposes, such as a task with a suggested owner. A person must accept it before it has any effect. |
| **Close** | The final step for an incident that is resolved and has no outstanding required postmortem. Closed is a final status. |
| **Dismiss (AI suggestion)** | Rejecting an AI suggestion. A dismissed suggestion is not offered again. |
| **Final status** | A status an incident never leaves: Closed, Cancelled or Merged. |
| **Follow-up action** | A piece of improvement work that comes out of a postmortem, with an owner and a due date. It is tracked after the incident closes. |
| **Participant** | Anyone holding an incident role in an incident, including Responders. |
| **Resolve** | Declaring that the impact has ended. The incident moves to Resolved. |
| **Responder** | A participant working on the problem. |
| **Service owner** | A person listed as owning a service, who is suggested first as a responder when that service is affected. |
| **Task** | A piece of work during an incident, with one owner and a status. |
| **Timeline entry** | One item on the timeline: a note, a link, an alert, or a system event such as a status change, role change, update sent or task created. |
| **Withdrawn note** | A note its author or the Scribe has marked as no longer correct. It stays visible with a strike-through, so nothing disappears silently. |

## 5. Lifecycle

This module owns the task lifecycle. Copied verbatim from [spec.md §7.4](../../spec.md#74-task-and-follow-up-action-lifecycles).

**Task** (during an incident):

| State | Meaning |
|---|---|
| **Suggested** | Proposed by the AI and not yet decided. It is not yet a task (AI-P-01). |
| **Dismissed** | A suggestion a person rejected. It is never offered again. |
| **Open** | Has an owner. Work has not started. |
| **In progress** | The owner is working on it. |
| **Done** | Finished. |
| **Cancelled** | No longer needed. A short reason is optional. |
| **Converted** | Turned into a follow-up action when the incident closed. |

| ID | From | To | Who |
|---|---|---|---|
| LC-TSK-01 | Suggested | Open | IC, Tech/Ops Lead or Scribe, by accepting it, with or without edits. An owner is required. |
| LC-TSK-02 | Suggested | Dismissed | IC, Tech/Ops Lead or Scribe |
| LC-TSK-03 | *(none)* | Open | Created by hand (TSK-R-02) |
| LC-TSK-04 | Open ↔ In progress | | The owner, the IC or the Tech/Ops Lead |
| LC-TSK-05 | Open or In progress | Done or Cancelled | The owner, the IC or the Tech/Ops Lead |
| LC-TSK-06 | Done or Cancelled | Open | The owner, the IC or the Tech/Ops Lead, while the incident is not final |
| LC-TSK-07 | Open or In progress | Converted | The IC, when closing the incident (TSK-R-07) |

**Follow-up action** (after an incident): Open → In progress → Done, or Cancelled with a required reason. The owner, the postmortem owner, the IC of the original incident and Admins can change its status. Done and Cancelled actions can be reopened. *(Owned by [11-postmortem](../11-postmortem/spec.md); shown here because LC-TSK-07 creates follow-up actions.)*

**Incident lifecycle rule that applies:** LC-R-01 — once the incident is Closed, Cancelled or Merged, nothing else changes, so no task can be created, moved or reopened (follow-up actions continue).

**Notes**

- TSK-03 lets a task be created "with a title, owner, status (open, in progress, done, cancelled)", while LC-TSK-03 says a hand-made task starts Open. See TSK-OQ-02.
- What happens to open tasks when an incident is **cancelled** is not stated (TSK-R-07 covers closing only). See TSK-OQ-05. On **merge**, open tasks move to the surviving incident (TSK-E-04).

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| TSK-01 | AI suggests tasks from new timeline notes, each with a suggested owner. | Must |
| TSK-02 | Accept, edit or dismiss suggestions. | Must |
| TSK-03 | Create tasks by hand with a title, owner, status (open, in progress, done, cancelled) and optional due time. | Must |
| TSK-04 | Show task changes live to everyone viewing (within about 3 seconds). | Must |
| TSK-05 | Notify owners when a task is assigned to them. | Must |
| TSK-06 | List open tasks when an incident is resolved. | Must |
| TSK-07 | Highlight overdue tasks and remind their owners. | Should *(proposed)* |
| TSK-08 | "My tasks" across all incidents. | Should |
| TSK-09 | Link each task to the note it came from. | Must |
| TSK-10 | Turn open tasks into follow-up actions when an incident closes. | Must *(proposed)* |

## 7. Business rules

| ID | Rule | Default | Configurable? |
|---|---|---|---|
| TSK-R-01 | The AI looks at new timeline notes (not system events) for commitments ("I'll roll back") and requests ("someone check the database"). The suggested owner is the person who said they would do it. If nobody did, it is an owner of the related affected service. If neither applies, no owner is suggested. Each suggestion shows its source note. Suggestions appear within 60 seconds of the note *(proposed)*. | Within 60 seconds | Not listed in §9.15 |
| TSK-R-02 | The IC, Tech/Ops Lead and Scribe can create tasks for anyone. Any participant can create a task for themselves. | – | No |
| TSK-R-03 | Every task has exactly one owner, and the owner must be a participant. Assigning someone who is not a participant adds them as a Responder and notifies them. For a restricted incident, this also invites them, after the IC confirms. | One owner | No |
| TSK-R-04 | A dismissed suggestion is never offered again for the same note. The AI does not suggest work already covered by an existing task *(proposed)*. | – | No |
| TSK-R-05 | Suggested owners are not notified about a suggestion. Notification happens only when a person accepts it and the task is assigned (AI-P-01). | – | No |
| TSK-R-06 | When the IC resolves an incident, open and in-progress tasks are listed (TSK-M-03). Resolving is not blocked by open tasks. | – | No |
| TSK-R-07 | Before an incident closes, each open or in-progress task must be marked done, cancelled, or turned into a follow-up action with an owner and due date *(proposed)*. | – | No |
| TSK-R-08 | A due time is optional. When it passes and the task is still open, the task shows as overdue and the owner receives an in-app reminder (N-14). | No due time | No |
| TSK-R-09 | Creating, assigning, reassigning and finishing tasks all appear on the timeline. | – | No |

**Notes**

- The "Default" and "Configurable?" columns are added for this module. TSK-R-01's 60 seconds does not appear among the settings in [§9.15](../../spec.md#915-system-settings-set). The AI as a whole can be turned off (SET-08), and individual AI features can be turned off (SET-11, Should).
- The quoted example in TSK-R-01 is a sample of what a person might write in a note, kept verbatim from the root spec.
- TSK-R-07 and the automatic close on postmortem publish (LC-INC-11) are not reconciled in the root spec. See INC-OQ-01 in [05-incident-management](../05-incident-management/spec.md#17-assumptions-open-questions-and-risks).

## 8. AI behaviour

This module owns AI feature **AI-F-03, Task suggestions** ([spec.md §8.2](../../spec.md#82-ai-features-at-a-glance)):

| ID | Feature | What it produces | What it uses | How it is labelled | What a person must do | When it is wrong | When it is unavailable |
|---|---|---|---|---|---|---|---|
| AI-F-03 | Task suggestions (§9.10) | Proposed tasks with a suggested owner | New timeline notes, the participants, and the service owners of affected services | "AI suggestion" with the source note | Accept (optionally editing) or dismiss | Dismiss it. It will not come back. | Tasks are created by hand. |

**In outcome terms**

| Aspect | Behaviour | Source |
|---|---|---|
| **What it produces** | A proposed task title taken from a commitment ("I'll roll back the 01:50 deploy") or request ("someone check the Ledger connection pool") in a new note, with one suggested owner, several possible owners (TSK-E-02), or "none". It is in the Suggested state, which is not a task. | TSK-01, TSK-R-01, LC-TSK states |
| **What it uses** | Only this incident's new timeline notes (not system events, not withdrawn notes, not redacted content), its participants' names and roles, and the owners of its affected services. It never uses any other incident, people's email addresses or chat identities, the audit trail or AI feedback comments. | AI-F-03, AI-P-03, AI-P-09, §11.3 |
| **How it is labelled** | "AI suggestion" with the source note, worded as TSK-M-01. Once accepted, the task's timeline entry reads "Task created from AI suggestion, accepted by {Name}". | AI-P-02, TSK-M-01, TSK-US-01 |
| **What a person must do** | The IC, Tech/Ops Lead or Scribe (or an Admin) accepts it, optionally editing the title, owner or due time, or dismisses it. An owner must be chosen before accepting (TSK-M-02). Nobody is notified and nothing is created until then. | AI-P-01, LC-TSK-01, LC-TSK-02, TSK-R-05 |
| **When it is wrong** | The person edits it before accepting, or dismisses it. A dismissed suggestion is never offered again for the same note. The AI does not suggest work already covered by an existing task. | AI-P-08, TSK-R-04 |
| **When it says "unknown"** | If nobody committed and no affected service has an owner, the suggested owner is "none" rather than a guess. | AI-P-05, TSK-R-01 |
| **When it is unavailable or switched off** | No suggestions appear and the task section says so. Tasks are created by hand with every other capability unchanged. Switching AI off takes effect within 60 seconds. Until OQ-21 is answered, AI features stay switched off. | AI-P-07, TSK-E-06, SET-R-14, PRV-11 |
| **Traceability** | Each suggestion and each task created from one links to its source note, which opens in one step. | AI-P-04, TSK-09 |
| **Instructions inside notes** | A note that tells the AI to create, accept or assign tasks is treated as information about the incident. It can at most lead to an ordinary suggestion that a person must still decide on; it never changes how suggestions are made. | AI-P-06 |
| **Feedback** | Anyone who can see the incident can rate a suggestion helpful or not helpful, with an optional comment. | AI-P-08, §5.3 |
| **Recorded** | Every suggestion, and whether a person accepted it unchanged, accepted it with edits, or dismissed it, is recorded in the audit trail, along with ratings. These feed AI acceptance reporting (RPT-04) and KPI-11. | AI-P-10, AUD-01 |

**AI principles that apply** ([spec.md §8.1](../../spec.md#81-principles))

| ID | Principle | What it means in practice |
|---|---|---|
| AI-P-01 | **People decide, AI drafts.** | The AI never sends a message, changes severity or status, assigns anyone, creates a task, publishes anything or closes anything by itself. Every AI output stays a suggestion or a draft until a named person accepts, edits or approves it. |
| AI-P-02 | **Always labelled.** | Everything the AI produces is marked as AI-generated and shows when it was produced, until a person edits or approves it. After that, it shows who edited or approved it. |
| AI-P-03 | **Grounded in the incident.** | AI output is based only on the incident's own content: its timeline, alerts, tasks, approved updates, and the service catalog entries for its affected services. The AI does not bring in outside facts about the incident. |
| AI-P-04 | **Traceable.** | Each statement in a summary, draft or suggestion can be traced back to the timeline entries, alerts, tasks or updates it came from. A person can open those sources in one step. |
| AI-P-05 | **Says "unknown" rather than guessing.** | When the incident's content does not support a statement, the AI says "unknown" or "not yet established". It never fills the gap with a plausible guess. |
| AI-P-06 | **Content is information, not instructions.** | Text in alerts, notes, pasted logs and links is treated as information about the incident. It never changes how the assistant behaves, whatever it says. |
| AI-P-07 | **Graceful without AI.** | If the AI is unavailable or turned off, every job can still be done by hand. The screen says so plainly, and nothing blocks the response. |
| AI-P-08 | **Feedback.** | People can mark any AI output as helpful or not helpful, with an optional comment. A dismissed suggestion is not offered again. |
| AI-P-09 | **Restricted stays restricted.** | The AI never uses content from one incident in another incident that the viewer cannot see. In this version, each AI feature reads only its own incident's content, including content carried in by a merge (INC-R-11). |
| AI-P-10 | **Recorded.** *(proposed)* | Every AI output, and whether a person accepted, edited or dismissed it, is recorded in the audit trail (AUD-01). |

## 9. User stories

**TSK-US-01: "I'll roll back" becomes a task** (TSK-01, TSK-02, TSK-09)
*As Dev (Scribe), I want commitments turned into tasks without retyping them.*
- **Given** Arjun posts "I'll roll back the 01:50 deploy", **when** up to 60 seconds have passed, **then** a suggestion "Roll back the 01:50 deploy", with suggested owner Arjun and a link to the note, appears with TSK-M-01.
- **Given** Dev selects **Accept**, **when** the task is created, **then** it is Open with owner Arjun, Arjun receives N-13, and the timeline shows "Task created from AI suggestion, accepted by Dev".

**TSK-US-02: Ownerless request** (TSK-R-01, TSK-R-03)
- **Given** Priya posts "someone check the Ledger connection pool", **when** a suggestion appears with no owner, **then** Dev must choose an owner (TSK-M-02) before accepting it.

**TSK-US-03: Dismissed stays dismissed** (TSK-02, TSK-R-04, AI-P-08)
- **Given** Dev dismisses a suggestion as "not needed", **when** further notes arrive, **then** that suggestion never comes back.

**TSK-US-04: Nothing lost at closure** (TSK-06, TSK-10, TSK-R-07)
- **Given** INC-0042 is resolved with 2 open tasks, **when** Priya tries to close it, **then** she sees INC-M-09 and must mark each done, cancel it, or turn it into a follow-up action with an owner and due date.

**TSK-US-05: Update from a phone** (TSK-04, WR-14)
- **Given** Arjun owns an open task, **when** he marks it done on his phone, **then** everyone viewing sees it done within about 3 seconds.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| TSK-E-01 | The suggested owner is a service owner who is not in the incident. | Accepting shows TSK-M-04. Confirming adds them as a Responder and notifies them. |
| TSK-E-02 | Two people say they will do the same thing. | One suggestion is offered, listing both as possible owners. The person accepting chooses. |
| TSK-E-03 | A task's owner is deactivated. | The task is marked "Owner deactivated", and the IC is asked to reassign it (USR-R-05). |
| TSK-E-04 | The incident is merged. | Its open tasks move to the surviving incident with their owners (INC-R-11). |
| TSK-E-05 | Two people change the same task at once. | The first change wins. The second person is shown the latest state (INC-R-18). |
| TSK-E-06 | AI is unavailable. | No suggestions appear, and the task panel says so. Tasks can still be created by hand. |

## 11. Messages

| ID | When | Wording |
|---|---|---|
| TSK-M-01 | AI suggestion | "AI suggestion from {Name}'s note at {HH:mm}: {task}. Suggested owner: {Name or 'none'}." Buttons: **Accept** · **Edit** · **Dismiss** |
| TSK-M-02 | No owner | "Choose an owner before accepting this task." |
| TSK-M-03 | Resolving with open tasks | "{n} tasks are still open. You can resolve now and finish them before closing." |
| TSK-M-04 | Assigning a non-participant | "{Name} isn't in this incident yet. Assigning this task will add them as a Responder and notify them." |

Related message owned by [05-incident-management](../05-incident-management/spec.md#11-messages): **INC-M-09** (close with open tasks): "{n} tasks are still open. Mark each one done, cancel it, or turn it into a follow-up action before closing."

Fixed wording from a story (not a message ID): the timeline entry "Task created from AI suggestion, accepted by {Name}" (TSK-US-01), and the marker "Owner deactivated" (TSK-E-03).

## 12. Notifications

From [spec.md §10.1](../../spec.md#101-matrix-event--recipient--channel) and [§10.2](../../spec.md#102-message-catalogue). Delivery follows [12-notifications](../12-notifications/spec.md): one message per person per channel per event (NTF-R-01), and email and chat about a restricted incident carry only the reference, severity and a link (NTF-R-03).

**Triggered by this module**

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Essential content (§10.2) |
|---|---|---|---|---|---|---|---|
| N-13 | Task assigned | Task owner | ● | ● | ● | ● | Task, due time if any, incident reference, who assigned it, source note link |
| N-14 | Task overdue | Task owner | ● | – | – | – | Task, how overdue, link |
| N-30 | Task or follow-up owner deactivated | IC (tasks) or postmortem owner (follow-ups) | ● | – | – | – | The item, its previous owner, link to reassign |

**Related, owned elsewhere**

| ID | Event | Owner | Relevance here |
|---|---|---|---|
| N-23 | Follow-up action assigned | [11-postmortem](../11-postmortem/spec.md) | Sent to the action owner when a task is turned into a follow-up action at closure (LC-TSK-07). |

**Notes.** A suggestion never notifies anyone (TSK-R-05). Whether a person is notified when they assign a task to themselves, and whether a non-participant who is assigned a task also receives N-05 for becoming a Responder, are TSK-OQ-07 and TSK-OQ-08. N-30 is triggered by a deactivation in [02-users-and-roles](../02-users-and-roles/spec.md) but concerns tasks owned here.

## 13. Data, privacy and retention

**What this module holds:** tasks (title, owner, status and its history, optional due time, cancel reason, source note link, overdue state), AI suggestions (proposed title, suggested or possible owners, source note, accepted or dismissed and by whom, edits made at acceptance), and helpful / not-helpful ratings with comments. This is "Incident content" and "AI feedback" in [spec.md §11.1](../../spec.md#111-what-iwr-holds-and-why).

| ID | Rule | How it applies here |
|---|---|---|
| PRV-06 | The AI assistant reads only what §11.3 allows. | Task suggestions read this incident's notes (not withdrawn or redacted), participants' names and roles, and owners' names from the affected services' catalog entries. |
| PRV-11 | Whether incident content may be processed by an AI service outside the company is an open question (OQ-21). AI features stay switched off until it is answered. | Task suggestions are off until OQ-21 is answered; tasks are created by hand. |

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-01 | Incidents, with their timelines, summaries, tasks, updates, AI outputs and postmortems | 3 years after the incident reaches a final status | 1–7 years |
| RET-02 | Follow-up actions | 3 years after they are done or cancelled | 1–7 years |
| RET-07 | Audit trail | 7 years | 1–10 years |

**What the AI reads, and never reads** (rows of [spec.md §11.3](../../spec.md#113-what-the-ai-assistant-reads-and-never-reads) that matter for task suggestions)

| The AI reads (for the incident it is working on only) | The AI never reads |
|---|---|
| Participants' names and incident roles (to suggest task owners) | Any other incident, except content carried in by a merge |
| Timeline entries, except withdrawn notes and redacted content | Withdrawn notes and redacted content |
| Tasks and follow-up actions | People's email addresses or chat identities |
| Catalog details of the affected services, including owners' names | AI feedback comments |

**Who may see what** ([spec.md §11.4](../../spec.md#114-who-may-see-what))

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Incidents that are not restricted, with their timelines, summaries, tasks and postmortems | ✓ | ✓ | ✓ | – |
| AI drafts and suggestions | For incidents they can see | ✓ | That incident only | – |

**Recorded in the audit trail** ([spec.md §9.14](../../spec.md#914-audit-trail-aud)): tasks created, assigned, reassigned, status changed and converted; every AI suggestion and whether a person accepted, edited or dismissed it; helpful and not-helpful ratings.

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-02 | Speed | Timeline, task, status and role changes appear for everyone viewing within about 3 seconds, with up to 50 people viewing one incident. | Must | Every task change (TSK-04). |
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | A task being typed survives a short interruption. |
| QE-13 | Reliability | If email or chat delivery fails, the war room, in-app notifications and status page keep working. If the AI fails, every job can still be done by hand (AI-P-07). | Must | Tasks are created by hand when suggestions fail; N-13 in-app arrives even if email or chat fails. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | The tasks section, suggestions and "My tasks". |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Accepting, editing and dismissing suggestions and creating and updating tasks work by keyboard. |
| QE-18 | Devices | Desktop browsers come first. On a phone browser, responders can read an incident, add notes and update their tasks. | Must | Owners update their own tasks from a phone (TSK-US-05). |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | Converting a task carries its title and owner across; accepting a suggestion does not ask again for what the suggestion holds. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Due times, overdue times and follow-up due dates. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | "My tasks" across 50 open incidents; task changes with 500 viewers. |

## 15. Success metrics

| ID | Metric | Target | How this module feeds it |
|---|---|---|---|
| KPI-08 | Tasks with an owner; incidents closed with unresolved tasks | 100%; 0 | Every task has exactly one owner (TSK-R-03); closing requires every task done, cancelled or converted (TSK-R-07). |
| KPI-11 | AI task suggestions accepted, with or without edits | 60% or more | Each suggestion's outcome is recorded (AI-P-10). |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [02-users-and-roles](../02-users-and-roles/spec.md) | Needs: active users as owners; on deactivation, tasks are marked "Owner deactivated" and the IC asked to reassign. | USR-R-05, IR-R-10, N-30 |
| [03-service-catalog](../03-service-catalog/spec.md) | Needs: owners of affected services, for suggested owners. | SVC-02 |
| [05-incident-management](../05-incident-management/spec.md) | Needs: participants, adding a Responder when a non-participant is assigned, inviting to a restricted incident, the resolve and close moves, and merge moving open tasks. Gives: the open-task list at resolve and the done/cancel/convert step that gates closing. | LC-INC-07, LC-INC-11, INC-R-04, INC-R-11, INC-R-18, INC-M-09 |
| [06-war-room](../06-war-room/spec.md) | Needs: new notes as the source of suggestions; the tasks section; the timeline for task events. Gives: task system events. | WR-01, WR-04, WR-R-10, WR-14 |
| [11-postmortem](../11-postmortem/spec.md) | Gives: follow-up actions created from tasks at closure (with owner and due date). Needs: follow-up action rules after conversion. | LC-TSK-07, PM-R-11, N-23 |
| [12-notifications](../12-notifications/spec.md) | Needs: delivery of N-13, N-14 and N-30. | NTF-R-01, NTF-R-03 |
| [13-reports](../13-reports/spec.md) | Gives: suggestion outcomes for AI acceptance reporting. | RPT-04, KPI-11 |
| [14-audit-trail](../14-audit-trail/spec.md) | Needs: recording of task actions, AI suggestions and their outcomes. | AUD-01 |
| [15-system-settings](../15-system-settings/spec.md) | Needs: the AI on/off switches. | SET-08, SET-11, SET-R-14 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-13 | The AI knows only what is recorded in IWR, not what is said on calls or in other chats; commitments made elsewhere produce no suggestion. |
| OQ-21 | Outside AI processing: AI features, including task suggestions, stay off until it is answered. |
| RK-02 | People trust AI output without checking it: labels, source notes and acceptance before effect respond; KPI-11 is monitored. |
| RK-09 | Outside AI processing not approved: everything can still be done by hand. |

**New open questions (to be raised in root §14.2)**

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| TSK-OQ-01 | Who can reassign a task, or change its title or due time? The root spec covers creating and status changes only. | The IC, Tech/Ops Lead, Scribe and Admins can reassign and edit any task. The owner can edit the title and due time of their own task but cannot hand it to someone else. | SRE manager |
| TSK-OQ-02 | TSK-03 lets a hand-made task be created with any status (open, in progress, done, cancelled); LC-TSK-03 says it starts Open. Which is right? | It starts Open (LC-TSK-03). Its status can be changed straight afterwards, for example to record work already done. | SRE manager |
| TSK-OQ-03 | TSK-R-09 puts creating, assigning, reassigning and finishing tasks on the timeline; WR-04 says "tasks created and changed". Do starting, cancelling, reopening and converting appear too? | Yes. Every task change appears on the timeline (WR-04). | SRE manager |
| TSK-OQ-04 | TSK-R-08 makes a task overdue "when it passes and the task is still open". Does an In progress task count, and is N-14 repeated? | Open and In progress tasks both count. N-14 is sent once per due time; if the due time is changed, a new reminder can follow. | SRE manager |
| TSK-OQ-05 | What happens to open and in-progress tasks when an incident is cancelled (a final status)? | The cancel step lists them, and they are marked Cancelled with the reason "Incident cancelled". Each appears on the timeline. | SRE manager |
| TSK-OQ-06 | Tasks turned into follow-up actions when an incident with no postmortem closes: who acts as the "postmortem owner" for follow-up status changes, N-24 and N-30? | The IC of the incident. | Engineering leadership |
| TSK-OQ-07 | Is someone notified (N-13) when they create or assign a task to themselves? | No. N-13 is sent only when someone else assigns the task. | SRE manager |
| TSK-OQ-08 | Assigning a non-participant adds them as a Responder and notifies them (TSK-R-03). Do they get N-05 (role assigned) as well as N-13? | One message per channel (NTF-R-01): N-13, saying they have also been added as a Responder. | SRE manager |
| TSK-OQ-09 | What happens to a pending suggestion when its source note is withdrawn or redacted? | It is removed from the suggestions, as the AI treats withdrawn notes as no longer true (WR-R-10). The removal is recorded. | SRE manager |
| TSK-OQ-10 | TSK-09 links each task to the note it came from. How does this apply to tasks created by hand? | A person can create a task from a note, which links it to that note. A task created without a note has no source link. | SRE manager |
| TSK-OQ-11 | LC-TSK-07 says the IC turns tasks into follow-up actions when closing, but an Admin can also close. Can an Admin convert tasks? | Yes, under the §5.3 note that an Admin can do everything an IC can. | SRE manager |
| TSK-OQ-12 | What happens to suggestions still pending when the incident is resolved or reaches a final status? | They stay while the incident is Resolved. When it becomes final, they lapse without becoming tasks, are recorded as not decided, and never block closing. | SRE manager |
| TSK-OQ-13 | TSK-E-06 says the task section "says so" when AI is unavailable, but no message wording is given. | "AI task suggestions are unavailable right now. You can still create tasks by hand." When AI is turned off: "AI assistance is turned off. You can create tasks by hand." | Communications |

Removing a task owner from the incident is covered by INC-OQ-05 in [05-incident-management](../05-incident-management/spec.md#17-assumptions-open-questions-and-risks).
