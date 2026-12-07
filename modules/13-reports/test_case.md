# Reports (`RPT`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.13 Reports (`RPT`) — [module spec](spec.md) · [root spec](../../spec.md#913-reports-rpt) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-RPT-nnn`. "Traces to" lists the spec IDs the case proves. A case's priority is the highest priority of what it traces to. A case passes only if every **Then** and **And** after the **When** holds. IDs are never reused; a withdrawn case stays listed and is marked *Withdrawn*. Cases marked *(provisional)* check the suggested default of a module open question (RPT-OQ-nn) and must be revisited when that question is answered. Durations are written in hours and minutes, for example "1 h 35 min".

## Personas and starting conditions

| Persona | Who they are in these cases |
|---|---|
| **Neha** | Admin. Runs and exports reports. |
| **Karan** | Member. IC or Responder on several incidents. |
| **Priya** | Member. IC of several incidents. |
| **Meera** | Member. Comms Lead on several incidents. |
| **Rahul** | Stakeholder with no account. |

**Services:** Payments, Checkout, Customer Accounts, Search.

**Shared starting situations** (unless a case says otherwise):

- **S1: November 2026.** 38 incidents started between 01 Nov 2026, 00:00 and 30 Nov 2026, 23:59 IST: SEV1 3, SEV2 9, SEV3 18, SEV4 8. Each affects one service: Payments 12, Checkout 10, Customer Accounts 6, Search 10. 22 were alert-created and 16 declared. One of them, INC-0031, is restricted (SEV2, Customer Accounts). None were merged or cancelled unless a case says so. All are resolved.
- The cadence settings are the defaults (SEV1 30 min, SEV2 60 min, SEV3 on each status change, SEV4 none). The postmortem due period is 5 business days and there are no company holidays in the periods used.

## Test cases

### Capabilities

### TC-RPT-001: Incidents by severity, service and period
| | |
|---|---|
| **Traces to** | RPT-01, RPT-R-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Neha opens the incidents report for November 2026
- **Then** she sees 38 incidents in total
- **And** by severity: SEV1 3, SEV2 9, SEV3 18, SEV4 8
- **And** by service: Payments 12, Checkout 10, Customer Accounts 6, Search 10

### TC-RPT-002: Incidents outside the period are not counted
| | |
|---|---|
| **Traces to** | RPT-01, RPT-R-03 |
| **Priority** | Must |
| **Type** | Negative / Boundary |

- **Given** S1, plus INC-0040 started 31 Oct 2026, 23:58 and INC-0041 started 01 Dec 2026, 00:01
- **When** Neha opens the November 2026 report
- **Then** the total is still 38, and neither INC-0040 nor INC-0041 is included
- **And** INC-0040 appears in the October 2026 report and INC-0041 in the December 2026 report

### TC-RPT-003: Time to acknowledge, median and 90th percentile
| | |
|---|---|
| **Traces to** | RPT-02, LC-R-04, KPI-02, RPT-OQ-10 *(provisional)* |
| **Priority** | Must |
| **Type** | Positive |

- **Given** five alert-created SEV1–SEV2 incidents in November 2026 with times to acknowledge of 2, 3, 4, 6 and 20 minutes
- **When** Neha filters the time-to-acknowledge report to SEV1 and SEV2, November 2026
- **Then** the median time to acknowledge is 4 min
- **And** the 90th percentile is 20 min

### TC-RPT-004: Declared incidents have no time to acknowledge
| | |
|---|---|
| **Traces to** | RPT-02, LC-R-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** the five incidents from TC-RPT-003, plus three declared SEV1–SEV2 incidents in November 2026
- **When** Neha opens the same report
- **Then** the time-to-acknowledge figures are based on 5 incidents and are unchanged (median 4 min)
- **And** the three declared incidents do not appear in any time-to-acknowledge figure

### TC-RPT-005: Time to resolve, median and 90th percentile, without cancelled incidents
| | |
|---|---|
| **Traces to** | RPT-02, LC-R-03, RPT-R-03, RPT-OQ-10 *(provisional)* |
| **Priority** | Must |
| **Type** | Positive |

- **Given** the three SEV1 incidents of November 2026 lasted 50 min, 1 h 35 min and 3 h 10 min, and a fourth SEV1, INC-0035, was cancelled after 25 min
- **When** Neha opens the time-to-resolve report for SEV1, November 2026
- **Then** the median time to resolve is 1 h 35 min and the 90th percentile is 3 h 10 min
- **And** INC-0035 is not part of these figures

