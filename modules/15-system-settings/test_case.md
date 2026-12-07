# System settings (`SET`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.15 System settings (`SET`) — [module spec](spec.md) · [root spec](../../spec.md#915-system-settings-set) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-SET-nnn`. "Traces to" lists the spec IDs the case proves. A case's priority is the highest priority of what it traces to (Must, Should, Could). A case passes only if every **Then** and **And** after the **When** holds. IDs are never reused; a withdrawn case stays in this document marked *Withdrawn*. Where a case depends on a suggested default from an open question, the open question is named in "Traces to"; if the decision changes, the case changes with it. For range checks, "refused" always means the value is not saved, the earlier value stays in force, and SET-M-01 is shown with the range for that setting.

## Personas and starting conditions

**Personas** (from root §5)

| Persona | Account role | Used here as |
|---|---|---|
| Neha | Admin | Changes settings |
| Karan | Member | Declares incidents; on the "Engineering Managers" audience |
| Priya | Member | IC of INC-0042 |
| Meera | Member | Comms Lead of INC-0042 |
| Dev | Member | Scribe of INC-0042 |
| Arjun | Member | Tech/Ops Lead of INC-0042 |
| Rahul | Stakeholder (no account) | On the "Customer Success" audience |

A second Admin, Ravi, exists.

**Starting settings (S1):** every setting is at its root default (SET-R-01 to SET-R-10, §11.5), and AI features are on, except where a case says otherwise.

**Audiences (A1)**

| Audience | Email addresses | Chat channel | Follows |
|---|---|---|---|
| Leadership | the leadership mailing list | Teams channel "Leadership Updates" | SEV1, SEV2 |
| Customer Success | the customer success leads' addresses, including Rahul's | Google Chat space "CS Incidents" | SEV1; service Payment Gateway |
| Engineering Managers | Karan's and two other managers' addresses | – | SEV1 |

**Incidents (I1)**

- INC-0042: open SEV1, Identified, Payment Gateway affected, not restricted. Priya IC, Meera Comms Lead, Dev Scribe, Arjun Tech/Ops Lead. Last update sent 07 Dec 2026, 10:00 to Leadership and Customer Success.
- INC-0043: open SEV3, Investigating, Checkout affected. No updates sent.
- INC-0050: SEV2, resolved on Friday 04 Dec 2026, 16:00; postmortem required.

Unless a case says otherwise, each case starts from S1, A1 and I1 on Monday 07 Dec 2026.

## Test cases

### Capabilities

### TC-SET-001: Admin edits a severity definition and declarers see it
| | |
|---|---|
| **Traces to** | SET-01, SET-R-01, INC-R-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** the SEV3 definition is the draft wording
- **When** Neha changes it to "Limited impact on a standard service or a small group of users. A workaround exists." and saves
- **Then** when Karan next declares an incident, the severity chooser shows that new wording under SEV3
- **And** the other three definitions are unchanged

### TC-SET-002: Tighten SEV1 cadence for an open incident
| | |
|---|---|
| **Traces to** | SET-02, SET-R-12, SET-US-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 (SEV1) had its last update at 10:00 and the SEV1 cadence is 30 minutes, so the next update is due at 10:30
- **When** Neha changes the SEV1 cadence to 20 minutes at 10:05
- **Then** INC-0042's header shows the next update due at 10:20

### TC-SET-003: New acknowledgement timeout is used for a new Triggered incident
| | |
|---|---|
| **Traces to** | SET-03, SET-R-02, ALR-R-04, N-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha has changed the SEV1–SEV2 acknowledgement timeout from 5 to 3 minutes
- **When** a SEV2 alert creates a Triggered incident at 11:00 and nobody acknowledges it
- **Then** its escalation contacts and all Admins receive N-02 at 11:03, not before

### TC-SET-004: New reminder interval is used
| | |
|---|---|
| **Traces to** | SET-03, SET-R-04, ALR-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha has changed the reminder interval from 5 to 10 minutes
- **When** a SEV2 Triggered incident escalates at 11:05 and nobody acts
- **Then** the next reminder is sent at 11:15, not at 11:10

### TC-SET-005: New flood threshold and window are used
| | |
|---|---|
| **Traces to** | SET-04, SET-R-05, ALR-R-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha has changed the flood threshold to 5 alerts and the window to 2 minutes
- **When** one alert source sends 6 different alerts between 11:00 and 11:01
- **Then** the 6th alert causes the Triggered incidents to be grouped into the earliest one, as a flood

