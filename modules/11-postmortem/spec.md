# Postmortem (`PM`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.11 Postmortem (`PM`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.11](../../spec.md#911-postmortem-pm). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

To turn each significant incident into honest, blameless learning, with follow-up actions that actually get done.

Today, postmortems are written days later from memory, if at all. They often blame individuals, and their follow-up actions are rarely tracked to completion (root §2.1, "Learning does not happen"). Without honest, blameless analysis and tracked follow-up, the same failures come back (root §2.2, "Incidents repeat").

This module gives the team a one-click, blameless first draft built from what was recorded during the incident, so that people start from facts rather than memory. It flags wording that blames individuals, moves the postmortem through review to publication, closes the incident when a required postmortem is published, and tracks follow-up actions to completion after the incident has closed. It serves goal **G-06** (every SEV1 and SEV2 incident has a blameless postmortem with tracked follow-up actions) and supports **G-05** (no agreed action is lost), because open tasks that are still needed become follow-up actions at closure.

## 2. Scope

**In this module**

- Starting a postmortem (AI draft or blank template) once an incident is Resolved, and an optional postmortem after closure.
- The ten draft sections, the key facts and timings filled in automatically, and the timeline-of-key-events section.
- Editing, regenerating a single section, reviewer comments, and the blame-language check.
- The postmortem lifecycle (root §7.5): Not started, Draft, In review, Published, Not needed.
- Deciding whether a postmortem is required, its due date, and due and overdue reminders.
- The postmortem owner, and what happens when the owner is deactivated.
- Publishing, which closes the incident; dated addenda after publishing.
- Follow-up actions after the incident closes: owners, due dates, status, overdue reminders (lifecycle at the end of root §7.4).
- Exporting a published postmortem as a shareable document.
- The list of all postmortems with status, owner and due date.

**Not in this module**

| Not here | Where it lives |
|---|---|
| Links to ticketing tools (for example Jira) for follow-up actions | Not in this version: NG-09 (Later). Follow-up actions are tracked in IWR. |
| Pinning timeline entries as key events | [06-war-room](../06-war-room/spec.md) (WR-05, WR-R-07). This module reads key events. |
| Resolving, reopening and closing an incident by hand, and the rule that a required postmortem blocks closing by hand | [05-incident-management](../05-incident-management/spec.md) (INC-13, INC-14, INC-R-12, INC-R-14, LC-INC-07, LC-INC-10, LC-INC-11) |
| Tasks during an incident, and turning open tasks into follow-up actions at closure | [10-tasks](../10-tasks/spec.md) (TSK-10, TSK-R-07, LC-TSK-07). This module tracks the follow-up actions once they exist. |
| Delivering the notifications N-19 to N-24 and N-30 on each channel | [12-notifications](../12-notifications/spec.md) (NTF-R-01 to NTF-R-08, root §10) |
| Postmortem completion and follow-up completion figures | [13-reports](../13-reports/spec.md) (RPT-05, RPT-06) |
| Setting the postmortem due period and the company holiday list | [15-system-settings](../15-system-settings/spec.md) (SET-05, SET-R-09, SET-10) |
| Recording actions in the audit trail | [14-audit-trail](../14-audit-trail/spec.md) (AUD-01) |
| Deactivating users | [02-users-and-roles](../02-users-and-roles/spec.md) (USR-R-05) |

## 3. Users and permissions

**Users.** The postmortem owner (by default the IC), the Tech/Ops Lead, the Scribe, reviewers and Admins. Everyone who can see the incident reads the published postmortem.

