# Users and roles (`USR`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.2 Users and roles (`USR`) — [module spec](spec.md) · [root spec](../../spec.md#92-users-and-roles-usr) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-USR-nnn`. "Traces to" lists the spec IDs the case proves. A case's priority is the highest priority of what it traces to (a business rule, message or edge case takes the priority of the capability it serves). A case passes only if every **Then** and **And** after the **When** holds. IDs are never reused. If a case is withdrawn it stays here marked *Withdrawn*. All times are IST, written `dd MMM yyyy, HH:mm`.

## Personas and starting conditions

| Who | Account | Notes |
|---|---|---|
| **Neha** | Admin (AR-02), active | Does most of the user management in these cases. |
| **Ravi** | Admin, active (example user, not a root persona) | A second Admin. |
| **Karan** | Member (AR-01), active, email `karan@company.example`, has a Teams identity and no Google Chat identity | |
| **Priya** | Member, active | IC of INC-0060. |
| **Arjun** | Member, active | Tech/Ops Lead of INC-0060. |
| **Meera** | Member, active | Comms Lead of INC-0060. |
| **Dev** | Member, active | The only owner of the Search service. |
| **Rahul** | Stakeholder (AR-03), no account | |

Shared situations (each case says which apply; anything not mentioned is not true for that case):

- **INC-0042**: SEV2, Payments, status Investigating, Karan is IC.
- **INC-0031**: SEV2, Checkout, status Resolved since 05 Dec 2026, 16:00, Karan is IC.
- **INC-0060**: SEV1, Checkout, status Identified, not restricted. Priya is IC, Arjun Tech/Ops Lead, Meera Comms Lead, Karan Responder. Meera has an update draft in progress.
- **INC-0020**: Closed. Karan was its IC and Dev its Scribe.
- **INC-0050**: SEV1, Customer Accounts, restricted. Karan is invited and is its Scribe.
- **Payments** service: owners Karan and Priya. **Search** service: only owner Dev.
- IWR holds 300 users, among them "Mehul Shah" (`mehul.shah@company.example`), "Sumehra Khan" (`s.khan@company.example`) and "Megha Rao" (`megha.rao@company.example`).
- Audit trail checks are done by Neha ([14 Audit trail](../14-audit-trail/spec.md)).

## Test cases

### Capabilities

### TC-USR-001: List users with their role and status
| | |
|---|---|
| **Traces to** | USR-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** IWR holds 300 users, some invited, some active and some deactivated
- **When** Neha opens the user list
- **Then** each user is shown with name, email address, account role and status (invited, active or deactivated)

### TC-USR-002: Filter users by account role and by status
| | |
|---|---|
| **Traces to** | USR-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha and Ravi are the only Admins and two users are deactivated
- **When** Neha filters by the Admin role, and then separately by status *Deactivated*
- **Then** the first list shows exactly Neha and Ravi
- **And** the second list shows exactly the two deactivated users

### TC-USR-003: Create a user sends an invitation
| | |
|---|---|
| **Traces to** | USR-02, USR-06, USR-US-01, N-27 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** no account uses `sana@company.example`
- **When** Neha creates a user named "Sana Kapoor" with that email address, the Member role and a Teams identity, and saves at 07 Dec 2026, 10:00
- **Then** Sana appears in the user list with status *Invited*
- **And** Sana receives one invitation email at that address

### TC-USR-004: Duplicate email is refused on create
| | |
|---|---|
| **Traces to** | USR-02, USR-R-01, USR-US-01, USR-M-05 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan's account uses `karan@company.example`
- **When** Neha tries to create a new user with that email address
- **Then** she sees USR-M-05
- **And** no user is created and no invitation is sent

### TC-USR-005: Email of a deactivated account cannot be reused
| | |
|---|---|
| **Traces to** | USR-R-01, USR-02, USR-M-05 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** a deactivated account uses `vikram@company.example`
- **When** Neha tries to create a new user with that email address
- **Then** she sees USR-M-05 and nothing is created

### TC-USR-006: Email address is required; chat identities are optional
| | |
|---|---|
| **Traces to** | USR-06, USR-02 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is creating a user named "Imran Ali" with the Member role
- **When** she leaves the email address empty and saves
- **Then** the user is not created and she is told an email address is needed
- **And** when she adds `imran@company.example`, leaves both chat identities empty and saves, the user is created with status *Invited*