### TC-SET-006: Postmortem due period change applies only to incidents resolved afterwards
| | |
|---|---|
| **Traces to** | SET-05, SET-R-09, SET-R-12 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0050 was resolved on Fri 04 Dec 2026, so its postmortem is due 11 Dec 2026 (5 business days)
- **When** Neha changes the postmortem due period to 3 business days at 10:00 on Mon 07 Dec 2026, and INC-0051 (SEV1) is resolved at 11:00 the same day
- **Then** INC-0050's postmortem is still due 11 Dec 2026
- **And** INC-0051's postmortem is due 10 Dec 2026 (3 business days)

### TC-SET-007: Admin creates an audience that becomes a default
| | |
|---|---|
| **Traces to** | SET-06, UPD-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha creates an audience "Support Leads" with two email addresses and the Teams channel "Support Floor", following SEV1, SEV2 and the service Checkout
- **When** Meera opens an update draft for INC-0042 (SEV1)
- **Then** "Support Leads" is among the default audiences selected
- **And** when the Comms Lead of a SEV3 incident affecting Checkout opens a draft, "Support Leads" is also selected by default

### TC-SET-008: An audience in use can be edited
| | |
|---|---|
| **Traces to** | SET-06, SET-R-15 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** "Customer Success" received INC-0042's update at 10:00 and INC-0042 is open
- **When** Neha adds an email address to "Customer Success" and saves
- **Then** the change is saved
- **And** INC-0042's next update to "Customer Success" also goes to the added address

### TC-SET-009: An audience in use by an open incident cannot be removed
| | |
|---|---|
| **Traces to** | SET-R-15, SET-OQ-07 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** "Leadership" received INC-0042's update and INC-0042 is open
- **When** Neha tries to remove "Leadership"
- **Then** the removal is refused, she is told an open incident uses it, and "Leadership" stays

### TC-SET-010: An audience no open incident uses can be removed
| | |
|---|---|
| **Traces to** | SET-06, SET-R-15, SET-OQ-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** "Engineering Managers" has only been used by incidents that are now Resolved or Closed
- **When** Neha removes it
- **Then** it no longer appears in the list of audiences or in any new draft's audience choices

### TC-SET-011: An audience must have an email address or chat channel
| | |
|---|---|
| **Traces to** | SET-06, SET-R-15 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is creating an audience "Finance" following SEV1
- **When** she saves it with no email address and no chat channel
- **Then** the save is refused and she is told it needs at least one email address or chat channel
- **And** when she edits "Engineering Managers" to remove all its email addresses, that save is refused too

### TC-SET-012: Admin sets a retention period
| | |
|---|---|
| **Traces to** | SET-07, SET-R-10, RET-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** in-app notifications are kept for 90 days
- **When** Neha changes it to 180 days and saves
- **Then** the retention settings show in-app notifications kept for 180 days

### TC-SET-013: Switch AI off for everyone
| | |
|---|---|
| **Traces to** | SET-08, SET-R-14, SET-US-02, SET-M-02, SUM-M-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** AI features are on, and Priya is viewing INC-0042 and Karan is viewing INC-0043
- **When** Neha switches AI features off and confirms SET-M-02
- **Then** within 60 seconds both war rooms' summary panels show "AI assistance is turned off. The IC or Scribe can keep this summary up to date by hand."
- **And** Dev can type each of the six summary parts by hand on INC-0042

### TC-SET-014: Cancelling the AI-off confirmation keeps AI on
| | |
|---|---|
| **Traces to** | SET-08, SET-M-02 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** AI features are on
- **When** Neha selects to turn AI off and then cancels the confirmation
- **Then** AI features stay on and the summaries keep refreshing
- **And** no settings change is recorded

### TC-SET-015: Switch AI back on
| | |
|---|---|
| **Traces to** | SET-08, SET-R-11, SET-OQ-09 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** AI features are off and Dev has typed the summary for INC-0042 by hand
- **When** Neha switches AI features on
- **Then** within 60 seconds AI drafts and suggestions are offered again
- **And** Dev's hand-written summary points are kept until a person changes them

