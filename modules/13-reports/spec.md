# Reports (`RPT`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.13 Reports (`RPT`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.13](../../spec.md#913-reports-rpt). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

To show whether incident response is getting better, and where it isn't.

Outages last longer than they need to, effort is wasted, trust erodes and incidents repeat (root §2.2). An SRE manager such as Neha needs "evidence for improvement" (root §5.1, AR-02): how quickly incidents are acknowledged and resolved, whether stakeholders get updates on time, whether the AI assistance is actually useful, and whether postmortems and their follow-up actions get done. This module turns what IWR already records into those figures, filtered by period, severity, service and how the incident started, and lets Admins export them.

It is how the goals are measured. Its figures feed the success metrics in [root §13](../../spec.md#13-success-metrics) for **G-01** (KPI-02, KPI-15), **G-03** (KPI-05), **G-04** (KPI-06, KPI-12), **G-05** (KPI-11) and **G-06** (KPI-09, KPI-10).

## 2. Scope

**In this module**

- Counts of incidents by severity, service and period.
- Time to acknowledge and time to resolve, median and 90th percentile.
- Update cadence adherence.
- AI suggestion and draft acceptance, summary corrections and helpful ratings.
- Postmortem completion and follow-up action completion.
- False-alarm rate and reopened incidents.
- Filters, and exporting any report, with every export recorded.

**Not in this module**

| Not here | Where it lives |
|---|---|
| Searching and exporting the audit trail | [14-audit-trail](../14-audit-trail/spec.md) (AUD-03, AUD-04) |
| Reports for Members | Not in this version, pending OQ-20 (suggested default: Admins only) |
| Measuring the baselines for the success metrics | OQ-25: measured during the first two months after launch, using these reports |
| Survey answers for KPI-04 and adoption across teams for KPI-13 | See RPT-OQ-08 |
| Recording the underlying events (acknowledgements, updates, AI decisions, postmortems) | The owning modules; see §16 |
| On-call schedules, so no on-call figures | Not in this version: NG-01 (Later) |

## 3. Users and permissions

**Users.** Admins (OQ-20 asks whether Members should also see reports).

The root permission table (§5.3) covers actions inside an incident and has no reports row. Access to reports comes from account roles and root §11.4:

| Who | Open reports | Export reports | Source |
|---|---|---|---|
| Admin | ✓ | ✓ | AR-02 ("Runs and exports reports"), RPT-R-01 |
| Member (including any incident role) | – (OQ-20) | – | RPT-R-01, §11.4 |
| Invited to a restricted incident (Member) | – | – | §11.4 |
| Stakeholder | – | – | AR-03, §11.4 |

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Reports | – (OQ-20) | ✓ | – | – |

**Note.** RPT-R-02 says restricted incidents' titles are shown only to people who can see them. While only Admins see reports, every reader can see every title. The rule matters if OQ-20 opens reports to Members.

## 4. Terms used

Copied from the root [glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **AI draft** | Text written by the AI assistant (a status update or postmortem) that a person must review before it is used. |
| **AI suggestion** | Something the AI assistant proposes, such as a task with a suggested owner. A person must accept it before it has any effect. |
| **Business day** | Monday to Friday, excluding company holidays (OQ-12), in IST. |
| **Cancel** | Ending an incident as a false alarm. A reason is required. Cancelled is a final status. |
| **Declare** | A person creating an incident by hand. |
| **Dismiss (alert-created incident)** | Ending a Triggered incident as a false alarm without working on it. A reason is required. |
| **Dismiss (AI suggestion)** | Rejecting an AI suggestion. A dismissed suggestion is not offered again. |
| **Duration** | The time from the start of an incident (when it was declared, or when its first alert arrived) to when it was resolved. |
| **False alarm** | An incident that turns out not to be a real problem. It is cancelled or dismissed with a reason. |
| **Follow-up action** | A piece of improvement work that comes out of a postmortem, with an owner and a due date. It is tracked after the incident closes. |
| **Merge** | Folding a duplicate incident into another incident that covers the same problem. The duplicate ends in the final status Merged. |
| **Postmortem** | A written, blameless account of an incident: what happened, its impact, why it happened, how the response went and what will change. |
| **Reopen** | Moving a Resolved incident back to Investigating because the problem has returned. This is possible only within 72 hours of resolution. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Service** | A system or product component that the company runs. Each service is listed in the service catalog. |
| **Severity** | How serious an incident is, from SEV1 (most serious) to SEV4 (least serious). |
| **Situation summary** | The AI-maintained "what we know so far" for an incident: impact, affected services, current hypothesis, what has been tried, what is next and open questions. |
| **Time to acknowledge (TTA)** | For an alert-created incident, the time from its first alert to its acknowledgement. |
| **Time to resolve (TTR)** | The same as duration: the time from the start of an incident to its resolution. |
| **Update cadence** | How often a status update is due for each severity. |

## 5. Lifecycle

None owned. Reports read the lifecycles owned by other modules. The moves and rules that decide report figures are:

| ID | Gist (root §7) | Used for |
|---|---|---|
| LC-R-03 | Duration runs from when the incident was declared (or when its first alert arrived) to when it was resolved. If an incident is reopened and resolved again, duration runs to the latest resolution, and reports show how many times it was reopened (AS-06). | Time to resolve (RPT-02), reopened incidents (RPT-10) |
| LC-R-04 | Time to acknowledge runs from the first alert to acknowledgement. It applies only to alert-created incidents. | Time to acknowledge (RPT-02) |
| LC-INC-03 | Triggered → Investigating by acknowledging. Time to acknowledge stops. | Time to acknowledge |
| LC-INC-04, LC-INC-08 | Triggered → Cancelled by dismissing; open → Cancelled by cancelling. | False-alarm rate (RPT-09); left out of time to resolve (RPT-R-03) |
| LC-INC-05, LC-INC-09 | Merge into another incident. A merge of a Triggered incident also counts as its acknowledgement. | Counted once, as the surviving incident (RPT-R-03) |
| LC-INC-10 | Resolved → Investigating within 72 hours. | Reopened incidents (RPT-10) |
| LC-UPD-03 | Draft → Sent by **Approve and send**. | Cadence adherence (RPT-03), drafts sent (RPT-04) |
| LC-UPD-04 | Draft → Discarded. | Drafts discarded (RPT-04) |
| LC-TSK-01, LC-TSK-02 | Suggestion accepted (with or without edits) or dismissed. | AI suggestion acceptance (RPT-04) |
| LC-PM-04 | In review → Published. | Postmortem completion (RPT-05) |
| Follow-up action lifecycle (§7.4) | Open → In progress → Done, or Cancelled. | Follow-up completion (RPT-06) |

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| RPT-01 | Incidents by severity, service and period. | Must |
| RPT-02 | Time to acknowledge and time to resolve (median and 90th percentile) by severity, service and period. | Must |
| RPT-03 | Update cadence adherence. | Must |
| RPT-04 | AI suggestion acceptance: accepted unchanged, accepted with edits or dismissed; drafts sent with or without edits; summary corrections; helpful ratings. | Must |
| RPT-05 | Postmortem completion: required, published, published on time, overdue. | Must |
| RPT-06 | Follow-up action completion: open, done, done on time, overdue. | Must |
| RPT-07 | Export any report. Every export is recorded. | Must |
| RPT-08 | Filter by period (week, month, quarter, custom), severity, service, and whether the incident was declared or alert-created. | Must |
| RPT-09 | False-alarm rate (cancelled and dismissed incidents). | Should *(proposed)* |
| RPT-10 | Reopened incidents. | Should *(proposed)* |

## 7. Business rules

| ID | Rule |
|---|---|
| RPT-R-01 | Reports are available to Admins (OQ-20). |
| RPT-R-02 | Restricted incidents are included in the figures. Their titles are shown only to people who can see them. |
| RPT-R-03 | An incident is counted in the period it started. Merged incidents are counted once, as the surviving incident. Cancelled incidents are counted separately and left out of time-to-resolve figures. |
| RPT-R-04 | Cadence adherence is the share of due updates sent by their due time, by severity. |
| RPT-R-05 | An export states its filters and when it was produced, and is recorded in the audit trail (AUD-01). |

### 7.1 How each figure is worked out

This table ties each report figure to the root definitions it depends on. It adds no new rule. Where the root spec is silent, the gap is listed in §17 with a suggested default.

| Report | Figure | Defined by | Success metric | Open points |
|---|---|---|---|---|
| RPT-01 | Number of incidents | Counted in the period the incident started: when it was declared, or when its first alert arrived (RPT-R-03, LC-R-03). Merged incidents counted once, as the surviving incident. Cancelled incidents (including dismissed ones) shown separately. | – | RPT-OQ-01, RPT-OQ-02 |
| RPT-02 | Time to acknowledge, median and 90th percentile | From the first alert to acknowledgement, alert-created incidents only (LC-R-04, LC-INC-03, glossary "Time to acknowledge"). | KPI-02 (median: SEV1–SEV2 5 min or less; SEV3–SEV4 15 min or less) | RPT-OQ-04, RPT-OQ-10 |
| RPT-02 | Time to resolve, median and 90th percentile | Duration: from declaration or first alert to the latest resolution (LC-R-03, AS-06, glossary "Time to resolve"). Cancelled incidents left out (RPT-R-03). | KPI-15 (median SEV1–SEV2, falling quarter on quarter against the baseline) | RPT-OQ-03, RPT-OQ-10 |
| RPT-03 | Cadence adherence | The share of due updates sent by their due time, by severity (RPT-R-04). Due times follow the cadence rule UPD-R-06 (SEV1 30 min, SEV2 60 min, SEV3 on each status change, SEV4 none, by default). | KPI-06 (due SEV1–SEV2 updates sent on time: 90% or more) | RPT-OQ-05 |
| RPT-04 | Task suggestions: accepted unchanged, accepted with edits, dismissed | AI task suggestions and what a person did with them (LC-TSK-01, LC-TSK-02, AI-P-10). | KPI-11 (accepted, with or without edits: 60% or more) | – |
| RPT-04 | Update drafts: sent with edits, sent without edits | AI update drafts and whether they were sent or discarded (LC-UPD-02 to LC-UPD-04). | KPI-12 (AI update drafts that end up sent, not discarded: 70% or more) | – |
| RPT-04 | Summary corrections | Points of the situation summary corrected by the IC or Scribe (SUM-R-04, SUM-R-09). | – | – |
| RPT-04 | Helpful ratings | Helpful and not-helpful ratings of AI output (AI-P-08). | KPI-05 (situation summary rated "helpful": 70% or more of ratings) | RPT-OQ-11 |
| RPT-05 | Required, published, published on time, overdue | Required when the incident reached SEV1 or SEV2 (PM-R-05, OQ-11). Due a set number of business days after resolution (5 by default). On time means published by the due date. Overdue means past the due date and not published. | KPI-09 (100% published; 80% or more on time) | RPT-OQ-07 |
| RPT-06 | Open, done, done on time, overdue | Follow-up actions with their due dates and status (PM-R-11, §7.4). Done on time means done by the due date. | KPI-10 (80% or more done by their due date; 10% or less overdue by more than 30 days) | RPT-OQ-06, RPT-OQ-07 |
| RPT-09 | False-alarm rate | Cancelled and dismissed incidents (LC-INC-04, LC-INC-08). | Supports RK-05 | RPT-OQ-12 |
| RPT-10 | Reopened incidents | Incidents reopened, and how many times (LC-INC-10, LC-R-03). | – | – |

## 8. AI behaviour

This module has no AI feature. Related principles:

| ID | How it applies here |
|---|---|
| AI-P-08 | Helpful and not-helpful ratings are counted in RPT-04. |
| AI-P-10 | Every AI output, and whether a person accepted, edited, dismissed or corrected it, is recorded; RPT-04 is built from these records. |
| AI-P-09, PRV-06 | The AI assistant never reads reports (root §11.3, "Reports and settings, other than the severity definitions and update templates"). |

## 9. User stories

**RPT-US-01: Monthly review** (RPT-01, RPT-02, RPT-03)
- **Given** November 2026 had 38 incidents, **when** Neha opens the monthly report, **then** she sees counts by severity and service, median and 90th-percentile time to acknowledge and time to resolve, and cadence adherence by severity.

**RPT-US-02: Export is recorded** (RPT-07, RPT-R-05)
- **Given** Neha exports the postmortem completion report, **when** the export finishes, **then** the audit trail records who exported which report, with which filters, and when.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| RPT-E-01 | No incidents match the filters. | RPT-M-01 is shown. |
| RPT-E-02 | An incident spans two months. | It is counted in the month it started. |

## 11. Messages

| ID | When | Wording |
|---|---|---|
| RPT-M-01 | No data | "No incidents match these filters." |
| RPT-M-02 | Before export | "This export will be recorded in the audit trail." |

## 12. Notifications

None triggered. Reports send no notifications. The overdue states shown in RPT-05 and RPT-06 correspond to N-21 and N-24, which are sent by [11-postmortem](../11-postmortem/spec.md).

## 13. Data, privacy and retention

**What this module holds:** nothing of its own beyond the record that an export happened. Report figures are worked out from incident, update, task, AI and postmortem records held by other modules.

| ID | Rule | How it applies here |
|---|---|---|
| PRV-09 | An export keeps the visibility of its source. Only people who can see a restricted incident can export anything about it, and every export is recorded. | RPT-R-02, RPT-R-05. Restricted incidents' titles appear only for readers who can see them. |
| PRV-06 | The AI assistant reads only what §11.3 allows. | The AI never reads reports. |

**Retention** (root §11.5, proposed defaults, OQ-22):

| ID | Data | Default retention | Allowed range |
|---|---|---|---|
| RET-09 | Report exports | Not kept by IWR. Only the record that an export happened is kept (RET-07). | – |
| RET-07 | Audit trail | 7 years | 1–10 years |

**Note.** Report figures can only cover data that is still kept. Incidents are kept for 3 years after reaching a final status by default (RET-01), and follow-up actions for 3 years after they are done or cancelled (RET-02).

**Recorded in the audit trail** (AUD-01, root §9.14 "Exports"): every export of a report, with who, which report, which filters and when (RPT-R-05, RPT-US-02).

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | Report pages, including any chart, have a readable text equivalent. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Filters and export can be used with the keyboard alone. |
| QE-16 | Accessibility | Severity and status are never shown by colour alone. They always carry a text label. | Must | Severity breakdowns and overdue figures carry text labels. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Periods, export times and incident times in reports use this format, in IST. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | Reports stay correct and usable over a quarter at 400 incidents a month. |

## 15. Success metrics

Baselines are measured in the first two months after launch (OQ-25). Targets apply from the third month.

| ID | Metric | Target | Goal | Report |
|---|---|---|---|---|
| KPI-02 | Median time to acknowledge, alert-created incidents | SEV1–SEV2: 5 min or less; SEV3–SEV4: 15 min or less | G-01 | RPT-02 |
| KPI-05 | Situation summary rated "helpful" | 70% or more of ratings | G-03 | RPT-04 |
| KPI-06 | Due SEV1–SEV2 updates sent on time | 90% or more | G-04 | RPT-03 |
| KPI-09 | SEV1–SEV2 incidents with a published postmortem; published on time | 100%; 80% or more | G-06 | RPT-05 |
| KPI-10 | Follow-up actions done by their due date; overdue by more than 30 days | 80% or more; 10% or less | G-06 | RPT-06 (see RPT-OQ-06) |
| KPI-11 | AI task suggestions accepted, with or without edits | 60% or more | G-05 | RPT-04 |
| KPI-12 | AI update drafts that end up sent, not discarded | 70% or more | G-04 | RPT-04 |
| KPI-15 | Median time to resolve, SEV1–SEV2 | Falling quarter on quarter against the baseline | G-01, G-02 | RPT-02 with the quarter filter |

Metrics not covered by any report capability in the root spec: KPI-01, KPI-03, KPI-04, KPI-07, KPI-08, KPI-13 and KPI-14 (see RPT-OQ-08).

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [03-service-catalog](../03-service-catalog/spec.md) | Needs: the list of services for the service breakdown and filter. | SVC-01 |
| [04-alert-intake](../04-alert-intake/spec.md) | Needs: first-alert times, whether an incident was alert-created, dismissals. | LC-INC-01, LC-INC-04, LC-R-04 |
| [05-incident-management](../05-incident-management/spec.md) | Needs: start, acknowledgement, resolution and reopen times; severity history; merges and cancellations; restricted flag. | LC-INC-03, LC-INC-05, LC-INC-07 to LC-INC-10, LC-R-03, OQ-11 |
| [07-ai-situation-summary](../07-ai-situation-summary/spec.md) | Needs: summary corrections and helpful ratings. | SUM-R-04, SUM-06, SUM-R-09 |
| [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | Needs: due times, sent times, AI drafts sent or discarded, with or without edits. | UPD-R-06, LC-UPD-02, LC-UPD-03, LC-UPD-04 |
| [10-tasks](../10-tasks/spec.md) | Needs: AI task suggestions accepted unchanged, with edits, or dismissed. | LC-TSK-01, LC-TSK-02 |
| [11-postmortem](../11-postmortem/spec.md) | Needs: required flag, due dates, publication times, follow-up actions with due dates and status. | PM-R-05, PM-R-11, LC-PM-04 |
| [14-audit-trail](../14-audit-trail/spec.md) | Gives: a record of every report export. Needs: the AI decision records behind RPT-04. | AUD-01, RPT-R-05, AI-P-10 |
| [15-system-settings](../15-system-settings/spec.md) | Needs: cadence settings, postmortem due period and holiday list in force at the time. | SET-R-06, SET-R-09, SET-10 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-02 | "Open" means Triggered, Investigating, Identified or Monitoring; Resolved is neither open nor final. |
| AS-06 | For a reopened incident, duration runs to the latest resolution. |
| AS-08 | The first update is due one cadence interval after declaration or acknowledgement. |
| OQ-11 | Postmortem required on highest severity reached. |
| OQ-12 | Business days exclude a company holiday list kept by Admins. |
| OQ-20 | Reports are for Admins only in this version. |
| OQ-25 | Baselines measured during the first two months after launch. |
| RK-02 | People may trust AI output without checking; KPI-05, KPI-11 and KPI-12 are monitored through RPT-04. |
| RK-04 | Teams may keep working outside IWR; adoption target KPI-13. |
| RK-05 | Too many alerts; the false-alarm report (RPT-09) is part of the response. |

**New open questions** (to be raised in root §14.2)

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| RPT-OQ-01 | Which severity places an incident in a severity breakdown or filter: its first, final or highest severity? | The highest severity it reached, matching how postmortems are required (OQ-11). | SRE manager |
| RPT-OQ-02 | How is an incident with several affected services, or with "Service unknown", counted in the service breakdown? | Once under each affected service, so service rows can add up to more than the total; the total counts each incident once. "Service unknown" is its own row. | SRE manager |
| RPT-OQ-03 | How are incidents that are not yet resolved treated in time-to-resolve figures? | Left out until resolved, and shown as a separate count "Not yet resolved". | SRE manager |
| RPT-OQ-04 | Do dismissed incidents, and Triggered incidents merged into another (a merge counts as acknowledgement, LC-INC-05), count in time to acknowledge? | Dismissed incidents are left out, because nobody acknowledged them. A merged incident is not counted on its own (RPT-R-03); only the surviving incident's time to acknowledge counts. | SRE manager |
| RPT-OQ-05 | Which updates count as "due" for cadence adherence? | Every due time produced by UPD-R-06 while the incident is open. An update sent after its due time counts as late. A due time that passes with no update before the incident is resolved counts as missed. The final "resolved" update (UPD-R-08) and corrections are not due updates. SEV4 counts only if a cadence is set for it. | Communications |
| RPT-OQ-06 | KPI-10 needs the share of follow-up actions overdue by more than 30 days, which RPT-06 does not list. How are cancelled actions treated? | RPT-06 also shows actions overdue by more than 30 days. Cancelled actions are shown separately and left out of the done-on-time share. | Engineering leadership |
| RPT-OQ-07 | In which period are postmortems and follow-up actions counted? | In the period their incident started, as for incidents (RPT-R-03). | SRE manager |
| RPT-OQ-08 | Should reports also show KPI-01, KPI-03, KPI-04, KPI-07, KPI-08, KPI-13 and KPI-14, which no RPT capability covers? | Add KPI-03 (time to first service owner joining, SEV1–SEV2) and KPI-04 (answers to the in-app question) to the reports. KPI-01, KPI-07, KPI-08 and KPI-14 are guaranteed by rules and can be checked in the audit trail. KPI-13 is measured outside IWR. | Engineering leadership |
| RPT-OQ-09 | Where do the report periods start and end? | Weeks run Monday 00:00 to Sunday 23:59 IST. Months and quarters are calendar months and quarters in IST. A custom period is any range of whole days. | SRE manager |
| RPT-OQ-10 | How are the median and the 90th percentile worked out? | Median: the middle value, or the average of the two middle values. 90th percentile: the smallest value that at least 90% of the values are at or below. | SRE manager |
| RPT-OQ-11 | Should RPT-04 also cover postmortem drafts, blame flags and update safety checks (AI-F-04 to AI-F-06)? | Yes, as separate rows: postmortem sections kept or edited, blame flags accepted or dismissed, safety warnings shown. They do not change KPI-05, KPI-11 or KPI-12. | Engineering leadership |
| RPT-OQ-12 | What is the false-alarm rate a share of? | Cancelled and dismissed incidents as a share of all incidents that started in the period, merged incidents left out. | SRE manager |
