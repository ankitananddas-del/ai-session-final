# Sign-in and accounts (`AUTH`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.1 Sign-in and accounts (`AUTH`) — [module spec](spec.md) · [root spec](../../spec.md#91-sign-in-and-accounts-auth) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-AUTH-nnn`. "Traces to" lists the spec IDs the case proves. A case's priority is the highest priority of what it traces to (a business rule, message or edge case takes the priority of the capability it serves). A case passes only if every **Then** and **And** after the **When** holds. IDs are never reused. If a case is withdrawn it stays here marked *Withdrawn*. All times are IST, written `dd MMM yyyy, HH:mm`.

## Personas and starting conditions

| Who | Account | Notes |
|---|---|---|
| **Karan** | Member (AR-01), active, email `karan@company.example` | Knows his password. No failed attempts and no lock at the start of each case unless stated. Signed in on nothing at the start unless stated. |
| **Neha** | Admin (AR-02), active | Creates users and sends invitations (in Users and roles). |
| **Priya** | Member, active | IC of INC-0042. |
| **Meera** | Member, active | Comms Lead of INC-0042. |
| **Rahul** | Stakeholder (AR-03), **no account**, email `rahul@company.example` | |
| **Sana** | A new engineer (example user, not a root persona), status *Invited* | Neha created her account and the invitation was sent at 07 Dec 2026, 10:00, unless stated. |
| **Vikram** | An example Member whose account is **deactivated** | Knows his old password. |

Shared situations:

- **INC-0042**: an open SEV2 incident affecting the Payments service, not restricted, with Priya as IC. Karan has been paged to it and has the paging email with a link to INC-0042.
- **INC-0050**: an open SEV1 restricted incident affecting the Customer Accounts service. Karan has not been invited to it.
- Audit trail checks are done by Neha, who as an Admin can search the audit trail ([14 Audit trail](../14-audit-trail/spec.md)).

## Test cases

### Capabilities

### TC-AUTH-001: Sign in with email and password
| | |
|---|---|
| **Traces to** | AUTH-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is signed out and opens IWR's sign-in page
- **When** he enters `karan@company.example` and his correct password
- **Then** he is signed in and sees IWR as a Member

### TC-AUTH-002: Wrong password is refused
| | |
|---|---|
| **Traces to** | AUTH-01, AUTH-US-01, AUTH-M-01, AUTH-R-10 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan is signed out
- **When** he enters `karan@company.example` and a wrong password
- **Then** he is not signed in
- **And** he sees AUTH-M-01
- **And** the audit trail records a failed attempt for Karan's account with the time

### TC-AUTH-003: Unknown email address gets the same answer as a wrong password
| | |
|---|---|
| **Traces to** | AUTH-01, AUTH-M-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** no account exists for `nobody@company.example`
- **When** someone enters that address and any password
- **Then** nobody is signed in
- **And** AUTH-M-01 is shown, exactly as for a wrong password, so the screen does not reveal whether the address has an account

### TC-AUTH-004: Sign in with a one-time sign-in link
| | |
|---|---|
| **Traces to** | AUTH-02, AUTH-US-03, AUTH-R-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is signed out
- **When** he requests a sign-in link for `karan@company.example` at 07 Dec 2026, 02:11
- **And** he opens the link from his email at 02:13
- **Then** he is signed in

### TC-AUTH-005: A sign-in link works only once
| | |
|---|---|
| **Traces to** | AUTH-02, AUTH-R-03, AUTH-US-03, AUTH-M-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan signed in with a sign-in link at 02:13 and then signed out
- **When** he opens the same link again at 02:15
- **Then** AUTH-M-04 is shown
- **And** nobody is signed in

### TC-AUTH-006: Password sign-in locks after 5 failed attempts
| | |
|---|---|
| **Traces to** | AUTH-03, AUTH-R-01, AUTH-US-02, AUTH-M-02, AUTH-R-10 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan has entered a wrong password 5 times in a row, the 5th at 07 Dec 2026, 02:20
- **When** he tries a sixth time at 02:21, this time with his **correct** password
- **Then** password sign-in is refused
- **And** he sees AUTH-M-02 with the lock end time `02:35`
- **And** the audit trail records the lock for Karan's account

### TC-AUTH-007: Sign out ends that signed-in session
| | |
|---|---|
| **Traces to** | AUTH-04, AUTH-R-07, AUTH-R-10 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is signed in on his laptop and viewing INC-0042
- **When** he signs out
- **Then** he is signed out on the laptop
- **And** going back to the INC-0042 page shows the sign-in page, not the incident
- **And** the audit trail records the sign-out