### TC-SET-016: Admin changes template wording
| | |
|---|---|
| **Traces to** | SET-09, SET-R-16, UPD-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** the SEV1 template has the four parts impact, current status, what we are doing and next update time
- **When** Neha changes the wording of the "what we are doing" part and saves
- **Then** the next SEV1 draft that Meera starts by hand shows the new wording, still in the same four parts

### TC-SET-017: A template cannot lose one of its four parts
| | |
|---|---|
| **Traces to** | SET-09, SET-R-16 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is editing the SEV2 template
- **When** she removes the "next update time" part and saves
- **Then** the save is refused, she is told the template must contain impact, current status, what we are doing and next update time, and the template is unchanged

### TC-SET-018: Holidays are not counted as business days
| | |
|---|---|
| **Traces to** | SET-10, SET-R-09, PM-R-05 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** on 07 Dec 2026 Neha adds Fri 25 Dec 2026 to the holiday list, and the postmortem due period is 5 business days
- **When** INC-0060 (SEV2) is resolved on Wed 23 Dec 2026
- **Then** its postmortem is due 31 Dec 2026, not 30 Dec 2026 as it would be without the holiday, because 25 Dec 2026 is not a business day
- **And** the holiday list shows the date as `25 Dec 2026`

### TC-SET-019: One AI feature can be turned off on its own
| | |
|---|---|
| **Traces to** | SET-11 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** AI features are on
- **When** Neha turns off task suggestions only
- **Then** within 60 seconds no task suggestions appear on any incident, and the task panel says so; tasks can be created by hand
- **And** the situation summary still refreshes and update drafts can still be requested

### TC-SET-020: Turning all AI off overrides individual switches
| | |
|---|---|
| **Traces to** | SET-08, SET-11, SET-OQ-04 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** task suggestions are off individually and every other feature is on
- **When** Neha turns all AI off, and later turns all AI back on
- **Then** while all AI is off, no AI feature is offered anywhere
- **And** after turning it back on, every feature returns except task suggestions, which stay off

### Business rules (incl. boundaries)

### TC-SET-021: Severity definitions must have 1 to 4 sentences
| | |
|---|---|
| **Traces to** | SET-R-01, SET-01, SET-OQ-03 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing the SEV4 definition
- **When** she saves it empty, then with one sentence, then with four sentences, then with five sentences
- **Then** the empty definition is refused
- **And** one sentence and four sentences are both saved
- **And** five sentences are refused and the four-sentence definition stays in force

### TC-SET-022: Acknowledgement timeout SEV1–SEV2 range
| | |
|---|---|
| **Traces to** | SET-R-02, SET-E-01, SET-M-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing the SEV1–SEV2 acknowledgement timeout
- **When** she enters 1, then 30, then 0, then 31 minutes, saving each
- **Then** 1 and 30 are saved
- **And** 0 and 31 are refused with "Choose a value between 1 and 30."

### TC-SET-023: Acknowledgement timeout SEV3–SEV4 range
| | |
|---|---|
| **Traces to** | SET-R-03, SET-E-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing the SEV3–SEV4 acknowledgement timeout
- **When** she enters 5, 120, 4 and 121 minutes, saving each
- **Then** 5 and 120 are saved
- **And** 4 and 121 are refused with "Choose a value between 5 and 120."

### TC-SET-024: Reminder interval range
| | |
|---|---|
| **Traces to** | SET-R-04, SET-E-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing the unacknowledged reminder interval
- **When** she enters 1, 30, 0 and 31 minutes, saving each
- **Then** 1 and 30 are saved
- **And** 0 and 31 are refused with "Choose a value between 1 and 30."

### TC-SET-025: Flood threshold range
| | |
|---|---|
| **Traces to** | SET-R-05, SET-E-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing the flood threshold
- **When** she enters 3, 100, 2 and 101 alerts, saving each
- **Then** 3 and 100 are saved
- **And** 2 and 101 are refused with "Choose a value between 3 and 100."

### TC-SET-026: Flood window range
| | |
|---|---|
| **Traces to** | SET-R-05, SET-E-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing the flood window
- **When** she enters 1, 60, 0 and 61 minutes, saving each
- **Then** 1 and 60 are saved
- **And** 0 and 61 are refused with "Choose a value between 1 and 60."

