# Users and roles (`USR`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.2 Users and roles (`USR`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.2](../../spec.md#92-users-and-roles-usr). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

Root purpose: *"To keep an accurate list of the people who use IWR, how to reach them, and what they are allowed to do."*

IWR can only pull the right people in quickly if it knows who they are and how to reach them, and it can only keep incidents confidential if it knows what each person may do. Today nobody can quickly tell who owns a service or how to reach them (root §2.1). This module keeps the list of people, their account role (Member or Admin), their account status (invited, active, deactivated) and the contact details used for paging: email address, plus Google Chat and Microsoft Teams identities.

It also makes sure that when someone leaves, nothing they were responsible for is lost: an Incident Commander cannot be deactivated until they hand over, and their lead roles, tasks, follow-up actions, postmortems and service ownerships are flagged to the right person.

This module serves:

- **G-01** (exactly one accountable IC): an IC cannot be deactivated while their incident is open or Resolved (USR-R-04), so no incident loses its IC.
- **G-02** (the right people pulled in quickly): every person has the contact details paging needs (USR-06).
- **G-05** (no agreed action is lost) and **G-06** (follow-up actions tracked): a deactivated person's tasks and follow-up actions stay and are flagged for reassignment (USR-R-05).

## 2. Scope

**In this module**

- Listing and searching users (USR-01).
- Creating users, which sends an invitation, and resending invitations (USR-02, USR-05).
- Editing a user's name, email address, account role and chat identities (USR-03, USR-06), and Members editing their own display name and chat identities (USR-07).
- Deactivating and reactivating users, and what happens to their incident roles, tasks, follow-up actions, postmortems and service ownerships (USR-04, USR-08, USR-R-04 to USR-R-06).
- Keeping at least one Admin (USR-R-02, USR-R-03) and never deleting accounts (USR-R-07).

**Not in this module**

| Not here | Where it lives |
|---|---|
| Accepting an invitation, setting a password, signing in, ending sessions | [01 Sign-in and accounts](../01-auth/spec.md) (AUTH-05, AUTH-07, AUTH-R-05, AUTH-R-07) |
| Self sign-up | Not offered (AS-14) |
| Single sign-on, or importing people from a company directory | Not in this version (NG-10) |
| On-call schedules and rotations | Not in this version (NG-01). IWR does not know who is on call. |
| Paging by phone, SMS or push, so no phone numbers are held | Not in this version (NG-02) |
| More than one organisation | Never (NG-13) |
| Incident roles: assigning, removing and handing over IC | [05 Incident management](../05-incident-management/spec.md) and root §5.2 to §5.4 |
| Service owners and escalation contacts, and flagging services with no active owner | [03 Service catalog](../03-service-catalog/spec.md) (SVC-02, SVC-06, SVC-R-04) |
| Reassigning tasks and follow-up actions | [10 Tasks](../10-tasks/spec.md), [11 Postmortem](../11-postmortem/spec.md) |
| Personal choices about non-urgent notifications | [12 Notifications](../12-notifications/spec.md) (NTF-07) |
| Recording changes to users | [14 Audit trail](../14-audit-trail/spec.md) (AUD-01, "Administration") |

## 3. Users and permissions

Root: *"Admins manage users. Members edit their own contact details (proposed)."*

**Account-level permissions in this module**

| Action | Member (AR-01) | Admin (AR-02) | Stakeholder (AR-03) | Source |
|---|---|---|---|---|
| List and search users | – | ✓ | – | USR-01, AR-02 |
| Create a user (sends an invitation) | – | ✓ | – | USR-02, AS-14 |
| Edit any user's name, email address, account role and chat identities | – | ✓ (not their own Admin role) | – | USR-03, USR-R-02 |
| Deactivate and reactivate users | – | ✓ (not themselves) | – | USR-04, USR-R-03 |
| Resend an invitation | – | ✓ | – | USR-05 |
| Edit own display name and chat identities | ✓ | ✓ | – | USR-07, AR-01 |
| See other users' contact details | Name, and chat identity for direct contact | ✓ | – | root §11.4 |