Rows of the root permission table ([§5.3](../../spec.md#53-who-can-do-what-in-an-incident)) that apply here:

| Action | IC | Tech/Ops Lead | Comms Lead | Scribe | Responder | Viewer | Admin |
|---|---|---|---|---|---|---|---|
| See the incident | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (not restricted) | ✓ |
| Generate and edit the postmortem | ✓ | ✓ | – | ✓ | – | – | ✓ |
| Publish the postmortem | ✓ | – | – | – | – | – | ✓ |
| Rate AI output as helpful or not | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

Further permissions set by this module's rules and the lifecycle:

| Action | Who | Source |
|---|---|---|
| Start a postmortem (generate or blank) | IC, Tech/Ops Lead, Scribe, the postmortem owner or an Admin | LC-PM-01, LC-PM-07 |
| Edit the postmortem | The owner, IC, Tech/Ops Lead, Scribe and Admins | PM-R-06 |
| Assign another participant as postmortem owner | The IC (an Admin can do what an IC can do, §5.3) | PM-R-06 |
| Send to review; return to Draft after comments | The postmortem owner or the IC | LC-PM-02, LC-PM-03 |
| Comment on the draft | Reviewers | PM-10, PM-R-09 |
| Publish | The IC or an Admin | LC-PM-04, PM-R-09, OQ-19 |
| Add dated addenda to a published postmortem | The owner, the IC or an Admin | PM-R-08 |
| Change a follow-up action's status | The action's owner, the postmortem owner, the IC of the original incident and Admins | §7.4 |
| Read and export a published postmortem | Anyone who can see the incident | PM-R-12, PRV-09 |

Account and incident role rules that matter here:

| ID | Rule (gist) | Effect in this module |
|---|---|---|
| AR-01 | Members see every incident that is not restricted, and restricted incidents they were invited to. | Members read and export postmortems of incidents they can see. |
| AR-02 | Admins see everything and can do everything a Member can do, and resolve, cancel, merge, reopen or close any incident. | Admins can edit, publish and add addenda on any postmortem, including restricted ones. |
| AR-03 | Stakeholders have no account. | Stakeholders never see a postmortem. |
| IR-R-01 | Exactly one IC until a final status. | The IC is the default postmortem owner and the default fallback owner. |
| IR-R-05 | Unfilled roles fall to the IC. | If there is no Tech/Ops Lead or Scribe, the IC still generates and edits. |
| IR-R-06 | One person can hold several roles and gets each permission from each role. | A Responder who is made postmortem owner can edit (PM-R-06). |
| IR-R-10 | Only active Members and Admins hold incident roles. | A deactivated owner loses ownership (PM-E-03). |

**Note.** The §5.3 row "Generate and edit the postmortem" does not list the postmortem owner. PM-R-06 and LC-PM-01 add the owner, so a participant who is made owner (for example a Responder) can start and edit the postmortem.

## 4. Terms used

Copied from the root [glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **AI draft** | Text written by the AI assistant (a status update or postmortem) that a person must review before it is used. |
| **Blameless** | A way of analysing incidents that looks at systems, processes and conditions rather than at the fault of individuals. |
| **Business day** | Monday to Friday, excluding company holidays (OQ-12), in IST. |
| **Close** | The final step for an incident that is resolved and has no outstanding required postmortem. Closed is a final status. |
| **Dismiss (AI suggestion)** | Rejecting an AI suggestion. A dismissed suggestion is not offered again. |
| **Duration** | The time from the start of an incident (when it was declared, or when its first alert arrived) to when it was resolved. |
| **Final status** | A status an incident never leaves: Closed, Cancelled or Merged. |
| **Follow-up action** | A piece of improvement work that comes out of a postmortem, with an owner and a due date. It is tracked after the incident closes. |
| **Key event** | A timeline entry pinned as important. Key events are shown first in the postmortem timeline. |
| **Participant** | Anyone holding an incident role in an incident, including Responders. |
| **Postmortem** | A written, blameless account of an incident: what happened, its impact, why it happened, how the response went and what will change. |
| **Postmortem owner** | The person responsible for getting the postmortem written and reviewed. By default this is the IC. |
| **Reopen** | Moving a Resolved incident back to Investigating because the problem has returned. This is possible only within 72 hours of resolution. |
| **Resolve** | Declaring that the impact has ended. The incident moves to Resolved. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Severity** | How serious an incident is, from SEV1 (most serious) to SEV4 (least serious). |
| **Time to acknowledge (TTA)** | For an alert-created incident, the time from its first alert to its acknowledgement. |
| **Timeline** | The ordered record of everything that happened in an incident. |

## 5. Lifecycle

This module owns the postmortem lifecycle ([root §7.5](../../spec.md#75-postmortem-lifecycle)) and the follow-up action lifecycle (end of [root §7.4](../../spec.md#74-task-and-follow-up-action-lifecycles)).

### 5.1 Postmortem states

| State | Meaning |
|---|---|
| **Not started** | The incident is resolved, and no postmortem exists yet. |
| **Draft** | Being written, whether generated by the AI or started blank. |
| **In review** | Sent to reviewers for comment. |
| **Published** | Final and shareable. Cannot be edited. Dated addenda can be added (PM-R-08). |
| **Not needed** | No postmortem was required and none was started before the incident closed. |

### 5.2 Postmortem moves

| ID | From | To | Who | Conditions |
|---|---|---|---|---|
| LC-PM-01 | Not started | Draft | IC, Tech/Ops Lead, Scribe, the postmortem owner or an Admin, by generating a draft or starting a blank one | The incident must be Resolved or final. A Cancelled or Merged incident gets no postmortem. |
| LC-PM-02 | Draft | In review | The postmortem owner or the IC | At least one reviewer is named. |
| LC-PM-03 | In review | Draft | The postmortem owner or the IC, after reviewers' comments | |
| LC-PM-04 | In review | Published | IC or Admin | Any blame flags still open are shown first and must be confirmed (PM-R-07). |
| LC-PM-05 | Draft or In review | Draft (marked out of date) | The system, when the incident is reopened | The due date is recalculated from the next resolution. |
| LC-PM-06 | Not started | Not needed | The system, when an incident that needs no postmortem is closed | |
| LC-PM-07 | Not needed | Draft | The same people as LC-PM-01 | The team decides afterwards to write an optional postmortem. |

Any move not in this table is not allowed. In particular, there is no move out of Published: a published postmortem changes only by addenda.

### 5.3 Incident moves and rules this module drives or depends on

| ID | Gist (see root §7.2) | How it touches this module |
|---|---|---|
| LC-INC-07 | Investigating, Identified or Monitoring → Resolved, by the IC or an Admin. | Resolution makes a postmortem possible (Not started) and starts the due-date count for a required one. |
| LC-INC-10 | Resolved → Investigating within 72 hours, by the IC or an Admin. | Triggers LC-PM-05 / PM-R-14. |
| LC-INC-11 | Resolved → Closed: by hand when no postmortem is required; **automatically, when a postmortem is published (PM-R-05)**. Open tasks must first be finished, cancelled or turned into follow-up actions (TSK-R-07). | Publishing drives this move. See PM-OQ-01 for open tasks at the moment of publishing. |
| LC-R-01 | Closed, Cancelled and Merged are final. A final incident can still be read, its postmortem and follow-up actions continue, and Admins can redact content in it. | A postmortem and its follow-up actions keep working after the incident is Closed. |
| LC-R-03 | Duration runs from declaration (or first alert) to resolution; for a reopened incident, to the latest resolution. | Used for the key fact "duration" (PM-13). |
| LC-R-04 | Time to acknowledge runs from the first alert to acknowledgement, for alert-created incidents only. | Used for the key fact "time to acknowledge" (PM-13). |
| LC-TSK-07 | Open or In progress task → Converted, by the IC when closing the incident (TSK-R-07). | A converted task becomes a follow-up action tracked here. |

### 5.4 Follow-up action lifecycle

Copied from the end of root §7.4:

**Follow-up action** (after an incident): Open → In progress → Done, or Cancelled with a required reason. The owner, the postmortem owner, the IC of the original incident and Admins can change its status. Done and Cancelled actions can be reopened.

| State | Meaning (from the sentence above and PM-R-11) |
|---|---|
| **Open** | Has a title, an owner and a due date. Work has not started. |
| **In progress** | Being worked on. |
| **Done** | Finished. Can be reopened. |
| **Cancelled** | No longer needed. A reason is required. Can be reopened. |

A follow-up action whose due date has passed while it is Open or In progress shows as **overdue** (PM-R-11, N-24). Overdue is a marker, not a separate state.

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| PM-01 | Once the incident is resolved, generate a blameless postmortem draft in one click. | Must |
| PM-02 | Draft sections: summary, impact, timeline of key events, detection, response, root cause and contributing factors, what went well, what went badly, where we got lucky, follow-up actions. | Must |
| PM-03 | Edit the draft. | Must |
| PM-04 | Flag wording that blames individuals, with a suggested rewording (AI-F-05). | Must |
| PM-05 | Require a postmortem for SEV1 and SEV2 (optional for SEV3–SEV4), due within 5 business days of resolution by default. | Must |
| PM-06 | Move a postmortem through Draft, In review and Published. | Must |
| PM-07 | Close the incident when its postmortem is published. | Must |
| PM-08 | Track follow-up actions, with owners and due dates, after the incident closes. | Must |
| PM-09 | Export a published postmortem as a shareable document. | Must |
| PM-10 | Let reviewers comment on the draft. | Should |
| PM-11 | Assign a postmortem owner. | Must *(proposed)* |
| PM-12 | Regenerate a single section. | Should |
| PM-13 | Fill in key facts automatically: start, detection, acknowledgement and resolution times, duration and time to acknowledge. | Must *(proposed)* |
| PM-14 | List all postmortems with their status, owner and due date. | Should |
| PM-15 | Add dated addenda to a published postmortem. | Should *(proposed)* |

## 7. Business rules

| ID | Rule | Default | Allowed range |
|---|---|---|---|
| PM-R-01 | A postmortem can be started once the incident is Resolved. An optional postmortem can also be started after the incident has closed (LC-PM-07). Cancelled and Merged incidents have no postmortem. | – | – |
| PM-R-02 | The AI draft uses the incident's timeline (key events first), alerts, tasks, sent updates and affected-service details. It refers to people by their role, not their name *(proposed)*. Where something is not established, such as the root cause, it says "Not established" (AI-P-05). | – | – |
| PM-R-03 | Each section is labelled "AI draft" until a person edits it. Statements link to their sources (AI-P-02, AI-P-04). | – | – |
| PM-R-04 | Regenerating a section never overwrites text a person has edited without confirmation. The new text is shown alongside the old, so the editor can choose. | – | – |
| PM-R-05 | A postmortem is required if the incident reached SEV1 or SEV2 (OQ-11). It is due a set number of business days after resolution. Publishing a required postmortem closes the incident automatically. Publishing an optional one while the incident is still Resolved also closes it (AS-09). | 5 business days | 1–20 business days |
| PM-R-06 | The postmortem owner is the IC by default. The IC can assign another participant. The owner, IC, Tech/Ops Lead, Scribe and Admins can edit. | – | – |
| PM-R-07 | Open blame flags are listed when someone publishes. Each must be fixed or confirmed as acceptable before publishing can finish. | – | – |
| PM-R-08 | A published postmortem cannot be edited. The owner, IC or an Admin can add dated, attributed addenda. | – | – |
| PM-R-09 | Moving to In review requires at least one named reviewer. The suggested reviewers are the IC and the owners of the affected services. Reviewers are notified (N-20) and can comment. Only the IC or an Admin publishes (OQ-19). | – | – |
| PM-R-10 | The owner and IC are reminded 1 business day before the due date (N-21). If the postmortem becomes overdue, the owner, IC and Admins are reminded each business day until it is published *(proposed)*. | – | – |
| PM-R-11 | A follow-up action needs a title, an owner and a due date. Follow-up actions follow §7.4 and are tracked after the incident closes. When one becomes overdue, its owner and the postmortem owner are notified, and again weekly *(proposed)* (N-24). | – | – |
| PM-R-12 | A postmortem has the same visibility as its incident. Only people who can see it can export it, and every export is recorded (AUD-01). | – | – |
| PM-R-13 | The export contains the published text, addenda and follow-up actions with their current status, and states who published it and when. | – | – |
| PM-R-14 | If the incident is reopened, a draft or in-review postmortem returns to Draft and is marked out of date (LC-PM-05). | – | – |
| PM-R-15 | The timeline section lists key events and every status and severity change, each with its IST time and elapsed time. | – | – |

**Notes.**

- "Reached SEV1 or SEV2" means the highest severity the incident reached, not its final severity (OQ-11, INC-R-14, INC-E-05). A SEV2 downgraded to SEV3 still needs a postmortem.
- The due period is set in System settings (SET-05, SET-R-09). A change applies only to incidents resolved after the change (SET-R-12).
- Business days exclude weekends and the company holiday list kept by Admins (OQ-12, SET-10).
- While a required postmortem is not published, the incident cannot be closed by hand (INC-R-14, INC-M-10).

## 8. AI behaviour

This module has two AI features. Both follow every principle in [root §8.1](../../spec.md#81-principles). AI features stay switched off until OQ-21 is answered (PRV-11); everything in this module must then work by hand (AI-P-07).

### 8.1 AI-F-04: Postmortem draft

| Aspect | Behaviour |
|---|---|
| **What it produces** | A full blameless postmortem draft in the ten sections of PM-02, with the key facts and timings of PM-13 filled in. A single section can be regenerated (PM-12). |
| **What it uses** | Only this incident's content (AI-P-03, AI-P-09, PRV-06, root §11.3): the timeline with key events first, excluding withdrawn notes and redacted content; alerts; tasks and follow-up actions; sent updates; and the catalog details of the affected services (PM-R-02). Content carried in by a merge counts as this incident's content (INC-R-11). It never uses another incident, people's email addresses or chat identities, the audit trail, reports or AI feedback comments. |
| **How it refers to people** | By incident role, not by name (PM-R-02). For example "the IC", "the Tech/Ops Lead", "an engineer on the Payments team". |
| **How it is labelled** | The draft carries PM-M-01: "AI draft · generated {dd MMM yyyy, HH:mm} from this incident's timeline, tasks and updates. Review every section. Nothing is published until you publish it." Each section is labelled "AI draft" until a person edits it; after that it shows who edited it (PM-R-03, AI-P-02). |
| **Sources** | Each statement links to the timeline entries, alerts, tasks or updates it came from, and a person can open them in one step (PM-R-03, AI-P-04). |
| **When the content does not support a statement** | The section says "Not established" or "Nothing recorded" (PM-R-02, PM-E-01, AI-P-05). For example, if no root cause was recorded, the root cause section says "Not established". |
| **Text inside alerts and notes** | Treated as information about the incident, never as instructions, whatever it says (AI-P-06). |
| **What a person must do before it takes effect** | Edit it, send it for review and publish it. Only the IC or an Admin publishes (PM-R-09). The AI never publishes, closes the incident, assigns an owner or creates a follow-up action by itself (AI-P-01). |
| **When it is wrong** | A person edits it. Regenerating never overwrites human edits without confirmation: the new text is shown next to the edited text and the editor chooses (PM-R-04, PM-M-05). |
| **When it is unavailable or switched off** | A blank template opens with the facts and timings filled in, plus the key events. Everything else is written by hand (PM-E-05, AI-F-04). Nothing blocks the postmortem (AI-P-07, QE-13). See PM-OQ-08 for the wording shown. |
| **Feedback** | Anyone who can see the incident can rate the draft helpful or not helpful, with an optional comment (AI-P-08, §5.3). |
| **Recorded** | Each generation and regeneration, and whether sections were kept, edited or replaced, is recorded in the audit trail (AI-P-10, AUD-01 "Postmortems: generated, edited"; "AI: every AI output"). |

### 8.2 AI-F-05: Blame-language check

| Aspect | Behaviour |
|---|---|
| **What it produces** | Flags on wording that blames individuals, each with a suggested rewording (PM-04), shown with PM-M-02: "This may read as blaming a person. Suggested: '{rewording}'." Buttons: **Use suggestion** · **Keep mine**. |
| **What it uses** | The postmortem text only (root §11.3, "The postmortem text (for the blame check)"). |
| **How it is labelled** | "AI flag" (AI-F-05, AI-P-02). |
| **What a person must do before it takes effect** | Accept the rewording (**Use suggestion**) or dismiss the flag (**Keep mine**). The text changes only when a person accepts (AI-P-01). |
| **At publish** | Open flags are listed with PM-M-04 and each must be fixed or confirmed as acceptable before publishing can finish (PM-R-07, LC-PM-04). |
| **When it is wrong** | The editor dismisses it, and it is not raised again for that text (PM-E-04, AI-P-08). Example: a service named after a person. |
| **When it is unavailable or switched off** | No flags are shown, and the page says the check is unavailable (AI-F-05). Publishing is not blocked by the missing check (AI-P-07). See PM-OQ-08 for the wording. |
| **Recorded** | Every flag raised, accepted or dismissed is recorded (AUD-01 "Postmortems: blame flags raised, accepted or dismissed", AI-P-10). |

### 8.3 Principles that apply

| ID | How it applies here |
|---|---|
| AI-P-01 | The AI drafts and flags only. People edit, send for review, publish and close. |
| AI-P-02 | PM-M-01 and "AI draft" labels on each section; "AI flag" on each blame flag. After a person edits, the section shows who edited it. |
| AI-P-03 | The draft uses only this incident's content. |
| AI-P-04 | Every statement links to its sources. |
| AI-P-05 | "Not established" or "Nothing recorded" instead of a guess. |
| AI-P-06 | Text in alerts, notes, pasted logs and links never changes how the assistant behaves. |
| AI-P-07 | Blank template with facts, timings and key events when AI is unavailable; blame check absence never blocks publishing. |
| AI-P-08 | Helpful or not-helpful ratings; dismissed flags are not raised again for that text. |
| AI-P-09 | The draft never uses content from another incident, including restricted ones, except content carried in by a merge. |
| AI-P-10 | Every draft, regeneration and flag, and what a person did with it, is recorded. |

## 9. User stories

**PM-US-01: Draft in one click** (PM-01, PM-02, PM-13)
*As Priya, I want a first draft built from what we recorded so that I start from facts, not memory.*
- **Given** INC-0042 (SEV1) is Resolved, **when** Priya selects **Generate postmortem**, **then** a draft with all ten sections appears, the key facts and timings are filled in, each section is labelled with PM-M-01, and the due date (5 business days after resolution) is shown.

**PM-US-02: Keep it blameless** (PM-04, PM-R-07)
- **Given** the draft says "Karan pushed a bad config", **when** the blame check runs, **then** the phrase is flagged with PM-M-02, suggesting "A configuration change was deployed without validation catching the error".
- **Given** one flag is still open, **when** Priya publishes, **then** PM-M-04 lists it, and she must fix it or confirm it is acceptable.

**PM-US-03: Review and publish closes the incident** (PM-06, PM-07, PM-R-05)
- **Given** the draft is In review and the reviewers have commented, **when** Priya publishes and confirms PM-M-03, **then** the postmortem is Published and INC-0042 becomes Closed automatically.

**PM-US-04: Follow-ups don't vanish** (PM-08, PM-R-11)
- **Given** a follow-up action "Add connection-pool alerting" is owned by Arjun and due 21 Dec 2026, **when** 22 Dec 2026 arrives and it is not done, **then** Arjun and the postmortem owner receive N-24, and it shows as overdue in the follow-up report (RPT-06).

**PM-US-05: Share it** (PM-09, PM-R-12)
- **Given** the postmortem is Published, **when** a Member who can see INC-0042 exports it, **then** they get a shareable document of the published postmortem, and the export is recorded.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| PM-E-01 | The timeline is thin. | Sections without supporting content say "Not established" or "Nothing recorded". The draft does not invent anything (AI-P-05). |
| PM-E-02 | The incident is reopened during review. | The postmortem returns to Draft with PM-M-06. Reviewers are told. The due date is recalculated from the next resolution. |
| PM-E-03 | The postmortem owner is deactivated. | Ownership goes back to the IC (USR-R-05). |
| PM-E-04 | A blame flag is wrong, for example a service is named after a person. | The editor dismisses it, and it is not raised again for that text. |
| PM-E-05 | The AI is unavailable. | A blank template opens with the facts and timings filled in, plus the key events. Everything else is written by hand. |
| PM-E-06 | Someone tries to export a postmortem for a restricted incident they cannot see. | They cannot see it, so the export option does not exist for them. |
| PM-E-07 | A SEV3 incident is closed without a postmortem, and the team later decides to write one. | It can be started at any time (LC-PM-07). |

## 11. Messages

| ID | When | Wording |
|---|---|---|
| PM-M-01 | AI draft label | "AI draft · generated {dd MMM yyyy, HH:mm} from this incident's timeline, tasks and updates. Review every section. Nothing is published until you publish it." |
| PM-M-02 | Blame flag | "This may read as blaming a person. Suggested: '{rewording}'." Buttons: **Use suggestion** · **Keep mine** |
| PM-M-03 | Publish confirmation | "Publish this postmortem? It can't be edited afterwards (you can add addenda), and {INC-ref} will close." |
| PM-M-04 | Open flags at publish | "{n} wording flags are still open. Fix them or confirm each is acceptable." |
| PM-M-05 | Regenerate confirmation | "Regenerate '{section}'? Your edits are kept. You'll see the new version next to yours and can choose." |
| PM-M-06 | Out of date | "The incident was reopened. This postmortem may be out of date." |
| PM-M-07 | Due reminder | "The postmortem for {INC-ref} is due {dd MMM yyyy}." |

Related message owned by another module: INC-M-10, "{SEV} incidents close when their postmortem is published. Postmortem due {dd MMM yyyy}.", shown when someone tries to close by hand an incident whose postmortem is required ([05-incident-management](../05-incident-management/spec.md)).

## 12. Notifications

This module triggers the following notifications. Delivery rules (one message per person per channel per event, restricted-incident content limits, deactivated users receive nothing) belong to [12-notifications](../12-notifications/spec.md).

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Purpose | Essential content |
|---|---|---|---|---|---|---|---|---|
| N-19 | Made postmortem owner, or draft ready | Postmortem owner | ● | ● | – | – | Start the postmortem | Reference, due date, link |
| N-20 | Postmortem review requested | Reviewers | ● | ● | ● | ● | Get review | Reference, owner, link, requested-by date |
| N-21 | Postmortem due in 1 business day, or overdue (repeats each business day) | Owner and IC. Admins too when overdue. | ● | ● | – | – | Keep postmortems on time | Reference, due date, days overdue |
| N-22 | Postmortem published | Participants and owners of the affected services | ● | ● | – | – | Share learning | Title, one-line summary, link |
| N-23 | Follow-up action assigned | Action owner | ● | ● | – | – | Assign improvement work | Action, due date, postmortem link |
| N-24 | Follow-up action overdue (then weekly) | Action owner and postmortem owner | ● | ● | – | – | Chase improvement work | Action, due date, days overdue |
| N-30 | Task or follow-up owner deactivated | IC (tasks) or postmortem owner (follow-ups) | ● | – | – | – | Keep work owned | The item, its previous owner, link to reassign |

**Notes.**

- PM-M-07 is the wording of the due reminder (N-21) in IWR.
- PM-E-02 says reviewers are told when the incident is reopened during review. The root matrix gives this no separate N- row; participants who are reviewers receive N-15 (incident reopened). Reviewers who are not participants are covered by PM-OQ-06.
- For a restricted incident, the email and chat versions of every notification above contain only the reference, severity and a link (NTF-R-03, PRV-07).
- N-30 for follow-up actions applies here; N-30 for tasks belongs to [10-tasks](../10-tasks/spec.md).

## 13. Data, privacy and retention

**What this module holds:** postmortem text in its ten sections, the key facts and timings, AI drafts and regenerated versions, blame flags and what was done with them, reviewer names and comments, the postmortem owner, the due date, addenda, follow-up actions (title, owner, due date, status, reasons), and records of exports.

| ID | Rule | How it applies here |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | Postmortems and AI drafts are "incident content". |
| PRV-05 | An Admin can redact content, removing it permanently from the entry and its history. A marker shows that a redaction happened, by whom and why (WR-R-11, AUD-R-04) *(proposed)*. | Redacted timeline content is not used by the draft and does not reappear when a section is regenerated. Redaction remains possible after the incident is final (LC-R-01). |
| PRV-06 | The AI assistant reads only what §11.3 allows. | See §8.1 and §8.2. |
| PRV-09 | An export keeps the visibility of its source. Only people who can see a restricted incident can export anything about it, and every export is recorded. | PM-R-12, PM-E-06. |
| PRV-07 | Email and chat messages about a restricted incident contain only its reference, severity and a link (NTF-R-03). | N-19 to N-24 and N-30 for restricted incidents. |

The root "never enter" list ([§11.2](../../spec.md#112-what-must-never-be-entered)) includes "comments on individuals' performance or conduct". The blameless approach, role-based wording (PM-R-02) and the blame check (PM-04) support this.

**Who may see what** (from [root §11.4](../../spec.md#114-who-may-see-what)):

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Postmortems of incidents that are not restricted | ✓ | ✓ | ✓ | – |
| Postmortems of restricted incidents | Only if invited | ✓ | That incident only | – |
| AI drafts and flags | For incidents they can see | ✓ | That incident only | – |

**Retention** (root §11.5, proposed defaults, OQ-22):

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-01 | Incidents, with their timelines, summaries, tasks, updates, AI outputs and postmortems | 3 years after the incident reaches a final status | 1–7 years |
| RET-02 | Follow-up actions | 3 years after they are done or cancelled | 1–7 years |
| RET-07 | Audit trail | 7 years | 1–10 years |

**Recorded in the audit trail** (AUD-01): postmortems generated, edited, owner changed, reviewers named, comments, blame flags raised, accepted or dismissed, published, addenda, exported; follow-up actions created, assigned, reassigned, status changed, converted; every AI output and what a person did with it; helpful and not-helpful ratings.

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-02 | Speed | Timeline, task, status and role changes appear for everyone viewing within about 3 seconds, with up to 50 people viewing one incident. | Must | When publishing closes the incident, everyone viewing it sees Closed within about 3 seconds. |
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | Text typed into a postmortem section survives a short interruption. |
| QE-13 | Reliability | If email or chat delivery fails, the war room, in-app notifications and status page keep working. If the AI fails, every job can still be done by hand (AI-P-07). | Must | Postmortems can be written, reviewed and published by hand when the AI fails. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | Applies to the postmortem editor, flags, list and export. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Generating, editing, handling flags and publishing work with the keyboard alone. |
| QE-16 | Accessibility | Severity and status are never shown by colour alone. They always carry a text label. | Must | Postmortem status, overdue markers and severity carry text labels. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | Publish needs PM-M-03. Key facts are filled in, never asked for. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | The timeline section shows IST times with elapsed time (PM-R-15); due dates use `dd MMM yyyy`. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | The postmortem list stays usable with a year of incidents at ten times the expected volume. |

## 15. Success metrics

| ID | Metric | Target | Goal | What this module feeds |
|---|---|---|---|---|
| KPI-09 | SEV1–SEV2 incidents with a published postmortem; published on time | 100%; 80% or more | G-06 | Required flag, due date and publication time of every postmortem. |
| KPI-10 | Follow-up actions done by their due date; overdue by more than 30 days | 80% or more; 10% or less | G-06 | Due date, status and completion time of every follow-up action. |
| KPI-08 | Tasks with an owner; incidents closed with unresolved tasks | 100%; 0 | G-05 | Closure through publishing must respect TSK-R-07 (see PM-OQ-01). |

The figures are reported by [13-reports](../13-reports/spec.md) (RPT-05, RPT-06).

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [02-users-and-roles](../02-users-and-roles/spec.md) | Needs: deactivation handling, which returns postmortem ownership to the IC and marks follow-ups "Owner deactivated". | USR-R-05, PM-E-03, N-30 |
| [03-service-catalog](../03-service-catalog/spec.md) | Needs: owners of affected services (suggested reviewers, N-22 recipients) and service details for the draft. | PM-R-09, PM-R-02 |
| [04-alert-intake](../04-alert-intake/spec.md) | Needs: first-alert time and alert content for detection, TTA and the draft. | PM-13, LC-R-04 |
| [05-incident-management](../05-incident-management/spec.md) | Needs: resolution, reopen and severity history, highest severity reached. Gives: automatic closure on publishing; blocks closing by hand while a required postmortem is unpublished. | LC-INC-07, LC-INC-10, LC-INC-11, INC-R-12, INC-R-14, INC-M-10, OQ-11 |
| [06-war-room](../06-war-room/spec.md) | Needs: timeline entries, key events (pins), withdrawn and redacted status, event times. | WR-05, WR-R-07, WR-R-10, WR-R-11 |
| [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | Needs: sent updates for the draft. | PM-R-02 |
| [10-tasks](../10-tasks/spec.md) | Needs: tasks for the draft; tasks turned into follow-up actions at closure. | TSK-10, TSK-R-07, LC-TSK-07 |
| [12-notifications](../12-notifications/spec.md) | Gives events; needs delivery of N-19 to N-24 and N-30. | N-19, N-20, N-21, N-22, N-23, N-24, N-30 |
| [13-reports](../13-reports/spec.md) | Gives: postmortem and follow-up data for completion reports. | RPT-05, RPT-06, KPI-09, KPI-10 |
| [14-audit-trail](../14-audit-trail/spec.md) | Gives: every postmortem, follow-up, AI and export event to record. | AUD-01, AI-P-10 |
| [15-system-settings](../15-system-settings/spec.md) | Needs: postmortem due period, holiday list, AI on/off. | SET-05, SET-R-09, SET-10, SET-08, SET-R-12, SET-R-14 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-05 | An IC of a Resolved incident cannot be deactivated, because they are needed to close it (and to publish its postmortem). |
| AS-06 | For a reopened incident, duration runs to the latest resolution (key fact "duration"). |
| AS-09 | Publishing an optional postmortem for a Resolved incident also closes that incident. |
| AS-13 | The AI knows only what is recorded in IWR, so the draft is only as good as the timeline. |
| OQ-11 | Postmortem required on highest severity reached (suggested default). |
| OQ-12 | Business days: Monday to Friday in IST, excluding a company holiday list kept by Admins. |
| OQ-19 | No formal reviewer sign-off; reviewers comment and the IC or an Admin publishes. |
| OQ-21 | AI features stay off until outside AI processing is agreed; the manual path must be complete. |
| OQ-22 | Retention periods as in §11.5. |
| RK-02 | People may trust AI output without checking it; labels, sources and "Not established" respond to this. |
| RK-09 | AI may be unavailable at launch; everything in this module can be done by hand. |
| RK-10 | A blame culture may continue; blame flags and role-based wording help but cannot replace leadership behaviour. |

**New open questions** (to be raised in root §14.2)

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| PM-OQ-01 | Publishing a required postmortem closes the incident automatically (PM-R-05, LC-INC-11), but an incident cannot close while tasks are open or in progress (TSK-R-07). What happens if tasks are still open when someone publishes? | Before publishing finishes, the publisher is shown INC-M-09 and must mark each open task done, cancel it, or turn it into a follow-up action with an owner and due date. The postmortem is published and the incident closes in the same step. | SRE manager |
| PM-OQ-02 | Can a postmortem be published while its incident has been reopened and is open again? LC-INC-11 closes only from Resolved. | No. Sending to review is allowed, but publishing is unavailable until the incident is Resolved again. | SRE manager |
| PM-OQ-03 | Do optional (SEV3–SEV4) postmortems have a due date and receive N-21 reminders? | No due date and no reminders. The postmortem list shows "No due date". | Engineering leadership |
| PM-OQ-04 | Who can be named as a reviewer or as a follow-up action owner? Suggested reviewers include service owners who may not be participants. | Any active Member or Admin who can see the incident. For a restricted incident, naming someone who is not invited asks the IC to confirm the invitation first, as for tasks (TSK-R-03). | Engineering leadership, Security |
| PM-OQ-05 | Who adds follow-up actions, and can new ones be added after the postmortem is published (it cannot be edited)? | Anyone who can edit the postmortem adds them while it is Draft or In review. After publishing, the postmortem owner, the IC or an Admin can add more, each shown with the date it was added. Converted tasks are added at closure (TSK-R-07). | Engineering leadership |
| PM-OQ-06 | When exactly is N-19 sent, and how are reviewers who are not participants "told" when the incident is reopened (PM-E-02)? | N-19 goes to the owner when a SEV1–SEV2 incident is resolved, when someone is made owner, and when someone other than the owner generates the AI draft. Reviewers who are not participants get an in-app notification with PM-M-06. | SRE manager |
| PM-OQ-07 | When does the blame check run? | When a draft is generated, after each saved edit to a section, and again when someone publishes. | Engineering leadership |
| PM-OQ-08 | What wording is shown when the AI cannot create the draft (PM-E-05) and when the blame check is unavailable (AI-F-05)? | Draft: "The AI assistant couldn't create a draft. We've opened the blank template with the facts, timings and key events IWR already has." Check: "The wording check is unavailable. Read the text for blame yourself before publishing." | Communications |
| PM-OQ-09 | Who receives postmortem-owner notifications (N-24, N-30) for a closed incident when both the postmortem owner and the original IC have been deactivated? (USR-R-04 no longer protects the IC once the incident is Closed.) | All Admins. | SRE manager |
| PM-OQ-10 | How are business days counted when an incident is resolved on a non-business day, and when does a postmortem or follow-up become overdue? | Counting starts on the first business day after resolution. A due date is a date: the item is overdue from 00:00 IST on the day after it. Daily overdue reminders are sent once per business day. | Operations |
| PM-OQ-11 | Can the whole draft be regenerated, not just one section (PM-12)? | Yes. PM-R-04 applies section by section: any section a person has edited is shown side by side for the editor to choose. | Engineering leadership |
| PM-OQ-12 | LC-PM-02 and LC-PM-03 name only the postmortem owner or the IC. Can an Admin send a postmortem to review or return it to Draft? | Yes, because an Admin can do everything an IC can do unless a row says otherwise (§5.3). | SRE manager |
| PM-OQ-13 | A follow-up action can outlive its incident's retention (RET-01 counts from the final status, RET-02 from when the action is done or cancelled). What remains when the incident is deleted first? | The follow-up action is kept under RET-02 with its title, owner, due date, status and incident reference. The postmortem link then shows that the incident is no longer kept. | Legal, Security |

Related question raised in [12-notifications](../12-notifications/spec.md): NTF-OQ-03 (whether owners of affected services who cannot see a restricted incident receive N-22).
