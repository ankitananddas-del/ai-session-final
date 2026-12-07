# Incident declaration and management (`INC`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.5 Incident declaration and management (`INC`) — [module spec](spec.md) · [root spec](../../spec.md#95-incident-declaration-and-management-inc) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-INC-nnn`. "Traces to" lists the spec IDs the case proves. The priority is the highest priority of what it traces to (lifecycle moves, role rules, messages and edge cases count as Must unless they belong to a lower-priority capability). A case passes only if every **Then** and **And** holds. IDs are never reused; a withdrawn case stays in the document marked *Withdrawn*. Example times are on 07 Dec 2026 in IST unless a date is given.

## Personas and starting conditions

| Persona | Account role | Usual incident role in these cases |
|---|---|---|
| **Karan** | Member | Responder; owner of the Payments service |
| **Neha** | Admin | Not a participant unless stated |
| **Rahul** | Stakeholder (no account) | Receives updates and reads the status page |
| **Priya** | Member | IC |
| **Arjun** | Member | Tech/Ops Lead |
| **Meera** | Member | Comms Lead |
| **Dev** | Member | Scribe |
| **Asha** | Member | Not a participant (a Viewer when she opens a non-restricted incident) |
| **Vikram** | Member | Owner of the Checkout service, not a participant |

Services in the catalog: **Payments** (owner Karan, escalation contact Vikram), **Checkout** (owner Vikram), **Customer Accounts** (owner Asha). Payments and Checkout have team chat channels.

Shared starting situations:

- **S1:** INC-0042 is SEV2, Investigating, not restricted, affects Payments, and was declared by Priya at 02:10. Priya is IC, Arjun is Tech/Ops Lead, Meera is Comms Lead, Dev is Scribe and Karan is a Responder.
- **S2:** INC-0060 is a restricted SEV1 declared by Neha, who is its IC. Arjun and Karan are invited and are Responders. Asha and Priya are not invited.
- **S3:** INC-0061 is Triggered at SEV2 from an alert matched to Payments, which arrived at 03:00. Nobody has acknowledged it.

## Test cases

### Capabilities

### TC-INC-001: Declare an incident and become IC
| | |
|---|---|
| **Traces to** | INC-01, INC-R-01, LC-INC-02, IR-R-01, IR-R-02, INC-US-01, QE-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is signed in and holds no role in any incident
- **When** he enters the title "Card payments failing", chooses SEV2, enters the description "Card payments are failing for some customers" and submits
- **Then** a new incident is created in Investigating with a new reference such as INC-0070
- **And** Karan is shown as its only IC
- **And** he is taken straight to its war room
- **And** the time from opening the form to arriving in the war room is under 30 seconds

### TC-INC-002: Declaring without a title creates nothing
| | |
|---|---|
| **Traces to** | INC-01, INC-R-01, INC-US-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan has opened the declaration form
- **When** he chooses SEV2, enters a description, leaves the title empty and submits
- **Then** he is told the title is missing
- **And** no incident is created and no reference is used up in the incident list

### TC-INC-003: Declaring without a severity or description creates nothing
| | |
|---|---|
| **Traces to** | INC-R-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan has opened the declaration form
- **When** he enters a title and description but no severity and submits
- **Then** he is told the severity is missing and nothing is created
- **When** he then chooses SEV3, clears the description and submits
- **Then** he is told the description is missing and nothing is created

### TC-INC-004: Services and the restricted flag are optional at declaration
| | |
|---|---|
| **Traces to** | INC-01, INC-R-01, INC-E-06 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Karan has opened the declaration form
- **When** he declares a SEV3 incident with a title and description, no affected services and the restricted flag off
- **Then** the incident is created in Investigating with Karan as IC
- **And** its war room asks for affected services to be added
- **And** no responders are suggested until a service is added

### TC-INC-005: Severity definitions are shown while choosing
| | |
|---|---|
| **Traces to** | INC-02, INC-R-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** the severity definitions are the draft wording in §9.15
- **When** Karan opens the severity chooser on the declaration form
- **Then** each of SEV1 to SEV4 is shown with its name and definition, for example "SEV2: Major — A critical or important service is badly degraded, or a significant group of users is affected, with no reasonable workaround."
- **And** the same definitions are shown when Priya changes the severity of INC-0042

### TC-INC-006: Edited severity definitions appear in the chooser
| | |
|---|---|
| **Traces to** | INC-R-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha has changed the SEV4 definition to "No current user impact. A risk to fix this week."
- **When** Karan next opens the severity chooser
- **Then** SEV4 shows the new wording, and no other definition has changed

### TC-INC-007: Possible duplicate shown while declaring
| | |
|---|---|
| **Traces to** | INC-03, INC-US-02, INC-M-01 |
| **Priority** | Should |
| **Type** | Message |

- **Given** INC-0041 "Card payments failing" is open and affects Payments
- **When** Karan selects Payments as an affected service while declaring
- **Then** he sees exactly: "Possible duplicate: INC-0041 'Card payments failing' is open and affects Payments. Join it instead?" with the buttons **Join INC-0041** and **Declare anyway**
- **When** he selects **Join INC-0041**
- **Then** no new incident is created and he is a Responder on INC-0041

### TC-INC-008: Declare anyway after a possible duplicate
| | |
|---|---|
| **Traces to** | INC-03, INC-M-01 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** Karan sees INC-M-01 for INC-0041 while declaring
- **When** he selects **Declare anyway** and submits
- **Then** a new incident is created with Karan as IC, and INC-0041 is unchanged

### TC-INC-009: Restricted incidents are never offered as possible duplicates to people who cannot see them
| | |
|---|---|
| **Traces to** | INC-03, INC-R-16 |
| **Priority** | Should |
| **Type** | Permission |

- **Given** S2, and INC-0060 affects Customer Accounts
- **When** Asha selects Customer Accounts while declaring
- **Then** no possible-duplicate message mentions INC-0060

### TC-INC-010: Upgrade severity without a reason
| | |
|---|---|
| **Traces to** | INC-04, INC-R-03, LC-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Priya changes the severity from SEV2 to SEV1 without a reason
- **Then** INC-0042 is SEV1 at once
- **And** the timeline shows the change from SEV2 to SEV1 by Priya

### TC-INC-011: Downgrade requires a reason
| | |
|---|---|
| **Traces to** | INC-04, INC-R-03, INC-US-03, INC-M-02, LC-R-05 |
| **Priority** | Must |
| **Type** | Message |

- **Given** INC-0042 is SEV1 with Priya as IC
- **When** Priya chooses SEV2
- **Then** she sees exactly: "Why are you lowering the severity to SEV2? This is shown on the timeline."
- **When** she enters "Only some card types affected" and confirms
- **Then** INC-0042 is SEV2 and the timeline shows the change with the reason

### TC-INC-012: A downgrade without a reason is not saved
| | |
|---|---|
| **Traces to** | INC-04, INC-R-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** INC-0042 is SEV1 with Priya as IC
- **When** Priya chooses SEV2 and tries to confirm with the reason empty
- **Then** the change is refused and INC-0042 stays SEV1

### TC-INC-013: A severity change recalculates when the next update is due
| | |
|---|---|
| **Traces to** | INC-R-03, INC-US-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, the last update was sent at 10:00, and the next is due at 11:00 (SEV2, 60 minutes)
- **When** Priya upgrades INC-0042 to SEV1 at 10:10
- **Then** the war room header shows the next update due at 10:30 (30 minutes after the last sent update)

### TC-INC-014: Severity can change while Resolved but not once final
| | |
|---|---|
| **Traces to** | LC-R-05, LC-R-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0042 is Resolved
- **When** Priya upgrades it to SEV1
- **Then** the change is saved and shown on the timeline
- **Given** INC-0044 is Closed
- **When** Priya, its former IC, or Neha tries to change its severity
- **Then** no severity change is possible and INC-0044 keeps its severity

