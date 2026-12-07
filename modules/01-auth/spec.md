# Sign-in and accounts (`AUTH`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.1 Sign-in and accounts (`AUTH`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.1](../../spec.md#91-sign-in-and-accounts-auth). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

Root purpose: *"To let staff into IWR quickly, including at 3 a.m. during an incident, and to keep everyone else out."*

Incidents happen at any hour, and the first minutes decide how long an outage lasts. A responder who has been paged must be able to get from the paging message to the incident in a few steps, even if they have forgotten their password or mistyped it several times. At the same time, IWR holds confidential incident content (§11.1), so only people with an active account may get in, and an account that has been deactivated must stop working within seconds.

This module serves:

- **G-01** (an accountable IC within minutes): nobody who needs to acknowledge or take charge is held up at the sign-in screen. Sign-in links and passwords are alternatives to each other (AUTH-R-02, RK-01).
- **G-02** (the right people pulled in quickly): a paged person lands straight on the incident after signing in (AUTH-08).
- It also underpins every other goal, because every action in IWR is attributable to a signed-in person and recorded (AUTH-R-10, AUD-01).

## 2. Scope

**In this module**

- Signing in with an email address and password (AUTH-01) or a one-time emailed sign-in link (AUTH-02).
- Locking password sign-in after repeated failures, while leaving link sign-in available (AUTH-03, AUTH-R-01, AUTH-R-02).
- Signing out, and ending all of a person's signed-in sessions when they are deactivated (AUTH-04, AUTH-05, AUTH-R-07).
- Resetting a forgotten password (AUTH-06).
- Letting an invited user set their password and activate their account (AUTH-07).
- Returning the person to the page they were trying to open (AUTH-08), and showing them their own recent sign-in activity (AUTH-09).
- Password rules, link validity and staying signed in (AUTH-R-03 to AUTH-R-09).

**Not in this module**

| Not here | Where it lives |
|---|---|
| Single sign-on | Not in this version (NG-10, Later) |
| Paging by phone, SMS or push (no sign-in by those routes either) | Not in this version (NG-02, Later) |
| Self sign-up | Not offered. Accounts are created only by Admins (AS-14). |
| Creating users, sending and resending invitations, deactivating and reactivating users, account roles | [02 Users and roles](../02-users-and-roles/spec.md) (USR-02, USR-04, USR-05) |
| Delivering the invitation, sign-in link, password reset and lock emails | [12 Notifications](../12-notifications/spec.md) (N-27, N-28). This module decides *when* they are sent and what they do. |
| Searching, exporting and checking the record of sign-in events | [14 Audit trail](../14-audit-trail/spec.md) (AUD-01, AUD-03) |
| Who may see which incident once signed in | [05 Incident management](../05-incident-management/spec.md) (INC-R-16) and root §5.3 |
| Changing the stay-signed-in period | Later (AUTH-R-08). Not a setting in [15 System settings](../15-system-settings/spec.md) in this version. |

## 3. Users and permissions

Root: *"All Members and Admins. Admins also send invitations (see §9.2)."*

