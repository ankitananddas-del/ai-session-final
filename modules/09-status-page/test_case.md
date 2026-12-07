# Internal status page (`STP`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.9 Internal status page (`STP`) — [module spec](spec.md) · [root spec](../../spec.md#99-internal-status-page-stp) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-STP-nnn`. "Traces to" lists the spec IDs the case proves. A case's priority is the highest priority of the items it traces to. A case passes only if every **Then** and **And** after the **When** holds; if any one fails, the case fails. IDs are never reused: a withdrawn case stays in this document marked *Withdrawn*. All times are IST, 24-hour. Where a rule is still an open question in the root spec (OQ-17, OQ-18, OQ-26), the case checks the suggested default and says so.

## Personas and starting conditions

| Persona | Account role | Role in these cases |
|---|---|---|
| **Rahul** | Stakeholder (no account) | Reads the status page from inside the company |
| **Karan** | Member | Reads the status page; Responder on INC-0042 |
| **Meera** | Member | Comms Lead of INC-0042 |
| **Priya** | Member | IC of INC-0042 |
| **Arjun** | Member | IC of INC-0080 (no Comms Lead) |
| **Neha** | Admin | IC of restricted INC-0060 |

**Shared starting conditions:**

- **S1.** INC-0042, SEV1, status Identified, internal title "Ledger saturation after the 01:50 change", stakeholder-facing title "Card payments partially failing", affected services Payments and Payment Gateway, Priya IC, Meera Comms Lead, Karan Responder. Two updates were sent that included the status page: at 02:30 and at 03:00. The timeline has notes, a situation summary, two tasks and an AI draft in progress.
- **S2.** INC-0060, SEV2, restricted, open, Neha IC.
- **S3.** INC-0061, SEV2, Triggered (created from an alert, not yet acknowledged).
- **S4.** INC-0080, SEV3, Investigating, Arjun IC, no update sent yet.

## Test cases

### Capabilities

### TC-STP-001: Open incidents listed with the right details
| | |
|---|---|
| **Traces to** | STP-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Rahul opens the status page
- **Then** INC-0042 is listed under open incidents as "Card payments partially failing"
- **And** it shows affected services Payments and Payment Gateway, status *Identified*, and the text of the 03:00 update with its sent time

### TC-STP-002: Restricted, Triggered and not-yet-updated incidents are not listed
| | |
|---|---|
| **Traces to** | STP-01, STP-R-02, STP-R-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1, S2, S3 and S4
- **When** Rahul opens the status page
- **Then** only INC-0042 is listed; INC-0060, INC-0061 and INC-0080 do not appear in any form

### TC-STP-003: Incidents resolved in the last 7 days are listed
| | |
|---|---|
| **Traces to** | STP-02, STP-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 was resolved on 04 Dec 2026, 03:40 and its final update was sent at 03:45
- **When** Rahul opens the status page on 07 Dec 2026
- **Then** INC-0042 is listed under "Resolved in the last 7 days" with status *Resolved* and its final update

### TC-STP-004: 7-day resolved window boundary
| | |
|---|---|
| **Traces to** | STP-02, STP-R-05 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0042 was resolved on 07 Dec 2026, 10:00
- **When** the page is viewed on 14 Dec 2026 at 09:59 and again at 10:01
- **Then** at 09:59 INC-0042 is still listed under "Resolved in the last 7 days"
- **And** at 10:01 it is no longer listed

### TC-STP-005: The page refreshes by itself
| | |
|---|---|
| **Traces to** | STP-03, STP-R-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Rahul has the page open showing the 03:00 update
- **When** Meera sends a new update that includes the status page at 03:30
- **Then** by 03:31 the page shows the 03:30 update as the latest, without Rahul reloading

### TC-STP-006: The page does not stay stale without saying so
| | |
|---|---|
| **Traces to** | STP-03, STP-E-04, STP-M-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Rahul has the page open, last refreshed successfully at 03:10, and the page then cannot get fresh information
- **When** he looks at it at 03:15
- **Then** it does not present itself as current: it shows "This page may be out of date. Last updated 03:10."

### TC-STP-007: Update history oldest to newest
| | |
|---|---|
| **Traces to** | STP-04 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** S1
- **When** Rahul opens INC-0042's update history on the page
- **Then** he sees the 02:30 update first and the 03:00 update second, each with its sent time

