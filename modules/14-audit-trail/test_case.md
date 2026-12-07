# Audit trail (`AUD`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.14 Audit trail (`AUD`) — [module spec](spec.md) · [root spec](../../spec.md#914-audit-trail-aud) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-AUD-nnn`. "Traces to" lists the spec IDs the case proves. A case's priority is the highest priority of what it traces to (a business rule, message or edge case takes the priority of the capability it serves). A case passes only if every **Then** and **And** after the **When** holds. IDs are never reused. If a case is withdrawn it stays here marked *Withdrawn*. All times are IST, written `dd MMM yyyy, HH:mm`. Audit records are kept to the second (AUD-R-01), so times inside records are written with seconds. A few cases depend on the suggested default of a new open question; they say so, and must be revised if the question is decided differently.

Unless a case says otherwise, "Neha opens the audit trail" means Neha, an Admin, searches it, and "a record shows" means a record with who, what, which item and when.

## Personas and starting conditions

| Who | Account | Notes |
|---|---|---|
| **Neha** | Admin (AR-02), active | Searches, exports and checks the audit trail. |
| **Ravi** | Admin, active (example user, not a root persona) | A second Admin. |
| **Karan** | Member (AR-01), active | Responder on INC-0042. |
| **Priya** | Member, active | IC of INC-0042. |
| **Arjun** | Member, active | Tech/Ops Lead of INC-0042. |
| **Meera** | Member, active | Comms Lead of INC-0042. |
| **Dev** | Member, active | Scribe of INC-0042. |
| **Rahul** | Stakeholder (AR-03), no account | Receives updates for the "Customer Success" audience. |

Shared situations:

- **INC-0042**: SEV2, Payments service, not restricted. Created on 07 Dec 2026 at 02:05:12 from an alert sent by the connected monitoring tool named "Payments Monitoring". Priya acknowledged it at 02:10:40 and is IC. Arjun, Meera, Dev and Karan hold the roles above.
- **INC-0050**: SEV1, Customer Accounts service, **restricted**. Priya is IC. Karan is not invited.
- AI features are on (SET-R-11).

## Test cases

### Capabilities

### TC-AUD-001: An action by a person is recorded with who, what, item and when
| | |
|---|---|
| **Traces to** | AUD-01, AUD-R-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan declares a new incident, INC-0043, at 07 Dec 2026, 09:15:07
- **When** Neha opens the audit trail and finds that record
- **Then** it shows who: Karan; what: incident declared; item: INC-0043; when: 07 Dec 2026, 09:15:07 IST

### TC-AUD-002: An action by an alert source is recorded with the source as the actor
| | |
|---|---|
| **Traces to** | AUD-01, AUD-R-01, LC-INC-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 was created from an alert at 02:05:12
- **When** Neha opens the record of its creation
- **Then** it shows who: "Payments Monitoring" (the alert source); what: created from alert; item: INC-0042; when: 07 Dec 2026, 02:05:12

### TC-AUD-003: An action by IWR itself is recorded with "IWR" as the actor
| | |
|---|---|
| **Traces to** | AUD-01, AUD-R-01, LC-INC-11 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 is Resolved and Priya publishes its required postmortem at 08 Dec 2026, 16:00:30, which closes the incident automatically
- **When** Neha opens the audit trail for INC-0042
- **Then** "postmortem published" shows who: Priya
- **And** "closed" shows who: "IWR", at 08 Dec 2026, 16:00:30 or a second or two later

### TC-AUD-004: There is no way to change or remove a record
| | |
|---|---|
| **Traces to** | AUD-02, AUD-R-02, AUD-E-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is an Admin looking at any record in the audit trail
- **When** she looks for a way to edit, delete, hide or remove it, singly or in bulk
- **Then** no such action exists anywhere in IWR

### TC-AUD-005: Search by person
| | |
|---|---|
| **Traces to** | AUD-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan and Dev have both added notes to INC-0042 today
- **When** Neha searches the audit trail by person "Karan"
- **Then** every record listed has Karan as the actor, and none has Dev

### TC-AUD-006: Filter by action
| | |
|---|---|
| **Traces to** | AUD-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** severity has been changed on three incidents this week
- **When** Neha filters by the action "severity changed"
- **Then** exactly those three severity changes are listed, each with its reason where one was given