### TC-AUTH-008: After signing out, the incident cannot be seen without signing in again
| | |
|---|---|
| **Traces to** | AUTH-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan has signed out on his laptop
- **When** he opens the INC-0042 link from his paging email on the same laptop
- **Then** he is asked to sign in, and no incident content is shown before he does

### TC-AUTH-009: Deactivation ends every signed-in session
| | |
|---|---|
| **Traces to** | AUTH-05, AUTH-R-07, AUTH-US-06, AUTH-M-07 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is not IC of any incident and is signed in on his laptop and on his phone browser
- **When** Neha deactivates Karan's account
- **Then** within seconds both signed-in sessions have ended
- **And** Karan's next action on the laptop shows AUTH-M-07, and so does his next action on the phone
- **And** the audit trail records that Karan's sessions were ended by deactivation

### TC-AUTH-010: A deactivated user cannot sign back in
| | |
|---|---|
| **Traces to** | AUTH-05, AUTH-US-06, AUTH-M-06 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan was deactivated in TC-AUTH-009
- **When** he tries to sign in with his correct password
- **Then** sign-in is refused with AUTH-M-06

### TC-AUTH-011: Reset a forgotten password
| | |
|---|---|
| **Traces to** | AUTH-06, AUTH-R-04, AUTH-US-04, AUTH-M-05, AUTH-R-10 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is signed out and has forgotten his password
- **When** he requests a password reset for `karan@company.example` at 07 Dec 2026, 09:00
- **And** he opens the reset link at 09:20 and sets a valid new password
- **Then** he can sign in with the new password
- **And** his old password no longer works
- **And** the audit trail records the reset requested at 09:00 and completed at 09:20

### TC-AUTH-012: A reset link works only once
| | |
|---|---|
| **Traces to** | AUTH-06, AUTH-R-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan used a reset link to set a new password at 09:20
- **When** he opens the same reset link again at 09:25
- **Then** he cannot set a password with it, and is told it can no longer be used and that he can request another

### TC-AUTH-013: Accept an invitation and become active
| | |
|---|---|
| **Traces to** | AUTH-07, AUTH-US-05, AUTH-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Sana's invitation was sent at 07 Dec 2026, 10:00
- **When** she opens the invitation link at 11:00 and sets a valid password
- **Then** her account is active
- **And** she is signed in
- **And** in Users and roles her status shows *Active* (not *Invited*)

### TC-AUTH-014: An invitation link works only once
| | |
|---|---|
| **Traces to** | AUTH-07, AUTH-R-05, AUTH-M-08 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Sana accepted her invitation at 11:00 and then signed out
- **When** she opens the same invitation link at 11:30
- **Then** AUTH-M-08 is shown
- **And** she is not signed in and her password is unchanged

### TC-AUTH-015: Taken to the page they were trying to open after a password sign-in
| | |
|---|---|
| **Traces to** | AUTH-08, AUTH-US-01 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** Karan is signed out
- **When** he opens the INC-0042 link in his paging email
- **And** he signs in with his correct email address and password
- **Then** he lands on the INC-0042 war room, not on a home page

### TC-AUTH-016: Taken to the page they were trying to open after a link sign-in
| | |
|---|---|
| **Traces to** | AUTH-08, AUTH-02 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** Karan is signed out on his phone browser and opens the INC-0042 link from his paging message
- **When** he requests a sign-in link and opens it on the same phone
- **Then** he lands on the INC-0042 war room

### TC-AUTH-017: See your own recent sign-in activity
| | |
|---|---|
| **Traces to** | AUTH-09 |
| **Priority** | Could |
| **Type** | Positive |

- **Given** Karan made one failed password attempt at 07 Dec 2026, 08:58 and signed in at 08:59 on his laptop
- **When** he opens his own sign-in activity
- **Then** he sees both events with their time (`07 Dec 2026, 08:58` and `07 Dec 2026, 08:59`), outcome and the device used

### TC-AUTH-018: Nobody sees another person's sign-in activity through AUTH-09
| | |
|---|---|
| **Traces to** | AUTH-09 |
| **Priority** | Could |
| **Type** | Negative |

- **Given** Karan is signed in
- **When** he looks at his sign-in activity
- **Then** only his own events are listed, and there is no way to choose another person's activity

### Business rules (including boundaries)

### TC-AUTH-019: Four failures do not lock
| | |
|---|---|
| **Traces to** | AUTH-R-01, AUTH-03 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan has entered a wrong password 4 times in a row
- **When** he enters his correct password on the 5th attempt
- **Then** he is signed in (no lock)

