# Service catalog (`SVC`): Test Cases

| | |
|---|---|
| **Document** | Acceptance test cases |
| **Module** | §9.3 Service catalog (`SVC`) — [module spec](spec.md) · [root spec](../../spec.md#93-service-catalog-svc) |
| **Version** | 0.1 (draft) |
| **Date** | 07 Dec 2026 |

## How to read

Each case has an ID of the form `TC-SVC-nnn`. "Traces to" lists the spec IDs the case proves. A case's priority is the highest priority of what it traces to (Must, Should, Could). A case passes only if every **Then** and **And** after the **When** holds. IDs are never reused; a withdrawn case stays in this document marked *Withdrawn*. Where a case depends on a suggested default from an open question, the open question is named in "Traces to"; if the decision changes, the case changes with it.

## Personas and starting conditions

**Personas** (from root §5)

| Persona | Account role | Used here as |
|---|---|---|
| Neha | Admin | Maintains the catalog; receives N-25 |
| Karan | Member | Owner of Payment Gateway |
| Priya | Member | IC of INC-0042 |
| Arjun | Member | Tech/Ops Lead of INC-0042 |
| Meera | Member | Comms Lead of INC-0042 |
| Dev | Member | Scribe of INC-0042 |
| Rahul | Stakeholder (no account) | Reads the status page |

Other active Members used as catalog contacts: Sana, Vikram, Lata, Omar, Farah, Ishaan and Tom. A second Admin, Ravi, exists.

**Starting catalog (S1)**

| Service | Tier | Owning team | Owners | Escalation contacts | Team chat channel | Depends on |
|---|---|---|---|---|---|---|
| Payment Gateway | critical | Payments | Karan, Sana | Vikram | Teams channel "Payments On-call" | Ledger |
| Ledger | critical | Finance Platform | Lata | Omar | Google Chat space "Ledger Team" | Customer Accounts |
| Customer Accounts | important | Identity | Farah | – | Teams channel "Identity" | – |
| Checkout | critical | Storefront | Ishaan | – | Teams channel "Storefront" | Payment Gateway |
| Search | standard | Discovery | Tom | – | – | – |

**Starting incident (S2):** INC-0042 is an open SEV2 incident in Investigating, declared 07 Dec 2026, 02:10, not restricted. Priya is IC, Arjun is Tech/Ops Lead, Meera is Comms Lead, Dev is Scribe. No affected services are marked yet. Unless a case says otherwise, every case starts from S1 and S2.

## Test cases

### Capabilities

### TC-SVC-001: Admin adds a complete service
| | |
|---|---|
| **Traces to** | SVC-01, SVC-02, SVC-US-01 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Neha is signed in as an Admin
- **When** she creates a service named "Refunds" with description "Handles customer refunds", tier important, owning team Payments, owners Karan and Sana, escalation contact Vikram, Teams channel "Payments On-call", and dependencies Payment Gateway and Ledger, and saves
- **Then** "Refunds" appears in the catalog with every one of those details shown
- **And** on INC-0042, Priya can choose "Refunds" when adding affected services

### TC-SVC-002: A service cannot be created without an owner
| | |
|---|---|
| **Traces to** | SVC-01, SVC-R-01, SVC-US-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is creating a service named "Refunds" with a tier and owning team
- **And** she has left the owners empty
- **When** she saves
- **Then** she is told that at least one owner is required
- **And** no service named "Refunds" appears in the catalog

### TC-SVC-003: Service names are unique
| | |
|---|---|
| **Traces to** | SVC-R-01, SVC-OQ-01 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** "Ledger" already exists in the catalog
- **When** Neha tries to create another service named "Ledger", and then one named "ledger"
- **Then** both saves are refused and she is told the name is already in use
- **And** the catalog still contains exactly one service called Ledger

### TC-SVC-004: Tier can only be critical, important or standard
| | |
|---|---|
| **Traces to** | SVC-02, SVC-R-02 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** Neha is creating or editing a service
- **When** she chooses a tier
- **Then** the only tiers offered are critical, important and standard
- **And** a service cannot be saved without one of them

### TC-SVC-005: Admin edits a service
| | |
|---|---|
| **Traces to** | SVC-01, SVC-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** "Ledger" has Omar as its only escalation contact
- **When** Neha adds Farah as a second escalation contact, changes its tier to important and saves
- **Then** the catalog shows Ledger with escalation contacts Omar and Farah and tier important
- **And** the next time Ledger is marked affected on an incident, Farah is suggested as its escalation contact

### TC-SVC-006: Retire a service that no open incident lists
| | |
|---|---|
| **Traces to** | SVC-01, SVC-R-06 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** "Search" was listed as affected on INC-0030, which is Closed, and no open incident lists it
- **When** Neha retires "Search"
- **Then** "Search" is shown as retired in the catalog
- **And** it is no longer offered when anyone adds affected services to an incident
- **And** INC-0030 still shows "Search" as an affected service

### TC-SVC-007: Retiring is blocked while an open incident lists the service
| | |
|---|---|
| **Traces to** | SVC-01, SVC-R-06, SVC-M-03 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** INC-0042 (Investigating) lists Payment Gateway as affected
- **When** Neha tries to retire Payment Gateway
- **Then** she sees "Payment Gateway is affected by open incident INC-0042. You can retire it once no open incident lists it."
- **And** Payment Gateway stays in use and can still be marked affected

### TC-SVC-008: Retiring is allowed once the only listing incident is no longer open
| | |
|---|---|
| **Traces to** | SVC-R-06 |
| **Priority** | Must |
| **Type** | Boundary |

- **Given** INC-0042 lists Payment Gateway, and Neha's attempt to retire it was refused while INC-0042 was Monitoring
- **When** Priya resolves INC-0042, so that no open incident lists Payment Gateway, and Neha tries again
- **Then** Payment Gateway is retired
- **And** INC-0042 (Resolved) still shows Payment Gateway as an affected service

### TC-SVC-009: A retired service cannot be newly marked as affected
| | |
|---|---|
| **Traces to** | SVC-R-06 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** "Search" has been retired
- **When** Priya adds affected services to INC-0042
- **Then** "Search" cannot be chosen
- **And** INC-0042's affected services are unchanged

### TC-SVC-010: Members browse and search the catalog
| | |
|---|---|
| **Traces to** | SVC-03 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Karan is signed in as a Member
- **When** he opens the catalog and searches for "ledg"
- **Then** Ledger is listed, with its tier, owning team, owners, escalation contacts, team chat channel and dependencies
- **And** when he clears the search, all five services in S1 are listed

### TC-SVC-011: Suggestions list owners, then escalation contacts
| | |
|---|---|
| **Traces to** | SVC-04, SVC-R-03, SVC-US-02 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** INC-0042 has no affected services
- **When** Priya marks Payment Gateway as affected
- **Then** suggested responders appear, listing Karan and Sana (owners) first, then Vikram (escalation contact)
- **And** each shows its reason, for example "Suggested because: Owner of Payment Gateway" for Karan and "Suggested because: Escalation contact of Payment Gateway" for Vikram

### TC-SVC-012: Suggestions include direct dependencies after the affected service's own people
| | |
|---|---|
| **Traces to** | SVC-05, SVC-R-03, SVC-US-02 |
| **Priority** | Should |
| **Type** | Positive |

- **Given** Payment Gateway depends on Ledger
- **When** Priya marks Payment Gateway as affected on INC-0042
- **Then** after Karan, Sana and Vikram, the list shows Lata ("Suggested because: Owner of Ledger") and then Omar ("Suggested because: Escalation contact of Ledger")

### TC-SVC-013: Only direct dependencies are used
| | |
|---|---|
| **Traces to** | SVC-05, SVC-R-07 |
| **Priority** | Should |
| **Type** | Negative |

- **Given** Payment Gateway depends on Ledger, and Ledger depends on Customer Accounts
- **When** Priya marks Payment Gateway as affected on INC-0042
- **Then** Farah (owner of Customer Accounts) is not suggested
- **And** Lata and Omar (Ledger) are suggested

### TC-SVC-014: Participants are left out of suggestions
| | |
|---|---|
| **Traces to** | SVC-R-03, SVC-US-02, IR-R-09 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Karan has joined INC-0042 as a Responder
- **When** Priya marks Payment Gateway as affected
- **Then** Karan is not listed in the suggestions
- **And** Sana and Vikram are listed

### TC-SVC-015: Deactivated users are left out of suggestions
| | |
|---|---|
| **Traces to** | SVC-R-03, IR-R-10 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Sana's account has been deactivated
- **When** Priya marks Payment Gateway as affected
- **Then** Sana is not listed in the suggestions
- **And** Karan and Vikram are listed

### TC-SVC-016: Suggestions never page anyone by themselves
| | |
|---|---|
| **Traces to** | SVC-R-05, SVC-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Priya has marked Payment Gateway as affected and suggestions are shown
- **When** 10 minutes pass and nobody selects anyone to page
- **Then** none of the suggested people has received a page (N-04) on any channel
- **And** INC-0042's timeline shows no page events

### TC-SVC-017: The IC pages from the suggestions
| | |
|---|---|
| **Traces to** | SVC-R-05, SVC-04, N-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** suggestions for Payment Gateway are shown on INC-0042
- **When** Priya selects Karan and pages him
- **Then** Karan receives N-04 in IWR, by email and in chat, saying who paged him and why: "Owner of Payment Gateway", with **Join** and **Decline**
- **And** Karan is shown as *Paged* on the incident and is not yet a participant

### TC-SVC-018: No affected services means no suggestions
| | |
|---|---|
| **Traces to** | SVC-04, INC-E-06 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** INC-0042 has no affected services
- **When** Priya opens the war room
- **Then** she is asked to add affected services and no responders are suggested
- **And** as soon as she adds Ledger, suggestions for Ledger appear

### TC-SVC-019: A service whose only owner is deactivated is flagged
| | |
|---|---|
| **Traces to** | SVC-06, SVC-R-04, SVC-US-03, USR-E-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Tom is the only owner of Search
- **When** Neha deactivates Tom and the deactivation completes
- **Then** Search shows "Search has no active owner. Add one so IWR can suggest the right people." in the catalog
- **And** each Admin (Neha and Ravi) receives N-25 for Search

### TC-SVC-020: A service with another active owner is not flagged
| | |
|---|---|
| **Traces to** | SVC-06, SVC-R-04 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Payment Gateway has owners Karan and Sana
- **When** Sana is deactivated
- **Then** Payment Gateway is not flagged as having no active owner
- **And** no N-25 is sent for Payment Gateway

### TC-SVC-021: The flag stays until an active owner is added
| | |
|---|---|
| **Traces to** | SVC-R-04 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Search is flagged as having no active owner
- **When** Neha edits Search without adding an owner (for example, she changes its description)
- **Then** the flag remains
- **And** when she then adds Farah as an owner and saves, the flag disappears

### TC-SVC-022: Open and recent incidents for a service, at the 90-day boundary
| | |
|---|---|
| **Traces to** | SVC-07, QE-21 |
| **Priority** | Should |
| **Type** | Boundary |

- **Given** on 07 Dec 2026 Ledger is listed by INC-0042 (open), by INC-0020 which started on 09 Sep 2026 (89 days ago, Closed), and by INC-0011 which started on 07 Sep 2026 (91 days ago, Closed)
- **When** Karan opens Ledger in the catalog
- **Then** INC-0042 is shown among its open incidents
- **And** INC-0020 is shown among its incidents from the last 90 days, with dates written like `09 Sep 2026, 14:05`
- **And** INC-0011 is not shown

### TC-SVC-023: Owner edits the description and contacts of their own service
| | |
|---|---|
| **Traces to** | SVC-08, SVC-OQ-06 |
| **Priority** | Could |
| **Type** | Positive |

- **Given** Karan owns Payment Gateway and is a Member
- **When** he changes its description and adds Omar as an escalation contact, and saves
- **Then** the catalog shows the new description and Omar as an escalation contact of Payment Gateway

### TC-SVC-024: Owner cannot edit a service they do not own
| | |
|---|---|
| **Traces to** | SVC-08 |
| **Priority** | Could |
| **Type** | Permission |

- **Given** Karan owns Payment Gateway but not Ledger
- **When** he opens Ledger in the catalog
- **Then** he can read it but is offered no way to edit it
- **And** Ledger's details are unchanged

### TC-SVC-025: Dependent services shown as possible wider impact
| | |
|---|---|
| **Traces to** | SVC-09 |
| **Priority** | Could |
| **Type** | Positive |

- **Given** Checkout depends on Payment Gateway
- **When** Priya marks Payment Gateway as affected on INC-0042
- **Then** Checkout is shown as a service that depends on Payment Gateway, as possible wider impact
- **And** Checkout is not added as an affected service unless someone adds it

### TC-SVC-026: A service cannot depend on itself
| | |
|---|---|
| **Traces to** | SVC-R-07 |
| **Priority** | Must |
| **Type** | Negative |

- **Given** Neha is editing Ledger
- **When** she tries to add Ledger as one of its own dependencies
- **Then** the change is refused and Ledger's dependencies are unchanged

### TC-SVC-027: Circular dependencies are allowed and use only direct links
| | |
|---|---|
| **Traces to** | SVC-R-07, SVC-05 |
| **Priority** | Must |
| **Type** | Positive |

- **Given** Payment Gateway depends on Ledger
- **When** Neha adds Payment Gateway as a dependency of Ledger and saves
- **Then** the change is saved
- **And** when Priya marks Ledger as affected on INC-0042, the suggestions list Lata and Omar, then Karan, Sana and Vikram as people of its direct dependency Payment Gateway, each person once

### TC-SVC-028: Two Admins edit the same service at once
| | |
|---|---|
| **Traces to** | SVC-OQ-11, QE-12 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Neha and Ravi both open Ledger for editing
- **When** Neha saves a new description, and then Ravi saves a different tier
- **Then** Neha's change is kept
- **And** Ravi is told Ledger has changed and is shown the latest details before he tries again

### Permissions

### TC-SVC-029: Members cannot create, edit or retire services
| | |
|---|---|
| **Traces to** | SVC-01, AR-02 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Dev is a Member who owns no service
- **When** he opens the catalog
- **Then** he can browse and search it but is offered no way to create, edit or retire any service
- **And** the catalog is unchanged

### TC-SVC-030: Contact details shown to a Member are limited
| | |
|---|---|
| **Traces to** | SVC-03, PRV-02, §11.4 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Karan has a Teams identity and a work email address
- **When** Dev (Member) views Payment Gateway in the catalog
- **Then** he sees Karan's name and chat identity for direct contact, but not Karan's email address
- **And** when Neha (Admin) views the same service, she sees all of Karan's contact details

### TC-SVC-031: A person invited to a restricted incident can browse the catalog
| | |
|---|---|
| **Traces to** | SVC-03, §11.4 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Omar has been invited to the restricted incident INC-0060
- **When** he opens the catalog
- **Then** he can browse and search every service, as any Member can

### TC-SVC-032: Restricted incidents in a service's incident list
| | |
|---|---|
| **Traces to** | SVC-R-08, SVC-07, AI-P-09 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** the restricted incident INC-0060 lists Customer Accounts as affected, and Farah has been invited to it but Dev has not
- **When** Dev, Farah and Neha each open Customer Accounts in the catalog
- **Then** Dev does not see INC-0060 or any of its details in the service's incident list
- **And** Farah and Neha both see INC-0060 listed

### TC-SVC-033: Who can act on suggestions
| | |
|---|---|
| **Traces to** | SVC-R-05, INC-09, §5.3 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** Payment Gateway is affected on INC-0042 and suggestions are shown
- **When** Arjun (Tech/Ops Lead) pages Vikram from the suggestions, and Neha (Admin, not a participant) pages Sana from the suggestions
- **Then** both pages are sent (N-04) and shown on the timeline
- **And** when Dev (Scribe), Meera (Comms Lead) or a Viewer looks at the same incident, none of them is offered a way to page anyone from the suggestions

### TC-SVC-034: Stakeholders never see catalog contacts
| | |
|---|---|
| **Traces to** | §11.4, STP-R-01 |
| **Priority** | Must |
| **Type** | Permission |

- **Given** an update for INC-0042 naming Payment Gateway as affected has been sent to the status page
- **When** Rahul reads the status page
- **Then** he sees the affected service name but no owners, escalation contacts or team chat channels
- **And** he has no way to open the service catalog

### User stories

User stories SVC-US-01 to SVC-US-03 are proven by TC-SVC-001, TC-SVC-002 (SVC-US-01), TC-SVC-011, TC-SVC-012, TC-SVC-014 (SVC-US-02) and TC-SVC-019, TC-SVC-047 (SVC-US-03).

### Edge cases

### TC-SVC-035: Affected service with no active owner still suggests escalation contacts
| | |
|---|---|
| **Traces to** | SVC-E-01 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Ledger's only owner Lata has been deactivated, and Omar is its escalation contact
- **When** Priya marks Ledger as affected on INC-0042
- **Then** Omar is suggested with "Suggested because: Escalation contact of Ledger"
- **And** the suggestions show "No active owner" for Ledger

### TC-SVC-036: A suggested person already in another open incident
| | |
|---|---|
| **Traces to** | SVC-E-02 |
| **Priority** | Should |
| **Type** | Edge |

- **Given** Vikram is a Responder on open incident INC-0043
- **When** Priya marks Payment Gateway as affected on INC-0042
- **Then** Vikram is still suggested
- **And** his suggestion shows a note such as "Also in INC-0043 as Responder"

### TC-SVC-037: A service with no team chat channel
| | |
|---|---|
| **Traces to** | SVC-E-03 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Search has no team chat channel
- **When** an alert matched to Search creates a Triggered incident
- **Then** Tom (owner) is notified as usual, and nothing is posted to any team channel for Search
- **And** when Neha views Search in the catalog, its team chat channel is marked as missing

### TC-SVC-038: A retired dependency is not used for suggestions
| | |
|---|---|
| **Traces to** | SVC-E-04 |
| **Priority** | Should |
| **Type** | Edge |

- **Given** Payment Gateway depends on Ledger, and Ledger has been retired
- **When** Priya marks Payment Gateway as affected on INC-0042
- **Then** Lata and Omar are not suggested because of Ledger
- **And** when Neha views Payment Gateway's dependency list, Ledger is marked as retired

### TC-SVC-039: The same person owns several affected services
| | |
|---|---|
| **Traces to** | SVC-E-05, SVC-R-03 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Karan owns both Payment Gateway and Checkout
- **When** Priya marks Payment Gateway and Checkout as affected on INC-0042
- **Then** Karan is listed once
- **And** his entry shows both reasons: "Suggested because: Owner of Payment Gateway" and "Suggested because: Owner of Checkout"

### TC-SVC-040: A person who is both owner and escalation contact
| | |
|---|---|
| **Traces to** | SVC-R-03, SVC-OQ-13 |
| **Priority** | Must |
| **Type** | Edge |

- **Given** Vikram is an escalation contact of Payment Gateway and an owner of Ledger
- **When** Priya marks Payment Gateway and Ledger as affected
- **Then** Vikram appears once, in the owners group (the earliest group he qualifies for), with both reasons shown

### Messages

### TC-SVC-041: Wording of the "no active owner" message
| | |
|---|---|
| **Traces to** | SVC-M-01 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Search has no active owner
- **When** anyone views Search in the catalog
- **Then** the message reads exactly: "Search has no active owner. Add one so IWR can suggest the right people."

### TC-SVC-042: Wording of the suggestion reason
| | |
|---|---|
| **Traces to** | SVC-M-02 |
| **Priority** | Must |
| **Type** | Message |

- **Given** Payment Gateway is affected on INC-0042
- **When** the suggestions appear
- **Then** Karan's reason reads exactly "Suggested because: Owner of Payment Gateway"
- **And** Vikram's reason reads exactly "Suggested because: Escalation contact of Payment Gateway"

### TC-SVC-043: Wording of the "retire blocked" message
| | |
|---|---|
| **Traces to** | SVC-M-03 |
| **Priority** | Must |
| **Type** | Message |

- **Given** INC-0042 is open and lists Ledger
- **When** Neha tries to retire Ledger
- **Then** the message reads exactly: "Ledger is affected by open incident INC-0042. You can retire it once no open incident lists it."

### Notifications

### TC-SVC-044: N-25 recipients and channels
| | |
|---|---|
| **Traces to** | N-25, SVC-R-04, NTF-R-01 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Neha and Ravi are Admins, both with email and Teams identities
- **When** Search becomes ownerless
- **Then** Neha and Ravi each receive exactly one in-app notification and exactly one email naming Search, with a link to it in the catalog
- **And** neither receives a Google Chat or Teams message about it
- **And** Karan (Member) receives nothing

### TC-SVC-045: N-25 is sent once, not repeated
| | |
|---|---|
| **Traces to** | N-25, SVC-R-04, SVC-OQ-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Admins received N-25 for Search when it became ownerless
- **When** Neha later edits Search's description without adding an owner, and a day passes
- **Then** no further N-25 is sent for Search
- **And** if an owner is added and later deactivated, so that Search becomes ownerless again, Admins receive N-25 once more

### TC-SVC-046: Catalog changes are used by the next alert notification
| | |
|---|---|
| **Traces to** | N-01, N-02, SVC-02 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Neha replaces Sana with Lata as an owner of Payment Gateway, and replaces Vikram with Omar as its escalation contact
- **When** a SEV2 alert matched to Payment Gateway arrives and nobody acknowledges it for 5 minutes
- **Then** Karan and Lata receive N-01, and the "Payments On-call" Teams channel gets a post; Sana does not receive N-01
- **And** after the timeout Omar and all Admins receive N-02; Vikram does not

### TC-SVC-047: Deactivating the only owner of a service flags it and tells Admins once
| | |
|---|---|
| **Traces to** | SVC-US-03, N-25, USR-R-05 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Tom is the only owner of Search
- **When** Neha deactivates Tom
- **Then** Search shows SVC-M-01 in the catalog as soon as the deactivation completes
- **And** each Admin receives N-25 once, in-app and by email

### TC-SVC-048: N-03 goes to owners and team channels of affected services
| | |
|---|---|
| **Traces to** | N-03, NTF-R-03 |
| **Priority** | Should |
| **Type** | Notification |

- **Given** Karan declares a new SEV1 incident, INC-0044, with Ledger affected
- **When** it is created
- **Then** Lata receives N-03 in IWR and by email, and the "Ledger Team" Google Chat space gets a post with severity, reference, title, affected service, IC name and link
- **And** when a restricted SEV1 incident is declared with Ledger affected, nothing is posted to "Ledger Team", and Lata's email contains only the reference, severity and a link

### TC-SVC-049: Team channel posts follow the channel recorded in the catalog
| | |
|---|---|
| **Traces to** | SVC-02, N-01, NTF-R-04, USR-R-08 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** Payment Gateway's team channel is the Teams channel "Payments On-call", and Karan has a Teams identity but no Google Chat identity
- **When** a Triggered incident is created for Payment Gateway
- **Then** exactly one post appears in "Payments On-call", and nothing is posted to any Google Chat space
- **And** Karan receives one in-app notification, one email and one Teams direct message, and no Google Chat message

### TC-SVC-050: Owners of affected services receive the published postmortem
| | |
|---|---|
| **Traces to** | N-22 |
| **Priority** | Must |
| **Type** | Notification |

- **Given** INC-0042 listed Payment Gateway as affected, and Sana (owner) was never a participant
- **When** Priya publishes INC-0042's postmortem
- **Then** Sana receives N-22 in IWR and by email, with the title, a one-line summary and a link
- **And** Karan, who is both an owner and a participant, receives it once per channel, not twice

### Audit and privacy

### TC-SVC-051: Catalog changes are recorded with before and after values
| | |
|---|---|
| **Traces to** | SVC-01, AUD-01 |
| **Priority** | Must |
| **Type** | Audit |

- **Given** Neha creates "Refunds", changes Ledger's tier from critical to important, and retires Search on 07 Dec 2026
- **When** she filters the audit trail for service catalog changes on that date
- **Then** each change is listed with Neha as the person, the service, the time in IST to the second, and the before and after values (for example tier "critical" → "important")

### TC-SVC-052: Owner edits are recorded
| | |
|---|---|
| **Traces to** | SVC-08, AUD-01 |
| **Priority** | Could |
| **Type** | Audit |

- **Given** Karan edits Payment Gateway's description as its owner
- **When** Neha searches the audit trail for Payment Gateway
- **Then** the change appears with Karan as the person, the time, and the old and new descriptions

### Quality expectations

### TC-SVC-053: Suggestions appear for everyone viewing within about 3 seconds
| | |
|---|---|
| **Traces to** | QE-02, SVC-OQ-10 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** 50 people are viewing INC-0042
- **When** Arjun marks Ledger as affected
- **Then** within about 3 seconds every viewer sees Ledger in the affected services and the "services added" entry on the timeline
- **And** within about 3 seconds Priya and Arjun see the suggestions for Ledger

### TC-SVC-054: A half-entered service survives a short interruption
| | |
|---|---|
| **Traces to** | QE-12 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Neha has typed a name, description and two owners for a new service but not saved
- **When** her connection drops for 20 seconds and returns
- **Then** what she typed is still there and she can save it
- **And** after saving, the service is present when anyone opens the catalog

### TC-SVC-055: Catalog and suggestions are accessible and work by keyboard alone
| | |
|---|---|
| **Traces to** | QE-14, QE-15 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Neha uses only the keyboard and a screen reader
- **When** she creates a service, and Priya (keyboard only) pages a person from the suggestions on INC-0042
- **Then** both can be completed without a mouse
- **And** every field, tier choice, flag and suggestion reason is announced with a text label, meeting WCAG 2.1 AA

### TC-SVC-056: Paging from a suggestion never asks for what IWR already knows
| | |
|---|---|
| **Traces to** | QE-19 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** Priya has just marked Payment Gateway as affected
- **When** she looks at the war room on a desktop screen
- **Then** the suggestions are visible without scrolling
- **And** paging Karan from them does not ask her why he is being paged; the page carries "Owner of Payment Gateway" automatically

### TC-SVC-057: Suggestions and search at ten times normal scale
| | |
|---|---|
| **Traces to** | QE-22 |
| **Priority** | Must |
| **Type** | Quality |

- **Given** IWR has 3,000 users and 50 open incidents
- **When** Neha searches the user list to add an owner, and Priya marks Payment Gateway as affected on INC-0042
- **Then** the matching users are listed promptly, and the suggestions appear for Priya within about 3 seconds, as at normal scale

## Traceability matrix

| Spec ID | Kind | Test cases |
|---|---|---|
| SVC-01 | Capability | TC-SVC-001, 002, 005, 006, 007, 029, 051 |
| SVC-02 | Capability | TC-SVC-001, 004, 005, 046, 049 |
| SVC-03 | Capability | TC-SVC-010, 030, 031 |
| SVC-04 | Capability | TC-SVC-011, 016, 017, 018 |
| SVC-05 | Capability | TC-SVC-012, 013, 027 |
| SVC-06 | Capability | TC-SVC-019, 020 |
| SVC-07 | Capability | TC-SVC-022, 032 |
| SVC-08 | Capability | TC-SVC-023, 024, 052 |
| SVC-09 | Capability | TC-SVC-025 |
| SVC-R-01 | Rule | TC-SVC-002, 003 |
| SVC-R-02 | Rule | TC-SVC-004 |
| SVC-R-03 | Rule | TC-SVC-011, 012, 014, 015, 039, 040 |
| SVC-R-04 | Rule | TC-SVC-019, 020, 021, 044, 045 |
| SVC-R-05 | Rule | TC-SVC-016, 017, 033 |
| SVC-R-06 | Rule | TC-SVC-006, 007, 008, 009 |
| SVC-R-07 | Rule | TC-SVC-013, 026, 027 |
| SVC-R-08 | Rule | TC-SVC-032 |
| SVC-US-01 | User story | TC-SVC-001, 002 |
| SVC-US-02 | User story | TC-SVC-011, 012, 014 |
| SVC-US-03 | User story | TC-SVC-019, 047 |
| SVC-E-01 | Edge case | TC-SVC-035 |
| SVC-E-02 | Edge case | TC-SVC-036 |
| SVC-E-03 | Edge case | TC-SVC-037 |
| SVC-E-04 | Edge case | TC-SVC-038 |
| SVC-E-05 | Edge case | TC-SVC-039 |
| SVC-M-01 | Message | TC-SVC-019, 041, 047 |
| SVC-M-02 | Message | TC-SVC-011, 042 |
| SVC-M-03 | Message | TC-SVC-007, 043 |
| N-25 | Notification (owned) | TC-SVC-019, 044, 045, 047 |
| N-01 | Notification (recipients supplied) | TC-SVC-046, 049 |
| N-02 | Notification (recipients supplied) | TC-SVC-046 |
| N-03 | Notification (recipients supplied) | TC-SVC-048 |
| N-04 | Notification (reason supplied) | TC-SVC-017, 033 |
| N-22 | Notification (recipients supplied) | TC-SVC-050 |
| NTF-R-01 | Notification rule | TC-SVC-044, 050 |
| NTF-R-03 | Notification rule | TC-SVC-048 |
| NTF-R-04 | Notification rule | TC-SVC-049 |
| QE-02 | Quality | TC-SVC-053 |
| QE-12 | Quality | TC-SVC-028, 054 |
| QE-14 | Quality | TC-SVC-055 |
| QE-15 | Quality | TC-SVC-055 |
| QE-19 | Quality | TC-SVC-056 |
| QE-21 | Quality | TC-SVC-022 |
| QE-22 | Quality | TC-SVC-057 |
| PRV-02 | Privacy | TC-SVC-030 |
| PRV-07 | Privacy | TC-SVC-048 |
| AUD-01 | Audit | TC-SVC-051, 052 |
| SVC-OQ-01 | Open question (suggested default) | TC-SVC-003 |
| SVC-OQ-05 | Open question (suggested default) | TC-SVC-045 |
| SVC-OQ-06 | Open question (suggested default) | TC-SVC-023 |
| SVC-OQ-10 | Open question (suggested default) | TC-SVC-053 |
| SVC-OQ-11 | Open question (suggested default) | TC-SVC-028 |
| SVC-OQ-13 | Open question (suggested default) | TC-SVC-040 |
| SVC-OQ-02, 03, 04, 07, 08, 09, 12 | Open questions | Not tested in this version: no agreed behaviour yet; cases will be added once decided. |