### TC-STP-008: "All clear" when nothing is open
| | |
|---|---|
| **Traces to** | STP-05, STP-M-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** no incident is open that is shown on the page, and the page last checked at 11:20
- **When** Rahul opens it
- **Then** it shows "No open incidents. Last checked 11:20."

### TC-STP-009: "All clear" does not hide a visible open incident, and does not reveal hidden ones
| | |
|---|---|
| **Traces to** | STP-05, STP-R-03, KPI-14 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** first only S2 and S3 exist (restricted and Triggered), and later S1 also exists
- **When** Rahul views the page in each situation
- **Then** with only S2 and S3 the page shows the all-clear state, with no count, hint or placeholder for INC-0060 or INC-0061
- **And** once INC-0042 is shown, the all-clear message is not shown

### TC-STP-010: Readable on a phone
| | |
|---|---|
| **Traces to** | STP-06, QE-18 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Rahul opens the page on a phone browser
- **Then** he can read the title, affected services, status and latest update of INC-0042 without zooming or scrolling sideways

### Business rules

### TC-STP-011: Only sent updates; nothing internal
| | |
|---|---|
| **Traces to** | STP-R-01, SUM-R-07, PRV-08 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1, with an AI draft in progress and a discarded draft in the history
- **When** Rahul reads everything the page shows for INC-0042
- **Then** he sees only the two sent updates
- **And** he sees no timeline note, no situation summary, no AI draft (in progress or discarded), no task, no AI label, and no name of Priya, Meera, Karan or anyone else working on the incident

### TC-STP-012: An incident appears from its first update that includes the status page
| | |
|---|---|
| **Traces to** | STP-R-02, OQ-17 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S4, not shown on the page
- **When** Arjun sends INC-0080's first update, including the status page, at 14:10
- **Then** by 14:11 INC-0080 appears under open incidents with that update

### TC-STP-013: An update sent only to audiences does not make an incident appear
| | |
|---|---|
| **Traces to** | STP-R-02 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S4
- **When** Arjun sends INC-0080's first update to the Checkout Support audience only, with the status page deselected
- **Then** INC-0080 still does not appear on the page

### TC-STP-014: Marking an incident restricted removes it at once
| | |
|---|---|
| **Traces to** | STP-R-03, UPD-E-07, INC-R-15, KPI-14 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and Rahul and Karan both have the page open
- **When** Priya marks INC-0042 restricted at 03:20
- **Then** INC-0042 disappears from both open pages at once, without them reloading
- **And** it does not appear for anyone who opens the page afterwards, in either list or in any history

### TC-STP-015: The stakeholder-facing title, never the internal title
| | |
|---|---|
| **Traces to** | STP-R-04, UPD-R-09 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Rahul reads the page, and Meera then changes the stakeholder-facing title to "Card and wallet payments partially failing" at 03:25
- **Then** the page never shows "Ledger saturation after the 01:50 change"
- **And** by 03:26 the page shows the new title; the 02:30 and 03:00 updates' own text is unchanged

### TC-STP-016: A cancelled incident is removed after its final update
| | |
|---|---|
| **Traces to** | STP-R-05, INC-R-09, LC-INC-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0050 is shown on the page with one update
- **When** its IC sends a final update "This turned out to be a false alarm" including the status page at 05:00, and then cancels the incident at 05:02
- **Then** the final update appears on the page by 05:01
- **And** by 05:03 INC-0050 is no longer on the page in either list

### TC-STP-017: A merged incident is replaced by the surviving incident
| | |
|---|---|
| **Traces to** | STP-R-05, INC-R-11, LC-INC-09 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0043 and INC-0042 are both shown on the page
- **When** INC-0043 is merged into INC-0042 at 03:40
- **Then** by 03:41 INC-0043 is no longer shown
- **And** INC-0042 is still shown with its own title, status and latest update

### TC-STP-018: Update and status change appear within 60 seconds (boundary)
| | |
|---|---|
| **Traces to** | STP-R-06 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** S1 with Rahul's page open
- **When** Priya moves INC-0042 to Monitoring at exactly 04:00:00, and the page is checked at 04:00:10 and at 04:01:00
- **Then** at 04:00:10 the page may still show *Identified* (either is a pass)
- **And** at 04:01:00 it must show *Monitoring*; if not, the case fails