### TC-AUTH-020: A successful sign-in resets the count
| | |
|---|---|
| **Traces to** | AUTH-R-01 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan entered a wrong password 4 times, then signed in successfully, then signed out
- **When** he enters a wrong password 4 more times and then his correct password
- **Then** he is signed in, because the count restarted after the successful sign-in (8 failures in total, but never 5 in a row)

### TC-AUTH-021: The lock applies to the account on every device
| | |
|---|---|
| **Traces to** | AUTH-R-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan's password sign-in was locked at 02:20 after 5 wrong attempts on his laptop
- **When** he tries his correct password on his phone browser at 02:25
- **Then** password sign-in is refused with AUTH-M-02 showing `02:35`

### TC-AUTH-022: Still locked just before 15 minutes
| | |
|---|---|
| **Traces to** | AUTH-R-01, AUTH-03 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan's password sign-in was locked at 07 Dec 2026, 02:20
- **When** he enters his correct password at 02:34
- **Then** password sign-in is refused with AUTH-M-02 showing `02:35`

### TC-AUTH-023: Password sign-in works again just after 15 minutes
| | |
|---|---|
| **Traces to** | AUTH-R-01, AUTH-03 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan's password sign-in was locked at 07 Dec 2026, 02:20
- **When** he enters his correct password at 02:36
- **Then** he is signed in

### TC-AUTH-024: The lock is fixed and not an Admin setting
| | |
|---|---|
| **Traces to** | AUTH-R-01, AUTH-R-03, AUTH-R-04, AUTH-R-05, AUTH-R-09 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is signed in as an Admin
- **When** she looks through System settings
- **Then** there is no setting for the number of failed attempts, the lock length, the sign-in link validity, the reset link validity, the invitation validity or the password length

### TC-AUTH-025: A locked person can still sign in with a link
| | |
|---|---|
| **Traces to** | AUTH-R-02, AUTH-US-02, AUTH-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan's password sign-in was locked at 02:20 and he has been paged to INC-0042
- **When** he requests a sign-in link at 02:21 and opens it at 02:24
- **Then** he is signed in and can open INC-0042

### TC-AUTH-026: Sign-in link still works at 14 minutes
| | |
|---|---|
| **Traces to** | AUTH-R-03 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan requested a sign-in link at 07 Dec 2026, 03:00
- **When** he opens it for the first time at 03:14
- **Then** he is signed in

### TC-AUTH-027: Sign-in link refused at 16 minutes
| | |
|---|---|
| **Traces to** | AUTH-R-03, AUTH-US-03, AUTH-M-04 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan requested a sign-in link at 07 Dec 2026, 03:00
- **When** he opens it for the first time at 03:16
- **Then** AUTH-M-04 is shown and nobody is signed in

### TC-AUTH-028: Reset link still works at 29 minutes
| | |
|---|---|
| **Traces to** | AUTH-R-04, AUTH-06 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan requested a password reset at 07 Dec 2026, 09:00
- **When** he opens the link at 09:29 and sets a valid new password
- **Then** the new password is saved and works

### TC-AUTH-029: Reset link refused at 31 minutes
| | |
|---|---|
| **Traces to** | AUTH-R-04, AUTH-US-04, AUTH-06 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan requested a password reset at 07 Dec 2026, 09:00
- **When** he opens the link at 09:31
- **Then** he is told the link has expired and that he can request another
- **And** he cannot set a password with it, and his old password still works

### TC-AUTH-030: Setting a new password ends other sessions and clears the lock
| | |
|---|---|
| **Traces to** | AUTH-R-04, AUTH-US-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is signed in on his laptop
- **And** his password sign-in on his phone was locked at 09:00 after 5 wrong attempts
- **When** at 09:05 he opens a reset link on his phone and sets a valid new password
- **Then** his signed-in session on the laptop ends (his next action there shows AUTH-M-07)
- **And** at 09:06, before the 15 minutes are up, he can sign in on the phone with the new password

### TC-AUTH-031: Invitation still works just before 7 days
| | |
|---|---|
| **Traces to** | AUTH-R-05, AUTH-07 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Sana's invitation was sent at 07 Dec 2026, 10:00
- **When** she opens it for the first time at 14 Dec 2026, 09:00 and sets a valid password
- **Then** her account is active and she is signed in