### TC-RPT-006: Time to resolve for a reopened incident runs to the latest resolution
| | |
|---|---|
| **Traces to** | RPT-02, LC-R-03, AS-06, RPT-10 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0033 was declared 12 Nov 2026, 10:00, resolved 11:00, reopened 12:00 and resolved again 13:30
- **When** Neha looks at INC-0033 in the time-to-resolve report
- **Then** its time to resolve is 3 h 30 min, not 1 h
- **And** the report shows that INC-0033 was reopened once

### TC-RPT-007: Cadence adherence by severity, with the due time as the boundary
| | |
|---|---|
| **Traces to** | RPT-03, RPT-R-04, UPD-R-06, KPI-06 |
| **Priority** | Must |
| **Type** | Positive / Boundary |

- **Given** in November 2026 SEV1 incidents had 10 due updates: 8 sent before their due time, 1 sent at exactly its due time 14:30, and 1 sent at 15:01 against a due time of 15:00
- **When** Neha opens the cadence adherence report for November 2026
- **Then** SEV1 cadence adherence is 90% (9 of 10)
- **And** the update sent at exactly 14:30 counts as on time, and the one sent at 15:01 does not

### TC-RPT-008: SEV4 has no cadence to adhere to
| | |
|---|---|
| **Traces to** | RPT-03, UPD-R-06 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1, with SEV4 cadence set to none, and two updates sent by choice for SEV4 incidents
- **When** Neha opens the cadence adherence report for November 2026
- **Then** no due updates are counted for SEV4, and the two voluntary updates do not lower or raise any adherence figure

### TC-RPT-009: AI suggestion and draft acceptance, corrections and ratings
| | |
|---|---|
| **Traces to** | RPT-04, KPI-05, KPI-11, KPI-12, AI-P-08, AI-P-10 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** in November 2026: 10 AI task suggestions were decided (4 accepted unchanged, 2 accepted with edits, 4 dismissed); 10 AI update drafts were finished (5 sent without edits, 2 sent with edits, 3 discarded); 3 situation-summary points were corrected; the situation summary received 10 ratings (7 helpful, 3 not helpful)
- **When** Neha opens the AI acceptance report for November 2026
- **Then** task suggestions show accepted unchanged 4, accepted with edits 2, dismissed 4 (60% accepted)
- **And** update drafts show sent without edits 5, sent with edits 2, discarded 3 (70% sent)
- **And** summary corrections show 3, and summary ratings show 7 of 10 helpful (70%)

### TC-RPT-010: Hand-written updates and hand-made tasks are not counted as AI output
| | |
|---|---|
| **Traces to** | RPT-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** TC-RPT-009, plus 4 updates written by hand from the template and 6 tasks created by hand in November 2026
- **When** Neha opens the same report
- **Then** every figure in TC-RPT-009 is unchanged

### TC-RPT-011: Postmortem completion
| | |
|---|---|
| **Traces to** | RPT-05, PM-R-05, KPI-09 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** four November 2026 incidents reached SEV1 or SEV2: INC-0021 published on its due date, INC-0022 published two business days before its due date, INC-0023 published one day after its due date, and INC-0024 not published and past its due date on 07 Dec 2026; plus a SEV3 incident with an optional published postmortem
- **When** Neha opens the postmortem completion report for November 2026 on 07 Dec 2026
- **Then** required is 4, published 3, published on time 2, overdue 1
- **And** the SEV3 incident's optional postmortem is not counted as required

### TC-RPT-012: A postmortem is required by the highest severity reached
| | |
|---|---|
| **Traces to** | RPT-05, PM-R-05, OQ-11 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0025 was SEV2, was downgraded to SEV3 with a reason, and was resolved in November 2026
- **When** Neha opens the postmortem completion report
- **Then** INC-0025 is counted as required

### TC-RPT-013: Follow-up action completion
| | |
|---|---|
| **Traces to** | RPT-06, PM-R-11, KPI-10 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** 9 follow-up actions from November 2026 incidents, on 07 Dec 2026: 6 Done (5 by their due date, 1 after it), 3 Open (1 of them past its due date)
- **When** Neha opens the follow-up completion report
- **Then** it shows open 3, done 6, done on time 5, overdue 1