### TC-USR-007: Edit a user's name, email, role and chat identities
| | |
|---|---|
| **Traces to** | USR-03, USR-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is a Member with a Teams identity and no Google Chat identity
- **When** Neha changes his name to "Karan Malhotra", adds a Google Chat identity, changes his role to Admin and saves
- **Then** the user list shows the new name, role Admin, and both chat identities
- **And** Karan can open admin pages from his next action

### TC-USR-008: Changing an email to one already in use is refused
| | |
|---|---|
| **Traces to** | USR-03, USR-R-01, USR-M-05 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Priya's account uses `priya@company.example`
- **When** Neha changes Karan's email address to `priya@company.example` and saves
- **Then** she sees USR-M-05 and Karan's email address is unchanged

### TC-USR-009: Deactivate a user after confirming
| | |
|---|---|
| **Traces to** | USR-04, USR-M-04, AUTH-R-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is IC of no incident that is open or Resolved
- **When** Neha chooses to deactivate Karan and confirms USR-M-04
- **Then** Karan's status is *Deactivated*
- **And** Karan is signed out everywhere within seconds

### TC-USR-010: Backing out of the confirmation changes nothing
| | |
|---|---|
| **Traces to** | USR-04, USR-M-04, QE-19 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha chooses to deactivate Karan and sees USR-M-04
- **When** she cancels instead of confirming
- **Then** Karan stays *Active*, still signed in, and keeps all his incident roles and tasks

### TC-USR-011: Reactivate a user
| | |
|---|---|
| **Traces to** | USR-04, USR-R-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan was deactivated on 07 Dec 2026, 11:00, when he was Scribe of INC-0050
- **When** Neha reactivates him at 15:00
- **Then** his status is *Active*
- **And** he can sign in with his existing password
- **And** he is not Scribe of INC-0050 (his earlier role is not restored)

### TC-USR-012: Resend an invitation
| | |
|---|---|
| **Traces to** | USR-05, AUTH-R-05, N-27 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Sana is *Invited*, with an invitation sent at 10:00
- **When** Neha resends the invitation at 12:00
- **Then** Sana receives one new invitation email
- **And** the 10:00 link shows AUTH-M-08, and the 12:00 link lets her set a password

### TC-USR-013: Members edit their own display name and chat identities
| | |
|---|---|
| **Traces to** | USR-07 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** Karan is a Member with a Teams identity
- **When** he opens his own profile, changes his display name to "Karan M." and adds a Google Chat identity
- **Then** both changes are saved and shown to others where his name appears

### TC-USR-014: Members cannot change their own email address or role
| | |
|---|---|
| **Traces to** | USR-07, AR-01 |
| **Priority** | Should |
| **Type** | Negative |

- **Given** Karan is a Member on his own profile
- **When** he looks for a way to change his email address or account role
- **Then** neither can be changed by him

### TC-USR-015: Before deactivating, the Admin sees what the person holds
| | |
|---|---|
| **Traces to** | USR-08 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** Karan is IC of no open or Resolved incident, is Scribe of INC-0060 and Scribe of INC-0050, owns 2 open tasks in INC-0060, owns 1 open follow-up action from an earlier postmortem, and is an owner of the Payments service
- **When** Neha chooses to deactivate him
- **Then** before confirming she is shown his Scribe roles in INC-0060 and INC-0050, his 2 open tasks, his 1 follow-up action and his ownership of Payments
- **And** USR-M-04 shows the matching counts: 2 incidents, 2 open tasks and 1 follow-up action

### Business rules

### TC-USR-016: An Admin cannot remove their own Admin role
| | |
|---|---|
| **Traces to** | USR-R-02, USR-US-03, USR-M-02 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is editing her own account
- **When** she changes her role to Member and saves
- **Then** the change is refused with USR-M-02 and she stays an Admin

### TC-USR-017: There is always at least one Admin
| | |
|---|---|
| **Traces to** | USR-R-02, USR-03 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha and Ravi are the only two Admins
- **When** Neha changes Ravi's role to Member
- **Then** the change is saved and Neha is now the only Admin
- **And** when Neha then tries to change her own role to Member, it is refused with USR-M-02, so IWR still has one Admin

