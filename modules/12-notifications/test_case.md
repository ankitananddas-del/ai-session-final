# Notifications (`NTF`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.12 Notifications (`NTF`) and §10 Notifications — [module spec](spec.md) · [root spec](../../spec.md#912-notifications-ntf) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-NTF-nnn`. "Traces to" lists the spec IDs the case proves. A case's priority is the highest priority of what it traces to. A case passes only if every **Then** and **And** after the **When** holds. IDs are never reused; a withdrawn case stays listed and is marked *Withdrawn*. "Once per channel" means the person receives exactly one message for that event on each channel named, and none on any channel not named. Cases marked *(provisional)* check the suggested default of a module open question.

## Personas and starting conditions

| Persona | Account | Chat identities | Notes |
|---|---|---|---|
| **Priya** | Member | Google Chat and Teams | IC of INC-0042 and of INC-0070 |
| **Karan** | Member | Google Chat | Owner of Payments and of Customer Accounts. Responder on INC-0042. |
| **Arjun** | Member | Teams | Tech/Ops Lead of INC-0042. Escalation contact of Payments. Owner of Checkout. |
| **Meera** | Member | Teams | Comms Lead of INC-0042 |
| **Dev** | Member | None | Scribe of INC-0042. Only owner of Search. |
| **Neha** | Admin | Google Chat | Escalation contact of Checkout. IC of restricted INC-0060. |
| **Vikram** | Admin | Teams | A second Admin |
| **Sam** | Member | Google Chat | Can see INC-0042 but has not joined it (Viewer) |
| **Rahul** | Stakeholder (no account) | – | On the "Customer Success" audience by email |

**Services:** Payments (team channel: Google Chat space "Payments team"); Checkout (team channel: Teams channel "Checkout team"); Customer Accounts (team channel: Google Chat space "Accounts team"); Search.