### TC-AUTH-032: Invitation refused just after 7 days
| | |
|---|---|
| **Traces to** | AUTH-R-05, AUTH-E-06, AUTH-M-08 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Sana's invitation was sent at 07 Dec 2026, 10:00
- **When** she opens it for the first time at 14 Dec 2026, 11:00
- **Then** AUTH-M-08 is shown
- **And** her status stays *Invited*

### TC-AUTH-033: Resending an invitation cancels the earlier one
| | |
|---|---|
| **Traces to** | AUTH-R-05, AUTH-US-05, AUTH-M-08, USR-05 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Sana's first invitation was sent at 10:00 and Neha resent it at 12:00
- **When** Sana opens the 10:00 invitation link at 12:30
- **Then** AUTH-M-08 is shown
- **And** when she then opens the 12:00 link and sets a valid password, her account becomes active

### TC-AUTH-034: Sign-in link request does not reveal whether an account exists
| | |
|---|---|
| **Traces to** | AUTH-R-06, AUTH-US-03, AUTH-M-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** `karan@company.example` has an account and `rahul@company.example` does not
- **When** a sign-in link is requested for each address in turn
- **Then** both requests show AUTH-M-03 with the matching address, with no difference in wording or what happens next on screen
- **And** only Karan receives an email

### TC-AUTH-035: Password reset request does not reveal whether an account exists
| | |
|---|---|
| **Traces to** | AUTH-R-06, AUTH-M-05 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** `karan@company.example` has an account and `rahul@company.example` does not
- **When** a password reset is requested for each address in turn
- **Then** both requests show AUTH-M-05 with the matching address, with no difference in wording or what happens next on screen
- **And** only Karan receives a reset email

### TC-AUTH-036: Signing out on one device leaves other devices signed in
| | |
|---|---|
| **Traces to** | AUTH-R-07, AUTH-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is signed in on his laptop and his phone browser
- **When** he signs out on the laptop
- **Then** he is still signed in on the phone and can keep working there

### TC-AUTH-037: Still signed in after 11 hours 59 minutes without activity
| | |
|---|---|
| **Traces to** | AUTH-R-08 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan's last action in IWR was at 07 Dec 2026, 02:00
- **When** he takes his next action at 13:59
- **Then** he is still signed in and the action works

### TC-AUTH-038: Signed out after 12 hours without activity
| | |
|---|---|
| **Traces to** | AUTH-R-08, AUTH-M-07 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan's last action in IWR was at 07 Dec 2026, 02:00
- **When** he tries to take an action at 14:01
- **Then** he is asked to sign in again with AUTH-M-07

### TC-AUTH-039: A long, active incident never signs anyone out
| | |
|---|---|
| **Traces to** | AUTH-R-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan signed in at 07 Dec 2026, 02:00 and works on INC-0042, adding a note at least every hour
- **When** it is 16:30 the same day (more than 14 hours after signing in)
- **Then** he is still signed in and has never been asked to sign in again

### TC-AUTH-040: Password shorter than 12 characters is refused
| | |
|---|---|
| **Traces to** | AUTH-R-09 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan is setting a new password from a valid reset link
- **When** he enters an 11-character password that is not commonly used
- **Then** the password is not saved and he is told why

### TC-AUTH-041: Password of exactly 12 characters is accepted
| | |
|---|---|
| **Traces to** | AUTH-R-09 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Karan is setting a new password from a valid reset link
- **When** he enters a 12-character password that is not commonly used
- **Then** the password is saved and he can sign in with it

### TC-AUTH-042: A commonly used password is refused, whatever its length
| | |
|---|---|
| **Traces to** | AUTH-R-09, AUTH-07 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Sana is setting her password from a valid invitation
- **When** she enters `password1234` (12 characters, commonly used)
- **Then** the password is not saved, she is told why, and her status stays *Invited*

### Permissions

### TC-AUTH-043: An Admin signs in the same way as a Member
| | |
|---|---|
| **Traces to** | AUTH-01, AUTH-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Neha is signed out
- **When** she signs in with her password, and on another occasion with a sign-in link
- **Then** both work and she sees IWR as an Admin

### TC-AUTH-044: A stakeholder without an account cannot sign in
| | |
|---|---|
| **Traces to** | AUTH-01, AUTH-02, AUTH-R-06 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Rahul has no IWR account
- **When** he tries to sign in with his email address and any password, and then requests a sign-in link
- **Then** the password attempt shows AUTH-M-01 and nobody is signed in
- **And** the link request shows AUTH-M-03 with `rahul@company.example`, and no email is sent to him

### TC-AUTH-045: An invited user cannot sign in by password before accepting
| | |
|---|---|
| **Traces to** | AUTH-01, AUTH-07 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Sana is *Invited* and has not opened her invitation
- **When** she tries to sign in with her email address and any password
- **Then** she is not signed in and sees AUTH-M-01