### TC-SET-027: SEV1 and SEV2 cadence ranges
| | |
|---|---|
| **Traces to** | SET-R-06, SET-02, UPD-R-06 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing update cadences
- **When** she enters for SEV1: 10, 120, 9 and 121 minutes; and for SEV2: 15, 240, 14 and 241 minutes, saving each
- **Then** SEV1 10 and 120, and SEV2 15 and 240, are saved
- **And** SEV1 9 and 121 are refused with "Choose a value between 10 and 120.", and SEV2 14 and 241 with "Choose a value between 15 and 240."

### TC-SET-028: SEV3 and SEV4 cadence options and ranges
| | |
|---|---|
| **Traces to** | SET-R-06, UPD-R-06 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing update cadences
- **When** for SEV3 she chooses "on each status change", then every 30, 480, 29 and 481 minutes; and for SEV4 she chooses "none", then every 60, 1440, 59 and 1441 minutes, saving each
- **Then** "on each status change", 30 and 480 are saved for SEV3, and "none", 60 and 1440 for SEV4
- **And** SEV3 29 and 481 are refused with "Choose a value between 30 and 480.", and SEV4 59 and 1441 with "Choose a value between 60 and 1440."

### TC-SET-029: Update reminder lead time and overdue repeat ranges
| | |
|---|---|
| **Traces to** | SET-R-07, SET-E-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing update reminder timings
- **When** she enters a lead time of 1, 15, 0 and 16 minutes, and an overdue repeat of 5, 60, 4 and 61 minutes, saving each
- **Then** lead times 1 and 15, and repeats 5 and 60, are saved
- **And** lead times 0 and 16 are refused with "Choose a value between 1 and 15.", and repeats 4 and 61 with "Choose a value between 5 and 60."

### TC-SET-030: Update delivery retry period range
| | |
|---|---|
| **Traces to** | SET-R-08, SET-E-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing the update delivery retry period
- **When** she enters 5, 120, 4 and 121 minutes, saving each
- **Then** 5 and 120 are saved
- **And** 4 and 121 are refused with "Choose a value between 5 and 120."

### TC-SET-031: Postmortem due period range
| | |
|---|---|
| **Traces to** | SET-R-09, SET-05, SET-E-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing the postmortem due period
- **When** she enters 1, 20, 0 and 21 business days, saving each
- **Then** 1 and 20 are saved
- **And** 0 and 21 are refused with "Choose a value between 1 and 20."

### TC-SET-032: Incident and follow-up action retention ranges
| | |
|---|---|
| **Traces to** | SET-R-10, SET-07, RET-01, RET-02 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing retention for incidents (RET-01) and follow-up actions (RET-02)
- **When** she enters 1, 7, 0 and 8 years for each, saving each
- **Then** 1 and 7 years are saved for both
- **And** 0 and 8 years are refused for both, with "Choose a value between 1 and 7."

### TC-SET-033: Raw alert content and sign-in record retention ranges
| | |
|---|---|
| **Traces to** | SET-R-10, RET-03, RET-05 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing retention for raw alert content (RET-03) and sign-in records (RET-05)
- **When** she enters 90 days, 3 years, 89 days, and a value just over 3 years for each, saving each
- **Then** 90 days and 3 years are saved for both
- **And** 89 days and the value over 3 years are refused, with "Choose a value between 90 days and 3 years."

### TC-SET-034: In-app notification and chat identity retention ranges
| | |
|---|---|
| **Traces to** | SET-R-10, RET-04, RET-06 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing retention for in-app notifications (RET-04) and deactivated users' chat identities (RET-06)
- **When** she enters 30, 365, 29 and 366 days for each, saving each
- **Then** 30 and 365 days are saved for both
- **And** 29 and 366 days are refused, with "Choose a value between 30 and 365."

### TC-SET-035: Audit trail retention range
| | |
|---|---|
| **Traces to** | SET-R-10, RET-07 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is editing audit trail retention
- **When** she enters 1, 10, 0 and 11 years, saving each
- **Then** 1 and 10 years are saved
- **And** 0 and 11 years are refused with "Choose a value between 1 and 10."

### TC-SET-036: Fixed values are not offered as settings
| | |
|---|---|
| **Traces to** | SET-R-10, RET-08, RET-09, §9.15 fixed values |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha opens every settings page
- **When** she looks for presence retention, report export retention, the reopen window, the status page's resolved list, the account lock and the password reset link validity
- **Then** none of them can be changed
- **And** presence is shown as "Not kept" and report exports as "Not kept by IWR"