### TC-AUD-007: Filter by incident
| | |
|---|---|
| **Traces to** | AUD-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 and INC-0043 both have activity today
- **When** Neha filters by incident INC-0042
- **Then** every record listed concerns INC-0042 or an item within it (a note, task, update, role), and none concerns INC-0043

### TC-AUD-008: Filter by item
| | |
|---|---|
| **Traces to** | AUD-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** the Payments service in the catalog was edited twice this month and Karan's user account once
- **When** Neha filters by the item "Payments" (service), and then by the item "Karan" (user)
- **Then** the first result shows the two service edits with before and after values
- **And** the second shows the change to Karan's account

### TC-AUD-009: Date range includes its first and last day and nothing outside
| | |
|---|---|
| **Traces to** | AUD-03 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** records exist at 06 Dec 2026, 23:59:58; 07 Dec 2026, 00:00:01; 08 Dec 2026, 23:59:58; and 09 Dec 2026, 00:00:01
- **When** Neha filters by the date range 07 Dec 2026 to 08 Dec 2026 (end date included, per the suggested default of AUD-OQ-11)
- **Then** the records at 07 Dec 2026, 00:00:01 and 08 Dec 2026, 23:59:58 are listed
- **And** the records at 06 Dec 2026, 23:59:58 and 09 Dec 2026, 00:00:01 are not

### TC-AUD-010: Filters combine
| | |
|---|---|
| **Traces to** | AUD-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Dev edited notes in INC-0042 and INC-0043 on 07 Dec 2026, and Karan edited a note in INC-0042
- **When** Neha filters by person Dev, action "entry edited", incident INC-0042 and date 07 Dec 2026
- **Then** only Dev's edits in INC-0042 on that day are listed

### TC-AUD-011: Export search results, and the export is recorded
| | |
|---|---|
| **Traces to** | AUD-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha has filtered the audit trail by incident INC-0042
- **When** she exports the results at 07 Dec 2026, 11:00:05
- **Then** she gets a document with exactly the records shown on screen
- **And** a new record shows who: Neha; what: audit trail exported; when: 07 Dec 2026, 11:00:05

### TC-AUD-012: Run an integrity check
| | |
|---|---|
| **Traces to** | AUD-05, AUD-US-02, AUD-M-01 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** the audit trail has been in use since September 2026 and nothing has been altered
- **When** Neha runs an integrity check at 07 Dec 2026, 11:30
- **Then** IWR confirms the trail is intact with AUD-M-01
- **And** no Admin is notified

### TC-AUD-013: A failed integrity check shows where and tells all Admins
| | |
|---|---|
| **Traces to** | AUD-05, AUD-02, AUD-R-02, AUD-US-02, AUD-M-02, N-29 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** a record from around 03 Nov 2026, 14:00 has been altered outside IWR's normal use (for acceptance, this is arranged with the company's security team)
- **When** Neha runs an integrity check
- **Then** IWR shows AUD-M-02 naming 03 Nov 2026, 14:00 and shows where the alteration was detected
- **And** every active Admin, including Neha and Ravi, receives N-29

### Business rules

### TC-AUD-014: Two events in the same minute are told apart by the second
| | |
|---|---|
| **Traces to** | AUD-R-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Arjun moves INC-0042 to Identified at 03:00:05 and Priya changes its severity to SEV1 at 03:00:41
- **When** Neha opens both records
- **Then** they show 03:00:05 and 03:00:41 respectively, in that order

### TC-AUD-015: Changes carry before and after values
| | |
|---|---|
| **Traces to** | AUD-R-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Priya changed INC-0042's severity from SEV2 to SEV1, and later Neha changed the SEV1 update cadence from 30 to 20 minutes
- **When** Neha opens those two records
- **Then** the severity record shows before "SEV2", after "SEV1"
- **And** the settings record shows before "30 min", after "20 min"

### TC-AUD-016: Records refer to timeline content, so a redaction really removes it
| | |
|---|---|
| **Traces to** | AUD-R-03, AUD-R-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan posted a note at 02:40 containing a password by mistake, and Neha redacted it at 02:50 with the reason "Password pasted by mistake"
- **When** Neha opens the audit records for that note (added at 02:40, redacted at 02:50) and exports them
- **Then** neither the records nor the export contain the password anywhere
- **And** the 02:40 record still shows that Karan added a note to INC-0042 at 02:40