### TC-RPT-014: Done on the due date is on time; overdue starts the day after
| | |
|---|---|
| **Traces to** | RPT-06, PM-R-11, PM-US-04 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** "Add connection-pool alerting" is due 21 Dec 2026 and "Tidy retry settings" is due 21 Dec 2026
- **When** the first is marked Done on 21 Dec 2026 and the second is still Open on 22 Dec 2026, when Neha opens the report
- **Then** the first is counted as done on time
- **And** the second is counted as overdue on 22 Dec 2026, and was not overdue on 21 Dec 2026

### TC-RPT-015: Export any report
| | |
|---|---|
| **Traces to** | RPT-07, RPT-M-02 |
| **Priority** | Must |
| **Type** | Positive / Message |

- **Given** Neha has the cadence adherence report for November 2026 open
- **When** she selects **Export**
- **Then** before the export she sees "This export will be recorded in the audit trail."
- **And** after she confirms, she receives the report as a document with the same figures as on screen

### TC-RPT-016: Each report can be exported
| | |
|---|---|
| **Traces to** | RPT-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Neha exports, in turn, the incidents, time-to-acknowledge and time-to-resolve, cadence adherence, AI acceptance, postmortem completion, follow-up completion, false-alarm and reopened incidents reports
- **Then** each export succeeds and matches its report on screen
- **And** each export is recorded separately

### TC-RPT-017: Filter by period, severity, service and how the incident started
| | |
|---|---|
| **Traces to** | RPT-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Neha filters November 2026 to SEV2, Payments, alert-created
- **Then** only incidents matching all three filters are counted, and every figure on the page uses the same filters
- **And** switching the period to week, quarter and a custom range (for example 09 Nov 2026 to 22 Nov 2026) changes the figures to that period

### TC-RPT-018: Week boundaries *(provisional)*
| | |
|---|---|
| **Traces to** | RPT-08, RPT-R-03, RPT-OQ-09 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0026 started Sun 15 Nov 2026, 23:59 and INC-0027 started Mon 16 Nov 2026, 00:00
- **When** Neha opens the weekly report for the week of 09 Nov 2026 and for the week of 16 Nov 2026
- **Then** INC-0026 is counted only in the week of 09 Nov 2026
- **And** INC-0027 is counted only in the week of 16 Nov 2026

### TC-RPT-019: Declared and alert-created filter
| | |
|---|---|
| **Traces to** | RPT-08, RPT-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1 (22 alert-created, 16 declared)
- **When** Neha filters November 2026 to declared incidents only, and then to alert-created only
- **Then** the declared view counts 16 incidents and shows no time-to-acknowledge figure
- **And** the alert-created view counts 22 incidents with time-to-acknowledge figures

### TC-RPT-020: False-alarm rate *(provisional)*
| | |
|---|---|
| **Traces to** | RPT-09, RPT-R-03, RPT-OQ-12 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** 40 incidents started in November 2026 (none merged): 2 were dismissed while Triggered and 2 were cancelled after investigation
- **When** Neha opens the false-alarm report for November 2026
- **Then** it shows 4 false alarms (2 dismissed, 2 cancelled) and a false-alarm rate of 10%

### TC-RPT-021: Reopened incidents
| | |
|---|---|
| **Traces to** | RPT-10, LC-INC-10, LC-R-03 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** in November 2026 INC-0033 was reopened once and INC-0034 twice
- **When** Neha opens the reopened incidents report for November 2026
- **Then** it lists INC-0033 (reopened 1 time) and INC-0034 (reopened 2 times), and no other incident

### Business rules

### TC-RPT-022: Restricted incidents count in the figures; titles shown only to those who can see them
| | |
|---|---|
| **Traces to** | RPT-R-02, PRV-09 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, including restricted INC-0031 (SEV2, Customer Accounts)
- **When** Neha opens the November 2026 report and the list behind the SEV2 count
- **Then** INC-0031 is included in SEV2 9 and Customer Accounts 6
- **And** Neha, who can see every incident, sees INC-0031's title

### TC-RPT-023: Merged incidents are counted once, as the surviving incident
| | |
|---|---|
| **Traces to** | RPT-R-03, LC-INC-09 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, plus INC-0043 (declared 20 Nov 2026) merged into INC-0042 (declared 20 Nov 2026)
- **When** Neha opens the November 2026 report
- **Then** the total is 39: INC-0042 counted once and INC-0043 not counted on its own
- **And** INC-0043 does not appear in any time-to-acknowledge or time-to-resolve figure