### TC-USR-018: An Admin cannot deactivate themselves
| | |
|---|---|
| **Traces to** | USR-R-03, USR-US-03, USR-M-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is viewing her own account
- **When** she tries to deactivate herself
- **Then** it is refused with USR-M-03 and she stays active

### TC-USR-019: Another Admin can deactivate an Admin
| | |
|---|---|
| **Traces to** | USR-R-03, USR-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha and Ravi are Admins and Ravi is IC of no open or Resolved incident
- **When** Neha deactivates Ravi and confirms USR-M-04
- **Then** Ravi is *Deactivated*

### TC-USR-020: IC of an Investigating incident cannot be deactivated
| | |
|---|---|
| **Traces to** | USR-R-04, USR-US-02, USR-M-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan is IC of INC-0042, which is Investigating
- **When** Neha tries to deactivate him
- **Then** she sees USR-M-01 with a link that opens INC-0042
- **And** Karan stays active and still IC

### TC-USR-021: IC of a Monitoring incident cannot be deactivated
| | |
|---|---|
| **Traces to** | USR-R-04, USR-M-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Priya is IC of INC-0060 and its status has moved to Monitoring
- **When** Neha tries to deactivate Priya
- **Then** she sees USR-M-01 naming INC-0060, and Priya stays active

### TC-USR-022: IC of a Resolved incident cannot be deactivated
| | |
|---|---|
| **Traces to** | USR-R-04, USR-M-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan is IC of INC-0031, which is Resolved, and of no open incident
- **When** Neha tries to deactivate him
- **Then** she sees USR-M-01 naming INC-0031, and Karan stays active

### TC-USR-023: Having been IC of a Closed incident does not block deactivation
| | |
|---|---|
| **Traces to** | USR-R-04, USR-04 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan's only IC role was on INC-0020, which is Closed
- **When** Neha deactivates him and confirms
- **Then** Karan is deactivated
- **And** INC-0020 still shows Karan as its IC

### TC-USR-024: An offered but unaccepted handover still blocks deactivation
| | |
|---|---|
| **Traces to** | USR-R-04, IR-R-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan, IC of INC-0042, has offered the IC role to Priya, who has not accepted
- **When** Neha tries to deactivate Karan
- **Then** she sees USR-M-01 naming INC-0042, and Karan stays active and IC

### TC-USR-025: After an Admin takes over as IC, deactivation is allowed
| | |
|---|---|
| **Traces to** | USR-R-04, IR-R-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is IC of INC-0042 and of nothing else open or Resolved
- **When** Ravi takes over as IC of INC-0042, and then Neha deactivates Karan and confirms
- **Then** Karan is deactivated and Ravi stays IC of INC-0042

### TC-USR-026: A deactivated Tech/Ops Lead's role becomes unfilled and the IC is told
| | |
|---|---|
| **Traces to** | USR-R-05, IR-R-05, N-18 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Arjun is Tech/Ops Lead of INC-0060 (IC Priya)
- **When** Neha deactivates Arjun
- **Then** INC-0060 shows the Tech/Ops Lead role as unfilled
- **And** Priya is told, and can now move the status between Investigating, Identified and Monitoring and manage tasks as Tech/Ops Lead would

### TC-USR-027: A deactivated person's open tasks stay and are flagged to the IC
| | |
|---|---|
| **Traces to** | USR-R-05, N-30, TSK-E-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan owns 2 open tasks in INC-0060 (IC Priya)
- **When** Neha deactivates Karan
- **Then** both tasks are still there, marked "Owner deactivated"
- **And** Priya is asked to reassign them

### TC-USR-028: A deactivated person's follow-up actions are flagged to the postmortem owner
| | |
|---|---|
| **Traces to** | USR-R-05, N-30 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan owns an open follow-up action from the INC-0020 postmortem, whose postmortem owner is Dev
- **When** Neha deactivates Karan
- **Then** the follow-up action is still there, marked "Owner deactivated"
- **And** Dev is asked to reassign it

### TC-USR-029: Postmortem ownership goes back to the IC
| | |
|---|---|
| **Traces to** | USR-R-05, PM-E-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0031 (IC Karan) has a postmortem in Draft whose owner is Dev
- **When** Neha deactivates Dev
- **Then** Karan is now the postmortem owner of INC-0031