### TC-STP-019: No sign-in inside the company (proposed default)
| | |
|---|---|
| **Traces to** | STP-R-07, OQ-18, AS-12 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** OQ-18 at its suggested default
- **When** Rahul, who has no IWR account, opens the status page from inside the company
- **Then** he sees the page without being asked to sign in

### TC-STP-020: Not reachable from outside the company (proposed default)
| | |
|---|---|
| **Traces to** | STP-R-07, OQ-18, NG-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** OQ-18 at its suggested default
- **When** someone tries to open the status page from outside the company
- **Then** the page cannot be reached and nothing about any incident is shown

### TC-STP-021: Corrected marker
| | |
|---|---|
| **Traces to** | STP-R-08, UPD-R-10, LC-UPD-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Meera sends a correction to the 02:30 update at 03:10, including the status page
- **Then** the page's history for INC-0042 shows the correction with "Correction to the update sent at 02:30"
- **And** a *Corrected* marker is shown next to the correction, and the 02:30 update's text is unchanged

### Permissions

### TC-STP-022: Stakeholders, Members and Admins can read the page
| | |
|---|---|
| **Traces to** | AR-01, AR-02, AR-03, STP-01 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1
- **When** Rahul, Karan and Neha each open the status page
- **Then** each sees the same listing for INC-0042

### TC-STP-023: Nobody can edit the page directly
| | |
|---|---|
| **Traces to** | STP-R-01, UPD-R-04 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1
- **When** Neha (Admin), Meera (Comms Lead) and Priya (IC) each open the status page
- **Then** none of them is offered any way to add, change, hide or remove anything on it
- **And** the only way to change what it shows is by sending an update, changing status or title, or restricting the incident in IWR

### TC-STP-024: An Admin who can see a restricted incident still does not see it on the page
| | |
|---|---|
| **Traces to** | STP-R-03, AR-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S2
- **When** Neha, who is IC of INC-0060, opens the status page
- **Then** INC-0060 is not shown to her either

### User stories

### TC-STP-025: Check without asking
| | |
|---|---|
| **Traces to** | STP-US-01, STP-01, STP-03, QE-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 has two sent updates
- **When** Rahul opens the status page
- **Then** within about 2 seconds he sees "Card payments partially failing", the affected services, status *Identified* and the latest update
- **When** the page is open and a new update is sent
- **Then** it appears within 60 seconds without Rahul reloading

### TC-STP-026: Restricted and unconfirmed incidents stay off
| | |
|---|---|
| **Traces to** | STP-US-02, STP-R-02, STP-R-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** INC-0060 is restricted and INC-0061 is Triggered
- **When** Rahul, Karan and Neha each view the status page
- **Then** neither INC-0060 nor INC-0061 appears for any of them

### TC-STP-027: Recent history
| | |
|---|---|
| **Traces to** | STP-US-03, STP-02, STP-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 was resolved 3 days ago
- **When** Rahul views the page
- **Then** it is listed under "Resolved in the last 7 days" with its final update
- **And** when he views the page more than 7 days after the resolution, it is no longer listed

### Edge cases

### TC-STP-028: Open incident with no update yet
| | |
|---|---|
| **Traces to** | STP-E-01, OQ-17 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** S4 (Investigating, no update sent)
- **When** Rahul views the page
- **Then** INC-0080 is not shown

### TC-STP-029: Status changes without a new update
| | |
|---|---|
| **Traces to** | STP-E-02, STP-R-06 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** S1, latest update sent at 03:00
- **When** Priya moves INC-0042 to Monitoring at 03:20 and no update is sent
- **Then** by 03:21 the page shows status *Monitoring*
- **And** the latest update text is still the 03:00 update, unchanged

### TC-STP-030: A resolved incident is reopened
| | |
|---|---|
| **Traces to** | STP-E-03, INC-R-12 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** INC-0042 was resolved at 04:00 and is listed under "Resolved in the last 7 days"
- **When** Priya reopens it at 10:00 with a reason
- **Then** by 10:01 it is listed under open incidents with status *Investigating*, and not under the resolved list