**Rows of the root [§5.3 table](../../spec.md#53-who-can-do-what-in-an-incident) that this module depends on**

| Action | IC | Tech/Ops Lead | Comms Lead | Scribe | Responder | Viewer | Admin |
|---|---|---|---|---|---|---|---|
| Assign and remove roles; hand over IC | ✓ | – | – | – | – | – | ✓ (and take over IC) |

An IC must hand over (or an Admin must take over, IR-R-03) before the IC can be deactivated (USR-R-04).

**Incident-role rules relevant here**

| ID | Rule |
|---|---|
| IR-R-01 | **Exactly one IC.** An incident has exactly one IC from the moment it is declared or acknowledged until it reaches a final status (Closed, Cancelled or Merged). A Triggered incident has no IC yet. |
| IR-R-03 | **Handover.** The IC hands over by offering the role to another person. The handover happens only when that person accepts it, and it is recorded on the timeline. Until then, the current IC stays IC. An Admin can take over as IC at any time without the current IC accepting. The previous IC is told, and the takeover is recorded. |
| IR-R-05 | **Unfilled roles fall to the IC.** While the Tech/Ops Lead, Comms Lead or Scribe role is unfilled, the IC can do what that role does *(extends the brief's rule for Comms Lead approval to every role, AS-04)*. |
| IR-R-09 | **Participants.** Everyone who holds an incident role (including Responder) is a *participant* of that incident. When someone is removed from a lead role, they stay a Responder unless they are removed from the incident. |
| IR-R-10 | **Account status.** Only active Members and Admins can hold incident roles. Deactivating a user follows USR-R-04 and USR-R-05. |

Being on a stakeholder audience list gives nobody extra access to IWR (root §5.1). Being a service owner or escalation contact is not a role (root §5).

## 4. Terms used

Copied from the root [glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **Escalation contact** | A person listed against a service who is told when an alert-created incident for that service is not acknowledged in time, and who may be suggested as a responder. |
| **Final status** | A status an incident never leaves: Closed, Cancelled or Merged. |
| **Follow-up action** | A piece of improvement work that comes out of a postmortem, with an owner and a due date. It is tracked after the incident closes. |
| **Handover** | Passing the IC role from one person to another. It takes effect only when the new IC accepts. |
| **Incident Commander (IC)** | The single person accountable for an incident while it is open. |
| **Incident role** | What a person does in one incident: IC, Tech/Ops Lead, Comms Lead, Scribe or Responder. |
| **Open incident** | An incident in Triggered, Investigating, Identified or Monitoring. Resolved incidents are not open, but they are not final either. |
| **Page** | To ask a specific person to join an incident, by notifying them in IWR, by email and in chat. |
| **Participant** | Anyone holding an incident role in an incident, including Responders. |
| **Postmortem owner** | The person responsible for getting the postmortem written and reviewed. By default this is the IC. |
| **Service owner** | A person listed as owning a service, who is suggested first as a responder when that service is affected. |
| **Task** | A piece of work during an incident, with one owner and a status. |

## 5. Lifecycle

No root §7 lifecycle is owned here. The **account status** (invited, active, deactivated) named in USR-01 is not a §7 lifecycle; for convenience, the moves the root spec describes are gathered below. Each comes from the rule cited, and no new rule is added.

| From | To | Who or what | Source |
|---|---|---|---|
| *(new)* | Invited | An Admin creates the user, which sends an invitation | USR-02, USR-US-01 |
| Invited | Active | The user opens a valid invitation and sets a valid password | AUTH-07, AUTH-US-05 |
| Active | Deactivated | An Admin, not on themselves, and not while the user is IC of an open or Resolved incident | USR-04, USR-R-03, USR-R-04 |
| Deactivated | Active | An Admin reactivates the user. Earlier incident roles are not restored. | USR-04, USR-R-06 |

Whether an *Invited* user can be deactivated, and what then happens to their invitation, is not stated (USR-OQ-04).

This module also drives incident-role changes when someone is deactivated (USR-R-05): lead roles become unfilled and fall to the IC (IR-R-05), and the person's tasks and follow-up actions are marked "Owner deactivated". It does not change any incident's status.

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| USR-01 | List and search users by name, email, account role and status (invited, active, deactivated). | Must |
| USR-02 | Create a user with a name, email address and account role, which sends an invitation. | Must |
| USR-03 | Edit a user's name, email address, account role and chat identities. | Must |
| USR-04 | Deactivate and reactivate users. | Must |
| USR-05 | Resend an invitation. | Must |
| USR-06 | Record contact details used for paging: email address (required), plus optional Google Chat and Microsoft Teams identities. | Must |
| USR-07 | Let Members edit their own display name and chat identities. | Should *(proposed)* |
| USR-08 | Before deactivating someone, show the Admin that person's current incident roles, open tasks, follow-up actions and service ownerships. | Should *(proposed)* |

## 7. Business rules

The root table for this module has no Default or Configurable columns. None of these rules is a system setting.

| ID | Rule |
|---|---|
| USR-R-01 | An email address can belong to only one account, whether that account is active or deactivated. |
| USR-R-02 | An Admin cannot remove their own Admin role, so there is always at least one Admin. |
| USR-R-03 | An Admin cannot deactivate themselves. |
| USR-R-04 | A user who is IC of an incident that is open or Resolved cannot be deactivated until the IC role has been handed over. *(The brief says "open". Resolved is added because a Resolved incident still needs its IC to close it, AS-05.)* |
| USR-R-05 | When a user is deactivated: all their sessions end (AUTH-R-07). They are removed from any lead role in incidents that are not final, the IC is told, and the role becomes unfilled. Their open tasks and follow-up actions stay, are marked "Owner deactivated", and the IC (for tasks) or the postmortem owner (for follow-up actions) is asked to reassign them. If they were a postmortem owner, ownership goes back to the IC. Their service ownerships are kept but shown as inactive, which can trigger SVC-R-04. |
| USR-R-06 | A reactivated user can sign in again with their existing password or a sign-in link. Their earlier incident roles are not restored. |
| USR-R-07 | Accounts are never deleted, so that history stays attributable. Personal data is handled as described in §11. |
| USR-R-08 | If a person has no Google Chat or Teams identity, they get no direct chat messages on that channel. In-app and email notifications still reach them. |

**Notes**

- USR-R-04 applies only to the IC role. A Tech/Ops Lead, Comms Lead or Scribe can be deactivated at once; USR-R-05 then makes their role unfilled, and the IC covers it (IR-R-05, USR-E-01).
- A Triggered incident has no IC (IR-R-01), so it never blocks deactivation.
- USR-R-05 says the person is removed from *lead* roles. IR-R-10 says only active users can hold *any* incident role, and USR-M-04 says "removed from roles". What happens to their Responder role is raised as USR-OQ-03.
- USR-R-05 links to [03 Service catalog](../03-service-catalog/spec.md): if the person was a service's only active owner, SVC-R-04 flags the service and tells Admins once (N-25, USR-E-04).

## 8. AI behaviour

This module has no AI feature. Two root rules still constrain it:

- Per root §11.3, the AI assistant never reads people's email addresses or chat identities. It does read participants' names and incident roles, and the catalog details of affected services including owners' names, for task suggestions (AI-F-03).
- SVC-R-03 leaves deactivated users out of suggested responders, so a deactivated person is never suggested by IWR.

## 9. User stories

**USR-US-01: Add a new engineer** (USR-02, USR-06, AUTH-07)
*As Neha, I want to add a new engineer with their contact details so that they can be paged on day one.*
- **Given** Neha enters a name, a unique email address, the Member role and a Teams identity, **when** she saves, **then** the user appears with status *Invited* and receives an invitation email.
- **Given** the email address already belongs to an account, **when** she saves, **then** she sees USR-M-05 and nothing is created.

**USR-US-02: Deactivation is blocked for an IC** (USR-04, USR-R-04, USR-08)
- **Given** Karan is IC of INC-0042, which is Investigating, **when** Neha tries to deactivate him, **then** she sees USR-M-01 with a link to INC-0042, and Karan stays active.
- **Given** Karan has handed over the IC role, **when** Neha deactivates him and confirms USR-M-04, **then** he is signed out everywhere and his roles and tasks are handled as in USR-R-05.

**USR-US-03: Admins cannot lock themselves out** (USR-R-02, USR-R-03)
- **Given** Neha is editing her own account, **when** she tries to change her role to Member or deactivate herself, **then** the change is refused with USR-M-02 or USR-M-03.

**USR-US-04: Find a colleague** (USR-01)
- **Given** 300 users, **when** Neha types "meh", **then** every user whose name or email contains "meh" is listed, along with their role and status.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| USR-E-01 | An Admin deactivates the Comms Lead of an open SEV1. | The IC is told at once that the Comms Lead role is unfilled and that the IC now approves updates (IR-R-05). |
| USR-E-02 | An invitation went to a mistyped email address. | The Admin corrects the address and resends. The earlier invitation stops working (AUTH-R-05). |
| USR-E-03 | Two Admins edit the same user at the same moment. | The first save wins. The second Admin is told the user changed and is shown the latest details (INC-R-18). |
| USR-E-04 | A deactivated user is the only owner of a service. | The service is flagged as having no active owner, and Admins are told (SVC-R-04). |
| USR-E-05 | An Admin changes another Admin to a Member while that person is viewing admin pages. | Their access changes at once. Their next admin action is refused, and they are told their role changed. |

## 11. Messages

Wording is agreed and unchanged from the root spec. `{curly braces}` mark text IWR fills in.

| ID | When | Wording |
|---|---|---|
| USR-M-01 | Deactivation blocked | "{Name} is the Incident Commander of {INC-ref}. Hand over the IC role before deactivating them." |
| USR-M-02 | Removing own Admin role | "You can't remove your own Admin role. Ask another Admin to do it." |
| USR-M-03 | Deactivating self | "You can't deactivate your own account." |
| USR-M-04 | Confirm deactivation | "Deactivate {Name}? They'll be signed out everywhere and removed from roles in {n} incidents. {n} open tasks and {n} follow-up actions will be flagged for reassignment." |
| USR-M-05 | Duplicate email | "An account with this email address already exists." |

**Notes:** USR-E-03 and USR-E-05 tell an Admin something but have no message of their own (USR-OQ-01, USR-OQ-02). Messages shown to the deactivated person come from Sign-in and accounts (AUTH-M-06, AUTH-M-07).

## 12. Notifications

From root [§10.1](../../spec.md#101-matrix-event--recipient--channel) and [§10.2](../../spec.md#102-message-catalogue). Delivery is owned by [12 Notifications](../12-notifications/spec.md).

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Status page | Essential content (§10.2) | How this module triggers it |
|---|---|---|---|---|---|---|---|---|---|
| N-27 | Invitation, sign-in link, password reset | The user | – | ● | – | – | – | The link, what it does, when it expires, and "If you didn't request this, ignore this email" | Creating a user (USR-02) or resending an invitation (USR-05) sends the invitation. |
| N-18 | A role became unfilled because the person was deactivated | IC | ● | ● | – | – | – | Which role is now unfilled, and that the IC now covers it | Deactivating someone who holds a lead role in an incident that is not final (USR-R-05, USR-E-01). |
| N-30 | Task or follow-up owner deactivated | IC (tasks) or postmortem owner (follow-ups) | ● | – | – | – | – | The item, its previous owner, link to reassign | Deactivating someone who owns open tasks or follow-up actions (USR-R-05). |
| N-25 | Service has no active owner | Admins | ● | ● | – | – | – | Service name, link | Deactivating the only active owner of a service (USR-E-04). Owned by [03 Service catalog](../03-service-catalog/spec.md) (SVC-R-04). |

**Rules from [12 Notifications](../12-notifications/spec.md) that depend on data kept here**

| ID | Rule |
|---|---|
| NTF-R-01 | A person gets one message per channel for any single event, however many roles they hold. |
| NTF-R-04 | Direct chat messages go only to people with a chat identity set (USR-R-08). |
| NTF-R-05 | Deactivated users receive nothing. |

**Notes**

- Whether one deactivation that empties two lead roles in the same incident sends one N-18 or two, and whether N-30 is sent per item, is raised as USR-OQ-10 and USR-OQ-11.
- When postmortem ownership goes back to the IC (USR-R-05), whether the IC gets N-19 ("Made postmortem owner") is raised as USR-OQ-09.

## 13. Data, privacy and retention

**What this module holds:** staff account details: name, work email, account role, status, optional Google Chat and Teams identities (root [§11.1](../../spec.md#111-what-iwr-holds-and-why)).

| ID | Rule or period | How it applies here |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | No other personal data (for example phone numbers) is held about users. |
| PRV-02 | Contact details are used only for IWR's notifications. | Email and chat identities are used to notify and page, and for nothing else. |
| PRV-06 | The AI assistant reads only what §11.3 allows. | The AI never reads email addresses or chat identities. |
| RET-06 | A deactivated user's chat identities: removed 90 days after deactivation. Name and email are kept for attribution while referenced. Configurable 30–365 days. | A user reactivated after this point has no chat identities until they or an Admin add them again. |
| RET-07 | Audit trail: 7 years, 1–10 years. | Applies to the audit records of every change to users. |
| USR-R-07 | Accounts are never deleted, so that history stays attributable. Personal data is handled as described in §11. | Deactivation, not deletion, is how someone leaves IWR. |

**Who may see what** (root [§11.4](../../spec.md#114-who-may-see-what)):

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Other users' contact details | Name, and chat identity for direct contact | ✓ | Same as Member | – |

USR-08 shows the Admin the person's incident roles across all incidents, including restricted ones. Only Admins see this, and Admins can see every restricted incident (AR-02).

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | A saved user change is never lost. Two Admins saving at once never silently overwrite each other (USR-E-03). |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | Applies to the user list, user form, own-profile page and deactivation confirmation. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Every user-management action can be done by keyboard alone. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | Deactivation asks for confirmation that says exactly what will happen (USR-M-04). |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Dates such as when a user was invited or deactivated use this format. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | The user list and search work for 300 users (USR-US-04) and comfortably for 3,000. |

## 15. Success metrics

| ID | Metric | How this module feeds it |
|---|---|---|
| KPI-01 | Open incidents (past Triggered) with exactly one IC | USR-R-04 stops deactivation from leaving an incident without an IC. |
| KPI-03 | Median time from incident start to the first owner of an affected service joining, SEV1–SEV2 | Accurate contact details (USR-06) let pages reach owners on every channel they use. |
| KPI-08 | Tasks with an owner; incidents closed with unresolved tasks | Deactivated owners' tasks are flagged for reassignment, not lost (USR-R-05). |
| KPI-10 | Follow-up actions done by their due date; overdue by more than 30 days | Deactivated owners' follow-up actions are flagged for reassignment (USR-R-05). |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [01 Sign-in and accounts](../01-auth/spec.md) | Gives: accounts, email addresses and status; invitations to send. Needs: invitation acceptance to make an account active; ending all sessions on deactivation; sign-in for reactivated users. | AUTH-05, AUTH-07, AUTH-R-05, AUTH-R-07, USR-R-06 |
| [03 Service catalog](../03-service-catalog/spec.md) | Gives: the people who can be owners and escalation contacts, and whether they are active. Needs: the person's service ownerships (USR-08). Deactivation triggers SVC-R-04. | SVC-02, SVC-R-03, SVC-R-04, N-25 |
| [05 Incident management](../05-incident-management/spec.md) | Needs: who is IC of which open or Resolved incident (USR-R-04), current lead roles (USR-08). Gives: removal of a deactivated person from lead roles. Concurrent-change behaviour follows INC-R-18. | IR-R-01, IR-R-03, IR-R-05, IR-R-09, IR-R-10, INC-R-18 |
| [08 Stakeholder updates](../08-stakeholder-updates/spec.md) | Gives: a deactivated Comms Lead's removal, after which the IC takes over updates and any draft is kept. | UPD-E-04, USR-E-01 |
| [10 Tasks](../10-tasks/spec.md) | Gives: the "Owner deactivated" marking and the request to the IC to reassign. | TSK-E-03, USR-R-05, N-30 |
| [11 Postmortem](../11-postmortem/spec.md) | Gives: postmortem ownership going back to the IC; follow-up actions marked "Owner deactivated" for the postmortem owner to reassign. | PM-E-03, USR-R-05, N-30 |
| [12 Notifications](../12-notifications/spec.md) | Gives: email address, chat identities and status for every person. Needs: delivery of N-18, N-25, N-27, N-30. | USR-06, USR-R-08, NTF-R-04, NTF-R-05 |
| [14 Audit trail](../14-audit-trail/spec.md) | Gives: every change to users, with before and after values. | AUD-01 |
| [15 System settings](../15-system-settings/spec.md) | Needs: the retention period for deactivated users' chat identities. | SET-07, RET-06 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-05 | The block on deactivating an IC also covers Resolved incidents (USR-R-04). |
| AS-10 | All staff have a company email address. Some teams use Google Chat and some Microsoft Teams. |
| AS-14 | Accounts are created only by Admins. There is no self sign-up. |
| OQ-22 | Retention periods, including RET-06 for deactivated users' chat identities. |
| RK-06 | The service catalog goes stale. Deactivation shows ownerships as inactive and can flag a service (SVC-R-04). |
| RK-08 | Only one Admin, and they are unavailable. At least two Admins are recommended. USR-R-02 keeps at least one. |

**New open questions** (to be raised in root §14.2)

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| USR-OQ-01 | USR-E-05 says a person whose Admin role was removed "is told their role changed", but there is no agreed message. What is the wording? | "Your account role has changed to Member, so this page is no longer available to you." | Communications |
| USR-OQ-02 | USR-E-03 points to INC-R-18 for two Admins editing the same user. Is the incident wording INC-M-08 reused? | Yes: "{Name} changed this a moment ago. Here's the latest. Check it before trying again." | Communications |
| USR-OQ-03 | USR-R-05 removes a deactivated person from *lead* roles, but IR-R-10 says only active users can hold *any* incident role, and USR-M-04 says "removed from roles". Do they also stop being a Responder? | Yes. They are removed from every incident role, including Responder, in every incident that is not final. Their past entries stay on the timeline, attributed to them. | SRE manager |
| USR-OQ-04 | Can an Admin deactivate a user who is still *Invited*, and what happens to the invitation? | Yes. The invitation stops working at once (AUTH-M-08 if opened). Reactivating them later needs a new invitation (USR-05). | Security |
| USR-OQ-05 | What happens to an IC handover offered *to* someone who is then deactivated? | The offer is withdrawn automatically, the offering IC is told in-app, and they stay IC (IR-R-03). | SRE manager |
| USR-OQ-06 | On reactivation, what happens to tasks and follow-up actions still marked "Owner deactivated" and not yet reassigned? | The marker is removed and the person owns them again. Items already reassigned stay with their new owner. | SRE manager |
| USR-OQ-07 | On reactivation, are invitations to restricted incidents restored? | No, in line with USR-R-06. The IC or an Admin invites them again if needed. | Security |
| USR-OQ-08 | When an Admin changes a user's email address (USR-03), what happens to links already sent to the old address and to the user's sign-in? | The new address is used for sign-in and notifications as soon as it is saved. Sign-in links, reset links and invitations already sent to the old address stop working. Current signed-in sessions continue. | Security |
| USR-OQ-09 | When postmortem ownership goes back to the IC on deactivation (USR-R-05), does the IC receive N-19 ("Made postmortem owner")? | Yes. | SRE manager |
| USR-OQ-10 | If one deactivation leaves two lead roles unfilled in the same incident (for example Comms Lead and Scribe), does the IC get one N-18 or two? | One N-18 per incident per channel, naming every role now unfilled (NTF-R-01). | SRE manager |
| USR-OQ-11 | Is N-30 sent once per task or follow-up action, or once per deactivation? | One N-30 per recipient for each incident (tasks) or postmortem (follow-up actions), listing every affected item with a link to reassign each. | SRE manager |