### TC-USR-030: Service ownership is kept but shown as inactive
| | |
|---|---|
| **Traces to** | USR-R-05, SVC-R-04 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan and Priya both own the Payments service
- **When** Neha deactivates Karan
- **Then** Payments still lists Karan as an owner, shown as inactive
- **And** Payments is not flagged as having no active owner, because Priya is still active, and Admins receive no N-25 for it

### TC-USR-031: Roles in final incidents are left as they were
| | |
|---|---|
| **Traces to** | USR-R-05, LC-R-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Dev was Scribe of INC-0020 (Closed) and is Scribe of INC-0060 (Identified)
- **When** Neha deactivates Dev
- **Then** Dev is removed as Scribe of INC-0060 and the role shows as unfilled
- **And** INC-0020 still shows Dev as its Scribe

### TC-USR-032: A reactivated user can sign in with a link, and roles stay gone
| | |
|---|---|
| **Traces to** | USR-R-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Meera was Comms Lead of INC-0060, was deactivated at 11:00, and Priya has since covered updates
- **When** Neha reactivates Meera at 13:00 and Meera signs in with a sign-in link
- **Then** Meera is signed in
- **And** INC-0060 still shows the Comms Lead role as unfilled (or held by whoever Priya has since assigned)

### TC-USR-033: Accounts are never deleted
| | |
|---|---|
| **Traces to** | USR-R-07 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan has been deactivated
- **When** Neha looks at his account and at the user list
- **Then** there is no way to delete the account
- **And** Karan's past timeline notes in INC-0020 still show his name

### TC-USR-034: No Google Chat identity means no Google Chat direct message
| | |
|---|---|
| **Traces to** | USR-R-08, NTF-R-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan has a Teams identity and no Google Chat identity
- **When** Priya pages Karan to INC-0060 (N-04)
- **Then** Karan receives the page in-app, by email and in Teams
- **And** he receives no Google Chat direct message

### TC-USR-035: No chat identity at all: in-app and email still reach the person
| | |
|---|---|
| **Traces to** | USR-R-08, USR-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Imran has an email address and no chat identities
- **When** he is assigned a task in INC-0060 (N-13)
- **Then** he receives it in-app and by email, and no chat message is sent

### Permissions

### TC-USR-036: A Member cannot manage users
| | |
|---|---|
| **Traces to** | USR-01, USR-02, USR-03, USR-04, USR-05, AR-01 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Karan is a Member
- **When** he tries to open the user list, or follows a link to another user's admin page
- **Then** he cannot see the user list, and has no way to create, edit, deactivate, reactivate or resend an invitation for anyone

### TC-USR-037: An Admin can do every user-management action
| | |
|---|---|
| **Traces to** | USR-01, USR-02, USR-03, USR-04, USR-05, AR-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Ravi is an Admin
- **When** he lists users, creates a user, edits another user's role, deactivates and reactivates a user, and resends an invitation
- **Then** each action succeeds

### TC-USR-038: Members see colleagues' names and chat identities only
| | |
|---|---|
| **Traces to** | USR-06, USR-R-08 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Karan is a Member and Priya has a Teams identity
- **When** Karan views Priya where she appears in IWR (for example as IC of INC-0060)
- **Then** he sees her name and her Teams identity for direct contact
- **And** he is not shown her email address

### TC-USR-039: USR-08 includes restricted incidents, for Admins only
| | |
|---|---|
| **Traces to** | USR-08 |
| **Priority** | Should |
| **Type** | Permission |

- **Given** Karan is Scribe of restricted INC-0050
- **When** Neha (Admin) chooses to deactivate Karan
- **Then** his Scribe role in INC-0050 is listed
- **And** the same list is never shown to a Member, because only Admins can deactivate

### User stories

### TC-USR-040: Add a new engineer who can be paged on day one
| | |
|---|---|
| **Traces to** | USR-US-01, USR-02, USR-06, AUTH-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha creates "Sana Kapoor", `sana@company.example`, Member, with a Teams identity
- **When** Sana accepts the invitation and is then paged to INC-0060
- **Then** her status changes from *Invited* to *Active*
- **And** the page reaches her in-app, by email and in Teams

### TC-USR-041: Deactivation of an IC, blocked then allowed after handover
| | |
|---|---|
| **Traces to** | USR-US-02, USR-04, USR-R-04, USR-R-05, USR-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is IC of INC-0042 (Investigating) and owns 1 open task there
- **When** Neha tries to deactivate him
- **Then** she sees USR-M-01 with a link to INC-0042 and Karan stays active
- **And** after Karan hands over to Priya and Priya accepts, Neha deactivates him and confirms USR-M-04
- **And** Karan is signed out everywhere, and his open task is marked "Owner deactivated" with Priya asked to reassign it