### TC-STP-031: The page cannot get fresh information
| | |
|---|---|
| **Traces to** | STP-E-04, STP-M-03 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Rahul has the page open, last refreshed successfully at 03:10
- **When** the page cannot get fresh information for several minutes, and then can again
- **Then** while it cannot, the page shows STP-M-03 with "03:10"
- **And** once it can again, the message goes away and the page shows current information

### Messages

### TC-STP-032: Nothing-open wording
| | |
|---|---|
| **Traces to** | STP-M-01 |
| **Priority** | Must |
| **Type** | Message |

- **Given** no incident is shown as open, and the page last checked at 09:45
- **When** Rahul views the page
- **Then** it shows exactly "No open incidents. Last checked 09:45."

### TC-STP-033: Footer wording
| | |
|---|---|
| **Traces to** | STP-M-02, QE-21 |
| **Priority** | Must |
| **Type** | Message |

- **Given** any state of the page (incidents shown, all clear, or out of date)
- **When** Rahul scrolls to the bottom
- **Then** the footer reads exactly "This page shows approved updates only. All times are IST."

### TC-STP-034: Out-of-date wording
| | |
|---|---|
| **Traces to** | STP-M-03 |
| **Priority** | Must |
| **Type** | Message |

- **Given** the last successful refresh was at 16:40 and fresh information cannot be fetched
- **When** Rahul views the page
- **Then** it shows exactly "This page may be out of date. Last updated 16:40."

### Notifications

### TC-STP-035: N-11 reaches the status page with the right content
| | |
|---|---|
| **Traces to** | N-11, UPD-06, STP-R-01 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1
- **When** Meera sends an update at 03:30 to Leadership and the status page
- **Then** the page shows, for that update, the stakeholder-facing title, impact, current status, what we are doing, next update time and the time sent
- **And** it contains no name, note or AI label

### TC-STP-036: The page shows the update even when email or chat delivery fails
| | |
|---|---|
| **Traces to** | N-11, UPD-R-11, QE-13 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** all email and Teams delivery is failing
- **When** Meera sends an update at 03:30 to Leadership and the status page
- **Then** by 03:31 the update is on the status page, while the email and Teams channels show *Failed* and are retried

### Audit and privacy

### TC-STP-037: Restricted content never reaches the page
| | |
|---|---|
| **Traces to** | KPI-14, STP-R-03, UPD-R-05, RK-11 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** over a day: INC-0060 is restricted from the start and sends updates to the Security Council audience; INC-0042 is shown on the page and is then restricted at 03:20; INC-0065 (not restricted) is merged into INC-0060
- **When** the status page, its resolved list and every update history on it are checked throughout the day
- **Then** INC-0060 never appears, INC-0042 is gone from 03:20 onwards (including its earlier updates), and INC-0065 leaves the page when merged
- **And** no update text from any restricted incident appears anywhere on the page

### TC-STP-038: Only approved updates appear
| | |
|---|---|
| **Traces to** | KPI-07, STP-R-01, UPD-R-04 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** INC-0042's update history in IWR
- **When** each update shown on the status page is compared with it
- **Then** every update on the page matches, word for word, a Sent update with a named approver in the audit trail

### TC-STP-039: Severity is not shown (suggested default)
| | |
|---|---|
| **Traces to** | OQ-26, STP-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1 (SEV1) and OQ-26 at its suggested default
- **When** Rahul views the page
- **Then** INC-0042's listing shows no severity; it shows only the stakeholder-facing title, affected services, current status and latest update

### Quality expectations

### TC-STP-040: Loads in about 2 seconds
| | |
|---|---|
| **Traces to** | QE-06 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** 5 incidents shown as open and 6 in the resolved list
- **When** Rahul opens the page ten times through the day
- **Then** each time the full page is readable within about 2 seconds

### TC-STP-041: Available during the outages it reports
| | |
|---|---|
| **Traces to** | QE-09, QE-10, RK-01 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the company's customer-facing services (Payments, Checkout, Customer Accounts) are all down
- **When** Rahul opens the status page at any hour
- **Then** the page loads and shows current information

### TC-STP-042: Accessible, and status not shown by colour alone
| | |
|---|---|
| **Traces to** | QE-14, QE-16 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** S1 with INC-0042 *Identified* and one incident *Resolved*
- **When** the page is checked with a screen reader, with the keyboard only, and in grey-scale
- **Then** every listing, status and update can be reached and read; each status is written out as text
- **And** the page meets WCAG 2.1 level AA

