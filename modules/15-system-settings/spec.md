# System settings (`SET`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.15 System settings (`SET`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.15](../../spec.md#915-system-settings-set). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

Root purpose: *"To let Admins tune IWR to how the company works, within safe limits."*

The response problems in [§2](../../spec.md#2-problem-statement) are partly about timing and consistency: alerts nobody picks up, updates that go out late or in inconsistent wording, postmortems written days later or not at all. System settings is where Admins set the values that drive those timings and wordings for the whole company: the severity definitions people read when choosing a severity, how long an alert can wait before escalation, when an alert flood is grouped, how often stakeholder updates are due, the template every update follows, who the stakeholder audiences are, when postmortems are due, how long data is kept, and whether AI features are on. Every value has a safe range, every change is recorded, and a change reaches open incidents from their next calculation without disturbing what has already happened.

The module serves:

- **G-01**: acknowledgement timeouts and reminders make sure an unowned alert is escalated (KPI-02).
- **G-04**: update cadences, templates and audiences make stakeholder updates predictable and consistent (KPI-06, KPI-14).
- **G-06**: the postmortem due period and the holiday list set when postmortems are due (KPI-09).
- **G-03**, **G-04**, **G-05**: the AI switch decides whether AI summaries, drafts and suggestions are offered (KPI-05, KPI-11, KPI-12), while all work can still be done by hand (AI-P-07).

## 2. Scope

**In this module**

- Severity definitions (SET-01, SET-R-01).
- Update cadences, reminder lead time, overdue repeat and delivery retry period (SET-02, SET-R-06 to SET-R-08).
- Acknowledgement timeouts, reminder interval and alert flood thresholds (SET-03, SET-04, SET-R-02 to SET-R-05).
- Postmortem due period and the company holiday list (SET-05, SET-10, SET-R-09).
- Stakeholder audiences and update templates (SET-06, SET-09, SET-R-15, SET-R-16).
- Retention periods (SET-07, SET-R-10).
- Turning AI features off and on, for all of IWR and individually (SET-08, SET-11, SET-R-11, SET-R-14).

**Not in this module**

| Not here | Where it lives |
|---|---|
| Users and account roles | [02-users-and-roles](../02-users-and-roles/spec.md) |
| Services, owners and escalation contacts | [03-service-catalog](../03-service-catalog/spec.md) |
| Alert sources and matching rules | [04-alert-intake](../04-alert-intake/spec.md) (ALR-01, ALR-09) |
| Applying cadences, reminders and templates to an incident's updates | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) (UPD-R-06, UPD-R-07, UPD-R-11) |
| Applying timeouts and flood grouping to alerts | [04-alert-intake](../04-alert-intake/spec.md) (ALR-R-04, ALR-R-05, ALR-R-07) |
| Counting postmortem due dates and reminders | [11-postmortem](../11-postmortem/spec.md) (PM-R-05, PM-R-10) |
| Deleting data when a retention period ends | Each module that holds the data, under §11.5 |
| Personal notification choices | [12-notifications](../12-notifications/spec.md) (NTF-07) |
| Values fixed by the brief: the reopen window (72 hours), the status page's resolved list (7 days), the account lock (5 attempts, 15 minutes) and the password reset link validity (30 minutes) | Not configurable. See [05-incident-management](../05-incident-management/spec.md), [09-status-page](../09-status-page/spec.md) and [01-auth](../01-auth/spec.md). |
| More than one time zone or language | Not in this version (NG-12, Later). |
| More than one organisation | Never (NG-13). |

## 3. Users and permissions

**Users.** Admins.

| Action | Member | Admin | Stakeholder | Source |
|---|---|---|---|---|
| View or change any setting in this module | – | ✓ | – | AR-02, §11.4 ("Settings") |
| Read the severity definitions when choosing a severity | ✓ | ✓ | – | INC-02, INC-R-02 |
| Use the update template for the incident's severity when writing an update | Comms Lead, or IC if there is none (UPD-R-01) | As IC only | – | UPD-03 |
| Receive updates as a member of an audience | Only if on an audience list; gives no extra access | Same | ✓ | §5.1, UPD-05 |

No row of the [§5.3 permission table](../../spec.md#53-who-can-do-what-in-an-incident) belongs to this module: settings are not incident actions. Incident roles (IC, Comms Lead and others) give no access to settings.

**Role rules that apply here**

| ID | Rule (as in root) |
|---|---|
| AR-02 | Admin: manages stakeholder audiences and their chat channels, update templates, severity definitions and cadences, system settings and the audit trail. |
| AR-01 | Member: cannot change settings. A Member on an audience list gains no extra access to IWR (§5.1). |

## 4. Terms used

Copied verbatim from the [root glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **Acknowledgement timeout** | How long a Triggered incident can wait without being acknowledged before escalation contacts and Admins are notified. The default is 5 minutes for SEV1–SEV2 and 15 minutes for SEV3–SEV4. |
| **AI draft** | Text written by the AI assistant (a status update or postmortem) that a person must review before it is used. |
| **AI suggestion** | Something the AI assistant proposes, such as a task with a suggested owner. A person must accept it before it has any effect. |
| **Alert flood** | More alerts from one alert source in a short time than the grouping threshold allows (by default, more than 10 within 5 minutes). |
| **Audience (stakeholder audience)** | A named group of stakeholders set up by an Admin, such as "Leadership" or "Customer Success". It is reached through email addresses and/or a Google Chat space or Microsoft Teams channel. |
| **Business day** | Monday to Friday, excluding company holidays (OQ-12), in IST. |
| **Open incident** | An incident in Triggered, Investigating, Identified or Monitoring. Resolved incidents are not open, but they are not final either. |
| **Postmortem** | A written, blameless account of an incident: what happened, its impact, why it happened, how the response went and what will change. |
| **Severity** | How serious an incident is, from SEV1 (most serious) to SEV4 (least serious). |
| **Situation summary** | The AI-maintained "what we know so far" for an incident: impact, affected services, current hypothesis, what has been tried, what is next and open questions. |
| **Stakeholder** | Someone outside the response who needs to know about the incident, such as leadership, customer support or account managers. Stakeholders do not need an IWR account. |
| **Status update** | A message to stakeholders about an incident. Before it is sent, it must be approved by a person. |
| **Update cadence** | How often a status update is due for each severity. |

## 5. Lifecycle

None owned. Settings change the timings used by lifecycles owned elsewhere: acknowledgement timeouts for Triggered incidents ([04-alert-intake](../04-alert-intake/spec.md), LC-INC-03), update cadence for the status update lifecycle ([08-stakeholder-updates](../08-stakeholder-updates/spec.md), §7.3) and the postmortem due period ([11-postmortem](../11-postmortem/spec.md), §7.5). The 72-hour reopen window (LC-INC-10, LC-INC-12) is fixed and is not a setting.

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| SET-01 | Edit the severity definitions. | Must |
| SET-02 | Set the update cadence for each severity. | Must |
| SET-03 | Set the acknowledgement timeouts and reminder interval. | Must |
| SET-04 | Set the alert flood thresholds. | Must |
| SET-05 | Set the postmortem due period. | Must |
| SET-06 | Manage stakeholder audiences: name, email addresses and/or chat channels, and the severities and services they follow. | Must |
| SET-07 | Set retention periods (§11.5). | Must |
| SET-08 | Turn AI features off and on, for all of IWR. | Must |
| SET-09 | Manage the update template for each severity. | Must |
| SET-10 | Maintain the company holiday list used to count business days. | Should *(proposed, OQ-12)* |
| SET-11 | Turn individual AI features off and on. | Should *(proposed)* |

## 7. Business rules

**Severity definitions (draft wording, OQ-01)**

| Severity | Draft definition shown when choosing |
|---|---|
| **SEV1: Critical** | A critical service is down or unusable for most users, data is being lost or corrupted, or a security breach is in progress. Needs an immediate, all-hands response. |
| **SEV2: Major** | A critical or important service is badly degraded, or a significant group of users is affected, with no reasonable workaround. |
| **SEV3: Minor** | Limited impact. A standard service is affected, a small group of users is affected, or a workaround exists. |
| **SEV4: Low** | No current user impact, but a risk that needs attention, such as lost redundancy or an early warning sign. |

**Business rules: settings, defaults and ranges**

| ID | Setting | Default | Allowed range |
|---|---|---|---|
| SET-R-01 | Severity definitions | As above | Free text, 1–4 short sentences each |
| SET-R-02 | Acknowledgement timeout, SEV1–SEV2 | 5 min | 1–30 min *(range proposed)* |
| SET-R-03 | Acknowledgement timeout, SEV3–SEV4 | 15 min | 5–120 min *(range proposed)* |
| SET-R-04 | Unacknowledged reminder interval | 5 min *(proposed)* | 1–30 min |
| SET-R-05 | Alert flood threshold and window | More than 10 alerts in 5 min | 3–100 alerts; 1–60 min *(ranges proposed)* |
| SET-R-06 | Update cadence | SEV1 30 min; SEV2 60 min; SEV3 on each status change; SEV4 none | See UPD-R-06 |
| SET-R-07 | Update reminder lead time and overdue repeat | 5 min; 15 min *(proposed)* | 1–15 min; 5–60 min |
| SET-R-08 | Update delivery retry period | 30 min *(proposed)* | 5–120 min |
| SET-R-09 | Postmortem due period | 5 business days | 1–20 business days |
| SET-R-10 | Retention periods | See §11.5 | See §11.5 |
| SET-R-11 | AI features | On | On / Off |

Some values are fixed by the brief and cannot be configured: the reopen window (72 hours), the status page's resolved list (7 days), the account lock (5 attempts, 15 minutes) and the password reset link validity (30 minutes).

| ID | Rule |
|---|---|
| SET-R-12 | A setting change applies to open incidents from their next calculation, for example the next due update or the next reminder. A change to the postmortem due period applies only to incidents resolved after the change. |
| SET-R-13 | Every settings change is recorded with its before and after values (AUD-01). |
| SET-R-14 | Turning AI off takes effect everywhere within 60 seconds. Every AI panel then shows that AI is off and offers the manual way (AI-P-07). Existing AI outputs keep their labels. |
| SET-R-15 | An audience must have at least one email address or chat channel. An audience in use by an open incident can be edited, but it cannot be removed until no open incident uses it. |
| SET-R-16 | An update template must contain the four parts in UPD-03. Admins can change the wording within each part. |

**Notes**

- The ranges referred to by SET-R-06 and SET-R-10 are, verbatim from the root:
  - UPD-R-06 (cadence): SEV1: 10–120 min; SEV2: 15–240 min; SEV3: on status change, or every 30–480 min; SEV4: none, or every 60–1440 min *(ranges proposed, OQ-14)*.
  - §11.5 (retention): see section 13 of this document.
- SET-R-02 to SET-R-05 are the same values as ALR-R-04, ALR-R-05 and ALR-R-07. SET-R-07 is the same value as UPD-R-07, SET-R-08 as UPD-R-11, and SET-R-09 as PM-R-05.
- SET-US-01 shows how SET-R-12 recalculates: the next due time is the last sent update plus the new interval.
- The four template parts in UPD-03 are: **impact**, **current status**, **what we are doing**, **next update time**.
- SET-06 audiences supply the default audiences for each update: all audiences set up for the incident's severity plus all audiences set up for any of its affected services. Restricted incidents have no default audiences (UPD-R-05).
- SET-10 holidays are used wherever business days are counted: the postmortem due period (SET-R-09), its reminders (PM-R-10, N-21) and the "Business day" definition.

## 8. AI behaviour

This module has no AI feature of its own. It owns the switch that turns AI features off and on (SET-08, SET-11, SET-R-11, SET-R-14), and it holds two things the AI reads: the severity definitions and the update templates ([§11.3](../../spec.md#113-what-the-ai-assistant-reads-and-never-reads)). The AI never reads any other setting.

**What turning AI off means for each AI feature** (from [§8.2](../../spec.md#82-ai-features-at-a-glance), "When it is unavailable")

| ID | Feature | When AI is off |
|---|---|---|
| AI-F-01 | Situation summary | The panel says so and the IC or Scribe writes the summary by hand (SUM-E-02). With AI turned off, the panel shows SUM-M-03. |
| AI-F-02 | Status update draft | The template opens pre-filled with known facts such as services, status and next update time (UPD-E-01). |
| AI-F-03 | Task suggestions | Tasks are created by hand. |
| AI-F-04 | Postmortem draft | The blank postmortem template is used. |
| AI-F-05 | Blame-language check | No flags are shown, and the page says the check is unavailable. |
| AI-F-06 | Update safety check *(proposed)* | The page says the check is unavailable. |

**Principles that apply**

| ID | How it applies here |
|---|---|
| AI-P-01 | Turning AI on never lets the AI act by itself; it only makes drafts and suggestions available again. |
| AI-P-02 | Existing AI outputs keep their labels when AI is turned off (SET-R-14). |
| AI-P-07 | **Graceful without AI.** If the AI is unavailable or turned off, every job can still be done by hand. The screen says so plainly, and nothing blocks the response. |
| AI-P-10 | Turning AI off or on is a settings change, recorded with before and after values (SET-R-13). |

**Outside AI processing.** PRV-11: whether incident content may be processed by an AI service outside the company is an open question (OQ-21), and AI features stay switched off until it is answered. This is in tension with the SET-R-11 default of "On"; see SET-OQ-01.

## 9. User stories

**SET-US-01: Tighten SEV1 cadence** (SET-02, SET-R-12)
- **Given** an open SEV1 had its last update at 10:00 and the cadence is 30 minutes, **when** Neha changes it to 20 minutes at 10:05, **then** the next update for that incident is due at 10:20.

**SET-US-02: Switch AI off** (SET-08, SET-R-14)
- **Given** AI features are on, **when** Neha switches them off, **then** within 60 seconds every war room shows the AI-off message, and all jobs continue by hand.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| SET-E-01 | A value outside its allowed range is entered. | It is refused, and the allowed range is shown (SET-M-01). |
| SET-E-02 | AI is switched off while a draft is being generated. | The generation stops, and the person sees the template (UPD-E-01). |

Related edge case owned elsewhere: UPD-E-05 (an audience with no working channel cannot be selected, and an Admin is shown that its setup is incomplete).

## 11. Messages

| ID | When | Wording |
|---|---|---|
| SET-M-01 | Out of range | "Choose a value between {min} and {max}." |
| SET-M-02 | AI off confirmation | "Turn off AI features for everyone? Summaries, drafts and suggestions will stop within a minute. Everything can still be done by hand." |

Related message owned elsewhere: SUM-M-03 "AI assistance is turned off. The IC or Scribe can keep this summary up to date by hand." (the AI-off message shown in every war room's summary panel).

## 12. Notifications

This module sends no notification of its own. Its settings decide when, and to whom, other modules' notifications go ([§10.1](../../spec.md#101-matrix-event--recipient--channel)):

| ID | Event | Recipient | Setting that governs it |
|---|---|---|---|
| N-02 | Not acknowledged within the timeout (repeats) | Escalation contacts of the service and all Admins | SET-R-02, SET-R-03 (when it is first sent), SET-R-04 (how often it repeats) |
| N-09 | Update due soon (with a ready draft) | Comms Lead, or IC if there is none | SET-R-06 (when updates are due), SET-R-07 (lead time) |
| N-10 | Update overdue (repeats) | Comms Lead and IC | SET-R-06, SET-R-07 (overdue repeat) |
| N-11 | Update approved and sent | Chosen audiences (email, Google Chat, Teams, status page); participants (in-app) | SET-06 (audiences, their channels and the default audiences for each severity and service) |
| N-12 | Update delivery failed after retries | Comms Lead and IC | SET-R-08 (retry period) |
| N-21 | Postmortem due in 1 business day, or overdue (repeats each business day) | Owner and IC. Admins too when overdue. | SET-R-09 (due period), SET-10 (holidays that are not business days) |

## 13. Data, privacy and retention

**What this module holds:** severity definitions, update templates, timing values, AI switch settings, the holiday list, and stakeholder audiences with their names, email addresses, chat channels and the severities and services they follow.

| ID | Rule (as in root) | How it applies here |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | Audience contact details are held "to deliver approved updates" (§11.1). |
| PRV-02 | Contact details are used only for IWR's notifications. | Audience email addresses and chat channels are used only to deliver approved updates. |
| PRV-06 | The AI assistant reads only what §11.3 allows. | The AI reads the severity definitions and update templates, and no other setting. |
| PRV-11 | Whether incident content may be processed by an AI service outside the company is an open question (OQ-21). AI features stay switched off until it is answered. | The AI switch must stay off until OQ-21 is answered (see SET-OQ-01). |

**Who may see what** ([§11.4](../../spec.md#114-who-may-see-what))

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Settings | – | ✓ | – | – |

**Retention periods set here** (SET-07, [§11.5](../../spec.md#115-retention)). All periods are proposed defaults (OQ-22) and can be configured within the ranges shown. When a period ends, the content is permanently deleted. Audit records keep who did what and when, but not the deleted content (AUD-R-03).

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-01 | Incidents, with their timelines, summaries, tasks, updates, AI outputs and postmortems | 3 years after the incident reaches a final status | 1–7 years |
| RET-02 | Follow-up actions | 3 years after they are done or cancelled | 1–7 years |
| RET-03 | Raw alert content, including refused alerts | 1 year | 90 days–3 years |
| RET-04 | In-app notifications | 90 days | 30–365 days |
| RET-05 | Sign-in records | 1 year | 90 days–3 years |
| RET-06 | A deactivated user's chat identities | Removed 90 days after deactivation. Name and email are kept for attribution while referenced. | 30–365 days |
| RET-07 | Audit trail | 7 years | 1–10 years |
| RET-08 | Presence | Not kept | – |
| RET-09 | Report exports | Not kept by IWR. Only the record that an export happened is kept (RET-07). | – |

**Recorded actions:** every settings change, with before and after values (SET-R-13, AUD-01 "Administration": "Users, service catalog, alert sources, audiences, templates and settings: every change, with before and after values").

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | A saved setting is never lost; a half-edited template or definition survives a short interruption. |
| QE-13 | Reliability | If email or chat delivery fails, the war room, in-app notifications and status page keep working. If the AI fails, every job can still be done by hand (AI-P-07). | Must | With AI turned off, all work can still be done by hand. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | The settings pages meet WCAG 2.1 AA, including the out-of-range message. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Every setting can be changed with the keyboard alone. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | Turning AI off needs SET-M-02, which says exactly what will happen; template wording that reaches stakeholders is plain. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Holiday dates and the times of settings changes use the IST format. |

## 15. Success metrics

| ID | Metric | Target | Goal | How this module feeds it |
|---|---|---|---|---|
| KPI-02 | Median time to acknowledge, alert-created incidents | SEV1–SEV2: 5 min or less; SEV3–SEV4: 15 min or less | G-01 | Acknowledgement timeouts and reminders. |
| KPI-06 | Due SEV1–SEV2 updates sent on time | 90% or more | G-04 | Cadences and reminder lead time define "due" and "on time". |
| KPI-09 | SEV1–SEV2 incidents with a published postmortem; published on time | 100%; 80% or more | G-06 | The due period and holiday list define "on time". |
| KPI-05, KPI-11, KPI-12 | Summary rated helpful; task suggestions accepted; update drafts sent | 70%; 60%; 70% or more | G-03, G-05, G-04 | Measurable only while AI features are on. |
| KPI-14 | Restricted-incident content shown on the status page or sent to audiences nobody chose | 0, always | G-04 | Audiences and their channels are defined here. |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [01-auth](../01-auth/spec.md) | The account lock and reset link validity are fixed, not settings. | AUTH-R-01, AUTH-R-04 |
| [03-service-catalog](../03-service-catalog/spec.md) | Needs: services that audiences can follow. | SET-06, SVC-02 |
| [04-alert-intake](../04-alert-intake/spec.md) | Gives: acknowledgement timeouts, reminder interval, flood threshold and window. | ALR-R-04, ALR-R-05, ALR-R-07 |
| [05-incident-management](../05-incident-management/spec.md) | Gives: severity definitions shown when choosing severity. The reopen window is fixed. | INC-02, INC-R-02, INC-R-12 |
| [07-ai-situation-summary](../07-ai-situation-summary/spec.md) | Gives: the AI switch; the summary shows SUM-M-03 when AI is off. | SUM-07, SUM-M-03 |
| [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | Gives: cadences, reminder timings, retry period, templates, audiences, the AI switch. | UPD-03, UPD-05, UPD-R-05, UPD-R-06, UPD-R-07, UPD-R-11, UPD-E-01, UPD-E-05 |
| [09-status-page](../09-status-page/spec.md) | The 7-day resolved list is fixed. | STP-R-05 |
| [10-tasks](../10-tasks/spec.md) | Gives: the AI switch for task suggestions. | TSK-E-06 |
| [11-postmortem](../11-postmortem/spec.md) | Gives: due period, holiday list, AI switch for drafts and the blame check. | PM-R-05, PM-R-10, PM-E-05 |
| [12-notifications](../12-notifications/spec.md) | Its notifications are timed by these settings. | N-02, N-09, N-10, N-11, N-12, N-21 |
| [13-reports](../13-reports/spec.md) | Cadence adherence and postmortem timeliness are measured against these settings. | RPT-03, RPT-05 |
| [14-audit-trail](../14-audit-trail/spec.md) | Needs: every settings change recorded with before and after values. | AUD-01 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-08 | The first update is due one cadence interval after the incident was declared or acknowledged. |
| OQ-01 | Exact wording of the SEV1–SEV4 definitions: the draft above is used until decided. |
| OQ-06 | Unacknowledged reminders repeat every 5 minutes by default. |
| OQ-12 | Business days are Monday to Friday in IST, excluding a company holiday list kept by Admins. |
| OQ-14 | Allowed ranges for configurable values are as proposed in §9.4, §9.8 and §9.15. |
| OQ-15 | SEV3 update due within 30 minutes of a status change; remind 5 minutes before; repeat every 15 minutes when overdue. |
| OQ-16 | Failed update deliveries are retried for 30 minutes. |
| OQ-21 | Outside AI processing only under a company agreement; AI stays off until confirmed. |
| OQ-22 | Retention periods as in §11.5. |
| RK-08 | Only one Admin, and they are unavailable: nobody can fix setup. |
| RK-09 | Outside AI processing not approved: AI unavailable at launch; all work can be done by hand. |

**New open questions** (to be raised in root §14.2)

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| SET-OQ-01 | SET-R-11 gives AI features a default of "On", but PRV-11 and OQ-21 say AI features stay switched off until outside AI processing is approved. Which applies at launch? | AI features start Off at launch. An Admin switches them on once OQ-21 is answered; "On" is the normal state after that. | Security, Legal |
| SET-OQ-02 | Under SET-R-12, what happens when a new value makes the next due time already past (for example, the SEV1 cadence is cut to 10 minutes when the last update was 15 minutes ago, or an acknowledgement timeout is cut below how long an incident has already waited)? | The due time is the last event plus the new value, as in SET-US-01. If that time has passed, the update is overdue at once (N-10) or the escalation is sent at once (N-02). | SRE manager, Communications |
| SET-OQ-03 | SET-R-01 allows "1–4 short sentences". How is "short" checked? | 1–4 sentences, at most 400 characters per severity, never empty. | Engineering leadership |
| SET-OQ-04 | How do the switch for all of IWR (SET-08) and the individual switches (SET-11) interact? | Turning all AI off turns every feature off. Turning it back on restores each feature's own setting. Individual changes also take effect within 60 seconds. | SRE manager |
| SET-OQ-05 | Only the summary has an agreed "AI turned off" message (SUM-M-03). What do the update, task and postmortem panels say when AI is turned off (UPD-M-06 says the AI "couldn't" create a draft)? | Each panel shows a plain line in the style of SUM-M-03, saying AI assistance is turned off and naming the manual way. Wording is agreed in the owning modules. | Communications |
| SET-OQ-06 | When a retention period is shortened, is data already older than the new period deleted? | Yes, after a confirmation that says exactly what will be permanently deleted (QE-19). The change is recorded with before and after values. | Legal, Security |
| SET-OQ-07 | When is an audience "in use by an open incident" (SET-R-15)? | When it was chosen for an update sent for an open incident, or is chosen on the draft in progress for one. Being a default audience for a severity or service alone does not count. | Communications |
| SET-OQ-08 | When the holiday list changes, are postmortem due dates already shown recalculated? | No. Holiday changes apply to due dates calculated after the change, in the same way as SET-R-12 treats the due period. | Operations |
| SET-OQ-09 | SET-R-14 covers turning AI off. How quickly does turning it back on take effect, and what happens to panels being filled in by hand? | Within 60 seconds. Hand-written content is kept; the AI never overwrites it without a person confirming (as SUM-R-04 and PM-R-04). | SRE manager |
| SET-OQ-10 | Can an audience follow no severity and no service? | Yes. It is never a default audience, but the Comms Lead can still choose it. | Communications |
| SET-OQ-11 | Does a template change affect an update draft already in progress? | No. It applies to drafts started after the change. | Communications |