### TC-AUD-017: A redaction is recorded with who, when, which entry and reason only
| | |
|---|---|
| **Traces to** | AUD-R-04, AUD-E-02, PRV-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha redacted Karan's 02:40 note at 07 Dec 2026, 02:50:16 with the reason "Password pasted by mistake"
- **When** Neha filters the audit trail by the action "redacted"
- **Then** a record shows who: Neha; what: redacted; which entry: Karan's 02:40 note in INC-0042; when: 07 Dec 2026, 02:50:16; reason: "Password pasted by mistake"
- **And** the removed content is not shown

### TC-AUD-018: Audit retention defaults to 7 years and accepts only 1 to 10 years
| | |
|---|---|
| **Traces to** | AUD-R-05, RET-07 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha opens the retention settings
- **When** she looks at the audit trail period, then tries 0 years, 1 year, 10 years and 11 years in turn
- **Then** the default shown is 7 years
- **And** 1 and 10 years are accepted
- **And** 0 and 11 years are refused with SET-M-01: "Choose a value between 1 and 10."

### TC-AUD-019: Records from years ago are still there
| | |
|---|---|
| **Traces to** | AUD-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** IWR has been in use for more than a year and the audit retention period is the default 7 years
- **When** Neha filters by a date range covering IWR's first week of use
- **Then** every record from that week is still there

### Permissions

### TC-AUD-020: A Member cannot see, search, export or check the audit trail
| | |
|---|---|
| **Traces to** | AUD-03, AUD-04, AUD-05 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Karan is a Member
- **When** he looks for the audit trail, or follows a link to it that an Admin sent him
- **Then** he cannot see any audit record, and has no way to search, export or run an integrity check

### TC-AUD-021: Being IC gives no access to the audit trail
| | |
|---|---|
| **Traces to** | AUD-03 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Priya, a Member, is IC of INC-0042 and INC-0050
- **When** she looks for the audit records of her own incidents
- **Then** she cannot see them

### TC-AUD-022: Every Admin can search, export and check
| | |
|---|---|
| **Traces to** | AUD-03, AUD-04, AUD-05 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Ravi is an Admin
- **When** he searches the audit trail, exports the results and runs an integrity check
- **Then** each one works

### TC-AUD-023: Admins see records about restricted incidents
| | |
|---|---|
| **Traces to** | AUD-03, AUD-04 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** INC-0050 is restricted
- **When** Neha filters the audit trail by INC-0050 and exports the results
- **Then** its records are listed and included in the export

### User stories

### TC-AUD-024: Who approved that update?
| | |
|---|---|
| **Traces to** | AUD-US-01, AUD-01, AUD-03, KPI-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** in INC-0042 Meera requested an AI draft at 02:22:10, edited it at 02:27:45 and 02:29:02, and approved and sent it at 02:30:15 to the "Customer Success" audience by email and Teams and to the status page
- **And** Rahul questions what that update said
- **When** Neha filters the audit trail by INC-0042 and "update sent"
- **Then** she can see, for that update: who requested the draft (Meera, 02:22:10), the AI draft and when it was produced, each edit (Meera, 02:27:45 and 02:29:02), who approved and sent it (Meera, 02:30:15)
- **And** the delivery status for each channel (email, Teams, status page)

### TC-AUD-025: Tamper-evident over months
| | |
|---|---|
| **Traces to** | AUD-US-02, AUD-02, AUD-05 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** the audit trail has been running since September 2026
- **When** Neha runs an integrity check on 07 Dec 2026, 11:30
- **Then** IWR either confirms the whole trail is intact (AUD-M-01), or shows where it was altered (AUD-M-02) and tells all Admins (N-29); it never gives neither answer

### Edge cases

### TC-AUD-026: An Admin tries to remove an audit record
| | |
|---|---|
| **Traces to** | AUD-E-01, AUD-R-02 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Neha wants to remove a record of her own mistaken settings change
- **When** she looks for a way to remove or edit it
- **Then** no such action exists
- **And** the only way to correct the mistake is a new settings change, which is recorded as its own record