### TC-AUTH-046: Being signed in does not reveal a restricted incident
| | |
|---|---|
| **Traces to** | AUTH-08 |
| **Priority** | Should |
| **Type** | Permission |

- **Given** Karan is signed out and has a link to INC-0050, a restricted incident he is not invited to
- **When** he opens the link and signs in
- **Then** he is signed in but no content of INC-0050 (title, timeline, services) is shown to him

### User stories

### TC-AUTH-047: Paged, signed out, signed in, straight to the incident
| | |
|---|---|
| **Traces to** | AUTH-US-01, AUTH-01, AUTH-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan has an active account and is signed out
- **When** he opens the INC-0042 link from his paging email and enters his correct email address and password
- **Then** he is signed in and taken straight to INC-0042
- **And** the audit trail records the successful sign-in

### TC-AUTH-048: Locked out mid-incident, then in by link
| | |
|---|---|
| **Traces to** | AUTH-US-02, AUTH-03, AUTH-R-01, AUTH-R-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan has failed 5 password attempts in a row, the last at 02:20
- **When** he tries a sixth time
- **Then** password sign-in is refused, he sees AUTH-M-02 showing `02:35`, and the lock is recorded
- **And** when he then requests a sign-in link at 02:22 and opens it at 02:30 (within 15 minutes), he is signed in

### TC-AUTH-049: Sign-in link story end to end
| | |
|---|---|
| **Traces to** | AUTH-US-03, AUTH-02, AUTH-R-03, AUTH-R-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan requests a sign-in link at 03:00 and Rahul (no account) requests one at 03:01
- **When** each request is submitted
- **Then** each sees AUTH-M-03 with their own address
- **And** Karan's link, opened at 03:05, signs him in
- **And** the same link opened again at 03:06 shows AUTH-M-04 and nobody is signed in

### TC-AUTH-050: Accept an invitation, and a resent one replaces it
| | |
|---|---|
| **Traces to** | AUTH-US-05, AUTH-07, AUTH-R-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha created Sana's account at 10:00 and resent the invitation at 10:30
- **When** Sana opens the 10:00 link
- **Then** AUTH-M-08 is shown
- **And** when she opens the 10:30 link and sets a valid password, her account is active and she is signed in

### Edge cases

### TC-AUTH-051: A sign-in link works on a different device
| | |
|---|---|
| **Traces to** | AUTH-E-01, AUTH-02 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Karan requests a sign-in link from his laptop at 03:00
- **When** he opens the link on his phone browser at 03:03
- **Then** he is signed in on the phone

### TC-AUTH-052: A deactivated user with the correct password is refused and recorded
| | |
|---|---|
| **Traces to** | AUTH-E-02, AUTH-M-06, AUTH-R-10 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Vikram's account is deactivated
- **When** he enters his email address and his correct old password
- **Then** sign-in is refused with AUTH-M-06
- **And** the audit trail records the refused attempt against Vikram's account

### TC-AUTH-053: A deactivated user asking for a link gets the usual message but no link
| | |
|---|---|
| **Traces to** | AUTH-E-03, AUTH-M-03, AUTH-R-06 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Vikram's account is deactivated
- **When** he requests a sign-in link for his address
- **Then** AUTH-M-03 is shown with his address, exactly as for an active account
- **And** no email is sent to him
- **And** the audit trail records the request

### TC-AUTH-054: Signed out while typing a note: the text is kept
| | |
|---|---|
| **Traces to** | AUTH-E-04, QE-12 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Karan is typing a long note in INC-0042 and has not posted it
- **And** his signed-in session ends (for example, he sets a new password on his phone, AUTH-R-04)
- **When** he tries to post the note on his laptop
- **Then** he is asked to sign in again
- **And** after signing in he is back on INC-0042 with his typed text still there, ready to post

### TC-AUTH-055: Signed out while typing an update draft: the text is kept
| | |
|---|---|
| **Traces to** | AUTH-E-04, QE-12 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Meera, Comms Lead of INC-0042, is editing an update draft and her signed-in session ends
- **When** she signs in again
- **Then** her edits to the draft are still there

### TC-AUTH-056: Each new sign-in link cancels the earlier ones
| | |
|---|---|
| **Traces to** | AUTH-E-05, AUTH-M-04 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Karan requested sign-in links at 03:00, 03:01 and 03:02
- **When** he opens the 03:00 link at 03:04, then the 03:01 link
- **Then** both show AUTH-M-04 and he is not signed in
- **And** the 03:02 link signs him in