### TC-INC-015: Move between Investigating, Identified and Monitoring in any order
| | |
|---|---|
| **Traces to** | INC-05, LC-INC-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Priya moves INC-0042 to Monitoring with the note "Fix in place"
- **Then** it is Monitoring and the timeline shows the move and the note
- **When** she moves it to Identified without a note, and then to Investigating
- **Then** each move is accepted and appears on the timeline

### TC-INC-016: Assign the lead roles and a Responder
| | |
|---|---|
| **Traces to** | INC-06, INC-R-04, IR-R-04, N-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0070 is Investigating with Karan as IC and no other roles filled
- **When** Karan assigns Arjun as Tech/Ops Lead, Meera as Comms Lead, Dev as Scribe and Asha as Responder
- **Then** each assignment takes effect at once, with no acceptance step
- **And** each person receives N-05 naming their role, the severity, reference, title and Karan as the assigner
- **And** the war room header shows each role holder

### TC-INC-017: Only one of each lead role at a time
| | |
|---|---|
| **Traces to** | IR-R-04, IR-R-09, INC-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Priya assigns Karan as Scribe in place of Dev
- **Then** Karan is the only Scribe
- **And** Dev is no longer Scribe but remains on INC-0042 as a Responder
- **And** at no point are two people shown as Scribe

### TC-INC-018: Any number of Responders
| | |
|---|---|
| **Traces to** | IR-R-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Priya adds Asha, Vikram and Neha as Responders
- **Then** INC-0042 shows four Responders (Karan, Asha, Vikram, Neha)

### TC-INC-019: Remove someone from a lead role and from the incident
| | |
|---|---|
| **Traces to** | INC-06, IR-R-09 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Priya removes Meera from the Comms Lead role
- **Then** Meera is a Responder on INC-0042, and the Comms Lead role is shown as unfilled
- **When** Priya removes Karan from the incident
- **Then** Karan is no longer a participant, and the timeline shows both changes

### TC-INC-020: Unfilled roles fall to the IC
| | |
|---|---|
| **Traces to** | IR-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and Priya has removed Meera from the Comms Lead role and Dev from the Scribe role
- **When** Priya opens the update draft and edits a note Karan posted
- **Then** she can request, edit and approve the update, as the Comms Lead could
- **And** she can edit Karan's note, as the Scribe could
- **When** Priya assigns Meera as Comms Lead again
- **Then** only Meera (not Priya) can approve updates

### TC-INC-021: One person can hold several roles in one incident
| | |
|---|---|
| **Traces to** | IR-R-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0070 is a SEV3 with Karan as IC and no other roles filled
- **When** Karan assigns himself as Scribe and as Comms Lead
- **Then** the header shows Karan as IC, Scribe and Comms Lead
- **And** he can do everything each of those roles allows, such as pinning entries and approving updates

### TC-INC-022: One person can take part in several incidents
| | |
|---|---|
| **Traces to** | IR-R-07, INC-17 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and Arjun is also IC of INC-0070
- **When** Arjun opens "My incidents"
- **Then** he sees INC-0042 as Tech/Ops Lead and INC-0070 as IC
- **And** in INC-0042 he cannot resolve, while in INC-0070 he can

### TC-INC-023: Only active people can hold roles
| | |
|---|---|
| **Traces to** | IR-R-10 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1, and the account of a former engineer, Sunil, is deactivated
- **When** Priya tries to assign a role to Sunil or page him
- **Then** Sunil cannot be chosen

### TC-INC-024: Handover offer leaves the current IC in charge
| | |
|---|---|
| **Traces to** | INC-07, IR-R-03, INC-US-04, INC-M-03, N-06 |
| **Priority** | Must |
| **Type** | Message |

- **Given** S1
- **When** Priya offers the IC role to Arjun
- **Then** Arjun receives N-06 in-app, by email and by direct chat, with **Accept** and **Decline**
- **And** while Arjun has not responded, Priya sees exactly: "Waiting for Arjun to accept the Incident Commander role. You remain IC until then."
- **And** Priya can still resolve and change severity, and Arjun cannot

### TC-INC-025: Handover takes effect on acceptance
| | |
|---|---|
| **Traces to** | INC-07, IR-R-03, INC-US-04, N-07, IR-R-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Priya is IC and Scribe of INC-0042 and has offered the IC role to Arjun
- **When** Arjun selects **Accept** at 03:15
- **Then** Arjun is the only IC
- **And** Priya is a Responder and still Scribe
- **And** the timeline shows the handover from Priya to Arjun at 03:15
- **And** Priya receives N-07 in-app and by email saying Arjun is IC now, since 07 Dec 2026, 03:15

### TC-INC-026: A declined handover is recorded
| | |
|---|---|
| **Traces to** | INC-R-05, N-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Priya has offered the IC role to Arjun
- **When** Arjun selects **Decline**
- **Then** Priya remains IC
- **And** the decline is recorded, and Priya receives N-07 saying she is still IC

### TC-INC-027: The IC can withdraw a pending offer
| | |
|---|---|
| **Traces to** | INC-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Priya has offered the IC role to Arjun
- **When** Priya withdraws the offer and Arjun then opens N-06
- **Then** Arjun can no longer accept, and Priya remains IC

### TC-INC-028: Only one handover offer at a time
| | |
|---|---|
| **Traces to** | INC-R-05 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Priya has offered the IC role to Arjun and he has not responded
- **When** Priya tries to offer the IC role to Dev as well
- **Then** the second offer is refused until the first is accepted, declined or withdrawn

### TC-INC-029: An offer stays pending until someone acts
| | |
|---|---|
| **Traces to** | INC-R-05 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Priya offered the IC role to Arjun at 03:00
- **When** it is 05:00 and Arjun has not responded
- **Then** the offer is still pending, Priya is still IC, and Arjun can still accept it

### TC-INC-030: Admin takes over as IC
| | |
|---|---|
| **Traces to** | INC-07, IR-R-03, INC-US-04, N-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and Priya is unreachable
- **When** Neha selects **Take over as IC** at 03:40
- **Then** Neha is IC at once, without Priya accepting
- **And** Priya receives N-07 in-app and by email saying Neha is IC since 07 Dec 2026, 03:40
- **And** the timeline and the audit trail show the takeover by Neha

### TC-INC-031: Add and remove affected services
| | |
|---|---|
| **Traces to** | INC-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Arjun adds Checkout as an affected service
- **Then** INC-0042 lists Payments and Checkout, the timeline shows the addition, and Vikram is shown as a suggested responder with "Suggested because: Owner of Checkout"
- **When** Arjun removes Checkout
- **Then** INC-0042 lists only Payments and the timeline shows the removal

### TC-INC-032: A retired service cannot be newly added
| | |
|---|---|
| **Traces to** | INC-08 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1, and a service called "Gift Cards" has been retired
- **When** Arjun tries to add Gift Cards as an affected service
- **Then** Gift Cards cannot be chosen

### TC-INC-033: Removing a service that came from an alert
| | |
|---|---|
| **Traces to** | INC-E-07, INC-08 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** INC-0062 is Investigating and Checkout was added from an alert, marked "from alert"
- **When** its IC removes Checkout
- **Then** the removal is allowed and recorded on the timeline and in the audit trail
- **And** when the same Checkout alert fires again while INC-0062 is open, it joins INC-0062 as a duplicate and no new incident is created

### TC-INC-034: Page a suggested responder who joins
| | |
|---|---|
| **Traces to** | INC-09, INC-R-06, N-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and Vikram is suggested as escalation contact of Payments
- **When** Priya pages Vikram from the suggestions
- **Then** Vikram receives N-04 in-app, by email and by direct chat, saying who paged him and why ("Escalation contact of Payments"), with **Join** and **Decline**
- **And** the war room shows Vikram as *Paged*, and he is not yet a participant
- **When** Vikram selects **Join**
- **Then** he is a Responder, shown as *Joined*, and the timeline shows the page and the join