### TC-AUD-027: Content is redacted
| | |
|---|---|
| **Traces to** | AUD-E-02, AUD-R-04 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Karan's note in INC-0042 was edited twice and then redacted by Neha
- **When** Neha opens the audit records for the note
- **Then** she sees that it was added, edited twice and redacted, with who and when for each
- **And** none of the versions' content is shown, only that a redaction happened

### Messages

### TC-AUD-028: Wording of AUD-M-01
| | |
|---|---|
| **Traces to** | AUD-M-01 |
| **Priority** | Should |
| **Type** | Message |

- **Given** the trail is intact
- **When** Neha runs an integrity check at 07 Dec 2026, 11:30
- **Then** she sees exactly: "Audit trail intact. Checked 07 Dec 2026, 11:30."

### TC-AUD-029: Wording of AUD-M-02
| | |
|---|---|
| **Traces to** | AUD-M-02 |
| **Priority** | Should |
| **Type** | Message |

- **Given** a record from around 03 Nov 2026, 14:00 has been altered outside IWR's normal use
- **When** Neha runs an integrity check
- **Then** she sees exactly: "The audit trail may have been altered around 03 Nov 2026, 14:00. All Admins have been told."

### Notifications

### TC-AUD-030: N-29 goes to every Admin, in-app and by email, once each
| | |
|---|---|
| **Traces to** | N-29, AUD-05, NTF-R-01 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Neha and Ravi are active Admins, a third Admin was deactivated last week, and Karan is a Member
- **When** an integrity check finds an alteration around 03 Nov 2026, 14:00
- **Then** Neha and Ravi each receive exactly one in-app notification and exactly one email, saying where the problem was detected, with a link to the audit trail
- **And** no Google Chat or Teams message is sent
- **And** the deactivated Admin and Karan receive nothing

### What is recorded

### TC-AUD-031: Sign-in events are recorded
| | |
|---|---|
| **Traces to** | AUD-01, AUTH-R-10 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** on 07 Dec 2026 Karan fails a password attempt, is locked after 5 failures, requests and uses a sign-in link, signs out, requests and completes a password reset; Neha creates Sana, who accepts her invitation; and Neha deactivates a signed-in user, ending their sessions
- **When** Neha filters the audit trail for 07 Dec 2026 and the Sign-in area
- **Then** there is a record for each: failed attempt, lock, link requested, link used, sign-in, sign-out, reset requested, reset completed, invitation sent, invitation accepted, sessions ended by deactivation

### TC-AUD-032: Incident events are recorded, with reasons
| | |
|---|---|
| **Traces to** | AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** in INC-0042: it was created from an alert, Priya acknowledged it, Priya edited the title and description, Arjun added the Checkout service and removed it, Priya downgraded severity from SEV1 to SEV2 with the reason "Impact limited to one region", marked it restricted then lifted the restriction, invited and removed Ravi, resolved it, reopened it with the reason "Errors returned", resolved it again and closed it
- **When** Neha filters by INC-0042
- **Then** each of these events has its own record with who and when, and the downgrade and reopen records show their reasons

### TC-AUD-033: Dismissed, merged, cancelled and linked incidents are recorded
| | |
|---|---|
| **Traces to** | AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Karan dismissed alert-created INC-0044 as a false alarm with a reason, Priya merged INC-0045 into INC-0042, Priya cancelled INC-0046 with a reason, and Arjun declared INC-0047 linked to an incident resolved more than 72 hours earlier
- **When** Neha filters by each of those incidents
- **Then** she finds records for the dismissal, the merge (naming both incidents), the cancellation (with reason) and the link, each with who and when

### TC-AUD-034: Role events, handovers and pages are recorded
| | |
|---|---|
| **Traces to** | AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** in INC-0042 Priya assigned Dev as Scribe and later removed him; Priya offered IC to Arjun, who declined; Priya offered IC to Karan and then withdrew the offer; Priya offered IC to Karan again and he accepted; Ravi then took over as IC; Arjun paged Dev, who joined, and paged Meera, who declined
- **When** Neha filters by INC-0042 and the Roles area
- **Then** each event has its own record: assigned, removed, handover offered (three times), declined, withdrawn, accepted, Admin takeover, the two pages and each response