### TC-STP-043: Plain language throughout
| | |
|---|---|
| **Traces to** | QE-19, STP-R-04 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** S1
- **When** Rahul reads the whole page
- **Then** it uses stakeholder-facing titles and approved update text only; there is no internal title, incident role, internal code or jargon in any text the page itself adds

### TC-STP-044: Times in IST, 24-hour
| | |
|---|---|
| **Traces to** | QE-21, RK-12 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** an update sent on 07 Dec 2026 at 14:05
- **When** Rahul views it on the page
- **Then** its time reads "07 Dec 2026, 14:05" (or "14:05"), in 24-hour form, never "2:05 PM", and the footer says all times are IST

### TC-STP-045: Holds at ten times normal scale
| | |
|---|---|
| **Traces to** | QE-22, QE-06, STP-R-06 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** 50 incidents are shown as open and many staff have the page open at once
- **When** a new update is sent for one incident and another changes status
- **Then** the page still loads in about 2 seconds for a new reader, and both changes appear for everyone within 60 seconds

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| STP-01 | Capability | TC-STP-001, TC-STP-002, TC-STP-022, TC-STP-025, TC-STP-039 |
| STP-02 | Capability | TC-STP-003, TC-STP-004, TC-STP-027 |
| STP-03 | Capability | TC-STP-005, TC-STP-006, TC-STP-025 |
| STP-04 | Capability | TC-STP-007 |
| STP-05 | Capability | TC-STP-008, TC-STP-009 |
| STP-06 | Capability | TC-STP-010 |
| STP-R-01 | Business rule | TC-STP-011, TC-STP-023, TC-STP-035, TC-STP-038 |
| STP-R-02 | Business rule | TC-STP-002, TC-STP-012, TC-STP-013, TC-STP-026 |
| STP-R-03 | Business rule | TC-STP-002, TC-STP-009, TC-STP-014, TC-STP-024, TC-STP-026, TC-STP-037 |
| STP-R-04 | Business rule | TC-STP-015, TC-STP-043 |
| STP-R-05 | Business rule | TC-STP-003, TC-STP-004, TC-STP-016, TC-STP-017, TC-STP-027 |
| STP-R-06 | Business rule | TC-STP-005, TC-STP-018, TC-STP-029, TC-STP-045 |
| STP-R-07 | Business rule | TC-STP-019, TC-STP-020 |
| STP-R-08 | Business rule | TC-STP-021 |
| STP-US-01 | User story | TC-STP-025 |
| STP-US-02 | User story | TC-STP-026 |
| STP-US-03 | User story | TC-STP-027 |
| STP-E-01 | Edge case | TC-STP-028 |
| STP-E-02 | Edge case | TC-STP-029 |
| STP-E-03 | Edge case | TC-STP-030 |
| STP-E-04 | Edge case | TC-STP-006, TC-STP-031 |
| STP-M-01 | Message | TC-STP-008, TC-STP-032 |
| STP-M-02 | Message | TC-STP-033 |
| STP-M-03 | Message | TC-STP-006, TC-STP-031, TC-STP-034 |
| N-11 | Notification (status page destination) | TC-STP-035, TC-STP-036 |
| QE-06 | Quality | TC-STP-025, TC-STP-040, TC-STP-045 |
| QE-09 | Quality | TC-STP-041 |
| QE-10 | Quality | TC-STP-041 |
| QE-13 | Quality | TC-STP-036 |
| QE-14 | Quality | TC-STP-042 |
| QE-16 | Quality | TC-STP-042 |
| QE-18 | Quality | TC-STP-010 |
| QE-19 | Quality | TC-STP-043 |
| QE-21 | Quality | TC-STP-033, TC-STP-044 |
| QE-22 | Quality | TC-STP-045 |
| AI-P-01 | AI principle (constraint) | TC-STP-011, TC-STP-038 |
| AI-P-09 | AI principle (constraint) | TC-STP-014, TC-STP-037 |
| PRV-08 | Privacy | TC-STP-011 |
| KPI-07 | Success metric | TC-STP-038 |
| KPI-14 | Success metric | TC-STP-009, TC-STP-014, TC-STP-037 |
| STP-OQ-01 to STP-OQ-05 | Open question | Not tested in this version: open; cases will be added once decided |