### TC-SET-037: AI features can only be On or Off
| | |
|---|---|
| **Traces to** | SET-R-11 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha opens the AI setting
- **When** she looks at the choices
- **Then** the only choices are On and Off

### TC-SET-038: Acknowledgement timeout change applies to a Triggered incident from its next calculation
| | |
|---|---|
| **Traces to** | SET-R-12, SET-R-03, SET-OQ-02, N-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** a SEV3 incident was Triggered by its first alert at 10:00 and would escalate at 10:15
- **When** Neha changes the SEV3–SEV4 timeout to 10 minutes at 10:05
- **Then** the escalation (N-02) is sent at 10:10

### TC-SET-039: Reminder interval change applies from the next reminder
| | |
|---|---|
| **Traces to** | SET-R-12, SET-R-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** a SEV2 Triggered incident escalated at 10:05 and the next reminder is due at 10:10
- **When** Neha changes the reminder interval to 10 minutes at 10:07
- **Then** the next reminder is sent at 10:15, and the escalation already sent at 10:05 is unchanged

### TC-SET-040: A shorter cadence that makes an update already due
| | |
|---|---|
| **Traces to** | SET-R-12, SET-OQ-02, N-10 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0042's last update was sent at 10:00 with a 30-minute cadence
- **When** Neha changes the SEV1 cadence to 10 minutes at 10:15
- **Then** INC-0042's update is shown as overdue straight away, the header shows "Update overdue by 5 min", and Meera and Priya receive N-10

### TC-SET-041: Every settings change is recorded with before and after values
| | |
|---|---|
| **Traces to** | SET-R-13, AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** at 10:05:12 Neha changed the SEV1 cadence from 30 to 20 minutes
- **When** Ravi filters the audit trail for settings changes on 07 Dec 2026
- **Then** he sees the change with Neha as who, "SEV1 update cadence", before "30 min", after "20 min", and the time `07 Dec 2026, 10:05:12`

### TC-SET-042: Audience, template, holiday and retention changes are recorded
| | |
|---|---|
| **Traces to** | SET-R-13, SET-06, SET-09, SET-10, SET-07 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha adds an email address to "Customer Success", edits the SEV1 template wording, adds 25 Dec 2026 as a holiday and changes in-app notification retention from 90 to 180 days
- **When** she searches the audit trail for her own changes
- **Then** each appears with who, when, which setting or audience, and its before and after values

### TC-SET-043: Turning AI off and on is recorded
| | |
|---|---|
| **Traces to** | SET-R-13, SET-08, AI-P-10 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha turned AI off at 11:00 and on at 11:30
- **When** Ravi searches the audit trail for AI setting changes
- **Then** both changes appear, with Neha as who, the times, and "On" → "Off" and "Off" → "On"

### TC-SET-044: Existing AI outputs keep their labels when AI is turned off
| | |
|---|---|
| **Traces to** | SET-R-14, AI-P-02 |
| **Priority** | Must |
| **Type** | AI |

- **Given** INC-0042 has an AI update draft labelled "AI draft · 10:12" and an AI task suggestion labelled "AI suggestion"
- **When** Neha turns AI off
- **Then** the existing draft and suggestion still show their AI labels and the time they were produced

### TC-SET-045: Each AI panel offers the manual way when AI is off
| | |
|---|---|
| **Traces to** | SET-R-14, AI-P-07, QE-13, AI-F-01, AI-F-02, AI-F-03, AI-F-04, AI-F-05, AI-F-06 |
| **Priority** | Must |
| **Type** | AI |

- **Given** AI features are off
- **When** Dev opens INC-0042's summary, Meera selects **Draft update**, Arjun looks at the task panel, and Priya opens INC-0050's postmortem
- **Then** the summary panel says AI is off and Dev can write it by hand
- **And** Meera gets the SEV1 template pre-filled with the stakeholder-facing title, affected services, current status and next due time, and the safety check says it is unavailable
- **And** the task panel says suggestions are off, and Arjun can create tasks by hand
- **And** Priya gets the blank postmortem template with facts and timings filled in, and the blame check says it is unavailable
- **And** nothing blocks any of them from finishing their work by hand

### TC-SET-046: AI off takes effect within 60 seconds everywhere
| | |
|---|---|
| **Traces to** | SET-R-14, SET-US-02 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** five war rooms are open in different people's browsers
- **When** Neha turns AI off at 11:00:00
- **Then** by 11:01:00 every one of the five war rooms shows that AI is off, without anyone reloading
- **And** no new AI summary refresh, draft or suggestion appears anywhere after 11:01:00