### TC-AUD-035: Timeline events are recorded, each version of an edit included
| | |
|---|---|
| **Traces to** | AUD-01, AUD-R-03 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Karan added a note at 02:15, edited it at 02:18 and again at 02:21, Dev tagged it "Finding", pinned and later unpinned it, and Karan withdrew another note
- **When** Neha filters by INC-0042 and the Timeline area
- **Then** there are records for: added, edited at 02:18, edited at 02:21, tagged, pinned, unpinned and withdrawn
- **And** from each edit record Neha can reach that version of the note as kept with the incident

### TC-AUD-036: Task and follow-up action events are recorded
| | |
|---|---|
| **Traces to** | AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Arjun created a task for Karan, reassigned it to Dev, Dev moved it to In progress, and when INC-0042 closed Priya converted another open task into a follow-up action
- **When** Neha filters by INC-0042 and the Tasks and follow-up actions area
- **Then** there are records for created, assigned, reassigned, status changed and converted, each with who and when

### TC-AUD-037: Update events are recorded, including retries and corrections
| | |
|---|---|
| **Traces to** | AUD-01, KPI-07 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** in INC-0042 Meera discarded one hand-written draft, sent an update whose Teams delivery failed and was retried by IWR, and later sent a correction to it
- **When** Neha filters by INC-0042 and the Updates area
- **Then** there are records for: draft created (by hand), discarded, draft created, approved and sent (by Meera), delivery status per channel including the failure, each retry (by "IWR"), and the correction
- **And** every sent update has an "approved and sent" record naming a person

### TC-AUD-038: Postmortem events are recorded
| | |
|---|---|
| **Traces to** | AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** for INC-0042 Dev generated the postmortem draft, edited it, the owner changed from Priya to Arjun, Arjun named Meera as reviewer, Meera commented, a blame flag was raised and Arjun accepted its rewording, another flag was dismissed, Priya published it, added an addendum and Karan exported it
- **When** Neha filters by INC-0042 and the Postmortems area
- **Then** there is a record for each of these events, with who and when

### TC-AUD-039: Every AI output and what a person did with it is recorded
| | |
|---|---|
| **Traces to** | AUD-01, AI-P-10 |
| **Priority** | Must |
| **Type** | AI |

- **Given** in INC-0042 the situation summary refreshed and Dev corrected one point; the AI suggested two tasks, Arjun accepted one with edits and dismissed the other; the AI drafted an update that Meera edited and sent; the update safety check warned about a name; and Karan rated the summary "not helpful" with a comment
- **When** Neha filters by INC-0042 and the AI area
- **Then** there is a record for each AI output (summary refresh, both suggestions, the draft, the check) marked as AI output, with "IWR" as the actor and when it was produced
- **And** a record for each person's response: corrected (Dev), accepted with edits and dismissed (Arjun), edited (Meera), and the "not helpful" rating (Karan)

### TC-AUD-040: Administration changes are recorded with before and after values
| | |
|---|---|
| **Traces to** | AUD-01, AUD-R-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha changed Karan's role from Member to Admin, added Dev as an owner of the Search service, switched off an alert source, renamed the "Leadership" audience to "Senior Leadership", edited the SEV2 update template and changed the SEV1–SEV2 acknowledgement timeout from 5 to 10 minutes
- **When** she filters by the Administration area
- **Then** each change has a record with who, when, and before and after values

### TC-AUD-041: Refused alerts are recorded
| | |
|---|---|
| **Traces to** | AUD-01, ALR-R-02 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** an alert arrives at 04:12:09 from a monitoring tool that is not connected
- **When** Neha opens the audit trail for that time
- **Then** a record shows the alert was refused, from which source, and when

### TC-AUD-042: Opening a restricted incident is recorded
| | |
|---|---|
| **Traces to** | AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** INC-0050 is restricted, Priya opens it at 05:00:00 and Ravi opens it at 05:10:00
- **When** Neha filters by INC-0050 and the Access area
- **Then** there is a record for each opening, naming Priya and Ravi with their times
- **And** opening the non-restricted INC-0042 produces no Access record

### TC-AUD-043: Every export is recorded
| | |
|---|---|
| **Traces to** | AUD-01, AUD-04, PRV-09 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha exported the postmortem completion report with the filter "last month, SEV1–SEV2", Karan exported the INC-0042 postmortem, and Ravi exported audit-trail search results
- **When** Neha filters by the Exports area
- **Then** there are three records: who exported what and when, the report record showing its filters

