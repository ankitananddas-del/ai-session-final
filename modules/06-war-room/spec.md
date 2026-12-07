# War room and live timeline (`WR`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.6 War room and live timeline (`WR`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.6](../../spec.md#96-war-room-and-live-timeline-wr). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

Root purpose: *"To give everyone in an incident one shared, live picture of the incident: who is involved, what has happened, what is known and what is being done."*

Today the facts of an incident are scattered across chat threads, calls and people's heads, and people who join late interrupt responders to find out what is going on ([spec.md §2.1](../../spec.md#21-what-happens-today)). The war room is the single page for one incident. Its header says at a glance how serious the incident is, where it is in its lifecycle, who holds which role and when the next stakeholder update is due. Below it sit the situation summary, the timeline, the tasks, the updates and the people present. The timeline is the ordered, permanent record of everything that happened: notes, links, alerts and the system events every other module adds. Every change reaches everyone viewing within about 3 seconds, nothing changes silently, and nothing disappears except by an Admin's recorded redaction.

It serves goals **G-03** (anyone joining understands the situation in under a minute without asking) and **G-05** (actions and decisions are visible to all), and supports **G-02** by showing pages and joins as they happen. The timeline is also the main source for the AI situation summary, task suggestions and the postmortem draft.

## 2. Scope

**In this module**

- The war room page for one incident: header, the order of the sections below it, and the people present.
- Timeline notes and links, system events, ordering by event time, recording past events, pinning key events, tagging, filtering and links to single entries.
- Editing and withdrawing notes with full history; redaction by Admins.
- Live updating for everyone viewing, reconnecting after a dropped connection, and the read-only state once an incident is final.
- The warning before posting something that looks like a secret.
- Reading, adding notes and updating one's own tasks from a phone browser.

**Not in this module**

| Adjacent behaviour | Owned by |
|---|---|
| Declaring, status moves, severity, roles, joining as a Responder, merge, restricted incidents | [05-incident-management](../05-incident-management/spec.md) |
| The content and behaviour of the situation summary shown in the war room | [07-ai-situation-summary](../07-ai-situation-summary/spec.md) |
| The tasks section, AI task suggestions and task rules | [10-tasks](../10-tasks/spec.md) |
| The updates section, drafting, approval, cadence and delivery status | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) |
| Alerts, duplicates and recovered signals that appear on the timeline | [04-alert-intake](../04-alert-intake/spec.md) |
| The audit trail of timeline actions | [14-audit-trail](../14-audit-trail/spec.md) |
| Creating video calls or chat rooms automatically (NG-06): people attach a link to a call or chat room on the timeline instead; two-way chat (NG-04); native mobile apps (NG-11, Never) | Not in this version |

## 3. Users and permissions

Every participant and viewer uses the war room. Scribes curate the timeline. Admins can redact content. Stakeholders (AR-03) cannot see the war room, timeline, notes, tasks or AI drafts.