### TC-RPT-024: Cancelled incidents are counted separately
| | |
|---|---|
| **Traces to** | RPT-R-03, LC-INC-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, plus INC-0035 (SEV1) cancelled in November 2026
- **When** Neha opens the November 2026 incidents report
- **Then** INC-0035 appears in a separate "Cancelled" count
- **And** it is not part of the time-to-resolve figures (see TC-RPT-005)

### TC-RPT-025: An export states its filters and when it was produced
| | |
|---|---|
| **Traces to** | RPT-R-05, RPT-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha filters the postmortem completion report to November 2026, SEV1 and SEV2, all services
- **When** she exports it at 07 Dec 2026, 11:42
- **Then** the exported document states the filters (November 2026; SEV1, SEV2; all services; declared and alert-created) and "Produced 07 Dec 2026, 11:42 IST"

### Permissions

### TC-RPT-026: Admins can open and export reports
| | |
|---|---|
| **Traces to** | RPT-R-01, AR-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Neha is an Admin
- **When** she opens Reports and exports one
- **Then** both succeed

### TC-RPT-027: Members cannot open or export reports, whatever incident roles they hold
| | |
|---|---|
| **Traces to** | RPT-R-01, OQ-20, §11.4 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Priya is a Member and IC of several incidents, and Meera is a Member and Comms Lead
- **When** each tries to open Reports, including by following a link to a report Neha shared
- **Then** neither can see any report or figure, and neither has an export option

### TC-RPT-028: Stakeholders cannot reach reports
| | |
|---|---|
| **Traces to** | RPT-R-01, AR-03, §11.4 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Rahul has no IWR account
- **When** he follows a link to a report
- **Then** he cannot see any report or figure

### User stories

### TC-RPT-029: Monthly review
| | |
|---|---|
| **Traces to** | RPT-US-01, RPT-01, RPT-02, RPT-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1 (November 2026 had 38 incidents)
- **When** Neha opens the monthly report for November 2026
- **Then** she sees counts by severity and by service (as in TC-RPT-001)
- **And** she sees median and 90th-percentile time to acknowledge and time to resolve
- **And** she sees cadence adherence for each of SEV1, SEV2 and SEV3

### TC-RPT-030: Export is recorded
| | |
|---|---|
| **Traces to** | RPT-US-02, RPT-07, RPT-R-05, AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** TC-RPT-025 has been run
- **When** Neha (or another Admin) filters the audit trail by "export"
- **Then** a record shows that Neha exported the postmortem completion report, with the filters November 2026, SEV1, SEV2, all services, at 07 Dec 2026, 11:42 (to the second)

### Edge cases

### TC-RPT-031: No incidents match the filters
| | |
|---|---|
| **Traces to** | RPT-E-01, RPT-M-01 |
| **Priority** | Must |
| **Type** | Edge / Message |

- **Given** no SEV1 incident affected Search in November 2026
- **When** Neha filters November 2026 to SEV1 and Search
- **Then** she sees "No incidents match these filters." and no figures

### TC-RPT-032: An incident spanning two months is counted in the month it started
| | |
|---|---|
| **Traces to** | RPT-E-02, RPT-R-03 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** INC-0039 started 30 Nov 2026, 23:50 and was resolved 01 Dec 2026, 00:40
- **When** Neha opens the November 2026 and December 2026 reports
- **Then** INC-0039 is counted in November 2026 with a time to resolve of 50 min
- **And** it is not counted in December 2026

### Success-metric figures

### TC-RPT-033: Median time to resolve, quarter on quarter
| | |
|---|---|
| **Traces to** | KPI-15, RPT-02, RPT-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** SEV1–SEV2 incidents in Jul–Sep 2026 had a median time to resolve of 2 h 10 min, and in Oct–Dec 2026 of 1 h 40 min
- **When** Neha filters time to resolve to SEV1 and SEV2 and switches between the two quarters
- **Then** she sees 2 h 10 min for the first and 1 h 40 min for the second

### TC-RPT-034: Cadence adherence for SEV1 and SEV2 together
| | |
|---|---|
| **Traces to** | KPI-06, RPT-03, RPT-R-04, RPT-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** in November 2026 SEV1 had 9 of 10 due updates sent on time, and SEV2 had 18 of 20
- **When** Neha opens cadence adherence for November 2026
- **Then** SEV1 shows 90% and SEV2 shows 90%
- **And** with the filter set to SEV1 and SEV2 together, the figure is 90% (27 of 30)