### TC-USR-042: Find a colleague among 300 users
| | |
|---|---|
| **Traces to** | USR-US-04, USR-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** IWR holds 300 users including Mehul Shah, Sumehra Khan and Megha Rao
- **When** Neha types "meh" in the user search
- **Then** Mehul Shah (email contains "meh") and Sumehra Khan (name contains "meh") are listed with their role and status
- **And** Megha Rao is not listed, and nor is anyone else whose name and email do not contain "meh"

### Edge cases

### TC-USR-043: Deactivating the Comms Lead of an open SEV1
| | |
|---|---|
| **Traces to** | USR-E-01, IR-R-05, UPD-E-04, N-18 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Meera is Comms Lead of INC-0060 (SEV1, IC Priya) and has an update draft in progress
- **When** Neha deactivates Meera
- **Then** Priya is told at once that the Comms Lead role is unfilled and that she now approves updates
- **And** Priya can open, edit and approve the draft, which has been kept

### TC-USR-044: Correcting a mistyped invitation address
| | |
|---|---|
| **Traces to** | USR-E-02, USR-03, USR-05, AUTH-R-05 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Neha created Sana with `sanna@company.example` by mistake, and the invitation went there
- **When** Neha corrects the address to `sana@company.example` and resends
- **Then** an invitation goes to `sana@company.example`
- **And** the invitation sent to the mistyped address no longer works (AUTH-M-08)

### TC-USR-045: Two Admins edit the same user at once
| | |
|---|---|
| **Traces to** | USR-E-03, INC-R-18 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Neha and Ravi both open Karan's account at 10:00
- **When** Neha saves a new name at 10:01 and Ravi saves a different Teams identity at 10:01, a moment later
- **Then** Neha's change is saved
- **And** Ravi is told Karan's account changed and is shown the latest details, and his change is not saved until he tries again

### TC-USR-046: The only owner of a service is deactivated
| | |
|---|---|
| **Traces to** | USR-E-04, SVC-R-04, N-25 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Dev is the only owner of the Search service
- **When** Neha deactivates Dev
- **Then** the catalog shows SVC-M-01 for Search: "Search has no active owner. Add one so IWR can suggest the right people."
- **And** every Admin receives N-25 for Search once

### TC-USR-047: An Admin demoted while on admin pages
| | |
|---|---|
| **Traces to** | USR-E-05, USR-03 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Ravi is an Admin viewing the user list
- **When** Neha changes Ravi to a Member, and Ravi then tries to edit a user
- **Then** Ravi's action is refused and he is told his role changed
- **And** he can no longer see admin pages

### Messages

### TC-USR-048: Wording of USR-M-01
| | |
|---|---|
| **Traces to** | USR-M-01 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Karan Malhotra is IC of INC-0042, which is Investigating
- **When** Neha tries to deactivate him
- **Then** she sees exactly: "Karan Malhotra is the Incident Commander of INC-0042. Hand over the IC role before deactivating them."
- **And** "INC-0042" opens that incident

### TC-USR-049: Wording of USR-M-02
| | |
|---|---|
| **Traces to** | USR-M-02 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Neha is editing her own account
- **When** she tries to change her role to Member
- **Then** she sees exactly: "You can't remove your own Admin role. Ask another Admin to do it."

### TC-USR-050: Wording of USR-M-03
| | |
|---|---|
| **Traces to** | USR-M-03 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Neha is viewing her own account
- **When** she tries to deactivate it
- **Then** she sees exactly: "You can't deactivate your own account."

### TC-USR-051: Wording of USR-M-04
| | |
|---|---|
| **Traces to** | USR-M-04 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Arjun holds lead roles in 3 incidents that are not final, owns 4 open tasks and 2 follow-up actions, and is IC of none
- **When** Neha chooses to deactivate him
- **Then** she sees exactly: "Deactivate Arjun? They'll be signed out everywhere and removed from roles in 3 incidents. 4 open tasks and 2 follow-up actions will be flagged for reassignment."
- **And** nothing changes until she confirms