### TC-INC-035: Page by name; declined and no response
| | |
|---|---|
| **Traces to** | INC-09, INC-R-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Arjun pages Asha by name and she selects **Decline**
- **Then** Asha is shown as *Declined* and is not a participant
- **When** Arjun pages Vikram by name and Vikram does nothing
- **Then** Vikram is shown as *No response* and is not a participant

### TC-INC-036: Join a non-restricted incident as a Responder
| | |
|---|---|
| **Traces to** | INC-10, INC-R-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and Asha is viewing INC-0042 without having joined
- **When** Asha selects **Join as Responder**
- **Then** she is a Responder on INC-0042 and the timeline shows that she joined

### TC-INC-037: A restricted incident cannot be joined without an invitation
| | |
|---|---|
| **Traces to** | INC-10, INC-R-16 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S2
- **When** Asha opens a link to INC-0060
- **Then** she cannot see INC-0060 and has no way to join it

### TC-INC-038: Merge a duplicate incident
| | |
|---|---|
| **Traces to** | INC-11, INC-R-11, INC-US-05, INC-M-04, LC-INC-09, N-16 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and INC-0043 (SEV2, Investigating) describes the same outage, with Karan as IC, Asha as Responder, one alert, the affected service Checkout and one open task owned by Asha
- **When** Karan merges INC-0043 into INC-0042
- **Then** he sees exactly: "Merge INC-0043 into INC-0042? Its alerts, services, open tasks and people move across, and INC-0043 ends as Merged. This can't be undone."
- **When** he confirms
- **Then** INC-0043 is Merged
- **And** INC-0042 shows INC-0043's alert, the service Checkout and Asha's open task
- **And** Karan and Asha are Responders on INC-0042 (Karan keeps any role he already had there)
- **And** both timelines show the merge, each with a link to the other incident
- **And** INC-0043's timeline can still be read
- **And** Priya, the IC of INC-0042, receives N-16 in-app and by email

### TC-INC-039: A merged incident of higher severity asks the IC to review
| | |
|---|---|
| **Traces to** | INC-R-11 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1 (SEV2) and INC-0043 is SEV1
- **When** INC-0043 is merged into INC-0042
- **Then** INC-0042 stays SEV2
- **And** Priya is asked to review the severity of INC-0042

### TC-INC-040: Audiences and future duplicates follow the merge
| | |
|---|---|
| **Traces to** | INC-R-11 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** an update was sent for INC-0043 to the audience "Customer Success", and INC-0043 is then merged into INC-0042
- **When** Meera next opens an update draft for INC-0042
- **Then** "Customer Success" is among the chosen audiences
- **And** when an alert that duplicates INC-0043's alert arrives, it joins INC-0042

### TC-INC-041: The merge target must be a different, open incident
| | |
|---|---|
| **Traces to** | INC-R-10, LC-INC-09 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1, and INC-0044 is Resolved
- **When** Priya tries to merge INC-0042 into INC-0044
- **Then** INC-0044 cannot be chosen as the target
- **And** INC-0042 itself cannot be chosen as its own target

### TC-INC-042: Merge target resolved during confirmation
| | |
|---|---|
| **Traces to** | INC-E-03, INC-R-10 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Karan has chosen INC-0042 as the target for INC-0043 and sees INC-M-04
- **When** Priya resolves INC-0042 and Karan then confirms the merge
- **Then** the merge is refused
- **And** Karan is shown that INC-0042 is now Resolved, and INC-0043 is unchanged

### TC-INC-043: A restricted incident cannot be merged into a non-restricted one
| | |
|---|---|
| **Traces to** | INC-R-10 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1 and S2
- **When** Neha tries to merge INC-0060 into INC-0042
- **Then** the merge is refused and both incidents are unchanged

### TC-INC-044: A non-restricted incident can be merged into a restricted one after a warning
| | |
|---|---|
| **Traces to** | INC-R-10 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S2, and INC-0045 is a non-restricted open incident with Priya as IC and Asha as Responder
- **When** Priya chooses INC-0060 as the merge target
- **Then** she is warned that INC-0045's content becomes restricted before she confirms
- **When** she confirms
- **Then** INC-0045 is Merged and its content is part of INC-0060
- **And** Neha, IC of INC-0060, is notified
- **And** Priya and Asha join INC-0060 as Responders and can see it; other Members cannot

### TC-INC-045: Cancel an incident as a false alarm
| | |
|---|---|
| **Traces to** | INC-12, INC-R-08, LC-INC-08, N-16 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and no update has been sent for INC-0042
- **When** Priya cancels it with the reason "Test traffic, not a real problem"
- **Then** INC-0042 is Cancelled, and the reason is on the timeline
- **And** every participant receives N-16 in-app with the reason

### TC-INC-046: Cancelling without a reason is refused
| | |
|---|---|
| **Traces to** | INC-12, INC-R-08 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1
- **When** Priya tries to cancel INC-0042 with the reason empty
- **Then** the cancel is refused and INC-0042 stays Investigating

### TC-INC-047: Cancel after an update was sent: send a final update
| | |
|---|---|
| **Traces to** | INC-R-09, INC-US-06, INC-M-05, LC-INC-08 |
| **Priority** | Must |
| **Type** | Message |

- **Given** INC-0050 is Investigating with Priya as IC and Meera as Comms Lead, and one update has been sent
- **When** Priya cancels it with a reason
- **Then** she sees exactly: "Stakeholders have received 1 update(s) about this incident. Send a final update saying it was a false alarm, or skip it with a reason."
- **And** INC-0050 is still Investigating
- **When** a final update "This turned out to be a false alarm" is approved and sent
- **Then** INC-0050 becomes Cancelled

### TC-INC-048: Cancel after an update was sent: skip with a reason
| | |
|---|---|
| **Traces to** | INC-R-09, LC-INC-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0050 has one sent update and Priya sees INC-M-05
- **When** she chooses to skip the final update and gives the reason "Stakeholders were told by phone"
- **Then** INC-0050 becomes Cancelled and the skip and its reason appear on the timeline

### TC-INC-049: Cancel after an update was sent cannot finish without a final update or a reason
| | |
|---|---|
| **Traces to** | INC-R-09 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** INC-0050 has one sent update and Priya sees INC-M-05
- **When** she tries to skip the final update with no reason, or closes the message without choosing
- **Then** INC-0050 is not cancelled

### TC-INC-050: Reopen within 72 hours
| | |
|---|---|
| **Traces to** | INC-13, INC-R-12, LC-INC-10, INC-US-07, N-15 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 (SEV2, Priya IC) was resolved 10 hours ago and had a sent update that included the status page
- **When** Priya reopens it with the reason "Failures are back"
- **Then** it is Investigating with Priya still IC
- **And** it is back in the open list on the status page
- **And** the war room header shows the next update due one SEV2 interval (60 minutes) after the last sent update, as the cadence has restarted
- **And** every participant receives N-15 in-app and by email with the new status, who reopened it and the reason

### TC-INC-051: Reopen boundary: just inside the 72-hour window
| | |
|---|---|
| **Traces to** | INC-R-12, LC-INC-10 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0042 was resolved on 04 Dec 2026, 10:00
- **When** Priya reopens it with a reason on 07 Dec 2026, 09:59 (71 hours 59 minutes later)
- **Then** the reopen succeeds

