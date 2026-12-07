# Audit trail (`AUD`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.14 Audit trail (`AUD`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.14](../../spec.md#914-audit-trail-aud). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

Root purpose: *"To provide a complete, trustworthy record of who did what and when, for accountability and investigation."*

When something goes wrong in a response (an update reached stakeholders with the wrong wording, a severity was lowered too early, a restricted incident was opened by someone unexpected), managers need to find out exactly what happened without relying on memory or chat threads (root §2.1). The audit trail is that record. It covers every action people take in IWR, every action IWR takes by itself, every alert source event that creates or is refused, every AI output and what a person did with it, and every export. Records can only be added, and any tampering can be detected, so the record can be trusted.

This module serves:

- **G-04** (nothing reaches stakeholders without a person's approval): every update shows who approved and sent it (KPI-07 is measured from these records).
- **G-01** and **G-05**: who held command and who owned each task is always provable after the fact.
- The AI principle **AI-P-10**: every AI output, and whether a person accepted, edited or dismissed it, is recorded.
- Admins' need for "evidence for improvement" (AR-02).

## 2. Scope

**In this module**

- Recording every event listed in "What is recorded" (AUD-01, §6 below).
- Keeping records add-only and tamper-evident (AUD-02, AUD-R-02).
- Searching, filtering and exporting the record (AUD-03, AUD-04).
- Letting Admins check that the trail is intact, and telling all Admins if it is not (AUD-05, N-29).
- How redaction and retention appear in the record (AUD-R-03, AUD-R-04, AUD-R-05).

**Not in this module**

| Not here | Where it lives |
|---|---|
| Doing the redaction itself | [06 War room](../06-war-room/spec.md) (WR-15, WR-R-11) |
| The edit history shown on a timeline entry ("View history") | [06 War room](../06-war-room/spec.md) (WR-M-03). The audit trail records each version but is not the place people read a note's history. |
| Reports of response times, cadence, AI acceptance and postmortem completion | [13 Reports](../13-reports/spec.md). Reports are built from incident data; their exports are recorded here (RPT-R-05). |
| Setting the audit retention period | [15 System settings](../15-system-settings/spec.md) (SET-07, RET-07) |
| Each module's decision about *what* it records | The owning module, for example AUTH-R-10, SUM-R-09, SET-R-13. This module guarantees how every record is kept. |
| Showing people their own sign-in activity | [01 Sign-in and accounts](../01-auth/spec.md) (AUTH-09), from sign-in records, not from the audit trail |

## 3. Users and permissions

Root: *"Admins."*

| Action | Member (AR-01) | Admin (AR-02) | Stakeholder (AR-03) | Source |
|---|---|---|---|---|
| Search and filter the audit trail | – | ✓ | – | AUD-03, §11.4, §11.6 |
| Export audit-trail search results | – | ✓ | – | AUD-04, §11.6 |
| Run an integrity check | – | ✓ | – | AUD-05 |
| Be told of an integrity problem | – | ✓ (all Admins) | – | AUD-05, N-29 |
| Change or remove a record | – | – | – | AUD-R-02, AUD-E-01 |

Every person's actions are recorded, whatever their role. Holding an incident role (even IC) gives no access to the audit trail. Only Admins see it, and Admins can see every restricted incident (AR-02).

**Rows of the root [§5.3 table](../../spec.md#53-who-can-do-what-in-an-incident) that this module depends on:** every row, because every action in that table is recorded. In particular:

| Action | IC | Tech/Ops Lead | Comms Lead | Scribe | Responder | Viewer | Admin |
|---|---|---|---|---|---|---|---|
| Mark restricted, invite people to a restricted incident | ✓ | – | – | – | – | – | ✓ |
| Request, edit and approve stakeholder updates; choose audiences | only if no Comms Lead | – | ✓ | – | – | – | as IC only |

Opening a restricted incident is recorded for whoever opens it (Access, below), and approval of every update is recorded with the approver's name.

## 4. Terms used

Copied from the root [glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **AI draft** | Text written by the AI assistant (a status update or postmortem) that a person must review before it is used. |
| **AI suggestion** | Something the AI assistant proposes, such as a task with a suggested owner. A person must accept it before it has any effect. |
| **Alert source** | A monitoring tool that an Admin has connected to IWR so that its alerts arrive automatically. |
| **Approval** | A named person's explicit decision that a status update may be sent. Nothing reaches stakeholders without it. |
| **Audit trail** | The permanent record of who did what in IWR and when. |
| **IST** | Indian Standard Time, the only time zone IWR uses. |
| **Redaction** | An Admin permanently removing sensitive content (such as a password pasted by mistake) from an incident, while a record shows that a redaction took place *(proposed)*. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Timeline entry** | One item on the timeline: a note, a link, an alert, or a system event such as a status change, role change, update sent or task created. |

## 5. Lifecycle

None owned; see root [§7](../../spec.md#7-the-incident-lifecycle). Every lifecycle move in §7 is recorded here (root §7.2: *"Every move appears on the timeline and is recorded in the audit trail."*).

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| AUD-01 | Record every event listed in the table below. | Must |
| AUD-02 | Records can only be added. They can never be changed or removed, and any tampering can be detected. | Must |
| AUD-03 | Search and filter by person, action, incident, item and date range. | Must |
| AUD-04 | Export search results. The export itself is recorded. | Must |
| AUD-05 | Let Admins check that the trail is intact. If tampering is detected, all Admins are told. | Should *(proposed)* |

**What is recorded** (root table, verbatim)

| Area | Events |
|---|---|
| Sign-in | Successful sign-in, failed attempt, lock, sign-in link requested and used, password reset requested and completed, invitation sent and accepted, sign-out, sessions ended by deactivation |
| Incidents | Declared, created from alert, acknowledged, dismissed, every status and severity change (with reason), title and description edits, services added or removed, restricted on or off, people invited or removed, merged, cancelled, reopened, linked, closed |
| Roles | Assigned, removed, IC handover offered, accepted, declined or withdrawn, Admin takeover, pages and their responses |
| Timeline | Every entry added, edited (each version), withdrawn, pinned, unpinned, tagged and redacted |
| Tasks and follow-up actions | Created, assigned, reassigned, status changed, converted |
| Updates | Draft created (AI or by hand), edited, discarded, approved and sent (by whom), delivery status per channel, retries, corrections |
| Postmortems | Generated, edited, owner changed, reviewers named, comments, blame flags raised, accepted or dismissed, published, addenda, exported |
| AI | Every AI output (summary refresh, draft, suggestion, flag, check), and whether a person accepted, edited, dismissed or corrected it. Helpful and not-helpful ratings. |
| Administration | Users, service catalog, alert sources, audiences, templates and settings: every change, with before and after values. Alerts refused. |
| Access *(proposed)* | Opening a restricted incident |
| Exports | Every export of reports, postmortems and the audit trail |

**Notes:** Other modules point to this table from their own rules: AUTH-R-10 (sign-in), ALR-R-02 (alerts refused), SUM-R-09 (summary refreshes and corrections), WR-R-11 (redactions), PM-R-12 (postmortem exports), RPT-R-05 (report exports), SET-R-13 (settings changes), AI-P-10 (AI outputs).

## 7. Business rules

The root table for this module has no Default or Configurable columns.

| ID | Rule |
|---|---|
| AUD-R-01 | Each record states who (a person, "IWR", or an alert source), what, which item and when (IST, to the second), plus before and after values for changes. |
| AUD-R-02 | Nobody, including Admins, can change or remove a record. Any attempt to tamper can be detected. |
| AUD-R-03 | Audit records refer to timeline content rather than copying it, so that a redaction really removes sensitive content *(proposed)*. |
| AUD-R-04 | A redaction is recorded with who, when, which entry and the reason. The removed content is not recorded. |
| AUD-R-05 | Audit records are kept for the audit retention period (RET-07). |

**Notes**

- "IWR" is the actor for things the system does by itself, for example an incident closing automatically when its postmortem is published (LC-INC-11), alerts grouped during a flood (LC-INC-05, ALR-R-07), retries of a failed delivery (UPD-R-11), and each summary refresh (SUM-R-09). An alert source is the actor when an alert creates an incident (LC-INC-01).
- AUD-R-03 and the retention rules work together: when incident content is deleted at the end of RET-01, the audit record still shows who did what and when, but not the deleted content (root §11.5).
- AUD-R-02 says no record is ever removed, while AUD-R-05 says records are kept for the retention period. How records leave the trail at the end of RET-07 is raised as AUD-OQ-01.

## 8. AI behaviour

This module has no AI feature. Two AI principles still constrain it:

| ID | Principle | What it means here |
|---|---|---|
| AI-P-10 | **Recorded.** *(proposed)* Every AI output, and whether a person accepted, edited or dismissed it, is recorded in the audit trail (AUD-01). | The "AI" area of What is recorded: every summary refresh, draft, suggestion, flag and check, and what a person did with it, plus helpful and not-helpful ratings (AI-P-08). |
| AI-P-09 | **Restricted stays restricted.** | The AI never reads the audit trail (root §11.3), so nothing in it can leak into an AI output in another incident. |

## 9. User stories

**AUD-US-01: Who approved that update?** (AUD-01, AUD-03)
- **Given** a stakeholder questions an update sent at 02:30, **when** Neha filters the audit trail by INC-0042 and "update sent", **then** she sees who requested the draft, the AI draft, each edit, who approved it and when, and delivery per channel.

**AUD-US-02: Tamper-evident** (AUD-02, AUD-05)
- **Given** the audit trail has been running for months, **when** Neha runs an integrity check, **then** IWR confirms it is intact, or shows where it was altered and tells all Admins.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| AUD-E-01 | An Admin tries to remove an audit record. | No such action exists. |
| AUD-E-02 | Content is redacted. | The audit trail shows that a redaction happened, not what was removed (AUD-R-04). |

## 11. Messages

Wording is agreed and unchanged from the root spec. `{curly braces}` mark text IWR fills in.

| ID | When | Wording |
|---|---|---|
| AUD-M-01 | Integrity check passed | "Audit trail intact. Checked {dd MMM yyyy, HH:mm}." |
| AUD-M-02 | Integrity check failed | "The audit trail may have been altered around {dd MMM yyyy, HH:mm}. All Admins have been told." |

**Notes:** before an export, Reports shows RPT-M-02 ("This export will be recorded in the audit trail."). The root spec does not say whether the same message is shown before an audit-trail export (AUD-OQ-05).

## 12. Notifications

From root [§10.1](../../spec.md#101-matrix-event--recipient--channel) and [§10.2](../../spec.md#102-message-catalogue). Delivery is owned by [12 Notifications](../12-notifications/spec.md).

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Status page | Essential content (§10.2) |
|---|---|---|---|---|---|---|---|---|
| N-29 | Audit trail integrity problem *(proposed)* | Admins | ● | ● | – | – | – | Where the problem was detected, link to the audit trail |

**Notes:** N-29 goes to every active Admin (AUD-05: "all Admins are told"), once per person per channel (NTF-R-01). Deactivated Admins receive nothing (NTF-R-05).

## 13. Data, privacy and retention

**What this module holds:** the audit trail (root [§11.1](../../spec.md#111-what-iwr-holds-and-why), "See §9.14", held for accountability and investigation). Records name people and items and hold before and after values for changes. They refer to timeline content rather than copying it (AUD-R-03).

Root [§11.6](../../spec.md#116-how-actions-are-recorded): *"Every action listed in §9.14 is recorded in the audit trail: who did it, what they did, to which item, and when, with before and after values for changes. Records can only be added. They can never be changed or removed, and any tampering can be detected (AUD-R-02). Only Admins can search or export the audit trail, and every audit-trail export is itself recorded."*

| ID | Rule or period | How it applies here |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | The audit trail is used for accountability and investigation only. |
| PRV-05 | An Admin can redact content, removing it permanently from the entry and its history. A marker shows that a redaction happened, by whom and why (WR-R-11, AUD-R-04) *(proposed)*. | The redaction is recorded without the removed content (AUD-R-04, AUD-E-02). |
| PRV-06 | The AI assistant reads only what §11.3 allows. | §11.3: the AI never reads the audit trail. |
| PRV-09 | An export keeps the visibility of its source. Only people who can see a restricted incident can export anything about it, and every export is recorded. | Only Admins can export the audit trail, and every export is recorded (AUD-04), including exports of reports and postmortems from other modules. |
| RET-01 | Incidents and their content: 3 years after the incident reaches a final status (1–7 years). | When incident content is deleted, audit records keep who did what and when, not the content (AUD-R-03, §11.5). |
| RET-05 | Sign-in records: 1 year (90 days–3 years). | See AUD-OQ-02. |
| RET-06 | A deactivated user's chat identities: removed 90 days after deactivation (30–365 days). | See AUD-OQ-08. |
| RET-07 | Audit trail: 7 years (1–10 years). | AUD-R-05. Set in System settings (SET-07). |
| RET-09 | Report exports: not kept by IWR. Only the record that an export happened is kept (RET-07). | The export record is kept here for RET-07. |

**Who may see what** (root [§11.4](../../spec.md#114-who-may-see-what)):

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Audit trail | – | ✓ | – | – |

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | Every action that took effect has its audit record, even if it happened just before an interruption. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | Applies to the audit search, results, export and integrity check. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Searching, filtering, exporting and running a check can be done by keyboard alone. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Times in records are IST. Records are to the second (AUD-R-01); see AUD-OQ-04 for how seconds are shown. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | The trail keeps up with every action at ten times expected use, and search stays usable over years of records. |

## 15. Success metrics

The audit trail is the evidence behind several metrics:

| ID | Metric | How this module feeds it |
|---|---|---|
| KPI-07 | Updates that reached stakeholders without a recorded approval | Every sent update has an "approved and sent (by whom)" record. The target of 0 is checked against these records. |
| KPI-14 | Restricted-incident content shown on the status page or sent to audiences nobody chose | Records of restriction on or off, audiences chosen and updates sent show whether this ever happened. |
| KPI-05, KPI-11, KPI-12 | Summary rated helpful; AI task suggestions accepted; AI update drafts sent | AI outputs, what people did with them, and ratings are recorded (AI-P-10). |

## 16. Dependencies on other modules

Every module records into the audit trail. The table lists what each one gives.

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [01 Sign-in and accounts](../01-auth/spec.md) | Needs: every sign-in event, invitation sent and accepted, sessions ended by deactivation. | AUTH-R-10 |
| [02 Users and roles](../02-users-and-roles/spec.md) | Needs: every change to users, with before and after values, including deactivation and reactivation. | USR-02 to USR-07 |
| [03 Service catalog](../03-service-catalog/spec.md) | Needs: every catalog change, with before and after values. | SVC-01, SVC-02 |
| [04 Alert intake](../04-alert-intake/spec.md) | Needs: incidents created from alerts (actor: the alert source), alert source changes, alerts refused. | LC-INC-01, ALR-R-02 |
| [05 Incident management](../05-incident-management/spec.md) | Needs: every incident and role event, restricted on or off, invitations, every lifecycle move. Gives: whether an incident is restricted, so openings can be recorded. | LC-INC-01 to LC-INC-12, IR-R-03, INC-R-15, INC-R-16 |
| [06 War room](../06-war-room/spec.md) | Needs: every timeline entry event, each version of an edit, and redactions (without the removed content). | WR-R-11, AUD-R-03, AUD-R-04 |
| [07 AI situation summary](../07-ai-situation-summary/spec.md) | Needs: each refresh and each correction, and ratings. | SUM-R-09, AI-P-10 |
| [08 Stakeholder updates](../08-stakeholder-updates/spec.md) | Needs: draft created, edits, discards, approval and sending by whom, delivery per channel, retries, corrections, AI checks. | LC-UPD-01 to LC-UPD-05, AI-P-10 |
| [10 Tasks](../10-tasks/spec.md) | Needs: task and follow-up action events, AI task suggestions and what happened to them. | LC-TSK-01 to LC-TSK-07, AI-P-10 |
| [11 Postmortem](../11-postmortem/spec.md) | Needs: postmortem events, blame flags and what happened to them, exports. | PM-R-12, AI-P-10 |
| [12 Notifications](../12-notifications/spec.md) | Needs: delivery of N-29 to all Admins. | N-29 |
| [13 Reports](../13-reports/spec.md) | Needs: every report export, with its filters. | RPT-07, RPT-R-05 |
| [15 System settings](../15-system-settings/spec.md) | Needs: every settings change with before and after values; the audit retention period. | SET-R-13, SET-07, RET-07 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| OQ-22 | Retention periods, including the audit trail (RET-07, 7 years). |
| RK-02 | People trust AI output without checking it. Recording what people did with AI output (AI-P-10) lets this be reviewed. |
| RK-03 | Sensitive data entered into notes. Redaction removes it, and the audit trail does not keep a copy (AUD-R-03, AUD-R-04). |
| RK-11 | Restricted information leaks. Access to restricted incidents is recorded, and KPI-14 is checked against the record. |

**New open questions** (to be raised in root §14.2)

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| AUD-OQ-01 | AUD-R-02 says no record is ever removed, but AUD-R-05 keeps records only for the retention period (RET-07). How do records leave the trail when that period ends, without looking like tampering? | Only IWR itself removes records, and only once they are older than the audit retention period. No person can do it. The removal is itself recorded (which date range, how many records), and the integrity check treats it as expected. | Legal, Security |
| AUD-OQ-02 | Sign-in records are kept for 1 year (RET-05), but the audit trail records every sign-in event (AUTH-R-10) for 7 years (RET-07). Which applies to a sign-in event? | The audit record of each sign-in event (who, what, when) is kept for RET-07. The fuller sign-in record, including the device used, is deleted at the end of RET-05. | Legal, Security |
| AUD-OQ-03 | AUD-05 lets Admins run a check. Is the trail also checked without anyone asking? | Yes. IWR also checks the whole trail at least once a day, and tells all Admins (N-29) if a problem is found. | Security |
| AUD-OQ-04 | AUD-R-01 records time to the second, but QE-21's format has no seconds. How are audit times shown? | `dd MMM yyyy, HH:mm:ss`, IST, in the audit trail and its exports. Everywhere else stays as QE-21. | Product owner |
| AUD-OQ-05 | Does an audit-trail export state its filters and when it was produced (like RPT-R-05), and is RPT-M-02 shown before it? | Yes to both. | Security |
| AUD-OQ-06 | Is every opening of a restricted incident recorded, including by Admins and by the IC? | Yes. Every opening, by anyone. | Security |
| AUD-OQ-07 | AUD-R-03 covers timeline content. Do audit records also refer to (rather than copy) AI outputs and update text, so that redaction and incident retention (RET-01) also apply to them? | Yes. Audit records refer to AI outputs, drafts and update text held with the incident, in the same way as timeline content. | Legal, Security |
| AUD-OQ-08 | User changes are recorded with before and after values (Administration), but a deactivated user's chat identities are removed after 90 days (RET-06). Do audit records keep those chat identities for 7 years? | No. Audit records refer to chat identities rather than copying them, so RET-06 removal applies; the record still shows who changed what and when. | Legal |
| AUD-OQ-09 | Is running an integrity check itself recorded? | Yes: who ran it, when, and the result. | Security |
| AUD-OQ-10 | If an Admin shortens the audit retention period (RET-07, range 1–10 years), are existing older records removed at once? | No. A shorter period applies only to records created after the change. The change itself is recorded with before and after values (SET-R-13). | Legal, Security |
| AUD-OQ-11 | In AUD-03, is the end date of a date range included? | Yes. A range covers whole days in IST, from 00:00:00 on the start date to 23:59:59 on the end date. | Product owner |