### TC-USR-052: Wording of USR-M-05
| | |
|---|---|
| **Traces to** | USR-M-05 |
| **Priority** | Must |
| **Type** | Message |

- **Given** `karan@company.example` already belongs to Karan
- **When** Neha tries to create a user with that address
- **Then** she sees exactly: "An account with this email address already exists."

### Notifications

### TC-USR-053: Invitation email on create, once
| | |
|---|---|
| **Traces to** | N-27, USR-02 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Neha creates Sana with a Teams identity at 07 Dec 2026, 10:00
- **When** the user is saved
- **Then** Sana receives exactly one email with the invitation link, what it does, its expiry (`14 Dec 2026, 10:00`) and "If you didn't request this, ignore this email"
- **And** nothing is sent to her in Teams or in-app

### TC-USR-054: N-18 to the IC when a lead role is emptied by deactivation
| | |
|---|---|
| **Traces to** | N-18, USR-R-05, NTF-R-01 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Meera is Comms Lead of INC-0060, and Priya is its IC and also holds the Scribe role there
- **When** Neha deactivates Meera
- **Then** Priya receives exactly one in-app notification and exactly one email saying the Comms Lead role is now unfilled and that she now covers it
- **And** she receives no Google Chat or Teams message for this event

### TC-USR-055: N-30 to the IC for tasks, in-app only
| | |
|---|---|
| **Traces to** | N-30, USR-R-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Karan owns an open task "Roll back Checkout release" in INC-0060 (IC Priya)
- **When** Neha deactivates Karan
- **Then** Priya receives an in-app notification naming the task, its previous owner Karan, and a link to reassign it
- **And** no email or chat message is sent for it

### TC-USR-056: N-30 to the postmortem owner for follow-up actions
| | |
|---|---|
| **Traces to** | N-30, USR-R-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Karan owns follow-up action "Add capacity alert for Checkout" from a postmortem owned by Dev
- **When** Neha deactivates Karan
- **Then** Dev receives an in-app notification naming the action, its previous owner Karan, and a link to reassign it

### TC-USR-057: Deactivated users receive nothing
| | |
|---|---|
| **Traces to** | NTF-R-05, USR-04 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Karan was deactivated at 11:00 and had a task due at 12:00 in INC-0060
- **When** 12:00 passes and INC-0060's severity changes at 12:05
- **Then** Karan receives no notification of any kind, in-app, by email or in chat

### Audit and privacy

### TC-USR-058: Creating and editing a user is recorded with before and after values
| | |
|---|---|
| **Traces to** | USR-02, USR-03, AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha created Sana at 10:00 as a Member and at 10:30 changed her role to Admin
- **When** Neha filters the audit trail by Sana
- **Then** she sees the creation (by Neha, 10:00, with name, email and role), the invitation sent (10:00), and the role change (by Neha, 10:30, before "Member", after "Admin")

### TC-USR-059: Deactivation and reactivation are recorded
| | |
|---|---|
| **Traces to** | USR-04, USR-R-05, AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha deactivated Arjun at 11:00 and reactivated him at 15:00
- **When** Neha filters the audit trail by Arjun
- **Then** she sees the deactivation and reactivation with who and when, the sessions ended by deactivation, and his removal as Tech/Ops Lead of INC-0060

### TC-USR-060: A Member's own profile change is recorded
| | |
|---|---|
| **Traces to** | USR-07, AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Karan changed his display name from "Karan" to "Karan M." at 09:00
- **When** Neha filters the audit trail by Karan
- **Then** she sees the change by Karan at 09:00, with before and after values

### Quality expectations

### TC-USR-061: A saved change survives an interruption
| | |
|---|---|
| **Traces to** | QE-12 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Neha saved Karan's new Google Chat identity and saw it saved
- **When** her connection drops and returns, and she reopens Karan's account
- **Then** the new Google Chat identity is there

### TC-USR-062: User management meets WCAG 2.1 AA
| | |
|---|---|
| **Traces to** | QE-14 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the user list, user form, own-profile page, USR-08 summary and USR-M-04 confirmation
- **When** they are reviewed against WCAG 2.1 level AA
- **Then** no failures are found

### TC-USR-063: User management by keyboard alone
| | |
|---|---|
| **Traces to** | QE-15 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Neha uses only the keyboard
- **When** she searches for a user, creates a user, edits a role, deactivates (including confirming) and resends an invitation
- **Then** she can complete each one without a mouse or touch