### TC-INC-052: Reopen boundary: just outside the 72-hour window
| | |
|---|---|
| **Traces to** | INC-R-12, INC-R-13, INC-US-07, INC-M-06, LC-INC-12 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0042 was resolved on 04 Dec 2026, 10:00
- **When** Priya tries to reopen it on 07 Dec 2026, 10:01 (72 hours 1 minute later)
- **Then** she sees exactly: "This incident was resolved more than 72 hours ago and can't be reopened. Declare a linked incident instead."
- **And** INC-0042 stays Resolved
- **And** she is offered **Declare linked incident**

### TC-INC-053: Reopening requires a reason
| | |
|---|---|
| **Traces to** | INC-R-12, LC-INC-10 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** INC-0042 was resolved 2 hours ago
- **When** Priya tries to reopen it with the reason empty
- **Then** the reopen is refused and INC-0042 stays Resolved

### TC-INC-054: Reopening marks a postmortem in progress out of date
| | |
|---|---|
| **Traces to** | INC-R-12 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 was resolved 20 hours ago and its postmortem is In review
- **When** Priya reopens it with a reason
- **Then** the postmortem returns to Draft and is marked out of date

### TC-INC-055: The reopen window and duration run from the latest resolution
| | |
|---|---|
| **Traces to** | INC-R-12, LC-R-03 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0042 started on 03 Dec 2026, 02:10, was resolved on 03 Dec 2026, 05:10, reopened, and resolved again on 05 Dec 2026, 09:00
- **When** Priya tries to reopen it on 08 Dec 2026, 08:59
- **Then** the reopen succeeds, because it is within 72 hours of the latest resolution
- **And** before that reopen, its duration was shown as running from 03 Dec 2026, 02:10 to 05 Dec 2026, 09:00, with one reopen counted

### TC-INC-056: Declare a linked incident after 72 hours
| | |
|---|---|
| **Traces to** | INC-13, INC-R-13, LC-INC-12 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 (SEV2, "Card payments failing", affects Payments) was resolved 80 hours ago
- **When** Asha, a Member who never took part, selects **Declare linked incident**
- **Then** the declaration form opens with the title "Card payments failing", the service Payments and SEV2 already filled in
- **When** she adds a description and submits
- **Then** a new incident is created in Investigating with Asha as IC
- **And** each incident shows a link to the other
- **And** INC-0042 is otherwise unchanged and still Resolved

### TC-INC-057: Close an incident that needs no postmortem
| | |
|---|---|
| **Traces to** | INC-14, INC-R-14, LC-INC-11 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0070 reached SEV3 at most, is Resolved, and has no open or in-progress tasks
- **When** its IC, Karan, closes it
- **Then** INC-0070 is Closed and the close appears on the timeline

### TC-INC-058: Closing by hand is blocked while a required postmortem is unpublished
| | |
|---|---|
| **Traces to** | INC-14, INC-R-14, INC-M-10 |
| **Priority** | Must |
| **Type** | Message |

- **Given** INC-0042 is SEV2, was resolved on 07 Dec 2026, and its postmortem is not yet published
- **When** Priya tries to close it
- **Then** she sees exactly: "SEV2 incidents close when their postmortem is published. Postmortem due 14 Dec 2026."
- **And** INC-0042 stays Resolved

### TC-INC-059: Publishing a required postmortem closes the incident automatically
| | |
|---|---|
| **Traces to** | LC-INC-11, INC-R-14 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 is SEV2, Resolved, has no open tasks, and its postmortem is In review
- **When** Priya publishes the postmortem
- **Then** INC-0042 becomes Closed without any further action, and the timeline shows "IWR" as the source of the close

### TC-INC-060: Closing is blocked while tasks are open
| | |
|---|---|
| **Traces to** | LC-INC-11, INC-M-09 |
| **Priority** | Must |
| **Type** | Message |

- **Given** INC-0070 (SEV3) is Resolved with one open task and one in-progress task
- **When** Karan, the IC, tries to close it
- **Then** he sees exactly: "2 tasks are still open. Mark each one done, cancel it, or turn it into a follow-up action before closing."
- **And** INC-0070 stays Resolved until each task is done, cancelled or turned into a follow-up action

### TC-INC-061: A postmortem is still required after a late downgrade
| | |
|---|---|
| **Traces to** | INC-E-05, INC-R-14 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** INC-0042 is SEV2
- **When** Priya downgrades it to SEV3 with a reason, resolves it, and then tries to close it
- **Then** she sees INC-M-10 for a required postmortem, because the incident reached SEV2

### TC-INC-062: Mark an incident restricted after declaration
| | |
|---|---|
| **Traces to** | INC-15, INC-R-15, INC-M-07 |
| **Priority** | Must |
| **Type** | Message |

- **Given** S1, and INC-0042 is on the status page after a sent update
- **When** Priya marks INC-0042 restricted
- **Then** she sees exactly: "Only invited people and Admins will see this incident, and it will leave the status page. Updates already sent can't be recalled."
- **When** she confirms
- **Then** INC-0042 leaves the status page at once
- **And** the current participants can still see it, and Asha can no longer see it

### TC-INC-063: Declare an incident as restricted
| | |
|---|---|
| **Traces to** | INC-01, INC-15, INC-R-15, INC-US-08, N-17 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha is declaring a SEV1 incident
- **When** she turns on the restricted flag, submits, and invites Arjun and Karan
- **Then** INC-0060 is created restricted with Neha as IC
- **And** Arjun and Karan each receive N-17 in-app and by email containing only the reference, severity and a link
- **And** when Asha searches the incident list for "INC-0060" or its title, nothing is found
- **And** INC-0060 never appears on the status page, even after an update is sent

### TC-INC-064: Lift a restriction
| | |
|---|---|
| **Traces to** | INC-15, INC-R-15 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S2
- **When** Neha selects to lift the restriction
- **Then** she is asked to confirm
- **When** she confirms
- **Then** INC-0060 is no longer restricted, Asha can now see it, and the change appears on the timeline and in the audit trail

### TC-INC-065: Remove an invited person from a restricted incident
| | |
|---|---|
| **Traces to** | INC-15, INC-R-16 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S2, and Karan has INC-0060 open
- **When** Neha removes Karan from INC-0060
- **Then** Karan loses access at once and can no longer see INC-0060 or find it in the incident list
- **And** Neha has no option to remove herself

### TC-INC-066: Assigning a role in a restricted incident invites the person
| | |
|---|---|
| **Traces to** | INC-R-04, INC-R-16 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S2
- **When** Neha assigns Priya as Comms Lead of INC-0060
- **Then** Priya can now see INC-0060
- **And** the email and chat messages she receives about it contain only the reference INC-0060, SEV1 and a link

### TC-INC-067: Paging into a restricted incident needs confirmation and reveals nothing
| | |
|---|---|
| **Traces to** | INC-E-04, INC-R-06, N-04 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** S2
- **When** Neha pages Vikram, who is not invited
- **Then** IWR asks Neha to confirm that Vikram will be invited
- **When** she confirms
- **Then** Vikram's email and chat messages read exactly: "[SEV1] INC-0060: you have a new notification for a restricted incident. Open IWR to view it."
- **And** they contain no title or other details
- **And** Vikram can now see INC-0060 but is not a participant until he joins

### TC-INC-068: Incident list ordering and filters
| | |
|---|---|
| **Traces to** | INC-16, INC-R-17 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** these incidents exist: INC-0071 SEV3 Investigating started 01:00; INC-0072 SEV1 Monitoring started 02:00; INC-0073 SEV1 Identified started 01:30; INC-0074 SEV2 Resolved started 00:30
- **When** Karan opens the incident list
- **Then** the order is INC-0073, INC-0072, INC-0071, then INC-0074
- **When** he filters by status Resolved
- **Then** only INC-0074 is shown
- **When** he filters by severity SEV1 and service Payments
- **Then** only SEV1 incidents affecting Payments are shown