### TC-SET-047: Restricted incidents still have no default audiences
| | |
|---|---|
| **Traces to** | SET-06, UPD-R-05, KPI-14 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** "Leadership" follows SEV1, and INC-0061 is a restricted SEV1 incident
- **When** its IC opens an update draft
- **Then** no audience is selected, "Leadership" must be chosen explicitly if wanted, and the status page option is unavailable

### Permissions

### TC-SET-048: Members cannot open or change settings
| | |
|---|---|
| **Traces to** | SET-01 to SET-11, AR-02, §11.4 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Karan is a Member
- **When** he looks for any settings page, or opens a link to one
- **Then** he is refused and sees no setting values
- **And** nothing changes

### TC-SET-049: Incident roles give no access to settings
| | |
|---|---|
| **Traces to** | SET-06, SET-09, AR-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Meera is Comms Lead and Priya is IC of INC-0042, both Members
- **When** Meera tries to edit the SEV1 template or the "Leadership" audience, and Priya tries to change the SEV1 cadence
- **Then** both are refused and nothing changes
- **And** Meera can still use the SEV1 template and choose audiences when writing INC-0042's update

### TC-SET-050: Members read severity definitions but cannot edit them
| | |
|---|---|
| **Traces to** | SET-01, INC-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Karan is declaring an incident
- **When** he opens the severity chooser
- **Then** he sees each severity's current definition
- **And** he is offered no way to edit them

### TC-SET-051: Being on an audience gives no extra access
| | |
|---|---|
| **Traces to** | SET-06, §5.1 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Karan is on "Engineering Managers", and Rahul (no account) is on "Customer Success"
- **When** an update for restricted SEV1 incident INC-0061 is sent only to "Leadership"
- **Then** Karan still cannot see INC-0061 in IWR and cannot open settings
- **And** Rahul receives only updates sent to "Customer Success" and cannot sign in to IWR

### TC-SET-052: Admins can change every setting
| | |
|---|---|
| **Traces to** | SET-01 to SET-11, AR-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Ravi is an Admin
- **When** he opens the settings
- **Then** he can view and change each setting in SET-01 to SET-11

### Edge cases

### TC-SET-053: A value outside its range is refused and the range is shown
| | |
|---|---|
| **Traces to** | SET-E-01, SET-M-01 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** the update delivery retry period is 30 minutes
- **When** Neha enters 200 minutes and saves
- **Then** it is refused, the allowed range is shown as "Choose a value between 5 and 120.", and 30 minutes stays in force

### TC-SET-054: AI switched off while a draft is being generated
| | |
|---|---|
| **Traces to** | SET-E-02, UPD-E-01 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Meera has selected **Draft update** on INC-0042 and the draft is still being generated
- **When** Neha turns AI off
- **Then** the generation stops and Meera sees the SEV1 template, with the known facts filled in
- **And** no AI draft appears afterwards

### Messages

### TC-SET-055: Wording of the out-of-range message
| | |
|---|---|
| **Traces to** | SET-M-01 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Neha is editing the SEV1–SEV2 acknowledgement timeout
- **When** she enters 45 minutes
- **Then** the message reads exactly: "Choose a value between 1 and 30."

### TC-SET-056: Wording of the AI-off confirmation
| | |
|---|---|
| **Traces to** | SET-M-02, QE-19 |
| **Priority** | Must |
| **Type** | Message |

- **Given** AI features are on
- **When** Neha selects to turn them off
- **Then** before anything changes she sees exactly: "Turn off AI features for everyone? Summaries, drafts and suggestions will stop within a minute. Everything can still be done by hand."

### Notifications

### TC-SET-057: Update reminder lead time setting controls when N-09 is sent
| | |
|---|---|
| **Traces to** | N-09, SET-R-07 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0042's next update is due at 10:30
- **When** Neha changes the reminder lead time from 5 to 10 minutes at 10:10
- **Then** Meera receives N-09 at 10:20, with a link to a ready draft, not at 10:25

### TC-SET-058: Overdue repeat setting controls how often N-10 repeats
| | |
|---|---|
| **Traces to** | N-10, SET-R-07 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0042's update was due at 10:30, nothing has been sent, and Meera and Priya received N-10 at 10:30
- **When** Neha changes the overdue repeat from 15 to 10 minutes at 10:32
- **Then** N-10 repeats to Meera and Priya at 10:40, not at 10:45