### TC-RPT-035: Severity breakdown uses the highest severity reached *(provisional)*
| | |
|---|---|
| **Traces to** | RPT-OQ-01, RPT-01, RPT-02 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0028 started as SEV3, was raised to SEV1, then lowered to SEV2 before being resolved
- **When** Neha opens the November 2026 report
- **Then** INC-0028 is counted under SEV1 only, in counts and in time figures

### TC-RPT-036: Incidents affecting several services *(provisional)*
| | |
|---|---|
| **Traces to** | RPT-OQ-02, RPT-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** S1, plus INC-0029 affecting both Payments and Checkout, and INC-0030 marked "Service unknown"
- **When** Neha opens the November 2026 report
- **Then** the total is 40
- **And** INC-0029 is counted once under Payments (13) and once under Checkout (11), and INC-0030 under "Service unknown" (1)

### TC-RPT-037: Unresolved incidents are left out of time to resolve *(provisional)*
| | |
|---|---|
| **Traces to** | RPT-OQ-03, RPT-02 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0036 started 30 Nov 2026 and is still Monitoring on 07 Dec 2026
- **When** Neha opens the November 2026 time-to-resolve report
- **Then** INC-0036 is not part of the median or 90th percentile
- **And** it is shown in a "Not yet resolved" count of 1

### TC-RPT-038: A due update never sent counts as missed *(provisional)*
| | |
|---|---|
| **Traces to** | RPT-OQ-05, RPT-03, RPT-R-04 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** a SEV2 incident had an update due at 11:00, nothing was sent, and the incident was resolved at 11:20 with a final "resolved" update at 11:25
- **When** Neha opens cadence adherence
- **Then** the 11:00 due update counts as missed (not on time)
- **And** the final "resolved" update is not counted as a due update

### TC-RPT-039: Follow-up actions overdue by more than 30 days *(provisional)*
| | |
|---|---|
| **Traces to** | RPT-OQ-06, RPT-06, KPI-10 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** on 07 Dec 2026 two follow-up actions are Open: one due 06 Nov 2026 (31 days overdue) and one due 07 Nov 2026 (30 days overdue)
- **When** Neha opens the follow-up completion report
- **Then** both are counted as overdue
- **And** only the first is counted as overdue by more than 30 days

### Audit and privacy

### TC-RPT-040: Report exports are not kept by IWR
| | |
|---|---|
| **Traces to** | RET-09, RPT-07 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha exported the cadence adherence report yesterday
- **When** she looks in IWR for that exported document
- **Then** IWR offers no stored copy of the export; only the audit record that the export happened is there

### Quality expectations

### TC-RPT-041: Reports work with the keyboard alone and meet WCAG 2.1 AA
| | |
|---|---|
| **Traces to** | QE-14, QE-15 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Neha uses only the keyboard
- **When** she opens a report, sets every filter, reads each figure and exports
- **Then** every step works without a mouse, focus is always visible, and each figure shown as a chart is also available as text
- **And** the report pages meet WCAG 2.1 level AA when checked

### TC-RPT-042: Severity and overdue figures carry text labels
| | |
|---|---|
| **Traces to** | QE-16, RPT-01, RPT-05 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the November 2026 report and the postmortem completion report
- **When** they are viewed in greyscale
- **Then** every severity row and the overdue figure can be identified from its text label

### TC-RPT-043: Dates, times and periods use the IST format
| | |
|---|---|
| **Traces to** | QE-21, RPT-R-05 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the export from TC-RPT-025
- **When** Neha reads the report and the export
- **Then** every date and time appears as `dd MMM yyyy, HH:mm`, 24-hour, labelled IST (for example "07 Dec 2026, 11:42 IST")