### TC-INC-069: Incident list filters by role and date, and search
| | |
|---|---|
| **Traces to** | INC-16, INC-R-17 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and INC-0055 started on 20 Nov 2026 with the description "Refunds delayed"
- **When** Arjun filters by his role "Tech/Ops Lead"
- **Then** INC-0042 is shown and incidents where he holds no role are not
- **When** Karan filters by the date range 15 Nov 2026 to 30 Nov 2026
- **Then** INC-0055 is shown and INC-0042 is not
- **When** Karan searches "INC-0055", then "Refunds delayed"
- **Then** INC-0055 is found by its reference and by its description

### TC-INC-070: The list hides restricted incidents from people who cannot see them
| | |
|---|---|
| **Traces to** | INC-R-17, INC-R-16, INC-US-08 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S2
- **When** Asha, Arjun and Neha each open the unfiltered incident list
- **Then** Asha does not see INC-0060
- **And** Arjun (invited) and Neha (Admin) see INC-0060 with a restricted marker

### TC-INC-071: "My incidents"
| | |
|---|---|
| **Traces to** | INC-17 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** S1 and S2
- **When** Karan opens "My incidents"
- **Then** he sees INC-0042 (Responder) and INC-0060 (Responder) and no incident where he holds no role
- **And** if Asha opens "My incidents", she sees none of them

### TC-INC-072: Link related incidents by hand
| | |
|---|---|
| **Traces to** | INC-18 |
| **Priority** | Could |
| **Type** | Positive |

- **Given** S1, and INC-0039 was a similar Payments problem last month
- **When** Priya links INC-0042 to INC-0039
- **Then** each incident shows a link to the other, and neither incident's status changes

### TC-INC-073: Concurrent severity changes
| | |
|---|---|
| **Traces to** | INC-E-01, INC-R-18, INC-M-08 |
| **Priority** | Must |
| **Type** | Message |

- **Given** S1, and Priya and Neha both have the severity chooser open
- **When** Priya saves SEV1, and a moment later Neha saves SEV3 with a reason
- **Then** INC-0042 is SEV1
- **And** Neha sees exactly: "Priya changed this a moment ago. Here's the latest. Check it before trying again." and is shown SEV1

### TC-INC-074: Concurrent changes to roles, title and services
| | |
|---|---|
| **Traces to** | INC-R-18 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** S1
- **When** Priya and Neha assign different people as Scribe at the same moment
- **Then** the first assignment stands, and the other person sees INC-M-08 with the latest role holders
- **And** the same happens when two people edit the title, or add and remove the same service, at the same moment

### TC-INC-075: The reference is unique and never changes
| | |
|---|---|
| **Traces to** | INC-R-19 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1
- **When** Priya edits the title, the severity changes, and INC-0043 is merged into INC-0042
- **Then** INC-0042 keeps the reference INC-0042, and INC-0043 keeps INC-0043
- **And** no two incidents in the list share a reference

### TC-INC-076: Edit the title and description; earlier versions are kept
| | |
|---|---|
| **Traces to** | INC-R-20 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, with the title "Card payments failing"
- **When** Priya changes it to "Card payments failing for one card type"
- **Then** the new title is shown everywhere in IWR
- **And** anyone who can see INC-0042 can view the earlier title, who changed it and when

### TC-INC-077: Only the IC or an Admin edits the title and description
| | |
|---|---|
| **Traces to** | INC-R-20 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1
- **When** Arjun, Meera, Dev and Karan each try to edit the title of INC-0042
- **Then** none of them can
- **And** Neha (Admin) can

### Lifecycle moves

### TC-INC-078: An alert creates a Triggered incident only when none covers it
| | |
|---|---|
| **Traces to** | LC-INC-01, IR-R-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** no open incident has an alert about high Payments failure rates
- **When** such an alert arrives automatically from a connected monitoring tool
- **Then** a new Triggered incident is created with no IC
- **When** the same alert arrives again while that incident is open
- **Then** no new incident is created

### TC-INC-079: Acknowledge a Triggered incident
| | |
|---|---|
| **Traces to** | LC-INC-03, IR-R-02, LC-R-04, N-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S3, and Karan has received N-01 linking to INC-0061
- **When** Karan follows the link at 03:04 and selects **Acknowledge**
- **Then** INC-0061 is Investigating and Karan is its IC
- **And** its time to acknowledge is recorded as 4 minutes

### TC-INC-080: Acknowledgement race
| | |
|---|---|
| **Traces to** | LC-INC-03, ALR-M-01, IR-R-01 |
| **Priority** | Must |
| **Type** | Message |

- **Given** S3
- **When** Karan selects **Acknowledge** at 03:04 and Asha selects it a moment later
- **Then** Karan is the only IC
- **And** Asha sees exactly: "Karan acknowledged this at 03:04 and is the Incident Commander. You can join as a Responder." with a **Join as Responder** option

### TC-INC-081: Dismiss a Triggered incident
| | |
|---|---|
| **Traces to** | LC-INC-04, ALR-M-02, N-02 |
| **Priority** | Must |
| **Type** | Message |

- **Given** S3, and escalation reminders (N-02) are being sent because the timeout has passed
- **When** Asha selects **Dismiss**
- **Then** she sees exactly: "Dismiss INC-0061 as a false alarm? Reminders will stop and the incident will be cancelled. Reason (required):"
- **When** she enters "Monitoring check misfired" and confirms
- **Then** INC-0061 is Cancelled, Asha is recorded as IC for the record, and no further N-02 reminders are sent
- **And** confirming with the reason empty is refused

### TC-INC-082: Merge a Triggered incident into an open incident
| | |
|---|---|
| **Traces to** | LC-INC-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1 and S3
- **When** Priya merges INC-0061 into INC-0042 and confirms INC-M-04
- **Then** INC-0061 is Merged and its alert is on INC-0042
- **And** INC-0061 counts as acknowledged at the time of the merge, and no further reminders are sent for it

### TC-INC-083: Tech/Ops Lead moves status but cannot resolve
| | |
|---|---|
| **Traces to** | LC-INC-06, LC-INC-07, LC-R-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1
- **When** Arjun moves INC-0042 to Identified and then to Monitoring
- **Then** both moves are accepted
- **When** Arjun looks for a way to resolve, cancel, merge or close INC-0042
- **Then** none is available to him

### TC-INC-084: Resolve lists open tasks and asks for a final update
| | |
|---|---|
| **Traces to** | LC-INC-07, TSK-M-03, N-08, N-15 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1 (SEV2) with 2 open tasks
- **When** Priya resolves INC-0042
- **Then** she first sees "2 tasks are still open. You can resolve now and finish them before closing."
- **When** she confirms
- **Then** INC-0042 is Resolved
- **And** Meera, as Comms Lead, is asked for a final "resolved" update with a ready draft
- **And** each participant receives exactly one in-app notification about the resolve

### TC-INC-085: A Triggered incident cannot be resolved directly
| | |
|---|---|
| **Traces to** | INC-E-08 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S3
- **When** Neha looks for a way to resolve INC-0061
- **Then** it is not available, and she can only acknowledge, dismiss or merge it

### TC-INC-086: Other moves out of Triggered are not allowed
| | |
|---|---|
| **Traces to** | INC-05 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S3
- **When** Neha tries to move INC-0061 straight to Identified or Monitoring, or to close it
- **Then** none of these moves is available

### TC-INC-087: Moves out of Resolved are limited to reopen and close
| | |
|---|---|
| **Traces to** | INC-05, LC-INC-10, LC-INC-11 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** INC-0042 was resolved 2 hours ago
- **When** Priya looks for ways to move it to Identified or Monitoring, cancel it or merge it
- **Then** none is available
- **And** only reopen (to Investigating) and close are offered