### TC-AUTH-057: Expired invitation, then resent by an Admin
| | |
|---|---|
| **Traces to** | AUTH-E-06, AUTH-M-08, USR-05 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Sana's invitation sent on 07 Dec 2026, 10:00 has expired
- **When** she opens it on 15 Dec 2026, 09:00
- **Then** AUTH-M-08 is shown
- **And** after Neha resends the invitation, the new link lets Sana set a password and become active

### Messages

### TC-AUTH-058: Wording of AUTH-M-01
| | |
|---|---|
| **Traces to** | AUTH-M-01 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Karan is signed out
- **When** he enters `karan@company.example` with a wrong password
- **Then** the screen reads exactly: "That email and password don't match. Check them and try again, or sign in with a link instead."
- **And** a way to sign in with a link is offered next to the message

### TC-AUTH-059: Wording of AUTH-M-02
| | |
|---|---|
| **Traces to** | AUTH-M-02 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Karan's password sign-in was locked at 07 Dec 2026, 02:20
- **When** he tries his password at 02:22
- **Then** the screen reads exactly: "Password sign-in is paused until 02:35 after too many attempts. You can sign in now with a link sent to your email."

### TC-AUTH-060: Wording of AUTH-M-03
| | |
|---|---|
| **Traces to** | AUTH-M-03 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Karan is signed out
- **When** he requests a sign-in link for `karan@company.example`
- **Then** the screen reads exactly: "If karan@company.example has an IWR account, a sign-in link is on its way. It works once and expires in 15 minutes."

### TC-AUTH-061: Wording of AUTH-M-04
| | |
|---|---|
| **Traces to** | AUTH-M-04 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Karan has a sign-in link requested at 03:00
- **When** he opens it at 03:20
- **Then** the screen reads exactly: "This sign-in link has expired or has already been used. Request a new one."

### TC-AUTH-062: Wording of AUTH-M-05
| | |
|---|---|
| **Traces to** | AUTH-M-05 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Karan is signed out
- **When** he requests a password reset for `karan@company.example`
- **Then** the screen reads exactly: "If karan@company.example has an IWR account, we've sent a password reset link. It expires in 30 minutes."

### TC-AUTH-063: Wording of AUTH-M-06
| | |
|---|---|
| **Traces to** | AUTH-M-06 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Vikram's account is deactivated
- **When** he signs in with his correct password
- **Then** the screen reads exactly: "Your IWR account is deactivated. Ask an IWR admin if you need access."

### TC-AUTH-064: Wording of AUTH-M-07
| | |
|---|---|
| **Traces to** | AUTH-M-07 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Karan's signed-in session on his laptop has ended because he set a new password on his phone
- **When** he takes his next action on the laptop
- **Then** the screen reads exactly: "You've been signed out. Sign in again to continue."

### TC-AUTH-065: Wording of AUTH-M-08
| | |
|---|---|
| **Traces to** | AUTH-M-08 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Sana's invitation has been replaced by a newer one
- **When** she opens the older link
- **Then** the screen reads exactly: "This invitation is no longer valid. Ask an IWR admin to send a new one."

### Notifications

### TC-AUTH-066: Sign-in link email (N-27)
| | |
|---|---|
| **Traces to** | N-27, AUTH-02 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Karan is active and has a Teams identity
- **When** he requests a sign-in link at 03:00
- **Then** he receives exactly one email containing the link, what it does (signs him in once), when it expires (03:15) and the line "If you didn't request this, ignore this email"
- **And** nothing about it is sent to him in-app, in Google Chat or in Teams

### TC-AUTH-067: Password reset email (N-27)
| | |
|---|---|
| **Traces to** | N-27, AUTH-06 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Karan is active
- **When** he requests a password reset at 09:00
- **Then** he receives exactly one email containing the link, what it does (sets a new password), when it expires (09:30) and the line "If you didn't request this, ignore this email"

### TC-AUTH-068: Invitation email (N-27)
| | |
|---|---|
| **Traces to** | N-27, AUTH-07, AUTH-R-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Neha creates Sana's account at 07 Dec 2026, 10:00
- **When** the account is saved
- **Then** Sana receives exactly one email containing the invitation link, what it does (sets her password and activates her account), when it expires (`14 Dec 2026, 10:00`) and the line "If you didn't request this, ignore this email"