### TC-USR-064: The deactivation confirmation says exactly what will happen
| | |
|---|---|
| **Traces to** | QE-19, USR-M-04, USR-08 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Arjun holds lead roles in 3 incidents that are not final, owns 4 open tasks and 2 follow-up actions, and is IC of none
- **When** Neha chooses to deactivate him
- **Then** the confirmation states the sign-out, the 3 incidents, the 4 tasks and the 2 follow-up actions, and the numbers match what actually happens after she confirms

### TC-USR-065: Dates use IST and the agreed format
| | |
|---|---|
| **Traces to** | QE-21 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Sana was invited at 07 Dec 2026, 14:05 IST
- **When** Neha views Sana's details and the related audit records
- **Then** the time is shown as `07 Dec 2026, 14:05` (24-hour), labelled IST

### TC-USR-066: Search stays quick at ten times the expected number of users
| | |
|---|---|
| **Traces to** | QE-22, USR-01 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** IWR holds 3,000 users
- **When** Neha types "meh" in the user search
- **Then** all matching users are listed with role and status, about as quickly as with 300 users

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| USR-01 | Capability | TC-USR-001, 002, 036, 037, 042, 066 |
| USR-02 | Capability | TC-USR-003, 004, 005, 006, 036, 037, 040, 053, 058 |
| USR-03 | Capability | TC-USR-007, 008, 017, 036, 037, 044, 047, 058 |
| USR-04 | Capability | TC-USR-009, 010, 011, 019, 023, 036, 037, 041, 057, 059 |
| USR-05 | Capability | TC-USR-012, 036, 037, 044 |
| USR-06 | Capability | TC-USR-003, 006, 007, 035, 038, 040 |
| USR-07 | Capability | TC-USR-013, 014, 060 |
| USR-08 | Capability | TC-USR-015, 039, 041, 064 |
| USR-R-01 | Business rule | TC-USR-004, 005, 008 |
| USR-R-02 | Business rule | TC-USR-016, 017 |
| USR-R-03 | Business rule | TC-USR-018, 019 |
| USR-R-04 | Business rule | TC-USR-020, 021, 022, 023, 024, 025, 041 |
| USR-R-05 | Business rule | TC-USR-026, 027, 028, 029, 030, 031, 041, 054, 055, 056, 059 |
| USR-R-06 | Business rule | TC-USR-011, 032 |
| USR-R-07 | Business rule | TC-USR-033 |
| USR-R-08 | Business rule | TC-USR-034, 035, 038 |
| USR-US-01 | User story | TC-USR-003, 004, 040 |
| USR-US-02 | User story | TC-USR-020, 041 |
| USR-US-03 | User story | TC-USR-016, 018 |
| USR-US-04 | User story | TC-USR-042 |
| USR-E-01 | Edge case | TC-USR-043 |
| USR-E-02 | Edge case | TC-USR-044 |
| USR-E-03 | Edge case | TC-USR-045 |
| USR-E-04 | Edge case | TC-USR-046 |
| USR-E-05 | Edge case | TC-USR-047 |
| USR-M-01 | Message | TC-USR-020, 021, 022, 024, 041, 048 |
| USR-M-02 | Message | TC-USR-016, 017, 049 |
| USR-M-03 | Message | TC-USR-018, 050 |
| USR-M-04 | Message | TC-USR-009, 010, 015, 051, 064 |
| USR-M-05 | Message | TC-USR-004, 005, 008, 052 |
| N-27 | Notification | TC-USR-003, 012, 053 |
| N-18 | Notification | TC-USR-026, 043, 054 |
| N-30 | Notification | TC-USR-027, 028, 055, 056 |
| N-25 | Notification | TC-USR-030, 046 |
| NTF-R-01 | Notification rule | TC-USR-054 |
| NTF-R-04 | Notification rule | TC-USR-034 |
| NTF-R-05 | Notification rule | TC-USR-057 |
| QE-12 | Quality expectation | TC-USR-061 |
| QE-14 | Quality expectation | TC-USR-062 |
| QE-15 | Quality expectation | TC-USR-063 |
| QE-19 | Quality expectation | TC-USR-010, 064 |
| QE-21 | Quality expectation | TC-USR-065 |
| QE-22 | Quality expectation | TC-USR-066 |