### TC-INC-088: An open incident cannot be closed without being resolved
| | |
|---|---|
| **Traces to** | INC-05, LC-INC-11 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1
- **When** Priya looks for a way to close INC-0042 while it is Investigating
- **Then** it is not available

### TC-INC-089: Final statuses never change, but stay readable
| | |
|---|---|
| **Traces to** | LC-R-01, IR-R-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** INC-0044 is Closed, INC-0045 is Cancelled and INC-0043 is Merged
- **When** Neha opens each one
- **Then** she can read each timeline in full
- **And** no status move, severity change, role change or note is possible on any of them
- **And** Neha can still redact content in INC-0044
- **And** INC-0044's postmortem follow-up actions can still be updated
- **And** none of them shows an IC handover option

### Permissions

### TC-INC-090: Only the IC or an Admin changes severity
| | |
|---|---|
| **Traces to** | INC-R-03, LC-R-05 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1, with Asha viewing
- **When** Arjun, Meera, Dev, Karan and Asha each look for a way to change severity
- **Then** none of them can
- **And** Neha, who is not a participant, can

### TC-INC-091: Comms Lead, Scribe, Responder and Viewer cannot move status
| | |
|---|---|
| **Traces to** | LC-INC-06, LC-R-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1, with Asha viewing
- **When** Meera, Dev, Karan and Asha each try to move INC-0042 to Identified, resolve, cancel, merge, reopen or close it
- **Then** none of these actions is available to them

### TC-INC-092: Admin who is not a participant can resolve, cancel, merge, reopen and close
| | |
|---|---|
| **Traces to** | LC-R-02, LC-INC-07, LC-INC-08, LC-INC-09, LC-INC-10, LC-INC-11 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** four incidents where Neha holds no role: INC-0080 and INC-0081 Investigating, INC-0082 Resolved 1 hour ago, INC-0083 Resolved SEV3 with no open tasks
- **When** Neha cancels INC-0080 with a reason, merges INC-0081 into INC-0042, reopens INC-0082 with a reason and closes INC-0083
- **Then** each action succeeds and appears on the timeline with Neha's name

### TC-INC-093: Only the IC or an Admin assigns roles and hands over
| | |
|---|---|
| **Traces to** | INC-06, INC-07, INC-R-04 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1
- **When** Arjun, Meera, Dev and Karan each try to assign a role or offer the IC role
- **Then** none of them can
- **And** only Neha has **Take over as IC**; Priya, as IC, has the offer option

### TC-INC-094: Only the IC or an Admin marks restricted or invites people
| | |
|---|---|
| **Traces to** | INC-15, INC-R-15 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1 and S2
- **When** Arjun tries to mark INC-0042 restricted, and Karan tries to invite Asha to INC-0060
- **Then** neither can
- **And** Priya can mark INC-0042 restricted and Neha can invite Asha to INC-0060

### TC-INC-095: Services and paging: IC, Tech/Ops Lead and Admin only
| | |
|---|---|
| **Traces to** | INC-08, INC-09 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1
- **When** Meera, Dev and Karan each try to add a service or page someone
- **Then** none of them can
- **And** Priya, Arjun and Neha can

### TC-INC-096: Viewer can see and join; Admin sees every restricted incident
| | |
|---|---|
| **Traces to** | INC-10, INC-R-16 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** S1 and S2
- **When** Asha opens INC-0042 and Neha opens INC-0060
- **Then** Asha can see INC-0042 and is offered **Join as Responder**
- **And** Neha can see INC-0060 and everything in it, without being invited

### Notifications

### TC-INC-097: Serious declared incident tells service owners
| | |
|---|---|
| **Traces to** | N-03 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Karan owns Payments and Vikram owns Checkout
- **When** Priya declares a SEV1 affecting Payments and Checkout
- **Then** Karan and Vikram each receive one in-app and one email notification with the severity, reference, title, affected service, Priya as IC and a link
- **And** the Payments and Checkout team chat channels each receive one post
- **When** Priya declares a SEV3 affecting Payments
- **Then** no N-03 is sent

### TC-INC-098: Serious restricted declaration: no team channel, no details
| | |
|---|---|
| **Traces to** | N-03, NTF-M-02 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Asha owns Customer Accounts
- **When** Neha declares a restricted SEV1 affecting Customer Accounts
- **Then** no post is made to any team chat channel
- **And** Asha's email contains only "[SEV1] INC-0060: you have a new notification for a restricted incident. Open IWR to view it." and a link

### TC-INC-099: Role assigned notification channels
| | |
|---|---|
| **Traces to** | N-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Dev has a Teams identity and no Google Chat identity
- **When** Priya assigns Dev as Scribe of INC-0042
- **Then** Dev receives exactly one in-app, one email and one Teams message, each with the role, severity, reference, title, who assigned it and a link
- **And** no Google Chat message is sent to him

### TC-INC-100: IC offer is urgent and reaches every channel
| | |
|---|---|
| **Traces to** | N-06 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Arjun has both a Google Chat and a Teams identity and has turned off non-urgent email
- **When** Priya offers him the IC role
- **Then** he receives exactly one message each in-app, by email, in Google Chat and in Teams, with **Accept** and **Decline**

### TC-INC-101: Handover outcome notification channels
| | |
|---|---|
| **Traces to** | N-07 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Priya has offered the IC role to Arjun
- **When** Arjun accepts
- **Then** Priya receives one in-app and one email notification stating who is IC now and when
- **And** no chat message is sent for it

### TC-INC-102: Severity or status change tells participants in-app only
| | |
|---|---|
| **Traces to** | N-08, INC-R-03 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1
- **When** Priya downgrades INC-0042 from SEV2 to SEV3 with the reason "Workaround available"
- **Then** Arjun, Meera, Dev and Karan each receive one in-app notification showing SEV2 to SEV3, Priya as the person who changed it, and the reason
- **And** no email or chat message is sent for it
- **And** Asha (not a participant) receives nothing

### TC-INC-103: Resolved and reopened notification channels
| | |
|---|---|
| **Traces to** | N-15 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1
- **When** Priya resolves INC-0042
- **Then** each participant receives one in-app notification and no email
- **When** Priya reopens it with the reason "Failures are back"
- **Then** each participant receives one in-app and one email notification with the new status, Priya's name and the reason

### TC-INC-104: Cancelled or merged notification channels
| | |
|---|---|
| **Traces to** | N-16 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0043 has Karan as IC and Asha as Responder, and INC-0042 has Priya as IC
- **When** Karan merges INC-0043 into INC-0042
- **Then** Karan and Asha each receive one in-app notification saying INC-0043 was merged into INC-0042, with a link
- **And** Priya receives one in-app and one email notification about the merge
- **And** Karan and Asha receive no email for it

### TC-INC-105: Invitation to a restricted incident
| | |
|---|---|
| **Traces to** | N-17 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S2
- **When** Neha invites Priya
- **Then** Priya receives one in-app and one email notification containing only INC-0060, SEV1 and a link
- **And** the email does not contain the title or any other detail

### TC-INC-106: Paged notification channels
| | |
|---|---|
| **Traces to** | N-04 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Vikram has a Google Chat identity only
- **When** Priya pages Vikram into INC-0042
- **Then** Vikram receives exactly one in-app, one email and one Google Chat message, each with the severity, reference, title, who paged him and why, and **Join** and **Decline**

### TC-INC-107: One message per channel for someone holding several roles
| | |
|---|---|
| **Traces to** | IR-R-08 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** in INC-0070 Karan is IC, Scribe and Comms Lead
- **When** Neha takes over as IC, and later changes the status
- **Then** for each event Karan receives one notification per channel, not one per role he holds