**Account roles** ([spec.md §5.1](../../spec.md#51-account-roles))

| ID | Role | What it means here |
|---|---|---|
| AR-01 | Member | Sees the war room of every non-restricted incident and of restricted incidents they are invited to. Must join as a Responder before posting. |
| AR-02 | Admin | Sees every war room, including restricted ones. Can redact content (WR-R-11). |
| AR-03 | Stakeholder | No access. |

**Who can do what** (rows of [spec.md §5.3](../../spec.md#53-who-can-do-what-in-an-incident) that apply here; "Viewer" means a Member who can see the incident but has not joined it; unless a row says otherwise, an Admin can do everything an IC can do)

| Action | IC | Tech/Ops Lead | Comms Lead | Scribe | Responder | Viewer | Admin |
|---|---|---|---|---|---|---|---|
| See the incident | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (not restricted) | ✓ |
| Join as a Responder | – | – | – | – | – | ✓ (not restricted) | ✓ |
| Add notes and links | ✓ | ✓ | ✓ | ✓ | ✓ | after joining | ✓ |
| Edit or withdraw a note | own | own | own | any | own | – | own |
| Pin entries; tag any entry | ✓ | – | – | ✓ | own notes only | – | ✓ |

Actions set by this module's rules rather than the table:

| Action | Who | Source |
|---|---|---|
| Edit or withdraw any note when there is no Scribe | IC | WR-R-04, IR-R-05 |
| Record a past event with its real event time | Scribe or IC (and an Admin, under the §5.3 note) | WR-10 |
| Redact content | Admin only, with a reason | WR-15, WR-R-11 |
| View a note's edit history | Anyone who can see the incident | WR-R-04 |

**Incident-role rules that matter here** ([spec.md §5.4](../../spec.md#54-holding-several-roles)): IR-R-05 (an unfilled Scribe role falls to the IC), IR-R-06 (a person holding several roles gets each role's permissions), IR-R-09 (everyone holding a role is a participant). The full set is owned by [05-incident-management](../05-incident-management/spec.md#3-users-and-permissions).

**Note.** The §5.3 row "Pin entries; tag any entry" gives Responders "own notes only" but gives the Tech/Ops Lead and Comms Lead "–". Whether they can tag their own notes is WR-OQ-01.

## 4. Terms used

Copied verbatim from [spec.md §6 Glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **Event time** | When something actually happened, as opposed to when it was written down. A Scribe can record a past event with its real event time. |
| **Final status** | A status an incident never leaves: Closed, Cancelled or Merged. |
| **Incident** | An unplanned problem with a production service that needs a coordinated response. Each incident has a short reference such as `INC-0042`. |
| **IST** | Indian Standard Time, the only time zone IWR uses. |
| **Key event** | A timeline entry pinned as important. Key events are shown first in the postmortem timeline. |
| **Participant** | Anyone holding an incident role in an incident, including Responders. |
| **Redaction** | An Admin permanently removing sensitive content (such as a password pasted by mistake) from an incident, while a record shows that a redaction took place *(proposed)*. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Scribe** | The participant who keeps the timeline accurate. |
| **Situation summary** | The AI-maintained "what we know so far" for an incident: impact, affected services, current hypothesis, what has been tried, what is next and open questions. |
| **Tag** | A label on a timeline entry: Finding, Hypothesis, Decision, Action or Question. |
| **Timeline** | The ordered record of everything that happened in an incident. |
| **Timeline entry** | One item on the timeline: a note, a link, an alert, or a system event such as a status change, role change, update sent or task created. |
| **War room** | The single page in IWR for one incident, where the response happens. |
| **Withdrawn note** | A note its author or the Scribe has marked as no longer correct. It stays visible with a strike-through, so nothing disappears silently. |

## 5. Lifecycle

None owned. The war room shows the incident lifecycle owned by [05-incident-management](../05-incident-management/spec.md#5-lifecycle) and changes its behaviour at one point in it:

| ID | Lifecycle rule | Effect in the war room |
|---|---|---|
| LC-R-01 | Closed, Cancelled and Merged are final. A final incident can still be read, its postmortem and follow-up actions continue, and Admins can redact content in it. Nothing else changes. | Once final, the timeline is read-only (WR-R-08) except for Admin redaction. A Resolved incident is not final, so its timeline stays open. |

Every status move appears on the timeline as a system event (§7.2: "Every move appears on the timeline and is recorded in the audit trail").

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| WR-01 | One page per incident. A header shows the reference, title, severity, status, live duration, role holders, restricted marker and when the next update is due. Below it are the situation summary, timeline, tasks, updates and the people present. | Must |
| WR-02 | Add notes to the timeline. | Must |
| WR-03 | Attach links (for example a dashboard, runbook or call) with an optional label. | Must |
| WR-04 | Add system events to the timeline automatically: status, severity and role changes; alerts, duplicates and recoveries; pages and joins; services added or removed; tasks created and changed; updates sent, with delivery status; merges. | Must |
| WR-05 | Pin entries as key events. | Must |
| WR-06 | Tag entries as Finding, Hypothesis, Decision, Action or Question. | Must |
| WR-07 | Show every change to everyone viewing within about 3 seconds, without a reload. | Must |
| WR-08 | Let the author and the Scribe edit notes, keeping every earlier version visible. | Must |
| WR-09 | Withdraw a note, which keeps it visible with a strike-through. | Should *(proposed)* |
| WR-10 | Let the Scribe or IC record a past event with its real event time. | Should *(proposed)* |
| WR-11 | Filter the timeline: key events only, by tag, by entry type, notes only. | Should |
| WR-12 | Show who is viewing the incident right now. | Must |
| WR-13 | Show every entry's IST time, plus the time elapsed since the incident started. | Must |
| WR-14 | On a phone browser: read the incident, add notes and update one's own tasks. | Must |
| WR-15 | Let Admins redact sensitive content (§11). | Should *(proposed)* |
| WR-16 | Copy a link to a specific timeline entry. | Could |

## 7. Business rules

| ID | Rule | Default | Configurable? |
|---|---|---|---|
| WR-R-01 | Each entry shows who made it (a person; "IWR" for system events; the source's name for alerts), its time in IST, and its elapsed time from the start of the incident, written as `T+hh:mm`. | – | No |
| WR-R-02 | The timeline is ordered by event time. An entry recorded later than it happened shows both times. | – | No |
| WR-R-03 | System events and alerts cannot be edited or withdrawn. | – | No |
| WR-R-04 | A note can be edited by its author or by the Scribe (or by the IC when there is no Scribe, IR-R-05). Every version is kept. An edited note shows "Edited", and anyone who can see the incident can view its history. | – | No |
| WR-R-05 | Notes posted by several people at once are all kept. If two people edit the *same* note at once, the second is told it changed and is shown the latest version (INC-R-18). | – | No |
| WR-R-06 | Changes reach everyone viewing within about 3 seconds (QE-02). A viewer who loses their connection sees WR-M-01, and their page catches up automatically when the connection returns. | About 3 seconds | No |
| WR-R-07 | Pinned entries appear in a "Key events" strip. Pinning and unpinning are recorded. | – | No |
| WR-R-08 | Once an incident reaches a final status, its timeline is read-only (LC-R-01). | – | No |
| WR-R-09 | Long pasted text, such as log extracts, is collapsed to a few lines and can be expanded *(proposed)*. | "A few lines" (not specified further) | No |
| WR-R-10 | A withdrawn note stays visible with a strike-through and shows who withdrew it. The AI treats withdrawn notes as no longer true. | – | No |
| WR-R-11 | Only an Admin can redact, and a reason is required. The content is removed from the entry and from its edit history. A marker remains: "Content redacted by {Admin} on {date, time}: {reason}". The redaction is recorded in the audit trail (AUD-R-04). | – | No |
| WR-R-12 | A viewer sees everything but must join as a Responder before posting (WR-M-02). | – | No |
| WR-R-13 | Before a note is posted, if it appears to contain a password, key or other secret, the author is warned and can edit it first (PRV-04). | – | No |

**Notes**

- The "Default" and "Configurable?" columns are added for this module. None of these values appears in the settings list in [§9.15](../../spec.md#915-system-settings-set).
- WR-R-04 and §5.3 agree: the IC edits only their own notes while a Scribe exists, and any note while the Scribe role is unfilled (IR-R-05). An Admin edits only their own notes; an Admin removes content only by redaction.
- WR-04 lists "tasks created and changed" as system events; TSK-R-09 lists creating, assigning, reassigning and finishing. See TSK-OQ-03 in [10-tasks](../10-tasks/spec.md#17-assumptions-open-questions-and-risks).

## 8. AI behaviour

This module has no AI feature. It is where two AI features are shown: the situation summary (AI-F-01, owned by [07-ai-situation-summary](../07-ai-situation-summary/spec.md)) and task suggestions (AI-F-03, owned by [10-tasks](../10-tasks/spec.md)). The timeline is their main source. These principles constrain this module:

| ID | How it applies here |
|---|---|
| AI-P-02 | AI output shown in the war room (summary, suggestions, update drafts) keeps its AI label and time until a person edits or approves it. |
| AI-P-04 | A summary point or suggestion that cites a timeline entry opens that entry in one step; the timeline scrolls to it and highlights it (SUM-US-02). |
| AI-P-06 | Text in notes, links and alerts on the timeline is information about the incident. A note that tells the AI to do something has no effect on the AI or on the incident. |
| AI-P-07 | The war room, timeline and every manual action keep working when AI is off or unavailable. |
| AI-P-09 | The war room of a restricted incident, and anything derived from it, is shown only to people who can see that incident. |
| AI-P-10 | AI outputs shown here are recorded by the modules that produce them. |
| PRV-06 / §11.3 | The AI does not read withdrawn notes or redacted content (WR-R-10, WR-R-11). |

## 9. User stories

**WR-US-01: Everyone sees the same thing** (WR-02, WR-07)
*As Arjun, I want my finding to reach everyone immediately so that nobody chases a ruled-out cause.*
- **Given** 20 people have INC-0042 open, **when** Arjun posts "Ledger connections saturated at 02:14" tagged *Finding*, **then** all 20 see it within about 3 seconds without reloading.

**WR-US-02: Capture a decision** (WR-05, WR-06)
- **Given** the team agrees to roll back, **when** Dev (Scribe) tags the note *Decision* and pins it, **then** it appears in Key events, and the pin is shown on the timeline.

**WR-US-03: Nothing changes silently** (WR-08, WR-R-04)
- **Given** Karan posted a note at 02:20, **when** Dev edits it to correct a figure, **then** the note shows "Edited 02:31 by Dev", and anyone can open the history to see both versions.

**WR-US-04: Late joiner catches up** (WR-01, SUM-01, QE-04)
*As Meera, joining 40 minutes in, I want to understand the situation without interrupting anyone.*
- **Given** INC-0042 has been open for 40 minutes, **when** Meera opens it, **then** the header, situation summary and key events are on the first screen, and she can tell the impact, status and current hypothesis in under a minute.

**WR-US-05: Record a past event** (WR-10, WR-R-02)
- **Given** the deploy that caused the outage happened at 01:50, **when** Dev adds an entry with event time 01:50 at 02:40, **then** it appears in time order at 01:50, showing "Recorded at 02:40 by Dev".

**WR-US-06: Work from a phone** (WR-14, QE-07)
- **Given** Karan is away from his desk, **when** he opens the incident link on his phone, **then** he can read the summary and timeline, add a note and mark his task done.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| WR-E-01 | Ten people post notes in the same second. | All ten are kept and shown in order (WR-R-05). |
| WR-E-02 | A responder's connection drops while they are typing a note. | Their typed text is kept on the page. They see WR-M-01, and the note can be posted once the connection returns. |
| WR-E-03 | Someone pastes a password into a note. | They are warned before posting (WR-M-04). If it is posted anyway, an Admin can redact it (WR-R-11). |
| WR-E-04 | Fifty people are viewing one incident. | Everyone still sees changes within about 3 seconds (QE-02). People present are shown as a count, with names available on demand. |
| WR-E-05 | Someone tries to edit a note after the incident is Closed. | It is refused with WR-M-06. |
| WR-E-06 | A link attached to the timeline is broken or private. | IWR shows it as entered. It does not check or open links. |

## 11. Messages

| ID | When | Wording |
|---|---|---|
| WR-M-01 | Connection lost | "Reconnecting… What you see may be out of date." |
| WR-M-02 | Viewer tries to post | "Join this incident to add notes." Button: **Join as Responder** |
| WR-M-03 | Edited note | "Edited {HH:mm} by {Name} · View history" |
| WR-M-04 | Possible secret | "This looks like it might contain a password or secret. Notes are kept permanently, so remove it before posting." Buttons: **Edit** · **Post anyway** |
| WR-M-05 | Redaction confirmation | "Permanently remove this content from the entry and its history? This can't be undone. A redaction marker with your name and reason will remain." |
| WR-M-06 | Read-only | "This incident is {status}. The timeline is read-only." |

Fixed wording from a rule (not a message ID): the redaction marker "Content redacted by {Admin} on {date, time}: {reason}" (WR-R-11), and "Recorded at {HH:mm} by {Name}" for a past event (WR-US-05).

## 12. Notifications

This module sends no notification of its own. Every event that notifies someone (role changes, pages, status changes, task assignment, updates sent and so on) is owned by the module that causes it; see [05-incident-management](../05-incident-management/spec.md#12-notifications), [08-stakeholder-updates](../08-stakeholder-updates/spec.md) and [10-tasks](../10-tasks/spec.md#12-notifications). The war room is where those notifications lead:

| ID | Rule (from [§9.12](../../spec.md#912-notifications-ntf)) | How it applies here |
|---|---|---|
| NTF-08 | Every email and chat message links to the item in IWR. | A link in any notification about an incident opens that incident's war room, at the item concerned where there is one (for example the task, or the timeline entry). Someone who cannot see a restricted incident cannot open it from a link. |

## 13. Data, privacy and retention

**What this module holds:** timeline entries (notes, links with labels, alerts as received, system events), each note's full edit history, withdrawals and who made them, pins, tags, event times and recorded times, redaction markers, and presence while it is current. This is "Incident content" and "Presence" in [spec.md §11.1](../../spec.md#111-what-iwr-holds-and-why).

**Never enter** ([spec.md §11.2](../../spec.md#112-what-must-never-be-entered)): passwords, keys or any other access secrets; full payment card or bank account numbers; government identity numbers; customers' personal details beyond what is strictly needed; health or other sensitive personal information; comments on individuals' performance or conduct.

| ID | Rule | How it applies here |
|---|---|---|
| PRV-03 | The "never enter" list is shown in IWR's help and linked from the note box. | The note box links to it. |
| PRV-04 | Before a note is posted, if it appears to contain a password, key or other secret, the author is warned and can edit it first (WR-R-13). | WR-M-04. |
| PRV-05 | An Admin can redact content, removing it permanently from the entry and its history. A marker shows that a redaction happened, by whom and why (WR-R-11, AUD-R-04) *(proposed)*. | WR-15, WR-M-05. |
| PRV-06 | The AI assistant reads only what §11.3 allows. | Withdrawn notes and redacted content are never read by the AI. |
| PRV-10 | Presence is shown only while it is current and is not kept. | WR-12. |

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-01 | Incidents, with their timelines, summaries, tasks, updates, AI outputs and postmortems | 3 years after the incident reaches a final status | 1–7 years |
| RET-07 | Audit trail | 7 years | 1–10 years |
| RET-08 | Presence | Not kept | – |

**Who may see what** ([spec.md §11.4](../../spec.md#114-who-may-see-what))

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Incidents that are not restricted, with their timelines, summaries, tasks and postmortems | ✓ | ✓ | ✓ | – |
| Restricted incidents | Only if invited | ✓ | That incident only | – |
| AI drafts and suggestions | For incidents they can see | ✓ | That incident only | – |

**Recorded in the audit trail** ([spec.md §9.14](../../spec.md#914-audit-trail-aud)): every timeline entry added, edited (each version), withdrawn, pinned, unpinned, tagged and redacted; and *(proposed)* opening a restricted incident. Audit records refer to timeline content rather than copying it, so a redaction really removes it (AUD-R-03); a redaction is recorded with who, when, which entry and the reason, but not the removed content (AUD-R-04).

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-02 | Speed | Timeline, task, status and role changes appear for everyone viewing within about 3 seconds, with up to 50 people viewing one incident. | Must | Every timeline change, and every change shown in the header. |
| QE-04 | Speed | Someone opening an incident can see the header, situation summary and key events on the first screen, and understand the situation in under a minute. | Must | The layout of the war room (WR-01, WR-US-04). |
| QE-07 | Speed | A war room opens in about 3 seconds *(proposed)*. | Should | Opening any war room, including one with a long timeline. |
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | Notes being typed survive a dropped connection (WR-E-02). |
| QE-13 | Reliability | If email or chat delivery fails, the war room, in-app notifications and status page keep working. If the AI fails, every job can still be done by hand (AI-P-07). | Must | The war room keeps working through delivery and AI failures. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | The whole war room. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Adding a note has a shortcut; pinning, tagging and filtering work by keyboard. |
| QE-16 | Accessibility | Severity and status are never shown by colour alone. They always carry a text label. | Must | The header. |
| QE-17 | Accessibility | The war room is comfortable to read at night. A dark appearance is offered, and the product owner prefers it as the default. | Should | The whole war room. |
| QE-18 | Devices | Desktop browsers come first. On a phone browser, responders can read an incident, add notes and update their tasks. | Must | WR-14. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | The note box stays in view; redaction needs WR-M-05. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Every timeline entry (WR-R-01, WR-13). |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | 500 viewers of one war room still see changes within about 3 seconds. |

## 15. Success metrics

| ID | Metric | Target | How this module feeds it |
|---|---|---|---|
| KPI-03 | Median time from incident start to the first owner of an affected service joining, SEV1–SEV2 | 10 min or less | Joins are shown on the timeline with their times. |
| KPI-04 | People joining late who say they understood the situation without asking (short in-app question) | 80% or more | The war room is what they see when they join. |
| KPI-13 | SEV1–SEV3 incidents run in IWR, three months after launch | 90% or more | Fast note entry and phone access keep the response in IWR (RK-04). |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [04-alert-intake](../04-alert-intake/spec.md) | Needs: alerts, duplicates, recovered signals and flood entries to show on the timeline. | ALR-R-03, ALR-R-08, ALR-R-12, ALR-M-04 |
| [05-incident-management](../05-incident-management/spec.md) | Needs: header data (reference, title, severity, status, start time, role holders, restricted flag), status, severity and role events, pages and joins, services added or removed, merges; joining as a Responder from WR-M-02. Gives: the place where every incident is run. | INC-R-07, INC-R-11, INC-R-18, LC-R-01 |
| [07-ai-situation-summary](../07-ai-situation-summary/spec.md) | Gives: timeline entries (excluding withdrawn and redacted content) as the summary's source; highlights an entry when a summary source is opened. Needs: the summary section. | SUM-R-01, SUM-R-02, SUM-US-02 |
| [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | Needs: the next update due time for the header, and updates sent with delivery status per channel for the timeline. | UPD-R-06, UPD-R-07, UPD-R-11 |
| [10-tasks](../10-tasks/spec.md) | Needs: the tasks section and task events. Gives: notes as the source of task suggestions and a link from each task to its source note. | TSK-04, TSK-09, TSK-R-01, TSK-R-09 |
| [11-postmortem](../11-postmortem/spec.md) | Gives: key events and the timeline for the postmortem draft. | PM-R-02, PM-R-15 |
| [12-notifications](../12-notifications/spec.md) | Needs: links in notifications that open the war room. | NTF-08 |
| [14-audit-trail](../14-audit-trail/spec.md) | Needs: recording of every timeline action and of redactions without the removed content. | AUD-01, AUD-R-03, AUD-R-04 |
| [15-system-settings](../15-system-settings/spec.md) | Needs: the AI on/off state, so AI sections show the manual way when AI is off. | SET-08, SET-R-14 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-13 | Responders record what they find in IWR; the AI knows only what is recorded there. |
| OQ-21 | Whether incident content may be processed by an outside AI service; AI stays off until answered, and the war room must work without it. |
| RK-01 | IWR affected by the same outage it manages: responders lose their war room when they need it most. |
| RK-03 | Sensitive data entered into notes: secret warning, redaction and retention respond. |
| RK-04 | Teams keep working in chat and calls rather than IWR: fast note entry and phone access respond. |
| RK-12 | Staff in other time zones misread times: elapsed time is always shown with IST times. |

**New open questions (to be raised in root §14.2)**

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| WR-OQ-01 | §5.3 lets a Responder tag their own notes but shows "–" for the Tech/Ops Lead and Comms Lead. Can they tag their own notes? | Yes. Every participant can tag their own notes. | SRE manager |
| WR-OQ-02 | Can an entry carry more than one tag, and can a tag be changed or removed? | One tag per entry. Whoever may tag the entry can change or remove the tag, and each change is recorded. | SRE manager |
| WR-OQ-03 | WR-14 lists reading, adding notes and updating one's own tasks on a phone. Adding a note needs joining first (WR-R-12). Can a person join as a Responder from a phone? | Yes. | SRE manager |
| WR-OQ-04 | What event times are allowed for a past event (WR-10)? WR-US-05 records an event (01:50) that may be before the incident started, but WR-R-01 only describes `T+hh:mm`. | Event time may not be in the future. It may be before the start of the incident, and is then shown as `T-hh:mm`. | SRE manager |
| WR-OQ-05 | WR-E-04 shows people present as a count at fifty viewers. Below what number are names shown directly? | Names are shown directly for up to 10 people; above that, a count with names on demand. | SRE manager |
| WR-OQ-06 | Can a withdrawn note be edited or un-withdrawn? | No. A withdrawn note stays as it is. The author posts a new note if it becomes true again. | SRE manager |
| WR-OQ-07 | Do links (WR-03) follow the same edit and withdraw rules as notes? | Yes. A link and its label are edited or withdrawn under WR-R-04 and WR-R-10. | SRE manager |