Sign-in is not an incident action, so no row of the root [§5.3 table](../../spec.md#53-who-can-do-what-in-an-incident) belongs to this module. The account-level rules that apply are:

| Who | Can do in this module | Source |
|---|---|---|
| Member (AR-01), active | Sign in by password or link, sign out, reset their own password, see their own recent sign-in activity | AR-01, AUTH-01 to AUTH-09 |
| Admin (AR-02), active | Everything a Member can do here. Sends and resends invitations (in Users and roles). | AR-02, USR-02, USR-05 |
| Invited user (account not yet active) | Open their invitation and set a password (AUTH-07) | AUTH-07, AUTH-R-05 |
| Deactivated user | Nothing. Sign-in is refused (AUTH-M-06), and a requested sign-in link is not sent (AUTH-E-03). | AUTH-E-02, AUTH-E-03, IR-R-10 |
| Stakeholder (AR-03, no account) | Nothing. *"He cannot sign in to IWR."* Stakeholders read updates delivered to them and the internal status page. | AR-03 |

| ID | Account-role rule relevant here |
|---|---|
| IR-R-10 | **Account status.** Only active Members and Admins can hold incident roles. Deactivating a user follows USR-R-04 and USR-R-05. |

## 4. Terms used

Copied from the root [glossary](../../spec.md#6-glossary).

| Term | Meaning |
|---|---|
| **Audit trail** | The permanent record of who did what in IWR and when. |
| **Incident** | An unplanned problem with a production service that needs a coordinated response. Each incident has a short reference such as `INC-0042`. |
| **IST** | Indian Standard Time, the only time zone IWR uses. |
| **Page** | To ask a specific person to join an incident, by notifying them in IWR, by email and in chat. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Stakeholder** | Someone outside the response who needs to know about the incident, such as leadership, customer support or account managers. Stakeholders do not need an IWR account. |

Words this module uses in their everyday sense (not root glossary terms): **signed-in session** (a person being signed in on one device or browser, AUTH-04); **sign-in link** (the one-time emailed link of AUTH-02); **invitation** (the emailed link that lets a new user set a password, AUTH-07); **lock** (the pause on password sign-in of AUTH-R-01).

## 5. Lifecycle

None owned; see root [§7](../../spec.md#7-the-incident-lifecycle). Account statuses (invited, active, deactivated) are managed in [02 Users and roles](../02-users-and-roles/spec.md#5-lifecycle).

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| AUTH-01 | Sign in with an email address and password. | Must |
| AUTH-02 | Sign in with a one-time sign-in link sent by email. | Must |
| AUTH-03 | Lock password sign-in for 15 minutes after 5 failed attempts. | Must |
| AUTH-04 | Sign out, which ends that signed-in session. | Must |
| AUTH-05 | End all of a person's sessions when they are deactivated. | Must |
| AUTH-06 | Reset a forgotten password with an emailed link that is valid for 30 minutes. | Must |
| AUTH-07 | Let a new user set their password from an emailed invitation. | Must |
| AUTH-08 | After signing in, take the person to the page they were trying to open, such as the incident in a paging message. | Should *(proposed)* |
| AUTH-09 | Show people their own recent sign-in activity. | Could *(proposed)* |

## 7. Business rules

| ID | Rule | Default | Configurable? |
|---|---|---|---|
| AUTH-R-01 | After 5 failed password attempts in a row, password sign-in for that account is locked for 15 minutes. A successful sign-in resets the count. | 5 attempts, 15 minutes | No |
| AUTH-R-02 | While password sign-in is locked, the person can still sign in with a one-time link, so that on-call engineers are never locked out of an incident *(proposed, OQ-02)*. | Allowed | No |
| AUTH-R-03 | A one-time sign-in link works once and expires after a short time (OQ-03). | 15 minutes | No |
| AUTH-R-04 | A password reset link works once and is valid for 30 minutes. Setting a new password ends every other session for that account and clears any lock *(proposed)*. | 30 minutes | No |
| AUTH-R-05 | An invitation link works once. Sending a new invitation cancels the earlier one. Invitations expire (OQ-03). | 7 days | No |
| AUTH-R-06 | Requests for a sign-in link or a password reset never reveal whether an email address has an account *(proposed)*. | – | – |
| AUTH-R-07 | Signing out ends that session. Deactivating a user ends all their sessions within seconds. | – | – |
| AUTH-R-08 | People stay signed in for a long time without activity, so that a long incident never signs them out (OQ-04). | 12 hours without activity | Later |
| AUTH-R-09 | Passwords must be at least 12 characters long and must not be a commonly used password (OQ-05). | 12 characters | No |
| AUTH-R-10 | Every sign-in, failed attempt, lock, link request, link use, password reset and sign-out is recorded in the audit trail. | – | – |

**Notes**

- The lock (5 attempts, 15 minutes) and the reset link validity (30 minutes) are fixed by the brief and are not system settings (root §9.15, sentence after SET-R-11).
- AUTH-R-02 and AUTH-R-01 work together: a lock pauses *password* sign-in only. Whether a link sign-in during a lock ends the lock early is not stated (AUTH-OQ-06).
- AUTH-R-04 is the only rule here that clears a lock before its 15 minutes are up.
- AUTH-R-07 is carried out when an Admin deactivates someone in [Users and roles](../02-users-and-roles/spec.md) (USR-04, USR-R-05).
- AUTH-R-10 is the list of sign-in events. The full list the audit trail records in the "Sign-in" area (root §9.14) also includes invitation sent and accepted, and sessions ended by deactivation; those are recorded too.

## 8. AI behaviour

This module has no AI feature. Per root §11.3, the AI assistant never reads sign-in records or people's email addresses. AI-P-10 does not apply because the module produces no AI output.

## 9. User stories

**AUTH-US-01: Sign in with a password** (AUTH-01, AUTH-08)
*As Karan, I want to sign in with my email address and password so that I can open the incident I was paged about.*
- **Given** Karan has an active account and opens an incident link while signed out, **when** he enters his correct email address and password, **then** he is signed in and taken straight to that incident.
- **Given** Karan enters a wrong password, **when** he submits, **then** he sees AUTH-M-01 and the failed attempt is recorded.

**AUTH-US-02: Locked out mid-incident** (AUTH-03, AUTH-R-01, AUTH-R-02)
*As Karan, I want a way in even after mistyping my password, so that a lockout never stops me responding.*
- **Given** Karan has failed 5 password attempts in a row, **when** he tries a sixth time, **then** password sign-in is refused, he sees AUTH-M-02 showing the time the lock ends, and the lock is recorded.
- **Given** password sign-in is locked, **when** he requests a sign-in link and opens it within 15 minutes, **then** he is signed in.

**AUTH-US-03: One-time sign-in link** (AUTH-02, AUTH-R-03, AUTH-R-06)
*As Karan, I want to sign in from a link in my email so that I don't need to remember a password at 3 a.m.*
- **Given** any email address is entered, **when** a sign-in link is requested, **then** AUTH-M-03 is shown, whether or not the address has an account.
- **Given** a link has been used once or is older than 15 minutes, **when** it is opened, **then** AUTH-M-04 is shown and nobody is signed in.

**AUTH-US-04: Reset a forgotten password** (AUTH-06, AUTH-R-04)
- **Given** Karan requested a reset 20 minutes ago, **when** he opens the link and sets a valid new password, **then** the new password works, his other sessions end and any lock is cleared.
- **Given** the reset link is 31 minutes old, **when** he opens it, **then** he is told it has expired and can request another.

**AUTH-US-05: Accept an invitation** (AUTH-07, AUTH-R-05)
- **Given** Neha has created an account for a new engineer, **when** the engineer opens the invitation link and sets a valid password, **then** their account is active and they are signed in.
- **Given** Neha resent the invitation, **when** the engineer opens the older link, **then** AUTH-M-08 is shown.

**AUTH-US-06: Deactivation takes effect at once** (AUTH-05, AUTH-R-07)
- **Given** a user is signed in on two devices, **when** Neha deactivates them, **then** both sessions end, the user's next action shows AUTH-M-07, and they cannot sign in again (AUTH-M-06).

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| AUTH-E-01 | A one-time link is opened on a different device from the one that requested it. | It works. The link proves the person controls the mailbox. |
| AUTH-E-02 | A deactivated user enters the correct password. | Sign-in is refused with AUTH-M-06, and the attempt is recorded. |
| AUTH-E-03 | A deactivated user requests a sign-in link. | AUTH-M-03 is shown as usual, but no link is sent. The request is recorded. |
| AUTH-E-04 | Someone is signed out while typing a timeline note or update draft. | They are asked to sign in again. The text they were typing is not lost *(proposed)*. |
| AUTH-E-05 | Several sign-in links are requested in a row. | Each new link cancels the earlier ones *(proposed)*. |
| AUTH-E-06 | An invited user's invitation has expired. | AUTH-M-08 is shown. An Admin resends it (USR-05). |

## 11. Messages

Wording is agreed and unchanged from the root spec. `{curly braces}` mark text IWR fills in.

| ID | When | Wording |
|---|---|---|
| AUTH-M-01 | Wrong email or password | "That email and password don't match. Check them and try again, or sign in with a link instead." |
| AUTH-M-02 | Password sign-in locked | "Password sign-in is paused until {HH:mm} after too many attempts. You can sign in now with a link sent to your email." |
| AUTH-M-03 | Sign-in link requested | "If {email} has an IWR account, a sign-in link is on its way. It works once and expires in 15 minutes." |
| AUTH-M-04 | Link expired or used | "This sign-in link has expired or has already been used. Request a new one." |
| AUTH-M-05 | Reset requested | "If {email} has an IWR account, we've sent a password reset link. It expires in 30 minutes." |
| AUTH-M-06 | Deactivated account | "Your IWR account is deactivated. Ask an IWR admin if you need access." |
| AUTH-M-07 | Session ended | "You've been signed out. Sign in again to continue." |
| AUTH-M-08 | Invitation expired or replaced | "This invitation is no longer valid. Ask an IWR admin to send a new one." |

**Notes:** AUTH-US-04 says an expired reset link tells the person it has expired, and AUTH-R-09 refuses weak passwords, but neither has agreed wording. See AUTH-OQ-01 and AUTH-OQ-02.

## 12. Notifications

From root [§10.1](../../spec.md#101-matrix-event--recipient--channel) and [§10.2](../../spec.md#102-message-catalogue). Delivery is owned by [12 Notifications](../12-notifications/spec.md); this module decides when they are sent.

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Status page | Essential content (§10.2) |
|---|---|---|---|---|---|---|---|---|
| N-27 | Invitation, sign-in link, password reset | The user | – | ● | – | – | – | The link, what it does, when it expires, and "If you didn't request this, ignore this email" |
| N-28 | Password sign-in locked *(proposed)* | The user | – | ● | – | – | – | Lock time, and how to sign in with a link |

**Notes**

- N-27 for a sign-in link or password reset is sent only when the email address belongs to an active account (AUTH-R-06, AUTH-E-03). The screen message is the same either way (AUTH-M-03, AUTH-M-05).
- N-27 for an invitation is triggered by [Users and roles](../02-users-and-roles/spec.md) (USR-02, USR-05). This module defines what the link does (AUTH-07, AUTH-R-05).
- Deactivated users receive nothing (NTF-R-05).
- These emails go to the account's email address only. They are not sent in-app (the person is not signed in) or by chat.

## 13. Data, privacy and retention

**What this module holds:** staff account details used to sign in (work email address, password, account status) and sign-in records (time, outcome, device used), per root [§11.1](../../spec.md#111-what-iwr-holds-and-why).

| ID | Rule or period | How it applies here |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | Sign-in records are kept for security and investigating misuse only. |
| PRV-02 | Contact details are used only for IWR's notifications. | The email address is used to send N-27 and N-28, and for nothing else. |
| PRV-06 | The AI assistant reads only what §11.3 allows. | The AI never reads sign-in records or email addresses (§11.3). |
| RET-05 | Sign-in records: 1 year by default, configurable 90 days–3 years. | Applies to the sign-in records this module creates. See AUD-OQ-02 for how this sits with the 7-year audit trail. |
| RET-07 | Audit trail: 7 years by default, 1–10 years. | Applies to the audit records of AUTH-R-10 events. |

**Who may see what** (root [§11.4](../../spec.md#114-who-may-see-what)): a person sees only their own sign-in activity (AUTH-09). The audit trail, which holds everyone's sign-in events, is visible to Admins only. Stakeholders cannot sign in.

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-09 | Availability | IWR can be used at any hour, every day. It is available at least 99.9% of each month, which means no more than about 45 minutes of unavailability *(proposed, OQ-23)*. | Must | Sign-in is the front door. If people cannot sign in, IWR is unavailable to them. |
| QE-10 | Availability | IWR stays usable when the company's customer-facing services are down. An outage of the systems it helps manage must not take IWR down too (see RK-01). | Must | Sign-in keeps working during a customer-facing outage. Password and link sign-in are alternatives (AUTH-R-02). |
| QE-12 | Reliability | Nothing that has been saved is ever lost. After a short interruption, people carry on where they left off. Text they were typing is not lost. | Must | Being signed out mid-typing does not lose the text (AUTH-E-04). |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | Applies to every sign-in, reset and invitation screen. |
| QE-15 | Accessibility | Everything can be done with the keyboard alone, and the most frequent actions (add a note, acknowledge, open the update draft) have keyboard shortcuts *(proposed)*. | Must (shortcuts: Should) | Signing in, requesting a link, resetting a password and accepting an invitation can all be done by keyboard alone. |
| QE-18 | Devices | Desktop browsers come first. On a phone browser, responders can read an incident, add notes and update their tasks. | Must | A responder paged on their phone can sign in on the phone browser, by password or link. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | The "sign in with a link instead" route is visible on the sign-in screen without scrolling, and messages are plain. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | The lock end time (AUTH-M-02) and sign-in activity (AUTH-09) use IST, 24-hour. |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | Many people can sign in at once when a SEV1 pages a whole team. |

## 15. Success metrics

This module does not have a metric of its own. It supports:

| ID | Metric | How this module feeds it |
|---|---|---|
| KPI-02 | Median time to acknowledge, alert-created incidents | A paged person who signs in lands on the incident (AUTH-08) and is never locked out (AUTH-R-02), so sign-in does not add to time to acknowledge. |
| KPI-03 | Median time from incident start to the first owner of an affected service joining, SEV1–SEV2 | As above, for paged service owners. |
| KPI-13 | SEV1–SEV3 incidents run in IWR, three months after launch | Fast, reliable sign-in removes a reason to work outside IWR (RK-04). |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [02 Users and roles](../02-users-and-roles/spec.md) | Needs: accounts, their email address and status (invited, active, deactivated); invitations created and resent; deactivation events. Gives: ending all sessions on deactivation; activating an account when the invitation is accepted. | USR-02, USR-04, USR-05, USR-R-05, USR-R-06, AUTH-05, AUTH-07, AUTH-R-07 |
| [05 Incident management](../05-incident-management/spec.md) | Gives: the person's identity for every incident action. AUTH-08 returns them to the incident they were opening; whether they may see it is decided there. | AUTH-08, INC-R-16 |
| [06 War room](../06-war-room/spec.md) | Gives: re-sign-in without losing typed text. | AUTH-E-04, WR-E-02 |
| [08 Stakeholder updates](../08-stakeholder-updates/spec.md) | Gives: re-sign-in without losing an update draft being typed. | AUTH-E-04 |
| [12 Notifications](../12-notifications/spec.md) | Needs: delivery of N-27 and N-28 by email. Paging messages carry links that AUTH-08 honours. | N-27, N-28, NTF-08, NTF-R-05 |
| [14 Audit trail](../14-audit-trail/spec.md) | Gives: every sign-in event in AUTH-R-10, plus invitation sent and accepted and sessions ended by deactivation. | AUTH-R-10, AUD-01 |
| [15 System settings](../15-system-settings/spec.md) | Needs: the retention period for sign-in records. The lock and reset validity are fixed, not settings. | SET-07, RET-05 |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-10 | All staff have a company email address, which is what they sign in with. |
| AS-14 | Accounts are created only by Admins. There is no self sign-up. |
| OQ-02 | Can a locked person still use a sign-in link? Default: yes (AUTH-R-02). |
| OQ-03 | Validity of sign-in links (15 minutes) and invitations (7 days). |
| OQ-04 | How long someone stays signed in without activity. Default: 12 hours (AUTH-R-08). |
| OQ-05 | Password rules. Default: at least 12 characters, not commonly used (AUTH-R-09). |
| OQ-22 | Retention periods, including sign-in records (RET-05). |
| RK-01 | IWR affected by the same outage it manages. Response includes AUTH-R-02: password and link are alternatives. |
| RK-08 | Only one Admin, unavailable: nobody can resend invitations. At least two Admins are recommended. |

**New open questions** (to be raised in root §14.2)

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| AUTH-OQ-01 | AUTH-US-04 says a person opening an expired reset link "is told it has expired and can request another", but there is no agreed message. What is the wording? | "This password reset link has expired or has already been used. Request a new one." Shown for an expired or already-used reset link. | Communications |
| AUTH-OQ-02 | What does a person see when a new password breaks AUTH-R-09? | "Use at least 12 characters, and avoid commonly used passwords." The password is not saved. | Security |
| AUTH-OQ-03 | AUTH-E-05 says a new sign-in link cancels earlier ones. Does a new password reset request cancel earlier reset links in the same way? | Yes. Only the latest reset link works. | Security |
| AUTH-OQ-04 | AUTH-E-03 covers a deactivated user asking for a sign-in link. What happens when a deactivated user asks for a password reset? | AUTH-M-05 is shown as usual, no link is sent, and the request is recorded. | Security |
| AUTH-OQ-05 | What happens when an invited user who has not yet accepted their invitation asks for a sign-in link or a password reset? | AUTH-M-03 or AUTH-M-05 is shown as usual, no link is sent, and the request is recorded. They activate their account through the invitation (AUTH-07), which an Admin can resend (USR-05). | Security |
| AUTH-OQ-06 | Does signing in with a link while password sign-in is locked end the lock early? | No. The person is signed in, but password sign-in stays paused until the time shown in AUTH-M-02. When the lock ends, the count of failed attempts starts again from zero. Only setting a new password clears a lock early (AUTH-R-04). | Security |
| AUTH-OQ-07 | Do password attempts made during a lock count towards a new lock or make the lock longer? | No. They are refused with AUTH-M-02 and recorded, and the lock still ends at the time first shown. | Security |
| AUTH-OQ-08 | What counts as "activity" for AUTH-R-08 (12 hours without activity)? | Any action the person takes in IWR, including opening a page. A page left open with no action does not count. | Security |
| AUTH-OQ-09 | Can a signed-in person change their own password without using the reset link? | Not in this version. They use the reset route (AUTH-06), which also ends their other sessions (AUTH-R-04). | Security |
| AUTH-OQ-10 | How much activity does AUTH-09 show? | The person's own sign-ins, failed attempts, locks, link requests and sign-outs from the last 30 days, newest first, with time, outcome and device used. | Security |
| AUTH-OQ-11 | Under AUTH-08, what happens if the page the person was opening is a restricted incident they cannot see? | They are taken to the incident list instead. Nothing about the incident, not even whether it exists, is shown. | Security |

Related: AUD-OQ-02 in [14 Audit trail](../14-audit-trail/spec.md#17-assumptions-open-questions-and-risks) covers how sign-in records (RET-05, 1 year) relate to audit records of sign-in events (RET-07, 7 years).