### TC-INC-108: A role left unfilled by deactivation falls to the IC
| | |
|---|---|
| **Traces to** | N-18, IR-R-05, IR-R-10 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1
- **When** an Admin deactivates Meera
- **Then** Meera is no longer Comms Lead and the role is shown as unfilled
- **And** Priya receives one in-app and one email notification saying the Comms Lead role is unfilled and that she now covers it
- **And** Priya can approve updates

### Audit and privacy

### TC-INC-109: Incident actions are recorded in the audit trail
| | |
|---|---|
| **Traces to** | INC-R-03, INC-R-15, INC-R-20, LC-R-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Priya has, on INC-0042, declared it, downgraded it with a reason, edited its title, added a service, marked it restricted, invited Asha, removed Asha, lifted the restriction, resolved it, reopened it and resolved it again
- **When** Neha filters the audit trail by INC-0042
- **Then** each of those actions is listed with Priya's name, what was done, INC-0042 and the time in IST to the second
- **And** changes show before and after values (for example SEV2 to SEV3 with the reason, old and new title)

### TC-INC-110: Role and paging actions are recorded
| | |
|---|---|
| **Traces to** | INC-R-04, INC-R-05, INC-R-06, IR-R-03 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** on INC-0042 Priya assigned Dev as Scribe, removed him, paged Vikram (who declined), offered the IC role to Arjun (declined), offered it again and withdrew it, and Neha then took over
- **When** Neha filters the audit trail by INC-0042 and "Roles"
- **Then** each assignment, removal, page and response, offer, decline, withdrawal and the takeover is listed with who, what and when

### TC-INC-111: Merge, cancel, dismiss, link and close are recorded
| | |
|---|---|
| **Traces to** | INC-R-11, INC-R-08, INC-R-13, INC-R-14, LC-INC-04 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** INC-0043 was merged into INC-0042, INC-0045 was cancelled, INC-0061 was dismissed, a linked incident was declared from INC-0039 and INC-0070 was closed
- **When** Neha searches the audit trail for each incident
- **Then** each action is recorded with who did it (or "IWR" for an automatic close), the reason where one was given, and when

### TC-INC-112: Opening a restricted incident is recorded
| | |
|---|---|
| **Traces to** | INC-R-16 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** S2
- **When** Karan opens INC-0060 at 04:12
- **Then** the audit trail shows that Karan opened INC-0060 at 07 Dec 2026, 04:12 (to the second)

### Quality expectations

### TC-INC-113: Status and role changes reach 50 viewers in about 3 seconds
| | |
|---|---|
| **Traces to** | QE-02 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** 50 people have INC-0042 open
- **When** Priya moves it to Identified and assigns Asha as Scribe
- **Then** every one of the 50 sees the new status and the new Scribe within about 3 seconds, without reloading

### TC-INC-114: Incident list search and filters respond in about 2 seconds
| | |
|---|---|
| **Traces to** | QE-08, QE-22 |
| **Priority** | Should |
| **Type** | Quality |

- **Given** 50 open incidents and 400 incidents from the past month
- **When** Karan searches "Payments" and then filters by SEV1
- **Then** each result list appears in about 2 seconds

### TC-INC-115: Declaring and acknowledging with the keyboard alone
| | |
|---|---|
| **Traces to** | QE-15 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan uses only the keyboard
- **When** he declares an incident, assigns a role and changes the status
- **Then** each action can be completed without a pointing device
- **And** on a Triggered incident, the acknowledge keyboard shortcut acknowledges it

### TC-INC-116: Severity and status always carry a text label
| | |
|---|---|
| **Traces to** | QE-16, QE-14 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the incident list shows incidents at every severity and status
- **When** it is viewed with colours removed (greyscale)
- **Then** every severity and status can still be read from its text label
- **And** the declaration form fields, the severity chooser and the incident list meet WCAG 2.1 level AA when checked by an accessibility reviewer

### TC-INC-117: Irreversible actions say exactly what will happen; known information is not asked again
| | |
|---|---|
| **Traces to** | QE-19 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** S1
- **When** Priya starts a merge and a cancel
- **Then** each asks for confirmation and states its effect (INC-M-04 for the merge; the cancel names the incident, that it becomes Cancelled and, where updates were sent, INC-M-05)
- **And** when Asha declares a linked incident from INC-0042, she is not asked again for its title, services or severity

### TC-INC-118: A first-time Member declares without help
| | |
|---|---|
| **Traces to** | QE-20, QE-01 |
| **Priority** | Should |
| **Type** | Quality |

- **Given** Asha has never used IWR and has had no training
- **When** she is asked to declare a SEV3 incident for Checkout
- **Then** she completes it without help in under 30 seconds

### TC-INC-119: Times are shown in IST in the agreed format
| | |
|---|---|
| **Traces to** | QE-21 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** INC-0042 started at 02:10 and was resolved at 04:25 on 07 Dec 2026
- **When** Karan views the incident list and the incident's details
- **Then** times read "07 Dec 2026, 02:10" and "07 Dec 2026, 04:25", in 24-hour IST, labelled as IST

### TC-INC-120: A half-filled declaration survives a short interruption
| | |
|---|---|
| **Traces to** | QE-12 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan has typed a title and description on the declaration form
- **When** his connection drops for 20 seconds and returns
- **Then** what he typed is still there and he can submit it

### Edge cases (added)