**Audiences:** "Customer Success" (Rahul's email address and the Teams channel "CS updates"); "Leadership" (an email list and the Google Chat space "Leadership updates").

**Shared starting situations** (unless a case says otherwise):

- **S1: INC-0042**, SEV1, affecting Payments, title "Card payments failing", status Investigating. Participants: Priya (IC), Arjun (Tech/Ops Lead), Meera (Comms Lead), Dev (Scribe), Karan (Responder).
- **S2: INC-0060**, restricted, SEV2, affecting Customer Accounts, title "Suspicious sign-ins on customer accounts". Neha is IC. Arjun is invited.
- **S3: INC-0070**, SEV2, affecting Checkout. Priya is both IC and Comms Lead.
- In every case, the person who causes an event is not among the expected recipients unless the case says so (see NTF-OQ-10). All times are IST.

## Test cases

### Capabilities

### TC-NTF-001: In-app notification arrives in real time
| | |
|---|---|
| **Traces to** | NTF-01, NTF-R-06, N-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, and Sam has IWR open on another page
- **When** Priya assigns Sam as a Responder on INC-0042
- **Then** within about 3 seconds an in-app notification appears for Sam, and his unread count goes up by 1, without him reloading anything

### TC-NTF-002: People who are not recipients get no in-app notification
| | |
|---|---|
| **Traces to** | NTF-01, N-08, IR-R-09 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1, Sam has not joined INC-0042
- **When** Neha (Admin) changes INC-0042's status from Investigating to Identified
- **Then** each participant receives N-08 in IWR
- **And** Sam receives nothing, because he is not a participant

### TC-NTF-003: Catch up later in the notification centre
| | |
|---|---|
| **Traces to** | NTF-02, NTF-US-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan has 4 unread notifications, received at 02:06, 02:20, 02:41 and 03:10 on 08 Dec 2026
- **When** he opens the notification centre
- **Then** he sees them newest first (03:10, 02:41, 02:20, 02:06) with an unread count of 4
- **And** when he selects the 02:41 notification, its item opens, that notification is marked read, and the unread count becomes 3

### TC-NTF-004: A person sees only their own notifications
| | |
|---|---|
| **Traces to** | NTF-02, AR-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Priya has 6 notifications and Karan has 4
- **When** Karan opens the notification centre
- **Then** he sees only his own 4, and there is no way for him to view Priya's

### TC-NTF-005: Email notification
| | |
|---|---|
| **Traces to** | NTF-03, N-04, NTF-R-08, NTF-08 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S1, Dev is not yet in INC-0071 (SEV2, "Search results empty", IC Priya)
- **When** Priya pages Dev into INC-0071
- **Then** Dev receives one email that begins "[SEV2] INC-0071" followed by a short plain-language line
- **And** the email shows the title, that Priya paged him, and a link to INC-0071 with **Join** and **Decline**

### TC-NTF-006: Events that are in-app only never send email
| | |
|---|---|
| **Traces to** | NTF-03, N-08, N-14, N-15 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S1, Karan owns a task in INC-0042 with a due time of 03:00
- **When** Neha changes the severity, 03:00 passes with the task still open, and Neha resolves INC-0042
- **Then** Karan receives N-08, N-14 and N-15 (resolved) in IWR only
- **And** he receives no email and no chat message for any of the three

### TC-NTF-007: Google Chat direct message and space post
| | |
|---|---|
| **Traces to** | NTF-04, N-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** an alert matched to Payments arrives at 08 Dec 2026, 02:05 and creates Triggered INC-0042
- **When** the incident is created
- **Then** Karan (owner, Google Chat identity) receives one Google Chat direct message
- **And** one post appears in the Google Chat space "Payments team"

### TC-NTF-008: No Google Chat identity means no Google Chat direct message
| | |
|---|---|
| **Traces to** | NTF-04, NTF-R-04, USR-R-08 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Arjun has a Teams identity but no Google Chat identity
- **When** Priya pages Arjun into INC-0071
- **Then** Arjun receives N-04 in IWR, by email and in Teams
- **And** he receives no Google Chat message

### TC-NTF-009: Teams direct message and channel post
| | |
|---|---|
| **Traces to** | NTF-05, N-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** an alert matched to Checkout arrives at 09 Dec 2026, 14:00 and creates Triggered INC-0072 (SEV2)
- **When** the incident is created
- **Then** Arjun (owner of Checkout, Teams identity) receives one Teams direct message
- **And** one post appears in the Teams channel "Checkout team"

### TC-NTF-010: No Teams identity means no Teams direct message
| | |
|---|---|
| **Traces to** | NTF-05, NTF-R-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan has a Google Chat identity but no Teams identity
- **When** INC-0042 is created from an alert matched to Payments
- **Then** Karan receives no Teams direct message
- **And** he receives N-01 in IWR, by email and in Google Chat

### TC-NTF-011: One message per channel when one person is recipient twice over
| | |
|---|---|
| **Traces to** | NTF-06, NTF-R-01, N-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0072 (SEV2, Checkout) is Triggered at 14:00 and Neha is both an escalation contact of Checkout and an Admin
- **When** the 5-minute acknowledgement timeout passes at 14:05
- **Then** Neha receives exactly one N-02 in IWR, one by email and one in Google Chat
- **And** she does not receive a second copy on any channel

### TC-NTF-012: One reminder per channel for a person holding two roles
| | |
|---|---|
| **Traces to** | NTF-US-01, NTF-06, IR-R-08, N-09, N-10 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** S3: Priya is IC and Comms Lead of INC-0070 (SEV2), the last update was sent at 10:00, so the next is due at 11:00
- **When** 10:55 arrives, and then 11:00 passes with nothing sent
- **Then** at 10:55 Priya receives exactly one N-09 in IWR, one by email, one in Google Chat and one in Teams
- **And** at 11:00 she receives exactly one N-10 on each of those four channels, not two

### TC-NTF-013: Personal choices about non-urgent notifications
| | |
|---|---|
| **Traces to** | NTF-07, NTF-R-02 |
| **Priority** | Could |
| **Type** | Positive |

- **Given** Karan opens his notification choices
- **When** he turns off Google Chat for "Task assigned", and then Dev assigns him a task in INC-0042
- **Then** Karan receives N-13 in IWR and by email, and no Google Chat message
- **And** the choices do not let him turn off any of N-01, N-02, N-04, N-06 or N-10

### TC-NTF-014: Every email and chat message links to its item
| | |
|---|---|
| **Traces to** | NTF-08, N-13 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Dev assigns Arjun the task "Roll back the 01:50 deploy" in INC-0042
- **When** Arjun selects the link in the email and, separately, in the Teams message
- **Then** each link opens that task in INC-0042 in IWR

### TC-NTF-015: A link does not give access to someone who cannot see the item
| | |
|---|---|
| **Traces to** | NTF-08, NTF-R-03, INC-R-16 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** S2, Arjun received N-17 for INC-0060 and forwards the email to Sam, who is not invited
- **When** Sam selects the link
- **Then** Sam cannot see INC-0060's title or any of its details
- **And** the forwarded email itself contains only the reference, severity and link

### Business rules

### TC-NTF-016: Urgent notifications go to every channel and cannot be turned off
| | |
|---|---|
| **Traces to** | NTF-R-02, N-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Priya has turned off every notification choice she is allowed to turn off
- **When** Neha pages Priya into INC-0078 (SEV2, IC Neha)
- **Then** Priya receives N-04 in IWR, by email, in Google Chat and in Teams

### TC-NTF-017: Restricted incident: email and chat carry only reference, severity and link
| | |
|---|---|
| **Traces to** | NTF-R-03, NTF-E-02, NTF-M-02, PRV-07, N-04 |
| **Priority** | Must |
| **Type** | Message / Edge |

- **Given** S2
- **When** Neha pages Karan into INC-0060 and confirms his invitation
- **Then** Karan's email and Google Chat message each read "[SEV2] INC-0060: you have a new notification for a restricted incident. Open IWR to view it." with a link
- **And** neither contains the title "Suspicious sign-ins on customer accounts", who paged him, why, or any other detail
- **And** his in-app notification, inside IWR, is available to him as usual

### TC-NTF-018: No chat identity means in-app and email only
| | |
|---|---|
| **Traces to** | NTF-R-04, NTF-E-01, USR-R-08, N-13 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Dev has no Google Chat or Teams identity
- **When** Arjun assigns Dev a task in INC-0042
- **Then** Dev receives N-13 in IWR and by email
- **And** no chat message is attempted or shown as failed for Dev

### TC-NTF-019: Deactivated users receive nothing
| | |
|---|---|
| **Traces to** | NTF-R-05, N-02 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Arjun, escalation contact of Payments, has been deactivated
- **When** a SEV1 incident for Payments is not acknowledged within 5 minutes
- **Then** Neha and Vikram receive N-02
- **And** Arjun receives nothing in IWR, by email or in Teams

### TC-NTF-020: In-app notification appears within about 3 seconds
| | |
|---|---|
| **Traces to** | NTF-R-06, N-08 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** S1, Dev has IWR open
- **When** Neha changes INC-0042 from Investigating to Identified at 02:40:00
- **Then** Dev's N-08 appears by about 02:40:03

### TC-NTF-021: Failed email is retried and recorded; in-app and chat are unaffected
| | |
|---|---|
| **Traces to** | NTF-R-07, NTF-E-03, NTF-OQ-05 *(provisional)* |
| **Priority** | Must |
| **Type** | Edge / Audit |

- **Given** email delivery to Karan fails
- **When** Priya pages Karan into INC-0071
- **Then** Karan's in-app notification and Google Chat message arrive as usual
- **And** the email is retried, and the failure and each retry are recorded where Admins can see them
- **And** if a retry succeeds, Karan receives the email once, not several times

### TC-NTF-022: Email and chat messages begin with severity and reference
| | |
|---|---|
| **Traces to** | NTF-R-08, N-13 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Dev assigns Karan the task "Check Ledger connection pool" in INC-0042
- **When** Karan reads the email and the Google Chat message
- **Then** each begins with "[SEV1] INC-0042" followed by a short plain-language line, for example "You have a new task: Check Ledger connection pool"

### Messages

### TC-NTF-023: Empty notification centre
| | |
|---|---|
| **Traces to** | NTF-M-01, NTF-02 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Sam has no unread notifications and has marked every notification read
- **When** he opens the notification centre
- **Then** he sees "You're all caught up." and an unread count of 0

### Notifications

### TC-NTF-024: N-01 to the owner and team channel of the matched service
| | |
|---|---|
| **Traces to** | N-01, NTF-R-02, OQ-07 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** an alert "Card authorisation errors above 20%" matched to Payments at SEV1 arrives at 08 Dec 2026, 02:05
- **When** Triggered INC-0042 is created
- **Then** Karan receives N-01 once in IWR, once by email and once in Google Chat
- **And** one post appears in "Payments team"
- **And** each shows SEV1, INC-0042, the title "Card authorisation errors above 20%", Payments, the alert time 08 Dec 2026, 02:05, and a link with **Acknowledge** and **Dismiss**

### TC-NTF-025: N-01 goes to Admins when the service is unknown
| | |
|---|---|
| **Traces to** | N-01, ALR-R-06, NTF-OQ-07 *(provisional)* |
| **Priority** | Must |
| **Type** | Notification |

- **Given** an alert matches no service and its source has no default service
- **When** a Triggered incident marked "Service unknown" is created
- **Then** Neha receives N-01 in IWR, by email and in Google Chat; Vikram in IWR, by email and in Teams
- **And** no team channel receives a post
- **And** Neha and Vikram also receive N-26 (TC-NTF-056)

### TC-NTF-026: N-01 for a restricted incident makes no team channel post
| | |
|---|---|
| **Traces to** | N-01, NTF-R-03, ALR-R-13 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** an alert from a source marked restricted is matched to Customer Accounts
- **When** a restricted Triggered incident INC-0061 (SEV2) is created
- **Then** "Accounts team" receives no post
- **And** Karan (owner, invited automatically) receives N-01 in IWR and, by email and Google Chat, the NTF-M-02 text "[SEV2] INC-0061: you have a new notification for a restricted incident. Open IWR to view it."

### TC-NTF-027: N-02 escalation repeats until acknowledged
| | |
|---|---|
| **Traces to** | N-02, ALR-R-04, ALR-R-05, NTF-R-02 |
| **Priority** | Must |
| **Type** | Notification / Boundary |

- **Given** INC-0042 (SEV1, Payments) was Triggered at 02:05 and nobody acknowledges it
- **When** time passes to 02:17, when Priya acknowledges
- **Then** nothing is sent at 02:09
- **And** at 02:10 Arjun (escalation contact) receives N-02 in IWR, by email and in Teams, Neha in IWR, by email and in Google Chat, and Vikram in IWR, by email and in Teams, each showing it has waited 5 min and is escalated
- **And** the same people receive N-02 again at 02:15, and nothing at 02:20

### TC-NTF-028: N-03 for a declared SEV1–SEV2 incident only
| | |
|---|---|
| **Traces to** | N-03 |
| **Priority** | Should |
| **Type** | Notification / Boundary |

- **Given** Priya declares INC-0073 at SEV2 affecting Checkout, and Karan declares INC-0074 at SEV3 affecting Checkout
- **When** both are created
- **Then** for INC-0073 Arjun (owner of Checkout) receives N-03 once in IWR and once by email, showing SEV2, INC-0073, the title, Checkout, IC Priya and a link, and no Teams direct message
- **And** for INC-0073 one post appears in "Checkout team"
- **And** for INC-0074 nobody receives N-03 and no post appears

### TC-NTF-029: N-03 for a restricted incident makes no team channel post
| | |
|---|---|
| **Traces to** | N-03, NTF-R-03 |
| **Priority** | Should |
| **Type** | Notification |

- **Given** Neha declares INC-0062 as restricted, SEV1, affecting Customer Accounts
- **When** it is created
- **Then** "Accounts team" receives no post about INC-0062

### TC-NTF-030: N-04 paged to join
| | |
|---|---|
| **Traces to** | N-04, NTF-R-02, INC-R-06 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S3, and Payments has been added to INC-0070
- **When** Priya pages Karan from the suggestions as owner of Payments
- **Then** Karan receives N-04 once in IWR, once by email and once in Google Chat
- **And** each shows SEV2, INC-0070, the title, "Paged by Priya: Owner of Payments", and a link with **Join** and **Decline**

### TC-NTF-031: N-05 assigned an incident role
| | |
|---|---|
| **Traces to** | N-05, INC-R-04 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S3
- **When** Priya assigns Meera as Comms Lead of INC-0070
- **Then** Meera receives N-05 once in IWR, once by email and once in Teams, showing the role Comms Lead, SEV2, INC-0070, the title, "assigned by Priya" and a link

### TC-NTF-032: N-06 offered the IC role, to a person with both chat identities
| | |
|---|---|
| **Traces to** | N-06, NTF-R-02, NTF-R-04 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Karan is IC of INC-0075 (SEV3) and Priya is a Responder on it
- **When** Karan offers the IC role to Priya
- **Then** Priya receives N-06 once in IWR, once by email, once in Google Chat and once in Teams
- **And** each shows SEV3, INC-0075, the title, "offered by Karan", and a link with **Accept** and **Decline**

### TC-NTF-033: N-07 when a handover is accepted or declined
| | |
|---|---|
| **Traces to** | N-07, IR-R-03 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1, Priya offers the IC role to Arjun
- **When** Arjun accepts at 03:12
- **Then** Priya receives N-07 once in IWR and once by email saying Arjun is IC since 08 Dec 2026, 03:12, and no chat message
- **And** in a repeat of this case where Arjun declines, Priya receives N-07 in IWR and by email saying she is still IC

### TC-NTF-034: N-07 when an Admin takes over
| | |
|---|---|
| **Traces to** | N-07, IR-R-03 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1, Priya is unreachable
- **When** Neha selects **Take over as IC** at 03:20
- **Then** Priya receives N-07 in IWR and by email saying Neha is IC since 08 Dec 2026, 03:20

### TC-NTF-035: N-08 severity or status changed
| | |
|---|---|
| **Traces to** | N-08, INC-R-03 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1
- **When** Neha lowers INC-0042 from SEV1 to SEV2 with the reason "Card payments recovering, only one region affected"
- **Then** Priya, Arjun, Meera, Dev and Karan each receive one N-08 in IWR showing SEV1 to SEV2, changed by Neha, and the reason
- **And** none of them receives it by email or chat

### TC-NTF-036: N-09 update due soon goes to the Comms Lead only
| | |
|---|---|
| **Traces to** | N-09, UPD-R-07, UPD-M-03, AI-P-02 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1, a SEV1 update was sent at 02:30, so the next is due at 03:00
- **When** it is 02:55
- **Then** Meera receives N-09 once in IWR, once by email and once in Teams, reading "The next SEV1 update for INC-0042 is due at 03:00. A draft is ready." with a link straight to the draft
- **And** the draft that the link opens carries its AI draft label inside IWR
- **And** Priya (IC) does not receive N-09, because there is a Comms Lead

### TC-NTF-037: N-09 goes to the IC when there is no Comms Lead
| | |
|---|---|
| **Traces to** | N-09 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0076 (SEV1) has no Comms Lead, Priya is IC, and the next update is due at 04:30
- **When** it is 04:25
- **Then** Priya receives N-09 in IWR, by email, in Google Chat and in Teams

### TC-NTF-038: N-10 update overdue repeats until an update is sent
| | |
|---|---|
| **Traces to** | N-10, NTF-R-02, UPD-R-07 |
| **Priority** | Must |
| **Type** | Notification / Boundary |

- **Given** S1, the next update was due at 03:00 and nothing is sent until 03:20
- **When** time passes from 03:00 to 03:20
- **Then** at 03:00 Meera (in IWR, by email, in Teams) and Priya (in IWR, by email, in Google Chat, in Teams) each receive N-10 showing the minutes overdue and a link to the draft
- **And** they receive it again at 03:15, and not again after the update is sent at 03:20

### TC-NTF-039: N-11 update approved and sent
| | |
|---|---|
| **Traces to** | N-11, UPD-R-04, PRV-08, KPI-07 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1, Meera has chosen the "Customer Success" audience and the status page, not "Leadership"
- **When** Meera approves and sends the update at 03:20
- **Then** Rahul receives one email, one post appears in the Teams channel "CS updates", and the update appears on the status page
- **And** each shows the stakeholder-facing title, the four parts (impact, current status, what we are doing, next update time) and the time sent, and none shows any person's name, notes or an AI label
- **And** every participant other than Meera receives one in-app N-11, and the "Leadership" list and space receive nothing

### TC-NTF-040: N-11 correction carries the Correction marker
| | |
|---|---|
| **Traces to** | N-11, UPD-R-10 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** the update sent at 03:20 gave the wrong region
- **When** Meera sends a correction
- **Then** Rahul's email and the "CS updates" post show the "Correction" marker, referring to the update sent at 03:20
- **And** the correction reaches at least the original audience

### TC-NTF-041: N-12 update delivery failed after retries
| | |
|---|---|
| **Traces to** | N-12, UPD-R-11 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** the "CS updates" Teams channel rejects the 03:20 update and 30 minutes of retries fail
- **When** the retry period ends at 03:50
- **Then** Meera and Priya each receive N-12 once in IWR and once by email, naming "Customer Success" and Teams, with a link to resend
- **And** neither receives N-12 in Google Chat or Teams

### TC-NTF-042: N-13 task assigned, only after a person accepts the suggestion
| | |
|---|---|
| **Traces to** | N-13, TSK-R-05, AI-P-01 |
| **Priority** | Must |
| **Type** | Notification / AI |

- **Given** an AI suggestion "Roll back the 01:50 deploy" with suggested owner Arjun appears from Arjun's 02:30 note
- **When** the suggestion has been shown for 5 minutes, and then Dev accepts it
- **Then** Arjun received nothing while it was only a suggestion
- **And** after Dev accepts, Arjun receives N-13 once in IWR, once by email and once in Teams, showing the task, no due time, INC-0042, "assigned by Dev" and a link to the source note

### TC-NTF-043: N-14 task overdue, in-app only
| | |
|---|---|
| **Traces to** | N-14, TSK-R-08 |
| **Priority** | Should |
| **Type** | Notification |

- **Given** Karan owns the task "Check Ledger connection pool" due 03:00
- **When** 03:00 passes and it is still open
- **Then** Karan receives N-14 in IWR showing the task, how overdue it is and a link
- **And** he receives no email or chat message for it

### TC-NTF-044: N-15 resolved (in-app) and reopened (in-app and email)
| | |
|---|---|
| **Traces to** | N-15 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1
- **When** Neha resolves INC-0042 at 03:40, and reopens it at 06:00 with the reason "Errors returned in one region"
- **Then** after the resolve each participant receives one in-app N-15 showing Resolved and who resolved it, and no email
- **And** after the reopen each participant receives N-15 once in IWR and once by email, showing Investigating, Neha and the reason

### TC-NTF-045: N-16 cancelled
| | |
|---|---|
| **Traces to** | N-16 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0077 (SEV3) has participants Karan (IC) and Dev, and no update was sent
- **When** Neha cancels it with the reason "Monitoring check misconfigured"
- **Then** Karan and Dev each receive one in-app N-16 showing it was cancelled and the reason
- **And** neither receives an email

### TC-NTF-046: N-16 merged, with email to the surviving IC
| | |
|---|---|
| **Traces to** | N-16, INC-R-10 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0043 has participants Karan (IC) and Dev; INC-0042's IC is Priya
- **When** Neha merges INC-0043 into INC-0042
- **Then** Karan and Dev each receive one in-app N-16 saying INC-0043 was merged into INC-0042, with a link
- **And** Priya receives N-16 once in IWR and once by email
- **And** Karan and Dev receive no email for it

### TC-NTF-047: N-17 invited to a restricted incident
| | |
|---|---|
| **Traces to** | N-17, NTF-R-03 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S2
- **When** Neha invites Dev to INC-0060
- **Then** Dev receives N-17 once in IWR and once by email
- **And** the email contains only "[SEV2] INC-0060", the restricted-incident line and a link, and not the title

### TC-NTF-048: N-18 a role became unfilled because the person was deactivated
| | |
|---|---|
| **Traces to** | N-18, USR-R-05, USR-E-01 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** S1, Meera is Comms Lead of INC-0042
- **When** Neha deactivates Meera
- **Then** Priya receives N-18 once in IWR and once by email, saying the Comms Lead role is now unfilled and that she now covers it
- **And** Priya receives no chat message for it

### TC-NTF-049: N-19 made postmortem owner
| | |
|---|---|
| **Traces to** | N-19 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0042 is Resolved, its postmortem is due 15 Dec 2026
- **When** Priya makes Karan the postmortem owner
- **Then** Karan receives N-19 once in IWR and once by email, showing INC-0042, due 15 Dec 2026 and a link, and no Google Chat message

### TC-NTF-050: N-20 postmortem review requested
| | |
|---|---|
| **Traces to** | N-20 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** the postmortem of INC-0042 (owner Priya) is in Draft
- **When** Priya sends it to review naming Karan and Arjun, requested by 14 Dec 2026
- **Then** Karan receives N-20 in IWR, by email and in Google Chat; Arjun in IWR, by email and in Teams
- **And** each shows INC-0042, owner Priya, a link and 14 Dec 2026

### TC-NTF-051: N-21 due reminder to owner and IC; Admins added only when overdue
| | |
|---|---|
| **Traces to** | N-21, PM-R-10 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0042's postmortem (owner Karan, IC Priya) is due Tue 15 Dec 2026 and not published
- **When** Mon 14 Dec and then Wed 16 Dec 2026 arrive
- **Then** on 14 Dec Karan and Priya each receive N-21 in IWR and by email, showing INC-0042 and due 15 Dec 2026; Neha and Vikram receive nothing
- **And** on 16 Dec Karan, Priya, Neha and Vikram each receive N-21 in IWR and by email showing 1 day overdue

### TC-NTF-052: N-22 postmortem published
| | |
|---|---|
| **Traces to** | N-22, NTF-R-01 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0042's postmortem is In review; Karan is both a Responder and owner of Payments
- **When** Neha publishes it
- **Then** each participant, including Karan, receives exactly one N-22 in IWR and one by email, with the title, a one-line summary and a link
- **And** nobody receives it in chat

### TC-NTF-053: N-23 follow-up action assigned
| | |
|---|---|
| **Traces to** | N-23 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0042's postmortem is in Draft
- **When** Priya adds "Add connection-pool alerting" owned by Arjun, due 21 Dec 2026
- **Then** Arjun receives N-23 once in IWR and once by email, with the action, 21 Dec 2026 and the postmortem link, and no Teams message

### TC-NTF-054: N-24 follow-up action overdue, then weekly
| | |
|---|---|
| **Traces to** | N-24, PM-R-11 |
| **Priority** | Must |
| **Type** | Notification / Boundary |

- **Given** "Add connection-pool alerting" (owner Arjun, postmortem owner Priya) is due 21 Dec 2026 and stays Open
- **When** 21 Dec to 29 Dec 2026 pass
- **Then** nobody receives N-24 on 21 Dec
- **And** Arjun and Priya each receive N-24 in IWR and by email on 22 Dec (1 day overdue) and on 29 Dec (8 days overdue), and on no day in between

### TC-NTF-055: N-25 service has no active owner, told once
| | |
|---|---|
| **Traces to** | N-25, SVC-R-04 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Dev is the only owner of Search
- **When** Neha deactivates Dev, and the next day Vikram edits Search's description without adding an owner
- **Then** Neha and Vikram each receive N-25 once in IWR and once by email after the deactivation, naming Search with a link
- **And** nobody receives N-25 again after Vikram's edit

### TC-NTF-056: N-26 alert could not be matched to a service
| | |
|---|---|
| **Traces to** | N-26, ALR-R-06 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** the alert from TC-NTF-025 matched no service
- **When** the "Service unknown" incident is created
- **Then** Neha and Vikram each receive N-26 once in IWR and once by email, showing the source, a summary of the alert and a link to the incident
- **And** they receive no chat message for N-26

### TC-NTF-057: N-27 account emails go by email only
| | |
|---|---|
| **Traces to** | N-27, AUTH-R-03, AUTH-R-04, AUTH-R-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Neha creates an account for a new engineer, and separately Karan requests a sign-in link and a password reset
- **When** the three emails arrive
- **Then** each contains the link, what it does, when it expires (invitation: 7 days; sign-in link: 15 minutes; password reset: 30 minutes) and "If you didn't request this, ignore this email"
- **And** none of them appears as an in-app or chat notification

### TC-NTF-058: N-28 password sign-in locked
| | |
|---|---|
| **Traces to** | N-28, AUTH-R-01, AUTH-R-02 |
| **Priority** | Should |
| **Type** | Notification |

- **Given** Karan's password has been entered wrongly 4 times in a row
- **When** a 5th wrong attempt is made at 10:00
- **Then** Karan receives one email stating that password sign-in is locked until 10:15 and how to sign in now with a link
- **And** he receives no in-app or chat notification for it

### TC-NTF-059: N-29 audit trail integrity problem
| | |
|---|---|
| **Traces to** | N-29, AUD-05 |
| **Priority** | Should |
| **Type** | Notification |

- **Given** an integrity check finds that the audit trail may have been altered around 05 Dec 2026, 11:20
- **When** the check finishes
- **Then** Neha and Vikram each receive N-29 once in IWR and once by email, saying where the problem was detected, with a link to the audit trail
- **And** no Member receives it

### TC-NTF-060: N-30 task or follow-up owner deactivated
| | |
|---|---|
| **Traces to** | N-30, USR-R-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Dev owns an open task in INC-0042 (IC Priya) and a follow-up action of INC-0051 whose postmortem owner is Karan
- **When** Neha deactivates Dev
- **Then** Priya receives one in-app N-30 for the task, and Karan one in-app N-30 for the follow-up action, each naming the item, Dev as previous owner and a link to reassign
- **And** neither receives an email or chat message for it

### Quality expectations

### TC-NTF-061: In-app notifications reach 50 viewers within about 3 seconds
| | |
|---|---|
| **Traces to** | QE-02, NTF-R-06, NTF-01 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** INC-0042 has 50 participants, all with IWR open
- **When** Neha changes its status to Monitoring
- **Then** each of the 50 sees one N-08 within about 3 seconds

### TC-NTF-062: Email or chat failure does not stop anything else
| | |
|---|---|
| **Traces to** | QE-13, NTF-R-07 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** email delivery is failing for everyone
- **When** INC-0042 is created from an alert, Priya acknowledges it, and she pages Arjun
- **Then** in-app notifications and Google Chat and Teams messages still arrive as in TC-NTF-024 and TC-NTF-030
- **And** the war room and the status page keep working

### TC-NTF-063: The notification centre works with the keyboard alone
| | |
|---|---|
| **Traces to** | QE-14, QE-15, NTF-02 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan uses only the keyboard and has 3 unread notifications
- **When** he opens the notification centre, moves through the list, opens one and returns
- **Then** every step works without a mouse, focus is always visible, and the unread count is announced as text
- **And** the notification centre meets WCAG 2.1 level AA when checked

### TC-NTF-064: Severity is always shown as text
| | |
|---|---|
| **Traces to** | QE-16, NTF-R-08 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan has notifications about SEV1, SEV2 and SEV3 incidents
- **When** he views them in IWR, by email and in Google Chat in greyscale
- **Then** each severity can be read from its text label, for example "[SEV1]"

### TC-NTF-065: Links open the right item on a phone browser
| | |
|---|---|
| **Traces to** | QE-18, NTF-08 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Arjun receives N-13 in Teams on his phone
- **When** he selects the link
- **Then** the task opens in INC-0042 in his phone browser, and he can mark it In progress there

### TC-NTF-066: Notifications put the action first in plain words
| | |
|---|---|
| **Traces to** | QE-19, N-01, N-04, N-06 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Karan receives N-01, Arjun N-04 and Priya N-06
- **When** each opens the message
- **Then** **Acknowledge** and **Dismiss**, **Join** and **Decline**, and **Accept** and **Decline** respectively are visible without scrolling
- **And** the wording contains no internal jargon or codes other than the severity and reference

### TC-NTF-067: Times in notifications use the IST format
| | |
|---|---|
| **Traces to** | QE-21, N-01, N-07 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** TC-NTF-024 and TC-NTF-033 have been run
- **When** Karan reads N-01 and Priya reads N-07
- **Then** the times read "08 Dec 2026, 02:05" and "08 Dec 2026, 03:12", 24-hour, labelled IST

### TC-NTF-068: One message per person still holds at ten times the expected scale
| | |
|---|---|
| **Traces to** | QE-22, NTF-R-01, NTF-R-06 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** INC-0042 has 500 people viewing, of whom 120 are participants, and 49 other incidents are open
- **When** Neha changes INC-0042's severity
- **Then** each of the 120 participants sees exactly one N-08 within about 3 seconds
- **And** none of the 380 other viewers receives N-08

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| NTF-01 | Capability | TC-NTF-001, TC-NTF-002, TC-NTF-061 |
| NTF-02 | Capability | TC-NTF-003, TC-NTF-004, TC-NTF-023, TC-NTF-063 |
| NTF-03 | Capability | TC-NTF-005, TC-NTF-006 |
| NTF-04 | Capability | TC-NTF-007, TC-NTF-008 |
| NTF-05 | Capability | TC-NTF-009, TC-NTF-010 |
| NTF-06 | Capability | TC-NTF-011, TC-NTF-012 |
| NTF-07 | Capability | TC-NTF-013 |
| NTF-08 | Capability | TC-NTF-005, TC-NTF-014, TC-NTF-015, TC-NTF-065 |
| NTF-R-01 | Business rule | TC-NTF-011, TC-NTF-052, TC-NTF-068 |
| NTF-R-02 | Business rule | TC-NTF-013, TC-NTF-016, TC-NTF-024, TC-NTF-027, TC-NTF-030, TC-NTF-032, TC-NTF-038 |
| NTF-R-03 | Business rule | TC-NTF-015, TC-NTF-017, TC-NTF-026, TC-NTF-029, TC-NTF-047 |
| NTF-R-04 | Business rule | TC-NTF-008, TC-NTF-010, TC-NTF-018, TC-NTF-032 |
| NTF-R-05 | Business rule | TC-NTF-019 |
| NTF-R-06 | Business rule | TC-NTF-001, TC-NTF-020, TC-NTF-061, TC-NTF-068 |
| NTF-R-07 | Business rule | TC-NTF-021, TC-NTF-062 |
| NTF-R-08 | Business rule | TC-NTF-005, TC-NTF-022, TC-NTF-064 |
| NTF-US-01 | User story | TC-NTF-012 |
| NTF-US-02 | User story | TC-NTF-003 |
| NTF-E-01 | Edge case | TC-NTF-018 |
| NTF-E-02 | Edge case | TC-NTF-017 |
| NTF-E-03 | Edge case | TC-NTF-021 |
| NTF-M-01 | Message | TC-NTF-023 |
| NTF-M-02 | Message | TC-NTF-017, TC-NTF-026 |
| N-01 | Notification | TC-NTF-007, TC-NTF-009, TC-NTF-010, TC-NTF-024, TC-NTF-025, TC-NTF-026 |
| N-02 | Notification | TC-NTF-011, TC-NTF-019, TC-NTF-027 |
| N-03 | Notification | TC-NTF-028, TC-NTF-029 |
| N-04 | Notification | TC-NTF-005, TC-NTF-008, TC-NTF-016, TC-NTF-017, TC-NTF-030 |
| N-05 | Notification | TC-NTF-001, TC-NTF-031 |
| N-06 | Notification | TC-NTF-032 |
| N-07 | Notification | TC-NTF-033, TC-NTF-034 |
| N-08 | Notification | TC-NTF-002, TC-NTF-020, TC-NTF-035, TC-NTF-061, TC-NTF-068 |
| N-09 | Notification | TC-NTF-012, TC-NTF-036, TC-NTF-037 |
| N-10 | Notification | TC-NTF-012, TC-NTF-038 |
| N-11 | Notification | TC-NTF-039, TC-NTF-040 |
| N-12 | Notification | TC-NTF-041 |
| N-13 | Notification | TC-NTF-013, TC-NTF-014, TC-NTF-018, TC-NTF-022, TC-NTF-042 |
| N-14 | Notification | TC-NTF-006, TC-NTF-043 |
| N-15 | Notification | TC-NTF-006, TC-NTF-044 |
| N-16 | Notification | TC-NTF-045, TC-NTF-046 |
| N-17 | Notification | TC-NTF-015, TC-NTF-047 |
| N-18 | Notification | TC-NTF-048 |
| N-19 | Notification | TC-NTF-049 |
| N-20 | Notification | TC-NTF-050 |
| N-21 | Notification | TC-NTF-051 |
| N-22 | Notification | TC-NTF-052 |
| N-23 | Notification | TC-NTF-053 |
| N-24 | Notification | TC-NTF-054 |
| N-25 | Notification | TC-NTF-055 |
| N-26 | Notification | TC-NTF-056 |
| N-27 | Notification | TC-NTF-057 |
| N-28 | Notification | TC-NTF-058 |
| N-29 | Notification | TC-NTF-059 |
| N-30 | Notification | TC-NTF-060 |
| QE-02 | Quality | TC-NTF-061 |
| QE-13 | Quality | TC-NTF-062 |
| QE-14 | Quality | TC-NTF-063 |
| QE-15 | Quality | TC-NTF-063 |
| QE-16 | Quality | TC-NTF-064 |
| QE-18 | Quality | TC-NTF-065 |
| QE-19 | Quality | TC-NTF-066 |
| QE-21 | Quality | TC-NTF-067 |
| QE-22 | Quality | TC-NTF-068 |
| AI-P-01 | AI principle (constraint) | TC-NTF-042 |
| AI-P-02 | AI principle (constraint) | TC-NTF-036, TC-NTF-039 |
| AI-P-09 | AI principle (constraint) | TC-NTF-017, TC-NTF-047 |
| PRV-07 | Privacy | TC-NTF-017, TC-NTF-047 |
| PRV-08 | Privacy | TC-NTF-039 |
| PRV-01, PRV-02 | Privacy | Not tested in this version: they forbid other uses of contact details, which cannot be shown by a manual product check; reviewed against [02-users-and-roles](../02-users-and-roles/spec.md). |
| RET-04, RET-06, RET-07 | Retention | Not tested in this version: periods of 30 days or more cannot be observed in a manual acceptance run; covered by retention settings in [15-system-settings](../15-system-settings/spec.md). |