### TC-SET-059: Audiences decide where a sent update goes
| | |
|---|---|
| **Traces to** | N-11, SET-06 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** the default audiences for INC-0042 (SEV1, Payment Gateway) are Leadership, Customer Success and Engineering Managers
- **When** Meera approves and sends an update to those defaults and the status page
- **Then** the leadership mailing list gets one email and "Leadership Updates" gets one Teams post; the customer success addresses (including Rahul's) get one email each and "CS Incidents" gets one Google Chat post; Engineering Managers get one email each and no chat post
- **And** the update appears on the status page, and participants get it in-app

### TC-SET-060: Retry period setting controls when N-12 is sent
| | |
|---|---|
| **Traces to** | N-12, SET-R-08 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Neha has set the delivery retry period to 10 minutes
- **When** an update sent at 11:00 cannot be delivered to "Leadership Updates" and keeps failing
- **Then** Meera and Priya receive N-12 at about 11:10, naming the audience and channel that failed, with a link to resend

### TC-SET-061: Holidays move postmortem reminders
| | |
|---|---|
| **Traces to** | N-21, SET-10, SET-R-09 |
| **Priority** | Should |
| **Type** | Notification |

- **Given** 25 Dec 2026 is on the holiday list, and INC-0060's postmortem is due 31 Dec 2026
- **When** the due date approaches
- **Then** the owner and IC receive N-21 ("due in 1 business day") on 30 Dec 2026
- **And** no reminder treats 25 Dec 2026 as a business day

### TC-SET-062: Timeout setting controls when N-02 is first sent and repeated
| | |
|---|---|
| **Traces to** | N-02, SET-R-02, SET-R-04 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** the SEV1–SEV2 timeout is 3 minutes and the reminder interval is 2 minutes
- **When** a SEV1 Triggered incident is created at 12:00 and nobody acts
- **Then** its escalation contacts and all Admins receive N-02 at 12:03, then again at 12:05 and 12:07

### Audit and privacy

### TC-SET-063: AI stays off until outside AI processing is approved
| | |
|---|---|
| **Traces to** | PRV-11, SET-R-11, SET-OQ-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** OQ-21 has not been answered at launch
- **When** anyone opens a war room on the first day
- **Then** AI features are off, every AI panel says so, and all work can be done by hand
- **And** the settings page shows AI features as Off

### TC-SET-064: Audience contact details are used only for updates
| | |
|---|---|
| **Traces to** | PRV-02, SET-06 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Rahul's address is on "Customer Success"
- **When** incidents are declared, paged, assigned and resolved over a day, without any update being sent to "Customer Success"
- **Then** Rahul receives nothing from IWR
- **And** audience addresses never appear as people to page or assign

### Quality expectations

### TC-SET-065: A half-edited template survives a short interruption
| | |
|---|---|
| **Traces to** | QE-12 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Neha has changed the wording of two template parts but not saved
- **When** her connection drops for 20 seconds and returns
- **Then** her edits are still there and she can save them

### TC-SET-066: Settings are accessible and can be changed by keyboard alone
| | |
|---|---|
| **Traces to** | QE-14, QE-15 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Neha uses only the keyboard and a screen reader
- **When** she changes a timeout, adds an audience, edits a template and turns AI off
- **Then** she can do all of it without a mouse
- **And** every field, its allowed range and the out-of-range message are announced as text, meeting WCAG 2.1 AA

### TC-SET-067: Template wording that reaches stakeholders is plain
| | |
|---|---|
| **Traces to** | QE-19, SET-R-16 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the default templates for SEV1–SEV4
- **When** a communications reviewer reads each part's wording
- **Then** it uses plain language with no internal jargon, and each part's heading is one of impact, current status, what we are doing and next update time

### TC-SET-068: Dates and times in settings use the IST format
| | |
|---|---|
| **Traces to** | QE-21 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the holiday list contains 25 Dec 2026, and Neha changed a setting at 10:05
- **When** she views the holiday list and the audit trail entry
- **Then** the holiday is shown as `25 Dec 2026` and the change time as `07 Dec 2026, 10:05` (24-hour, IST)

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| SET-01 | Capability | TC-SET-001, 021, 050 |
| SET-02 | Capability | TC-SET-002, 027 |
| SET-03 | Capability | TC-SET-003, 004 |
| SET-04 | Capability | TC-SET-005 |
| SET-05 | Capability | TC-SET-006, 031 |
| SET-06 | Capability | TC-SET-007, 008, 010, 011, 047, 059, 064 |
| SET-07 | Capability | TC-SET-012, 032 |
| SET-08 | Capability | TC-SET-013, 014, 015, 020 |
| SET-09 | Capability | TC-SET-016, 017 |
| SET-10 | Capability | TC-SET-018, 061 |
| SET-11 | Capability | TC-SET-019, 020 |
| SET-01 to SET-11 (permission) | Capability | TC-SET-048, 052 |
| SET-R-01 | Rule | TC-SET-001, 021 |
| SET-R-02 | Rule | TC-SET-003, 022, 062 |
| SET-R-03 | Rule | TC-SET-023, 038 |
| SET-R-04 | Rule | TC-SET-004, 024, 039, 062 |
| SET-R-05 | Rule | TC-SET-005, 025, 026 |
| SET-R-06 | Rule | TC-SET-027, 028 |
| SET-R-07 | Rule | TC-SET-029, 057, 058 |
| SET-R-08 | Rule | TC-SET-030, 060 |
| SET-R-09 | Rule | TC-SET-006, 018, 031, 061 |
| SET-R-10 | Rule | TC-SET-012, 032, 033, 034, 035, 036 |
| SET-R-11 | Rule | TC-SET-015, 037, 063 |
| SET-R-12 | Rule | TC-SET-002, 006, 038, 039, 040 |
| SET-R-13 | Rule | TC-SET-041, 042, 043 |
| SET-R-14 | Rule | TC-SET-013, 044, 045, 046 |
| SET-R-15 | Rule | TC-SET-008, 009, 010, 011 |
| SET-R-16 | Rule | TC-SET-016, 017, 067 |
| Fixed values (§9.15) | Rule | TC-SET-036 |
| SET-US-01 | User story | TC-SET-002 |
| SET-US-02 | User story | TC-SET-013, 046 |
| SET-E-01 | Edge case | TC-SET-022, 023, 024, 025, 026, 029, 030, 031, 053 |
| SET-E-02 | Edge case | TC-SET-054 |
| SET-M-01 | Message | TC-SET-022, 053, 055 |
| SET-M-02 | Message | TC-SET-013, 014, 056 |
| N-02 | Notification (timing governed) | TC-SET-003, 038, 062 |
| N-09 | Notification (timing governed) | TC-SET-057 |
| N-10 | Notification (timing governed) | TC-SET-040, 058 |
| N-11 | Notification (audiences governed) | TC-SET-059 |
| N-12 | Notification (timing governed) | TC-SET-060 |
| N-21 | Notification (timing governed) | TC-SET-061 |
| QE-12 | Quality | TC-SET-065 |
| QE-13 | Quality | TC-SET-045 |
| QE-14 | Quality | TC-SET-066 |
| QE-15 | Quality | TC-SET-066 |
| QE-19 | Quality | TC-SET-056, 067 |
| QE-21 | Quality | TC-SET-018, 041, 068 |
| RET-01 to RET-07 | Retention (configured) | TC-SET-012, 032, 033, 034, 035 |
| RET-08, RET-09 | Retention (fixed) | TC-SET-036 |
| PRV-02 | Privacy | TC-SET-064 |
| PRV-11 | Privacy | TC-SET-063 |
| AI-P-02 | AI principle | TC-SET-044 |
| AI-P-07 | AI principle | TC-SET-013, 045 |
| AI-P-10 | AI principle | TC-SET-043 |
| AI-F-01 to AI-F-06 (when off) | AI feature | TC-SET-045 |
| SET-OQ-01 | Open question (suggested default) | TC-SET-063 |
| SET-OQ-02 | Open question (suggested default) | TC-SET-038, 040 |
| SET-OQ-03 | Open question (suggested default) | TC-SET-021 |
| SET-OQ-04 | Open question (suggested default) | TC-SET-020 |
| SET-OQ-07 | Open question (suggested default) | TC-SET-009, 010 |
| SET-OQ-09 | Open question (suggested default) | TC-SET-015 |
| SET-OQ-05, 06, 08, 10, 11 | Open questions | Not tested in this version: no agreed behaviour yet; cases will be added once decided. |