### TC-INC-121: Admin takeover withdraws a pending handover offer
| | |
|---|---|
| **Traces to** | INC-E-02, INC-R-05, IR-R-03 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Priya has offered the IC role to Arjun and he has not responded
- **When** Neha takes over as IC
- **Then** the offer to Arjun is withdrawn and Arjun is told
- **And** if Arjun then opens N-06, he can no longer accept
- **And** Neha is the only IC

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| INC-01 | Capability | TC-INC-001, TC-INC-002, TC-INC-004, TC-INC-063 |
| INC-02 | Capability | TC-INC-005 |
| INC-03 | Capability | TC-INC-007, TC-INC-008, TC-INC-009 |
| INC-04 | Capability | TC-INC-010, TC-INC-011, TC-INC-012 |
| INC-05 | Capability | TC-INC-015, TC-INC-086, TC-INC-087, TC-INC-088 |
| INC-06 | Capability | TC-INC-016, TC-INC-017, TC-INC-019, TC-INC-093 |
| INC-07 | Capability | TC-INC-024, TC-INC-025, TC-INC-030, TC-INC-093 |
| INC-08 | Capability | TC-INC-031, TC-INC-032, TC-INC-033, TC-INC-095 |
| INC-09 | Capability | TC-INC-034, TC-INC-035, TC-INC-095 |
| INC-10 | Capability | TC-INC-036, TC-INC-037, TC-INC-096 |
| INC-11 | Capability | TC-INC-038, TC-INC-041 |
| INC-12 | Capability | TC-INC-045, TC-INC-046 |
| INC-13 | Capability | TC-INC-050, TC-INC-052, TC-INC-056 |
| INC-14 | Capability | TC-INC-057, TC-INC-058 |
| INC-15 | Capability | TC-INC-062, TC-INC-063, TC-INC-064, TC-INC-065, TC-INC-094 |
| INC-16 | Capability | TC-INC-068, TC-INC-069 |
| INC-17 | Capability | TC-INC-071, TC-INC-022 |
| INC-18 | Capability | TC-INC-072 |
| INC-R-01 | Rule | TC-INC-001, TC-INC-002, TC-INC-003, TC-INC-004 |
| INC-R-02 | Rule | TC-INC-005, TC-INC-006 |
| INC-R-03 | Rule | TC-INC-010, TC-INC-011, TC-INC-012, TC-INC-013, TC-INC-090, TC-INC-102, TC-INC-109 |
| INC-R-04 | Rule | TC-INC-016, TC-INC-066, TC-INC-093, TC-INC-110 |
| INC-R-05 | Rule | TC-INC-026, TC-INC-027, TC-INC-028, TC-INC-029, TC-INC-110, TC-INC-121 |
| INC-R-06 | Rule | TC-INC-034, TC-INC-035, TC-INC-067, TC-INC-110 |
| INC-R-07 | Rule | TC-INC-036 |
| INC-R-08 | Rule | TC-INC-045, TC-INC-046, TC-INC-111 |
| INC-R-09 | Rule | TC-INC-047, TC-INC-048, TC-INC-049 |
| INC-R-10 | Rule | TC-INC-041, TC-INC-042, TC-INC-043, TC-INC-044 |
| INC-R-11 | Rule | TC-INC-038, TC-INC-039, TC-INC-040, TC-INC-111 |
| INC-R-12 | Rule | TC-INC-050, TC-INC-051, TC-INC-052, TC-INC-053, TC-INC-054, TC-INC-055 |
| INC-R-13 | Rule | TC-INC-052, TC-INC-056, TC-INC-111 |
| INC-R-14 | Rule | TC-INC-057, TC-INC-058, TC-INC-059, TC-INC-061, TC-INC-111 |
| INC-R-15 | Rule | TC-INC-062, TC-INC-063, TC-INC-064, TC-INC-094, TC-INC-109 |
| INC-R-16 | Rule | TC-INC-009, TC-INC-037, TC-INC-065, TC-INC-066, TC-INC-070, TC-INC-096, TC-INC-112 |
| INC-R-17 | Rule | TC-INC-068, TC-INC-069, TC-INC-070 |
| INC-R-18 | Rule | TC-INC-073, TC-INC-074 |
| INC-R-19 | Rule | TC-INC-075 |
| INC-R-20 | Rule | TC-INC-076, TC-INC-077, TC-INC-109 |
| LC-INC-01 | Lifecycle move | TC-INC-078 |
| LC-INC-02 | Lifecycle move | TC-INC-001 |
| LC-INC-03 | Lifecycle move | TC-INC-079, TC-INC-080 |
| LC-INC-04 | Lifecycle move | TC-INC-081, TC-INC-111 |
| LC-INC-05 | Lifecycle move | TC-INC-082 |
| LC-INC-06 | Lifecycle move | TC-INC-015, TC-INC-083, TC-INC-091 |
| LC-INC-07 | Lifecycle move | TC-INC-083, TC-INC-084, TC-INC-092 |
| LC-INC-08 | Lifecycle move | TC-INC-045, TC-INC-047, TC-INC-048, TC-INC-092 |
| LC-INC-09 | Lifecycle move | TC-INC-038, TC-INC-041, TC-INC-092 |
| LC-INC-10 | Lifecycle move | TC-INC-050, TC-INC-051, TC-INC-053, TC-INC-087, TC-INC-092 |
| LC-INC-11 | Lifecycle move | TC-INC-057, TC-INC-059, TC-INC-060, TC-INC-087, TC-INC-088, TC-INC-092 |
| LC-INC-12 | Lifecycle move | TC-INC-052, TC-INC-056 |
| LC-R-01 | Lifecycle rule | TC-INC-014, TC-INC-089, TC-INC-109 |
| LC-R-02 | Lifecycle rule | TC-INC-083, TC-INC-091, TC-INC-092 |
| LC-R-03 | Lifecycle rule | TC-INC-055 |
| LC-R-04 | Lifecycle rule | TC-INC-079 |
| LC-R-05 | Lifecycle rule | TC-INC-010, TC-INC-011, TC-INC-014, TC-INC-090 |
| IR-R-01 | Role rule | TC-INC-001, TC-INC-025, TC-INC-078, TC-INC-080, TC-INC-089 |
| IR-R-02 | Role rule | TC-INC-001, TC-INC-079 |
| IR-R-03 | Role rule | TC-INC-024, TC-INC-025, TC-INC-030, TC-INC-110, TC-INC-121 |
| IR-R-04 | Role rule | TC-INC-016, TC-INC-017, TC-INC-018 |
| IR-R-05 | Role rule | TC-INC-020, TC-INC-108 |
| IR-R-06 | Role rule | TC-INC-021 |
| IR-R-07 | Role rule | TC-INC-022 |
| IR-R-08 | Role rule | TC-INC-107 |
| IR-R-09 | Role rule | TC-INC-017, TC-INC-019 |
| IR-R-10 | Role rule | TC-INC-023, TC-INC-108 |
| INC-US-01 | Story | TC-INC-001, TC-INC-002 |
| INC-US-02 | Story | TC-INC-007 |
| INC-US-03 | Story | TC-INC-011, TC-INC-013 |
| INC-US-04 | Story | TC-INC-024, TC-INC-025, TC-INC-030 |
| INC-US-05 | Story | TC-INC-038 |
| INC-US-06 | Story | TC-INC-047 |
| INC-US-07 | Story | TC-INC-050, TC-INC-052 |
| INC-US-08 | Story | TC-INC-063, TC-INC-070 |
| INC-E-01 | Edge case | TC-INC-073 |
| INC-E-02 | Edge case | TC-INC-121 |
| INC-E-03 | Edge case | TC-INC-042 |
| INC-E-04 | Edge case | TC-INC-067 |
| INC-E-05 | Edge case | TC-INC-061 |
| INC-E-06 | Edge case | TC-INC-004 |
| INC-E-07 | Edge case | TC-INC-033 |
| INC-E-08 | Edge case | TC-INC-085 |
| INC-M-01 | Message | TC-INC-007, TC-INC-008 |
| INC-M-02 | Message | TC-INC-011 |
| INC-M-03 | Message | TC-INC-024 |
| INC-M-04 | Message | TC-INC-038 |
| INC-M-05 | Message | TC-INC-047 |
| INC-M-06 | Message | TC-INC-052 |
| INC-M-07 | Message | TC-INC-062 |
| INC-M-08 | Message | TC-INC-073 |
| INC-M-09 | Message | TC-INC-060 |
| INC-M-10 | Message | TC-INC-058 |
| ALR-M-01 | Message (other module, shown here) | TC-INC-080 |
| ALR-M-02 | Message (other module, shown here) | TC-INC-081 |
| TSK-M-03 | Message (other module, shown here) | TC-INC-084 |
| SVC-M-02 | Message (other module, shown here) | TC-INC-031 |
| NTF-M-02 | Message (other module, shown here) | TC-INC-067, TC-INC-098 |
| N-01 | Notification (related) | TC-INC-079 |
| N-02 | Notification (related) | TC-INC-081 |
| N-03 | Notification | TC-INC-097, TC-INC-098 |
| N-04 | Notification | TC-INC-034, TC-INC-067, TC-INC-106 |
| N-05 | Notification | TC-INC-016, TC-INC-099 |
| N-06 | Notification | TC-INC-024, TC-INC-100 |
| N-07 | Notification | TC-INC-025, TC-INC-026, TC-INC-030, TC-INC-101 |
| N-08 | Notification | TC-INC-084, TC-INC-102 |
| N-15 | Notification | TC-INC-050, TC-INC-084, TC-INC-103 |
| N-16 | Notification | TC-INC-038, TC-INC-045, TC-INC-104 |
| N-17 | Notification | TC-INC-063, TC-INC-105 |
| N-18 | Notification (related) | TC-INC-108 |
| QE-01 | Quality | TC-INC-001, TC-INC-118 |
| QE-02 | Quality | TC-INC-113 |
| QE-08 | Quality | TC-INC-114 |
| QE-12 | Quality | TC-INC-120 |
| QE-14 | Quality | TC-INC-116 |
| QE-15 | Quality | TC-INC-115 |
| QE-16 | Quality | TC-INC-116 |
| QE-19 | Quality | TC-INC-117 |
| QE-20 | Quality | TC-INC-118 |
| QE-21 | Quality | TC-INC-119 |
| QE-22 | Quality | TC-INC-114 |