### TC-AUTH-069: Lock email (N-28)
| | |
|---|---|
| **Traces to** | N-28, AUTH-03 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Karan's password sign-in locks at 02:20
- **When** he makes two more refused attempts during the lock
- **Then** he receives exactly one email for this lock, giving the lock time (until 02:35) and how to sign in with a link
- **And** he receives no in-app or chat message about it

### TC-AUTH-070: Deactivated users receive no account emails
| | |
|---|---|
| **Traces to** | N-27, AUTH-E-03, NTF-R-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Vikram's account is deactivated
- **When** a sign-in link and a password reset are requested for his address
- **Then** he receives no email of any kind

### Audit and privacy

### TC-AUTH-071: Every sign-in event is in the audit trail
| | |
|---|---|
| **Traces to** | AUTH-R-10 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** on 07 Dec 2026 Karan, in this order: fails a password attempt (02:00), gets locked after 5 failures (02:04), requests a sign-in link (02:05), signs in with it (02:06), signs out (02:30), requests a password reset (09:00), completes it (09:10) and signs in with his new password (09:11)
- **When** Neha filters the audit trail by Karan for that day
- **Then** there is one record for each event: failed attempt, lock, link requested, link used, sign-in, sign-out, reset requested, reset completed, sign-in
- **And** each record shows who (Karan's account), what, and when in IST to the second

### TC-AUTH-072: Invitation sent and accepted are in the audit trail
| | |
|---|---|
| **Traces to** | AUTH-R-10, AUTH-07 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha created Sana's account at 10:00 and Sana accepted at 11:00
- **When** Neha filters the audit trail by Sana
- **Then** she sees "invitation sent" at 10:00 (by Neha) and "invitation accepted" at 11:00 (by Sana)

### TC-AUTH-073: Passwords never appear in the audit trail
| | |
|---|---|
| **Traces to** | AUTH-R-10, AUTH-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Karan made a failed attempt with the wrong password `Wrongpass2026!` and later reset his password
- **When** Neha opens those audit records
- **Then** neither the wrong password nor the new password appears anywhere in them

### Quality expectations

### TC-AUTH-074: Sign-in is available around the clock
| | |
|---|---|
| **Traces to** | QE-09 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** a full calendar month of IWR's availability record
- **When** the time during which people could not sign in is added up
- **Then** it is no more than about 45 minutes in that month, and sign-in worked at night and at weekends as well as in working hours

### TC-AUTH-075: Sign-in works while customer-facing services are down
| | |
|---|---|
| **Traces to** | QE-10, AUTH-R-02 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the Payments and Checkout services are down for customers and INC-0042 is open
- **When** Karan signs in by password, and Priya signs in by sign-in link
- **Then** both are signed in and can open INC-0042

### TC-AUTH-076: Sign-in screens meet WCAG 2.1 AA
| | |
|---|---|
| **Traces to** | QE-14 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** the sign-in, sign-in link request, password reset, set-password and invitation screens
- **When** they are reviewed against WCAG 2.1 level AA
- **Then** no failures are found, including for every message AUTH-M-01 to AUTH-M-08

### TC-AUTH-077: Sign-in by keyboard alone
| | |
|---|---|
| **Traces to** | QE-15 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan uses only the keyboard
- **When** he signs in by password, requests a sign-in link, requests a reset and sets a new password
- **Then** he can complete each one without a mouse or touch

### TC-AUTH-078: Sign-in on a phone browser
| | |
|---|---|
| **Traces to** | QE-18, AUTH-08 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan receives the INC-0042 paging email on his phone at 02:10 while signed out
- **When** he opens the link in his phone browser and signs in with a sign-in link
- **Then** he lands on INC-0042 and can read it and add a note on the phone

### TC-AUTH-079: The link route is visible without scrolling, in plain words
| | |
|---|---|
| **Traces to** | QE-19 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan opens the sign-in page on a laptop screen and on a phone screen
- **When** the page has loaded
- **Then** the places to enter the email address and password, the way to sign in, and the "sign in with a link" option are all visible without scrolling
- **And** no message on the sign-in, reset or invitation screens uses jargon

### TC-AUTH-080: Times use IST and 24-hour format
| | |
|---|---|
| **Traces to** | QE-21, AUTH-M-02, AUTH-09 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan's password sign-in locked at 07 Dec 2026, 14:20 IST
- **When** he sees AUTH-M-02 and later opens his sign-in activity
- **Then** AUTH-M-02 shows `14:35` (not `2:35 PM`)
- **And** the activity shows the lock as `07 Dec 2026, 14:20`, labelled IST

### TC-AUTH-081: Many people signing in at once
| | |
|---|---|
| **Traces to** | QE-22 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** a SEV1 has just paged 50 people, most of whom are signed out
- **When** they all sign in within the same two minutes, some by password and some by link
- **Then** every one of them is signed in and reaches the incident, taking no noticeably longer than a single person signing in alone

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| AUTH-01 | Capability | TC-AUTH-001, 002, 003, 043, 044, 045, 047, 073 |
| AUTH-02 | Capability | TC-AUTH-004, 005, 016, 025, 043, 044, 049, 051 |
| AUTH-03 | Capability | TC-AUTH-006, 019, 022, 023, 048, 069 |
| AUTH-04 | Capability | TC-AUTH-007, 008, 036 |
| AUTH-05 | Capability | TC-AUTH-009, 010 |
| AUTH-06 | Capability | TC-AUTH-011, 012, 028, 029, 067 |
| AUTH-07 | Capability | TC-AUTH-013, 014, 031, 042, 045, 050, 068, 072 |
| AUTH-08 | Capability | TC-AUTH-015, 016, 046, 047, 078 |
| AUTH-09 | Capability | TC-AUTH-017, 018, 080 |
| AUTH-R-01 | Business rule | TC-AUTH-006, 019, 020, 021, 022, 023, 024, 048 |
| AUTH-R-02 | Business rule | TC-AUTH-025, 048, 075 |
| AUTH-R-03 | Business rule | TC-AUTH-004, 005, 024, 026, 027, 049 |
| AUTH-R-04 | Business rule | TC-AUTH-011, 012, 024, 028, 029, 030 |
| AUTH-R-05 | Business rule | TC-AUTH-013, 014, 024, 031, 032, 033, 050, 068 |
| AUTH-R-06 | Business rule | TC-AUTH-034, 035, 044, 049, 053 |
| AUTH-R-07 | Business rule | TC-AUTH-007, 009, 036 |
| AUTH-R-08 | Business rule | TC-AUTH-037, 038, 039 |
| AUTH-R-09 | Business rule | TC-AUTH-024, 040, 041, 042 |
| AUTH-R-10 | Business rule | TC-AUTH-002, 006, 007, 011, 052, 071, 072, 073 |
| AUTH-US-01 | User story | TC-AUTH-002, 015, 047 |
| AUTH-US-02 | User story | TC-AUTH-006, 025, 048 |
| AUTH-US-03 | User story | TC-AUTH-004, 005, 027, 034, 049 |
| AUTH-US-04 | User story | TC-AUTH-011, 029, 030 |
| AUTH-US-05 | User story | TC-AUTH-013, 033, 050 |
| AUTH-US-06 | User story | TC-AUTH-009, 010 |
| AUTH-E-01 | Edge case | TC-AUTH-051 |
| AUTH-E-02 | Edge case | TC-AUTH-052 |
| AUTH-E-03 | Edge case | TC-AUTH-053, 070 |
| AUTH-E-04 | Edge case | TC-AUTH-054, 055 |
| AUTH-E-05 | Edge case | TC-AUTH-056 |
| AUTH-E-06 | Edge case | TC-AUTH-032, 057 |
| AUTH-M-01 | Message | TC-AUTH-002, 003, 044, 045, 058 |
| AUTH-M-02 | Message | TC-AUTH-006, 021, 022, 048, 059, 080 |
| AUTH-M-03 | Message | TC-AUTH-034, 044, 049, 053, 060 |
| AUTH-M-04 | Message | TC-AUTH-005, 027, 049, 056, 061 |
| AUTH-M-05 | Message | TC-AUTH-011, 035, 062 |
| AUTH-M-06 | Message | TC-AUTH-010, 052, 063 |
| AUTH-M-07 | Message | TC-AUTH-009, 030, 038, 064 |
| AUTH-M-08 | Message | TC-AUTH-014, 032, 033, 050, 057, 065 |
| N-27 | Notification | TC-AUTH-034, 035, 066, 067, 068, 070 |
| N-28 | Notification | TC-AUTH-069 |
| QE-09 | Quality expectation | TC-AUTH-074 |
| QE-10 | Quality expectation | TC-AUTH-075 |
| QE-12 | Quality expectation | TC-AUTH-054, 055 |
| QE-14 | Quality expectation | TC-AUTH-076 |
| QE-15 | Quality expectation | TC-AUTH-077 |
| QE-18 | Quality expectation | TC-AUTH-078 |
| QE-19 | Quality expectation | TC-AUTH-079 |
| QE-21 | Quality expectation | TC-AUTH-080 |
| QE-22 | Quality expectation | TC-AUTH-081 |