### TC-RPT-044: Reports stay correct at ten times the expected volume
| | |
|---|---|
| **Traces to** | QE-22, RPT-01, RPT-08 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** 1,200 incidents across October to December 2026 (400 a month), with known counts per severity and service
- **When** Neha opens the quarter report and applies severity and service filters
- **Then** every count matches the known counts, and the filters work as in TC-RPT-017

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| RPT-01 | Capability | TC-RPT-001, TC-RPT-002, TC-RPT-029, TC-RPT-035, TC-RPT-036, TC-RPT-042, TC-RPT-044 |
| RPT-02 | Capability | TC-RPT-003, TC-RPT-004, TC-RPT-005, TC-RPT-006, TC-RPT-019, TC-RPT-029, TC-RPT-033, TC-RPT-035, TC-RPT-037 |
| RPT-03 | Capability | TC-RPT-007, TC-RPT-008, TC-RPT-029, TC-RPT-034, TC-RPT-038 |
| RPT-04 | Capability | TC-RPT-009, TC-RPT-010 |
| RPT-05 | Capability | TC-RPT-011, TC-RPT-012, TC-RPT-042 |
| RPT-06 | Capability | TC-RPT-013, TC-RPT-014, TC-RPT-039 |
| RPT-07 | Capability | TC-RPT-015, TC-RPT-016, TC-RPT-025, TC-RPT-030, TC-RPT-040 |
| RPT-08 | Capability | TC-RPT-017, TC-RPT-018, TC-RPT-019, TC-RPT-033, TC-RPT-034, TC-RPT-044 |
| RPT-09 | Capability | TC-RPT-020 |
| RPT-10 | Capability | TC-RPT-006, TC-RPT-021 |
| RPT-R-01 | Business rule | TC-RPT-026, TC-RPT-027, TC-RPT-028 |
| RPT-R-02 | Business rule | TC-RPT-022 |
| RPT-R-03 | Business rule | TC-RPT-001, TC-RPT-002, TC-RPT-005, TC-RPT-018, TC-RPT-020, TC-RPT-023, TC-RPT-024, TC-RPT-032 |
| RPT-R-04 | Business rule | TC-RPT-007, TC-RPT-034, TC-RPT-038 |
| RPT-R-05 | Business rule | TC-RPT-025, TC-RPT-030, TC-RPT-043 |
| RPT-US-01 | User story | TC-RPT-029 |
| RPT-US-02 | User story | TC-RPT-030 |
| RPT-E-01 | Edge case | TC-RPT-031 |
| RPT-E-02 | Edge case | TC-RPT-032 |
| RPT-M-01 | Message | TC-RPT-031 |
| RPT-M-02 | Message | TC-RPT-015 |
| LC-R-03 | Lifecycle rule | TC-RPT-005, TC-RPT-006, TC-RPT-021 |
| LC-R-04 | Lifecycle rule | TC-RPT-003, TC-RPT-004 |
| KPI-02 | Success metric | TC-RPT-003 |
| KPI-05 | Success metric | TC-RPT-009 |
| KPI-06 | Success metric | TC-RPT-007, TC-RPT-034 |
| KPI-09 | Success metric | TC-RPT-011 |
| KPI-10 | Success metric | TC-RPT-013, TC-RPT-039 |
| KPI-11 | Success metric | TC-RPT-009 |
| KPI-12 | Success metric | TC-RPT-009 |
| KPI-15 | Success metric | TC-RPT-033 |
| QE-14 | Quality | TC-RPT-041 |
| QE-15 | Quality | TC-RPT-041 |
| QE-16 | Quality | TC-RPT-042 |
| QE-21 | Quality | TC-RPT-043 |
| QE-22 | Quality | TC-RPT-044 |
| AI-P-08 | AI principle (related) | TC-RPT-009 |
| AI-P-10 | AI principle (related) | TC-RPT-009 |
| AI-P-09, PRV-06 | AI principle / privacy | Not tested in this version: they forbid the AI from reading reports, which a manual product check cannot show; reviewed against [07-ai-situation-summary](../07-ai-situation-summary/spec.md) and the other AI modules. |
| PRV-09 | Privacy | TC-RPT-022 |
| RET-09 | Retention | TC-RPT-040 |
| RET-07 | Retention | Not tested in this version: a 7-year period cannot be observed in a manual acceptance run. |
| AUD-01 | Audit | TC-RPT-030 |
| RPT-OQ-01, RPT-OQ-02, RPT-OQ-03, RPT-OQ-05, RPT-OQ-06, RPT-OQ-09, RPT-OQ-10, RPT-OQ-12 | Open questions | TC-RPT-035, TC-RPT-036, TC-RPT-037, TC-RPT-038, TC-RPT-039, TC-RPT-018, TC-RPT-003 and TC-RPT-005, TC-RPT-020 *(provisional)* |