### Audit and privacy

### TC-AUD-044: The AI never cites the audit trail
| | |
|---|---|
| **Traces to** | AI-P-09, PRV-06 |
| **Priority** | Must |
| **Type** | AI |

- **Given** INC-0042 has a situation summary, an AI update draft and AI task suggestions
- **When** Neha opens the sources behind every statement in them
- **Then** every source is a timeline entry, alert, task, update or catalog entry of INC-0042; none is an audit record

### TC-AUD-045: An action that took effect just before an interruption still has its record
| | |
|---|---|
| **Traces to** | QE-12, AUD-01 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Arjun moves INC-0042 to Monitoring at 06:00:02 and his connection drops a moment later
- **When** Neha opens the audit trail for INC-0042
- **Then** the status change is recorded at 06:00:02 with Arjun as the actor, exactly once

### Quality expectations

### TC-AUD-046: Audit screens meet WCAG 2.1 AA
| | |
|---|---|
| **Traces to** | QE-14 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the audit search, filters, results, export and integrity check screens, and AUD-M-01 and AUD-M-02
- **When** they are reviewed against WCAG 2.1 level AA
- **Then** no failures are found

### TC-AUD-047: The audit trail can be used by keyboard alone
| | |
|---|---|
| **Traces to** | QE-15 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Neha uses only the keyboard
- **When** she filters by incident and date range, opens a record, exports the results and runs an integrity check
- **Then** she can complete each one without a mouse or touch

### TC-AUD-048: Times are IST, 24-hour, with the date first
| | |
|---|---|
| **Traces to** | QE-21, AUD-R-01 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Priya changed severity at 07 Dec 2026, 14:05:33 IST
- **When** Neha opens the record and its export
- **Then** the time reads `07 Dec 2026, 14:05:33` (24-hour, seconds shown per the suggested default of AUD-OQ-04), labelled IST, in both

### TC-AUD-049: Search stays usable at ten times expected use
| | |
|---|---|
| **Traces to** | QE-22, AUD-03 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** a year of IWR use at ten times the expected level (about 400 incidents a month and 3,000 users)
- **When** Neha filters by one incident, and then by one person over the whole year
- **Then** each result appears promptly, and every matching record is included

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| AUD-01 | Capability | TC-AUD-001, 002, 003, 024, 031, 032, 033, 034, 035, 036, 037, 038, 039, 040, 041, 042, 043, 045 |
| AUD-02 | Capability | TC-AUD-004, 013, 025 |
| AUD-03 | Capability | TC-AUD-005, 006, 007, 008, 009, 010, 020, 021, 022, 023, 024, 049 |
| AUD-04 | Capability | TC-AUD-011, 020, 022, 023, 043 |
| AUD-05 | Capability | TC-AUD-012, 013, 020, 022, 025, 030 |
| AUD-R-01 | Business rule | TC-AUD-001, 002, 003, 014, 015, 040, 048 |
| AUD-R-02 | Business rule | TC-AUD-004, 013, 026 |
| AUD-R-03 | Business rule | TC-AUD-016, 035 |
| AUD-R-04 | Business rule | TC-AUD-016, 017, 027 |
| AUD-R-05 | Business rule | TC-AUD-018, 019 |
| AUD-US-01 | User story | TC-AUD-024 |
| AUD-US-02 | User story | TC-AUD-012, 013, 025 |
| AUD-E-01 | Edge case | TC-AUD-004, 026 |
| AUD-E-02 | Edge case | TC-AUD-017, 027 |
| AUD-M-01 | Message | TC-AUD-012, 028 |
| AUD-M-02 | Message | TC-AUD-013, 029 |
| N-29 | Notification | TC-AUD-013, 030 |
| AI-P-10 | AI principle | TC-AUD-039 |
| AI-P-09 | AI principle | TC-AUD-044 |
| QE-12 | Quality expectation | TC-AUD-045 |
| QE-14 | Quality expectation | TC-AUD-046 |
| QE-15 | Quality expectation | TC-AUD-047 |
| QE-21 | Quality expectation | TC-AUD-048 |
| QE-22 | Quality expectation | TC-AUD-049 |
