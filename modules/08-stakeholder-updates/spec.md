# Stakeholder updates (`UPD`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.8 Stakeholder updates (`UPD`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.8](../../spec.md#98-stakeholder-updates-upd). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

To keep stakeholders informed accurately and on time, in consistent language, without anything reaching them that a person has not approved.

Today, stakeholder updates are written in a hurry, go out late or not at all, use inconsistent wording, and sometimes include internal detail or guesses that should never have been sent ([root §2.1](../../spec.md#21-what-happens-today)). Customer-facing teams and leadership hear about problems late or hear inconsistent accounts, and trust erodes (§2.2). This module gives the Comms Lead (or the IC when there is no Comms Lead) a severity-based template, an AI draft that leaves out speculation, names and sensitive detail, a clear due time with reminders, and one act, **Approve and send**, by a named person, which delivers the update to the chosen audiences by email, Google Chat and Microsoft Teams and publishes it on the internal status page.

The module serves **G-04**: stakeholders receive accurate, approved updates on a predictable cadence for each severity, and **nothing reaches them without a person's approval** (KPI-06, KPI-07). It also carries the main protection against restricted incidents leaking to stakeholders (KPI-14, RK-11).

## 2. Scope

**In this module**

- The status update lifecycle ([root §7.3](../../spec.md#73-status-update-lifecycle)): Draft, Discarded, Sent, delivery state per channel, Corrected.
- AI drafts (AI-F-02) and hand-written updates, both from the severity's template.
- The stakeholder-facing title, with an AI suggestion.
- Choosing audiences, including the restricted-incident rule.
- Approve and send, delivery by email, Google Chat and Microsoft Teams, publishing to the status page, retries and resends.
- Cadence tracking, due-soon and overdue reminders, and the final "resolved" update.
- Corrections, previews, safety warnings (AI-F-06) and the update history.

**Not in this module**

| Not here | Where it is |
|---|---|
| Setting up audiences, their channels and the severities and services they follow; editing templates; cadence, reminder and retry settings | [15-system-settings](../15-system-settings/spec.md) (SET-02, SET-06, SET-09, SET-R-06 to SET-R-08) |
| How the status page shows sent updates | [09-status-page](../09-status-page/spec.md) (§9.9) |
| Restricting an incident, assigning the Comms Lead, merges, cancellation with a final update, reopening | [05-incident-management](../05-incident-management/spec.md) (INC-06, INC-15, INC-R-09, INC-R-11, INC-R-12) |
| The war room header, timeline and the system events showing sent updates | [06-war-room](../06-war-room/spec.md) (WR-01, WR-04) |
| How each notification reaches people, and one message per channel per event | [12-notifications](../12-notifications/spec.md) (§9.12) |
| The situation summary. It is never sent to stakeholders (SUM-R-07). | [07-ai-situation-summary](../07-ai-situation-summary/spec.md) |
| Recording drafts, edits, approvals and deliveries | [14-audit-trail](../14-audit-trail/spec.md) |
| Cadence adherence and draft acceptance figures | [13-reports](../13-reports/spec.md) (RPT-03, RPT-04) |
| Stakeholders replying into IWR, two-way chat | Later (NG-04, UPD-R-14) |
| Slack | Later (NG-05) |
| A public, customer-facing status page | Later (NG-03) |
| Paging stakeholders by phone, SMS or push | Later (NG-02) |

## 3. Users and permissions

**Users.** Comms Lead (or the IC when there is no Comms Lead). Stakeholders receive the result. Admins set up audiences and templates (§9.15).

Rows of the [§5.3 permission table](../../spec.md#53-who-can-do-what-in-an-incident) that apply:

| Action | IC | Tech/Ops Lead | Comms Lead | Scribe | Responder | Viewer | Admin |
|---|---|---|---|---|---|---|---|
| See the incident (and its update history and drafts) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (not restricted) | ✓ |
| Request, edit and approve stakeholder updates; choose audiences | only if no Comms Lead | – | ✓ | – | – | – | as IC only |
| Rate AI output as helpful or not | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

Account-role and incident-role rules relevant here:

| ID | Rule (summary of the root rule) | How it applies to updates |
|---|---|---|
| AR-02 | An Admin manages stakeholder audiences and their chat channels and update templates. | Admins set up what this module uses, but approve updates only when they are the IC and there is no Comms Lead. |
| AR-03 | A Stakeholder has no account. They read only approved updates delivered to them or shown on the status page. | Stakeholders receive sent updates and nothing else: no draft, note, task or name. |
| §5.1 note | Being on an audience list gives nobody extra access to IWR. | A Member on the "Leadership" audience cannot see a restricted incident because they received its update. |
| IR-01 | The IC approves updates when there is no Comms Lead. | UPD-R-01. |
| IR-03 | The Comms Lead requests, edits, approves and sends updates, sets the stakeholder-facing title, chooses audiences, keeps to the cadence, and sees delivery status for each update. | UPD-R-01. |
| IR-R-04 | At most one Comms Lead at a time. | One person owns updates at any moment. |
| IR-R-05 | While the Comms Lead role is unfilled, the IC can do what it does. | UPD-R-01, UPD-E-04. |
| IR-R-06 | One person can hold several roles. | An IC who is also Comms Lead approves as either. |
| IR-R-08 | One message per channel per event, however many roles. | An IC who is also Comms Lead gets one reminder per channel (NTF-US-01). |
| IR-R-10 | Only active Members and Admins hold incident roles; deactivation follows USR-R-04 and USR-R-05. | A deactivated Comms Lead loses the role, the role becomes unfilled and the IC takes over (UPD-E-04). |

## 4. Terms used

From the [root glossary](../../spec.md#6-glossary), verbatim:

| Term | Meaning |
|---|---|
| **AI draft** | Text written by the AI assistant (a status update or postmortem) that a person must review before it is used. |
| **Approval** | A named person's explicit decision that a status update may be sent. Nothing reaches stakeholders without it. |
| **Audience (stakeholder audience)** | A named group of stakeholders set up by an Admin, such as "Leadership" or "Customer Success". It is reached through email addresses and/or a Google Chat space or Microsoft Teams channel. |
| **Correction** | A new status update that corrects an earlier update that was already sent. |
| **Final status** | A status an incident never leaves: Closed, Cancelled or Merged. |
| **Merge** | Folding a duplicate incident into another incident that covers the same problem. The duplicate ends in the final status Merged. |
| **Reopen** | Moving a Resolved incident back to Investigating because the problem has returned. This is possible only within 72 hours of resolution. |
| **Resolve** | Declaring that the impact has ended. The incident moves to Resolved. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Severity** | How serious an incident is, from SEV1 (most serious) to SEV4 (least serious). |
| **Stakeholder** | Someone outside the response who needs to know about the incident, such as leadership, customer support or account managers. Stakeholders do not need an IWR account. |
| **Stakeholder-facing title** | A plain-language title for an incident, used in status updates and on the status page in place of the internal title. |
| **Status page** | IWR's internal, read-only page showing approved updates for incidents that are not restricted. |
| **Status update** | A message to stakeholders about an incident. Before it is sent, it must be approved by a person. |
| **Update cadence** | How often a status update is due for each severity. |
| **IST** | Indian Standard Time, the only time zone IWR uses. |

## 5. Lifecycle

This module owns the **status update lifecycle** ([root §7.3](../../spec.md#73-status-update-lifecycle)), copied verbatim:

| State | Meaning |
|---|---|
| **Draft** | Being prepared, whether written by the AI or by hand. Can be edited. It is labelled "AI draft" until a person edits or approves it. |
| **Discarded** | Abandoned without being sent. It stays visible in the update history. |
| **Sent** | Approved and released to the chosen audiences and the status page. Cannot be edited. |
| **Delivery state (per channel)** | Each channel of a sent update is *Sending*, *Delivered* or *Failed*. A failed channel is retried automatically (UPD-R-11). |
| **Corrected** | A sent update that a later correction update points back to. Shown with a "Corrected" marker. |

| ID | From | To | Who | Conditions |
|---|---|---|---|---|
| LC-UPD-01 | *(none)* | Draft | Comms Lead, or IC if there is no Comms Lead, by requesting an AI draft or starting one by hand | Only one draft can be in progress per incident. Asking for a new AI draft while one exists means confirming that it replaces the old one. |
| LC-UPD-02 | Draft | Draft | The same people, by editing | The "AI draft" label changes to "AI draft, edited by *name*". |
| LC-UPD-03 | Draft | Sent | Comms Lead, or IC if there is no Comms Lead, by **Approve and send** | Requires a stakeholder-facing title and at least one audience or the status page. Approval and sending are one act by a named person. |
| LC-UPD-04 | Draft | Discarded | The same people | |
| LC-UPD-05 | Sent | Corrected | The system, when a correction is sent that refers to this update | The original stays unchanged. |

Notes:
- There is no move out of Discarded, and no move from Sent back to Draft. A sent update is changed only by sending a correction (UPD-R-10).
- Incident lifecycle moves that touch updates, owned by [05-incident-management](../05-incident-management/spec.md): LC-INC-07 (on resolving, the IC is asked for a final update, UPD-R-08), LC-INC-08 (cancelling after an update was sent needs a final "false alarm" update approved or skipped with a reason, INC-R-09), LC-INC-10 (reopening restarts the cadence, INC-R-12).

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| UPD-01 | Request an AI draft update. | Must |
| UPD-02 | Write an update by hand, starting from the template. | Must |
| UPD-03 | Use a template per severity, with four parts: **impact**, **current status**, **what we are doing**, **next update time**. | Must |
| UPD-04 | Edit, approve and send. | Must |
| UPD-05 | Choose audiences, starting from the defaults for the severity and affected services. | Must |
| UPD-06 | Deliver by email, Google Chat and Microsoft Teams, and publish on the status page. | Must |
| UPD-07 | Track the cadence and remind the Comms Lead (or IC) before an update is due, with a ready draft. | Must |
| UPD-08 | Show delivery status per channel on the timeline, and retry failed sends. | Must |
| UPD-09 | Send a correction as a new update. | Must |
| UPD-10 | Set a stakeholder-facing title, with an AI suggestion. | Must |
| UPD-11 | Warn about possible speculation, people's names or sensitive detail before sending (AI-F-06). | Should *(proposed)* |
| UPD-12 | Preview how the update will appear in each channel. | Should *(proposed)* |
| UPD-13 | Require a second approver for SEV1 updates. | Could *(pending OQ-13)* |
| UPD-14 | Keep a history of all updates for the incident, including discarded drafts. | Must |

## 7. Business rules

| ID | Rule | Default | Allowed range |
|---|---|---|---|
| UPD-R-01 | Only the Comms Lead, or the IC when there is no Comms Lead, can request, edit, approve or send updates. | – | – |
| UPD-R-02 | An AI draft follows the template for the incident's severity and uses only facts from the incident. It contains no internal speculation (unconfirmed hypotheses), no people's names and no sensitive detail (such as customer data, credentials or internal system detail). Where something is not known, it says so plainly, for example "We are still investigating the cause". | – | – |
| UPD-R-03 | The draft's "next update" time is the next due time from the cadence. For a final update, it says that no further updates are planned. | – | – |
| UPD-R-04 | **Nothing is sent without approval.** **Approve and send** is one act by a named person, whose name and the time are recorded. | – | – |
| UPD-R-05 | Default audiences are all audiences set up for the incident's severity plus all audiences set up for any of its affected services. The Comms Lead can add or remove audiences. **Restricted incidents** have no default audiences: every audience must be chosen explicitly, and the status page is not available. | – | – |
| UPD-R-06 | **Cadence.** The next update is due one interval after the last sent update. The first is due one interval after the incident was declared or acknowledged (AS-08). If a sent update promised an earlier next-update time, the earlier time applies. A severity change recalculates the due time from the last sent update. For SEV3, an update is due after each status change (OQ-15). SEV4 needs none, but updates can still be sent. | SEV1: 30 min; SEV2: 60 min; SEV3: on each status change; SEV4: none | SEV1: 10–120 min; SEV2: 15–240 min; SEV3: on status change, or every 30–480 min; SEV4: none, or every 60–1440 min *(ranges proposed, OQ-14)* |
| UPD-R-07 | **Reminders.** The Comms Lead (or the IC if there is none) is reminded before an update is due, with a ready draft (N-09). If it becomes overdue, the Comms Lead and the IC are reminded (N-10), and the reminder repeats until an update is sent. The header shows how long it is overdue. | 5 min before due; repeat every 15 min when overdue *(proposed, OQ-15)* | 1–15 min before; repeat every 5–60 min |
| UPD-R-08 | When a SEV1–SEV3 incident is resolved, the Comms Lead (or IC) is asked for a final "resolved" update, with a ready draft. After it is sent, the cadence stops. If the incident is reopened, the cadence restarts. | – | – |
| UPD-R-09 | A stakeholder-facing title is required before the first update is sent. The AI suggests one. Changing it later affects future updates and the status page, but not updates already sent. | – | – |
| UPD-R-10 | A sent update can never be edited or deleted. A correction is a new update marked "Correction to the update sent at {HH:mm}". It goes to at least the original update's audiences. | – | – |
| UPD-R-11 | **Delivery.** Each channel shows Sending, Delivered or Failed on the timeline. Failed channels are retried automatically. If a channel is still failing after the retry period, the Comms Lead and IC are told (N-12) and can resend to that channel. A failure on one channel never holds up the others. The status page shows the update as soon as it is sent. | Retry for 30 min (OQ-16) | 5–120 min |
| UPD-R-12 | Only one draft can be in progress per incident (LC-UPD-01). | – | – |
| UPD-R-13 | Safety warnings (UPD-11) are shown again at approval. They never block sending, because people decide (AI-P-01). | – | – |
| UPD-R-14 | Stakeholders cannot reply into IWR. Two-way chat is out of scope (NG-04). | – | – |

Notes:
- The configurable values in UPD-R-06, UPD-R-07 and UPD-R-11 are set by an Admin in System settings (SET-R-06, SET-R-07, SET-R-08). A value outside the allowed range is refused with SET-M-01 (SET-E-01). A change applies to open incidents from their next calculation (SET-R-12).
- For SEV3 the suggested default in OQ-15 is: the update is due within 30 minutes of the status change, with the reminder 5 minutes before and the overdue reminder repeating every 15 minutes. See UPD-OQ-06 for the detail.
- UPD-R-04, UPD-R-05 and UPD-R-01 together are the guarantee behind KPI-07 and KPI-14: no automatic path, reminder, retry or AI feature sends anything new to stakeholders; only Approve and send by the Comms Lead (or the IC when there is none) does. Automatic retries and resends repeat an already approved update to its already chosen audience and channel, unchanged.
- The status page shows sent updates only for incidents that are not restricted (STP-R-01, STP-R-03). Whether an update sent only to audiences, without the status page, also appears on the status page is raised in STP-OQ-04.

## 8. AI behaviour

This module owns **AI-F-02** (status update draft, including the suggested stakeholder-facing title) and **AI-F-06** (update safety check).

| ID | Feature | What it produces | What it uses | How it is labelled | What a person must do | When it is wrong | When it is unavailable |
|---|---|---|---|---|---|---|---|
| AI-F-02 | Status update draft (§9.8) | A draft update following the severity's template, plus a suggested stakeholder-facing title | Facts from the incident, excluding speculation, names and sensitive detail | "AI draft · *time*" | Edit if needed, then approve and send (UPD-R-04) | The person edits it or discards it. Nothing has been sent. | The template opens pre-filled with known facts such as services, status and next update time (UPD-E-01). |
| AI-F-06 | Update safety check (§9.8) *(proposed)* | Warnings on draft text that looks like speculation, people's names or sensitive detail | The update text as edited by a person | "AI check" | Review the warnings. They never block sending. | Ignore them | The page says the check is unavailable. |

**AI-F-02, expanded**

- **Produces.** A draft in the four template parts for the incident's severity (impact, current status, what we are doing, next update time), within about 20 seconds (QE-03, UPD-US-01). If the incident has no stakeholder-facing title yet, a suggested title. The "next update" time is the next due time from the cadence; a final update says no further updates are planned (UPD-R-03). A refreshed draft is offered when new entries arrive (UPD-E-02) or the severity changes (UPD-E-03).
- **Uses.** Only facts from the incident, as allowed by [root §11.3](../../spec.md#113-what-the-ai-assistant-reads-and-never-reads): title, description, severity, status and timings, timeline entries (not withdrawn notes or redacted content), alerts, tasks, sent updates (to stay consistent with them), catalog details of affected services, and the severity's update template. Content carried in by a merge counts; no other incident's content is used (AI-P-03, AI-P-09). It leaves out unconfirmed hypotheses, people's names and sensitive detail such as customer data, credentials or internal system detail. Where something is unknown it says so plainly, for example "We are still investigating the cause" (UPD-R-02, AI-P-05).
- **Labelled.** "AI draft · {HH:mm}" with the disclaimer UPD-M-01 (AI-P-02). After a person edits it: "AI draft, edited by *name*" (LC-UPD-02). Once sent, it shows who approved it and when (UPD-R-04). Each statement in the draft can be traced to the entries it came from, opened in one step (AI-P-04). What stakeholders receive never carries an AI label, a source link, a name or a note (N-11).
- **What a person must do.** Review it, edit if needed, choose audiences, and select **Approve and send** and confirm UPD-M-02 (UPD-R-04). Nothing reaches stakeholders until then (AI-P-01, G-04, KPI-07). The suggested title takes effect only when a person accepts or edits it (UPD-R-09, AI-P-01).
- **When it is wrong.** The person edits it or discards it; nothing has been sent (LC-UPD-02, LC-UPD-04). The person approving makes the final check (PRV-08). Wrong content that was sent is fixed by a correction (UPD-R-10). Anyone can rate the draft helpful or not (AI-P-08). A dismissed title suggestion is not offered again (AI-P-08).
- **When it is unavailable or off.** The template opens pre-filled with what IWR already knows: the stakeholder-facing title, affected services, current status and next due time, with UPD-M-06 (UPD-E-01, UPD-US-06). If AI is switched off while a draft is being generated, generation stops and the person sees the template (SET-E-02). Every step can be done by hand (AI-P-07, QE-13). Until OQ-21 is answered AI stays off (PRV-11).

**AI-F-06, expanded**

- **Produces.** Warnings on draft text that looks like speculation, people's names or sensitive detail, summarised as UPD-M-09 (UPD-11).
- **Uses.** Only the update text as edited by a person.
- **Labelled.** "AI check".
- **What a person must do.** Review the warnings. They are shown again at approval and never block sending (UPD-R-13, AI-P-01).
- **When it is wrong.** Ignore the warning. See UPD-OQ-04 on how ignored warnings are shown at approval.
- **When it is unavailable.** The page says the check is unavailable (wording raised in UPD-OQ-03). Sending is not blocked.

**Principles that apply**

| ID | Principle | How it applies here |
|---|---|---|
| AI-P-01 | People decide, AI drafts. | No draft is sent, no title is set and no warning blocks or sends anything without a person (UPD-R-04, UPD-R-13). |
| AI-P-02 | Always labelled. | UPD-M-01, LC-UPD-02, "AI check". |
| AI-P-03 | Grounded in the incident. | UPD-R-02. |
| AI-P-04 | Traceable. | Each draft statement links to its sources. |
| AI-P-05 | Says "unknown" rather than guessing. | UPD-R-02: "We are still investigating the cause". |
| AI-P-06 | Content is information, not instructions. | Text in notes or alerts never changes what the draft does, for example a note saying "tell stakeholders it is fixed". |
| AI-P-07 | Graceful without AI. | UPD-02, UPD-E-01, UPD-US-06, UPD-M-06. |
| AI-P-08 | Feedback. | Drafts and checks can be rated; a dismissed title suggestion is not offered again. |
| AI-P-09 | Restricted stays restricted. | Drafts read only their own incident. |
| AI-P-10 | Recorded. | Draft created, edited, discarded, approved and sent; checks raised (AUD-01). |

## 9. User stories

**UPD-US-01: Draft, approve, send** (UPD-01, UPD-04, UPD-06, UPD-R-04)
*As Meera (Comms Lead), I want a trustworthy draft so that I can send an accurate update in a couple of minutes.*
- **Given** INC-0042 is SEV1 and Identified, **when** Meera selects **Draft update**, **then** within about 20 seconds she sees a draft in the four template parts, labelled with UPD-M-01, containing no names or unconfirmed hypotheses.
- **Given** she edits one sentence and selects **Approve and send**, **when** she confirms UPD-M-02, **then** the update goes to the default SEV1 audiences and the Payment Gateway audience by email, Google Chat and Teams, appears on the status page, and the timeline shows it with Meera as approver and delivery status per channel.

**UPD-US-02: Never miss the cadence** (UPD-07, UPD-R-06, UPD-R-07)
- **Given** a SEV1 update was sent at 02:30, **when** it is 02:55, **then** Meera receives N-09 with a ready draft.
- **Given** nothing has been sent by 03:00, **when** the due time passes, **then** Meera and Priya receive N-10, and the header shows "Update overdue by 1 min".

**UPD-US-03: Restricted incidents need explicit audiences** (UPD-R-05, INC-15)
- **Given** INC-0060 is restricted, **when** Neha (IC, no Comms Lead) opens a draft, **then** no audience is selected, the status page option is unavailable, and UPD-M-08 is shown.

**UPD-US-04: Correct a mistake** (UPD-09, UPD-R-10)
- **Given** an update sent at 02:30 gave the wrong region, **when** Meera sends a correction, **then** a new update marked "Correction to the update sent at 02:30" goes to at least the same audiences, and the original is marked *Corrected* but not changed.

**UPD-US-05: Delivery fails** (UPD-08, UPD-R-11)
- **Given** the Teams channel for "Leadership" rejects an update, **when** 30 minutes of retries fail, **then** Meera and Priya receive N-12 with UPD-M-05, while email and Google Chat show *Delivered*.

**UPD-US-06: AI unavailable** (UPD-02, AI-P-07)
- **Given** the AI assistant is unavailable, **when** Meera selects **Draft update**, **then** she sees UPD-M-06 and the template opens, pre-filled with the stakeholder-facing title, affected services, current status and next due time.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| UPD-E-01 | The AI cannot produce a draft. | The template opens with known facts filled in (UPD-US-06). |
| UPD-E-02 | New timeline entries arrive after the draft was created. | The draft shows UPD-M-07 and offers to refresh it. Refreshing never discards human edits without confirmation. |
| UPD-E-03 | Severity changes while a draft is open. | The draft shows that the template and next due time have changed, and offers to update them. |
| UPD-E-04 | The Comms Lead is removed or deactivated mid-incident. | The IC is told and takes over updates (IR-R-05). Any draft is kept. |
| UPD-E-05 | The chosen audience has no working channel. | It cannot be selected, and an Admin is shown that its setup is incomplete. |
| UPD-E-06 | An incident is merged after updates were sent. | Its audiences are carried over to the surviving incident's next update (INC-R-11). |
| UPD-E-07 | An update is approved for an incident that is marked restricted a moment later. | The update has already gone to its chosen audiences, and the IC is warned (INC-M-07). It is removed from the status page at once. |

## 11. Messages

| ID | When | Wording |
|---|---|---|
| UPD-M-01 | AI draft label | "AI draft · {HH:mm}. Check every statement against the timeline. Nothing is sent until you approve it." |
| UPD-M-02 | Approve and send | "Send this update to {audiences} by {channels}, and to the status page? Sent updates can't be edited." |
| UPD-M-03 | Reminder | "The next {SEV} update for {INC-ref} is due at {HH:mm}. A draft is ready." |
| UPD-M-04 | Overdue | "Update overdue by {n} min." |
| UPD-M-05 | Delivery failed | "Couldn't deliver to {channel} for {audience} after {n} minutes of retries. Resend, or ask an Admin to check the channel." |
| UPD-M-06 | AI unavailable | "The AI assistant couldn't create a draft. We've opened the template with what IWR already knows." |
| UPD-M-07 | Stale draft | "There are {n} new timeline entries since this draft was created. Refresh the draft?" |
| UPD-M-08 | Restricted | "This incident is restricted. No audience is selected for you. Choose each one yourself." |
| UPD-M-09 | Safety warnings | "Check before sending: {n} possible issues (names, speculation or sensitive detail)." |

## 12. Notifications

This module triggers N-09, N-10, N-11 and N-12. Rows from the [§10.1 matrix](../../spec.md#101-matrix-event--recipient--channel):

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Status page |
|---|---|---|---|---|---|---|---|
| N-09 | Update due soon (with a ready draft) | Comms Lead, or IC if there is none | ● | ● | ● | ● | – |
| N-10 | Update overdue (repeats) | Comms Lead and IC | ● | ● | ● | ● | – |
| N-11 | Update approved and sent | Chosen audiences | – | ● | Ch | Ch | SP |
| | | Participants | ● | – | – | – | – |
| N-12 | Update delivery failed after retries | Comms Lead and IC | ● | ● | – | – | – |

Entries from the [§10.2 catalogue](../../spec.md#102-message-catalogue):

| ID | Purpose | Recipients | Essential content |
|---|---|---|---|
| N-09 | Prevent a late update | Comms Lead or IC | Due time, link straight to the ready draft |
| N-10 | Recover a missed update | Comms Lead and IC | Minutes overdue, link to the draft |
| N-11 | Inform stakeholders | Audiences, status page | Stakeholder-facing title, the four template parts (impact, current status, what we are doing, next update time), time sent. "Correction" marker when it is a correction. Never any names, notes or AI labels. |
| N-12 | Fix a failed delivery | Comms Lead and IC | Which audience and channel failed, link to resend |

Notification rules from §9.12 that apply:

| ID | Rule | How it applies |
|---|---|---|
| NTF-R-01 | A person gets one message per channel for any single event, however many roles they hold. | An IC who is also Comms Lead gets one N-09, N-10 or N-12 per channel (NTF-US-01). |
| NTF-R-02 | Urgent notifications (N-01, N-02, N-04, N-06, N-10) always go to every channel the person has. Nobody can turn them off. | N-10 cannot be turned off. |
| NTF-R-03 | For a restricted incident, email and chat messages contain only the incident reference, severity and a link. They never include the title or any details (PRV-07). | N-09, N-10 and N-12 for a restricted incident use NTF-M-02. For N-11 to chosen audiences, see UPD-OQ-01. |
| NTF-R-04 | Direct chat messages go only to people with a chat identity set (USR-R-08). | N-09, N-10 by chat only where the person has an identity. |
| NTF-R-05 | Deactivated users receive nothing. | A deactivated Comms Lead gets no reminders. |
| NTF-R-08 | Every email and chat message begins with the severity and reference, for example "[SEV1] INC-0042", followed by a short plain-language line. | Applies to N-09, N-10 and N-12. For N-11 to stakeholders, see UPD-OQ-02. |

Related, owned elsewhere: N-18 (a role became unfilled because the person was deactivated; tells the IC, UPD-E-04) and N-08 (severity or status changed).

## 13. Data, privacy and retention

**What this module holds**

| Data | Notes |
|---|---|
| Drafts (AI and hand-written), each edit, discarded drafts | Incident content; history kept (UPD-14) |
| Sent updates: title used, four parts, audiences, channels, approver and time, correction links | Incident content; never edited (UPD-R-10) |
| Delivery state per channel, retries and resends | Incident content and audit trail |
| Cadence: last sent, next due, reminders sent | Incident content |
| Safety warnings and title suggestions, and what people did with them | AI outputs (AI-P-10) |
| Ratings of drafts and checks | AI feedback |
| Audience email addresses and chat channels | Held by System settings; used here only to deliver approved updates (PRV-02) |

**Privacy rules that apply**

| ID | Rule |
|---|---|
| PRV-02 | Contact details are used only for IWR's notifications. |
| PRV-06 | The AI assistant reads only what §11.3 allows. |
| PRV-07 | Email and chat messages about a restricted incident contain only its reference, severity and a link (NTF-R-03). |
| PRV-08 | Stakeholders receive only approved updates. AI drafts never include people's names or sensitive detail (UPD-R-02), and the person approving makes the final check. |
| PRV-11 | Whether incident content may be processed by an AI service outside the company is an open question (OQ-21). AI features stay switched off until it is answered. |

**Retention**

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-01 | Incidents, with their timelines, summaries, tasks, updates, AI outputs and postmortems | 3 years after the incident reaches a final status | 1–7 years |
| RET-04 | In-app notifications (N-09 to N-12 in-app) | 90 days | 30–365 days |
| RET-07 | Audit trail | 7 years | 1–10 years |

Updates already delivered to stakeholders' email or chat are outside IWR and cannot be recalled (INC-R-15).

**Who may see what** (from [root §11.4](../../spec.md#114-who-may-see-what))

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Approved updates | ✓ | ✓ | ✓ | Those sent to them, and the status page |
| AI drafts and suggestions | For incidents they can see | ✓ | That incident only | – |
| Restricted incidents (and their updates and drafts) | Only if invited | ✓ | That incident only | – |
| Settings (audiences, templates) | – | ✓ | – | – |

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-02 | Speed | Timeline, task, status and role changes appear for everyone viewing within about 3 seconds, with up to 50 people viewing one incident. | Must | A sent update and its delivery status appear on the timeline for everyone within about 3 seconds. |
| QE-03 | Speed | An AI update draft appears within about 20 seconds of being requested. | Must | UPD-01, UPD-US-01. |
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | Draft edits are never lost; a dropped connection while editing keeps the text. |
| QE-13 | Reliability | If email or chat delivery fails, the war room, in-app notifications and status page keep working. If the AI fails, every job can still be done by hand (AI-P-07). | Must | UPD-R-11: a failed channel never holds up the others or the status page; UPD-E-01 for AI failure. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | The draft editor, audience chooser, confirmation and delivery status meet this level. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Drafting, choosing audiences and Approve and send work with the keyboard alone; opening the update draft has a shortcut (Should). |
| QE-16 | Accessibility | Severity and status are never shown by colour alone. They always carry a text label. | Must | Delivery states (Sending, Delivered, Failed) and the overdue marker carry text, not colour alone. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | UPD-M-02 names the audiences and channels; the template is pre-filled with known facts; update text is plain. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Due times, sent times and "next update" times are IST, 24-hour, and labelled IST for stakeholders (RK-12). |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | With 50 open incidents, each one's reminders and drafts still meet their times. |

## 15. Success metrics

| ID | Metric | Target | Goal | How this module feeds it |
|---|---|---|---|---|
| KPI-06 | Due SEV1–SEV2 updates sent on time | 90% or more | G-04 | Cadence and reminders (UPD-07, UPD-R-06, UPD-R-07). |
| KPI-07 | Updates that reached stakeholders without a recorded approval | 0, always | G-04 | UPD-R-04: every sent update records its approver and time. |
| KPI-12 | AI update drafts that end up sent, not discarded | 70% or more | G-04 | AI-F-02 outcomes. |
| KPI-14 | Restricted-incident content shown on the status page or sent to audiences nobody chose | 0, always | G-04 | UPD-R-05: no default audiences and no status page for restricted incidents; UPD-E-07. |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [05-incident-management](../05-incident-management/spec.md) | Needs: severity, status, restricted flag, who is IC and Comms Lead, merge effects, resolve, cancel and reopen events. Gives: the final update required before cancelling; the final "resolved" update. | INC-R-03, INC-R-09, INC-R-11, INC-R-12, INC-R-15, IR-R-05, LC-INC-07, LC-INC-08 |
| [06-war-room](../06-war-room/spec.md) | Gives: sent updates and delivery status as timeline events; the next-update due time and overdue time in the header. Needs: the timeline as the source of draft facts. | WR-01, WR-04 |
| [07-ai-situation-summary](../07-ai-situation-summary/spec.md) | Gives: sent updates as a summary source (SUM-R-01). The summary itself is never sent (SUM-R-07). Whether drafts respect corrected summary points is UPD-OQ-05. | SUM-R-01, SUM-R-07 |
| [09-status-page](../09-status-page/spec.md) | Gives: every sent update that includes the status page, the stakeholder-facing title, correction markers; removal when restricted. | UPD-06, UPD-R-05, UPD-R-09, UPD-R-11, UPD-E-07, STP-R-01, STP-R-02, STP-R-08 |
| [12-notifications](../12-notifications/spec.md) | Needs: delivery of N-09 to N-12 by in-app, email, Google Chat and Teams, one per person per channel per event, restricted-incident wording. | N-09, N-10, N-11, N-12, NTF-R-01, NTF-R-02, NTF-R-03, NTF-R-08 |
| [15-system-settings](../15-system-settings/spec.md) | Needs: audiences (and which severities and services they follow), templates, cadence, reminder and retry settings, AI on/off. | SET-02, SET-06, SET-08, SET-09, SET-11, SET-R-06, SET-R-07, SET-R-08, SET-R-14, SET-R-15, SET-R-16 |
| [03-service-catalog](../03-service-catalog/spec.md) | Needs: affected services, used for default audiences and draft facts. | UPD-R-05 |
| [02-users-and-roles](../02-users-and-roles/spec.md) | Needs: deactivation of a Comms Lead makes the role unfilled and tells the IC. | USR-R-05, N-18 |
| [14-audit-trail](../14-audit-trail/spec.md) | Gives: draft created (AI or by hand), edited, discarded, approved and sent (by whom), delivery status per channel, retries, corrections, AI checks, ratings. | AUD-01, AI-P-10 |
| [13-reports](../13-reports/spec.md) | Gives: cadence adherence and draft acceptance. | RPT-03, RPT-04, RPT-R-04 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-04 | While a lead role is unfilled, the IC can do what it does (the brief says this for update approval). |
| AS-08 | The first update is due one cadence interval after the incident was declared or acknowledged. |
| AS-10 | All staff have a company email address; some teams use Google Chat and some Microsoft Teams. |
| AS-12 | All stakeholders are company staff. |
| AS-13 | The AI knows only what is recorded in IWR. |
| OQ-13 | Do SEV1 updates need a second approver? Default: no, for this version (UPD-13 is Could). |
| OQ-14 | Allowed ranges for configurable values. Default: as proposed in §9.8. |
| OQ-15 | SEV3 due time after a status change, reminder lead time and overdue repeat. Default: due within 30 minutes; remind 5 minutes before; repeat every 15 minutes. |
| OQ-16 | How long failed deliveries are retried. Default: 30 minutes. |
| OQ-17 | Should an incident appear on the status page before its first approved update? Default: no. |
| OQ-21 | Outside AI processing. Until answered, AI stays off and updates are written from the template. |
| OQ-26 | Should the status page show severity? Default: no. |
| RK-02 | People trust AI output without checking it. Approval before anything is sent; KPI-12 monitored. |
| RK-07 | Notification fatigue. One message per event. |
| RK-09 | Outside AI processing not approved; everything can still be done by hand (AI-P-07). |
| RK-11 | Restricted information leaks. No default audiences (UPD-R-05), never on the status page; KPI-14 monitored. |
| RK-12 | Staff in other time zones misread times. Times are labelled IST. |

**New open questions (to be raised in root §14.2)**

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| UPD-OQ-01 | NTF-R-03 says email and chat messages about a restricted incident contain only the reference, severity and a link. Stakeholders have no account and cannot follow the link. Does an approved update for a restricted incident, sent to an explicitly chosen audience (N-11), carry its full content? | Yes. The approved update content goes in full to the audiences the Comms Lead (or IC) chose explicitly, because each one was chosen explicitly by a named person at approval. NTF-R-03 continues to apply to staff notifications (N-09, N-10, N-12). The in-app N-11 to participants is unaffected. | Security, Communications |
| UPD-OQ-02 | NTF-R-08 says every email and chat message begins with the severity and reference (for example "[SEV1] INC-0042"). Does this apply to updates sent to stakeholders (N-11), given that stakeholder wording must be plain (QE-19) and the status page does not show severity (OQ-26)? | Yes for email and chat, as NTF-R-08 says, followed by the stakeholder-facing title. The status page is unaffected (OQ-26). | Communications |
| UPD-OQ-03 | What does the draft screen say when AI is turned off (not merely unavailable), and when the safety check (AI-F-06) is unavailable or off? The root gives no message ID for either. | AI off: the template opens pre-filled with "AI assistance is turned off. We've opened the template with what IWR already knows." Check unavailable: "The safety check is unavailable. Check for names, speculation and sensitive detail yourself before sending." Neither blocks sending. | Communications |
| UPD-OQ-04 | UPD-R-13 shows safety warnings again at approval, while AI-P-08 says a dismissed suggestion is not offered again. If the person dismissed a warning while editing, is it shown again at approval? | At approval, every warning that still applies to the current text is listed; ones the person already dismissed are listed as "reviewed" rather than as new. A dismissed warning is not raised again on unchanged text. | Communications |
| UPD-OQ-05 | Should an AI draft take into account a point in the situation summary that the IC or Scribe corrected (SUM-R-04)? Corrected summary points are not in the list of what the AI reads (§11.3). | Yes. A corrected summary point is a person's statement about the incident; the draft must not contradict it and cites it as a source. §11.3 would list corrected summary points. | Product owner |
| UPD-OQ-06 | For SEV3 ("on each status change"): does declaring an incident create a due update, does acknowledging count as a status change, and which due time applies when several status changes happen before an update is sent? | Declaring creates no due update. Acknowledging (Triggered to Investigating) counts as a status change. Each status change sets a due time 30 minutes later (OQ-15); while one is unmet, a later change does not move it, and one sent update meets all of them. | Communications |
| UPD-OQ-07 | N-09 comes "with a ready draft". If a draft (AI or hand-written) is already in progress, or AI is off, what is the ready draft? | If a draft is in progress, the reminder links to it and no new AI draft replaces it (UPD-R-12, LC-UPD-01). If none exists and AI is on, a new AI draft is prepared. If AI is off or unavailable, the reminder links to the pre-filled template (UPD-E-01). | Communications |
| UPD-OQ-08 | When a non-restricted incident is merged into a restricted one (allowed after a warning, INC-R-10), its audiences are carried over to the surviving incident's next update (INC-R-11, UPD-E-06). This conflicts with "restricted incidents have no default audiences" (UPD-R-05) and risks KPI-14. | When the surviving incident is restricted, carried-over audiences are listed as suggestions but not selected; each must be chosen explicitly, and UPD-M-08 is shown. | Security, Communications |
| UPD-OQ-09 | Does resending to a failed channel (UPD-R-11) need a new approval? | No. A resend repeats the already approved update, unchanged, to the same audience and channel. Who resent it and when is recorded. Nothing new can be added on resend. | Communications |
| UPD-OQ-10 | If a severity change recalculates the due time (UPD-R-06) to a time already past (for example SEV2 last sent 02:30, upgraded to SEV1 at 03:10, so due 03:00), is the update overdue at once? | Yes: the update is shown as overdue from the recalculated due time and N-10 is sent at once, as a literal reading of UPD-R-06. | Communications |
| UPD-OQ-11 | When the cadence restarts after a reopen (UPD-R-08, INC-R-12), from what time is the next update due? | One interval after the reopen (for SEV3, 30 minutes after the reopen, which is a status change). | Communications |
| UPD-OQ-12 | For an incident that is not restricted, is the status page selected by default, can it be deselected, and how does UPD-M-02 read when it is deselected? | Selected by default and can be deselected (LC-UPD-03 allows "at least one audience or the status page"). When deselected, UPD-M-02 leaves out ", and to the status page". | Communications |
