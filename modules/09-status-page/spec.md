# Internal status page (`STP`): Module Specification

| | |
|---|---|
| **Document** | Module specification |
| **Module** | §9.9 Internal status page (`STP`) |
| **Version** | 0.1 (draft for agreement) |
| **Date** | 07 Dec 2026 |
| **Parent** | [spec.md §9.9](../../spec.md#99-internal-status-page-stp). Where this document and the root spec differ, the root spec is right. |
| **Test cases** | [test_case.md](test_case.md) |

## 1. Purpose

To give stakeholders and anyone in the company one place to check, at any time, what is affected right now, so they don't need to ask the responders.

Today, people who want to know "what's going on?" interrupt the responders, and customer-facing teams and leadership hear about problems late or inconsistently ([root §2](../../spec.md#2-problem-statement)). The status page is a read-only page, inside the company only, that shows each incident that is not restricted under its plain-language stakeholder-facing title, with its affected services, current status and the updates a Comms Lead (or IC) has approved and sent. It never shows anything that has not been approved: no notes, summaries, AI drafts, tasks or names of the people working on the incident.

The module serves **G-04** (stakeholders receive accurate, approved updates, and nothing reaches them without a person's approval) and supports the aim in §2.2 of protecting responders from interruptions. It must never show restricted-incident content (KPI-14, RK-11).

## 2. Scope

**In this module**

- The page listing open incidents that are not restricted, and incidents resolved in the last 7 days.
- What each listing shows (stakeholder-facing title, affected services, current status, latest sent update) and the update history.
- When an incident appears on the page and when it leaves it.
- Refreshing by itself, the "all clear" state, the out-of-date state, and the footer.
- Reading the page on a phone.

**Not in this module**

| Not here | Where it is |
|---|---|
| Writing, approving and sending updates, choosing whether an update goes to the status page, the stakeholder-facing title | [08-stakeholder-updates](../08-stakeholder-updates/spec.md) (UPD-06, UPD-R-05, UPD-R-09, UPD-R-11) |
| Restricting an incident, merging, cancelling, resolving, reopening | [05-incident-management](../05-incident-management/spec.md) (INC-R-09, INC-R-11, INC-R-12, INC-R-15) |
| The situation summary. It never appears here (SUM-R-07). | [07-ai-situation-summary](../07-ai-situation-summary/spec.md) |
| Delivering updates by email and chat | [08-stakeholder-updates](../08-stakeholder-updates/spec.md), [12-notifications](../12-notifications/spec.md) |
| A public, customer-facing status page | Later (NG-03) |
| Showing severity on the page | Not shown (OQ-26, suggested default) |
| More than one time zone or language | Later (NG-12) |

## 3. Users and permissions

**Users.** Stakeholders and all staff. Comms Leads decide what appears by sending updates.

The [§5.3 permission table](../../spec.md#53-who-can-do-what-in-an-incident) has no status page row: nobody edits the status page directly. What appears is decided only by sent updates (UPD-R-04) and by the incident's status and restricted flag.

| Who | What they can do here | Source |
|---|---|---|
| Stakeholder (AR-03, no account) | Read the status page. | AR-03, §11.4 |
| Member (AR-01) | Read the status page. | AR-01 |
| Admin (AR-02) | Read the status page. Admins see restricted incidents in IWR, but restricted incidents still never appear on the status page (STP-R-03). | AR-02, STP-R-03 |
| Comms Lead (IR-03), or IC when there is no Comms Lead (IR-R-05) | Decide what appears by sending updates that include the status page. | UPD-R-01, UPD-06 |
| IC or Admin | Marking an incident restricted removes it from the page at once (INC-R-15). | INC-15 |

Whether the page needs sign-in is not decided (STP-R-07, OQ-18). Proposed default: no sign-in, reachable only from inside the company.

## 4. Terms used

From the [root glossary](../../spec.md#6-glossary), verbatim:

| Term | Meaning |
|---|---|
| **Affected service** | A service from the service catalog that an incident is affecting or might be affecting. |
| **Cancel** | Ending an incident as a false alarm. A reason is required. Cancelled is a final status. |
| **Correction** | A new status update that corrects an earlier update that was already sent. |
| **Merge** | Folding a duplicate incident into another incident that covers the same problem. The duplicate ends in the final status Merged. |
| **Open incident** | An incident in Triggered, Investigating, Identified or Monitoring. Resolved incidents are not open, but they are not final either. |
| **Reopen** | Moving a Resolved incident back to Investigating because the problem has returned. This is possible only within 72 hours of resolution. |
| **Resolve** | Declaring that the impact has ended. The incident moves to Resolved. |
| **Restricted incident** | An incident, such as a security incident, that only invited people and Admins can see. It never appears on the status page. |
| **Stakeholder** | Someone outside the response who needs to know about the incident, such as leadership, customer support or account managers. Stakeholders do not need an IWR account. |
| **Stakeholder-facing title** | A plain-language title for an incident, used in status updates and on the status page in place of the internal title. |
| **Status (incident)** | Where an incident is in its lifecycle: Triggered, Investigating, Identified, Monitoring, Resolved, Closed, Cancelled or Merged. |
| **Status page** | IWR's internal, read-only page showing approved updates for incidents that are not restricted. |
| **Status update** | A message to stakeholders about an incident. Before it is sent, it must be approved by a person. |
| **Triggered** | The status of an incident created from an alert that nobody has acknowledged yet. |
| **IST** | Indian Standard Time, the only time zone IWR uses. |

## 5. Lifecycle

None owned. The incident lifecycle is owned by [05-incident-management](../05-incident-management/spec.md) and the status update lifecycle by [08-stakeholder-updates](../08-stakeholder-updates/spec.md). For reference, the "Shown on status page?" column of [root §7.1](../../spec.md#71-incident-statuses), verbatim:

| Status | Shown on status page? |
|---|---|
| **Triggered** | No |
| **Investigating** | Yes, once a first update is approved (STP-R-02) |
| **Identified** | Yes, as above |
| **Monitoring** | Yes, as above |
| **Resolved** | Yes, for 7 days after resolution |
| **Closed** | No |
| **Cancelled** | No. If an update was already sent, the final update says so (INC-R-09). |
| **Merged** | No. The surviving incident is shown instead. |

Related moves: LC-UPD-03 (an update is sent, and appears on the page if it included the status page), LC-UPD-05 (an update is corrected), LC-INC-07 (resolve), LC-INC-08 (cancel), LC-INC-09 (merge), LC-INC-10 (reopen). Note: §7.1 says Closed incidents are not shown, while STP-R-05 shows resolved incidents for 7 days after resolution; see STP-OQ-01.

## 6. Capabilities

| ID | Capability | Priority |
|---|---|---|
| STP-01 | List open incidents that are not restricted, each with its stakeholder-facing title, affected services, current status and latest sent update. | Must |
| STP-02 | List incidents resolved in the last 7 days. | Must |
| STP-03 | Refresh by itself. | Must |
| STP-04 | Show each incident's update history, oldest to newest. | Should |
| STP-05 | Show a clear "all clear" state when nothing is open. | Must |
| STP-06 | Be readable on a phone. | Must |

## 7. Business rules

| ID | Rule |
|---|---|
| STP-R-01 | The status page shows only sent (approved) updates. It never shows timeline notes, summaries, AI drafts, tasks or the names of the people working on the incident. |
| STP-R-02 | An incident appears from its first sent update that included the status page. Triggered incidents never appear *(proposed, OQ-17)*. |
| STP-R-03 | Restricted incidents never appear. Marking an incident restricted removes it at once. |
| STP-R-04 | The page shows the stakeholder-facing title, never the internal title. |
| STP-R-05 | Resolved incidents are shown for 7 days after resolution. Cancelled incidents are removed, after any final update (INC-R-09). For a merged incident, the surviving incident is shown. |
| STP-R-06 | The page refreshes by itself. A sent update or status change appears within 60 seconds *(proposed)*. |
| STP-R-07 | Whether the page needs sign-in is not decided (OQ-18). Proposed default: no sign-in, reachable only from inside the company. |
| STP-R-08 | Corrected updates show a *Corrected* marker next to the correction. |

Notes:
- The 7-day resolved window is fixed by the brief and cannot be configured (§9.15 note under SET-R-11).
- "Removes it at once" (STP-R-03, UPD-E-07, INC-R-15) is stricter than the 60 seconds of STP-R-06: a restricted incident must not be shown to anyone after the moment it is restricted, including people who already have the page open.
- Severity is not shown (OQ-26, suggested default): only the details listed in STP-01.
- A restricted incident cannot send an update to the status page in the first place (UPD-R-05).

## 8. AI behaviour

This module has no AI feature. The status page never shows AI output of any kind: no summaries and no AI drafts (STP-R-01, SUM-R-07). Updates shown here were approved by a named person, and what stakeholders see carries no AI label (N-11). The principles that still constrain it:

| ID | Principle | How it applies here |
|---|---|---|
| AI-P-01 | People decide, AI drafts. | Nothing appears here unless a person approved and sent it. |
| AI-P-09 | Restricted stays restricted. | Restricted incidents never appear (STP-R-03). |

## 9. User stories

**STP-US-01: Check without asking** (STP-01, STP-03)
*As Rahul, I want to see what is affected right now so that I can answer a customer without interrupting engineering.*
- **Given** INC-0042 has two sent updates, **when** Rahul opens the status page, **then** he sees "Card payments partially failing", the affected services, status *Identified* and the latest update, within about 2 seconds.
- **Given** the page is open, **when** a new update is sent, **then** it appears within 60 seconds without Rahul reloading.

**STP-US-02: Restricted and unconfirmed incidents stay off** (STP-R-02, STP-R-03)
- **Given** INC-0060 is restricted and INC-0061 is Triggered, **when** anyone views the status page, **then** neither appears.

**STP-US-03: Recent history** (STP-02, STP-R-05)
- **Given** INC-0042 was resolved 3 days ago, **when** Rahul views the page, **then** it is listed under "Resolved in the last 7 days" with its final update. After 7 days, it is no longer listed.

## 10. Edge cases

| ID | Situation | What the system does |
|---|---|---|
| STP-E-01 | An incident is open but no update has been sent yet. | It is not shown (STP-R-02, OQ-17). |
| STP-E-02 | Status changes without a new update. | The status shown changes. The latest update text stays the same. |
| STP-E-03 | A resolved incident is reopened. | It moves back to the open list with its current status. |
| STP-E-04 | The page cannot get fresh information. | It shows STP-M-03 with the time of the last successful refresh. |

## 11. Messages

| ID | When | Wording |
|---|---|---|
| STP-M-01 | Nothing open | "No open incidents. Last checked {HH:mm}." |
| STP-M-02 | Footer | "This page shows approved updates only. All times are IST." |
| STP-M-03 | Out of date | "This page may be out of date. Last updated {HH:mm}." |

## 12. Notifications

The status page is a destination of **N-11**, not a sender of notifications. Row from the [§10.1 matrix](../../spec.md#101-matrix-event--recipient--channel):

| ID | Event | Recipient | In-app | Email | Google Chat | Teams | Status page |
|---|---|---|---|---|---|---|---|
| N-11 | Update approved and sent | Chosen audiences | – | ● | Ch | Ch | SP |
| | | Participants | ● | – | – | – | – |

Catalogue entry from [§10.2](../../spec.md#102-message-catalogue):

| ID | Purpose | Recipients | Essential content |
|---|---|---|---|
| N-11 | Inform stakeholders | Audiences, status page | Stakeholder-facing title, the four template parts (impact, current status, what we are doing, next update time), time sent. "Correction" marker when it is a correction. Never any names, notes or AI labels. |

The status page shows an update as soon as it is sent, even if email or chat delivery is failing (UPD-R-11, QE-13). Restricted incidents are never shown (NTF-R-03 and PRV-07 cover the email and chat side).

## 13. Data, privacy and retention

**What this module holds.** Nothing of its own. It shows, read-only, data held by other modules: sent updates that included the status page, the stakeholder-facing title, affected service names, current status and resolution time. It does not record who views it (viewing the status page is not in the §9.14 list of recorded events).

**Privacy rules that apply**

| ID | Rule | How it applies |
|---|---|---|
| PRV-01 | IWR collects only the data listed in §11.1, for the purposes stated. | The page collects nothing from its readers. |
| PRV-07 | Email and chat messages about a restricted incident contain only its reference, severity and a link (NTF-R-03). | The status page goes further: restricted incidents do not appear at all (STP-R-03). |
| PRV-08 | Stakeholders receive only approved updates. AI drafts never include people's names or sensitive detail (UPD-R-02), and the person approving makes the final check. | STP-R-01. |

**Retention.** The status page keeps nothing itself. The updates it shows are kept with the incident under RET-01 (3 years after the incident reaches a final status; range 1–7 years). Resolved incidents leave the page after 7 days (STP-R-05), which is a display rule, not a retention period.

**Who may see what** (from [root §11.4](../../spec.md#114-who-may-see-what))

| Data | Member | Admin | Invited to a restricted incident | Stakeholder |
|---|---|---|---|---|
| Approved updates | ✓ | ✓ | ✓ | Those sent to them, and the status page |
| Incidents that are not restricted, with their timelines, summaries, tasks and postmortems | ✓ | ✓ | ✓ | – (only what the status page shows) |
| Restricted incidents | Only if invited | ✓ | That incident only | – (never on the status page) |

## 14. Quality expectations

| ID | Area | Expectation (in user terms) | Priority | How it applies here |
|---|---|---|---|---|
| QE-06 | Speed | The status page loads in about 2 seconds. | Must | STP-US-01. |
| QE-09 | Availability | IWR can be used at any hour, every day. It is available at least 99.9% of each month, which means no more than about 45 minutes of unavailability *(proposed, OQ-23)*. | Must | The status page is part of IWR and has the same availability. |
| QE-10 | Availability | IWR stays usable when the company's customer-facing services are down. An outage of the systems it helps manage must not take IWR down too (see RK-01). | Must | The status page must be readable during the outages it reports. |
| QE-13 | Reliability | If email or chat delivery fails, the war room, in-app notifications and status page keep working. If the AI fails, every job can still be done by hand (AI-P-07). | Must | A sent update appears on the page even when its email or chat delivery fails. |
| QE-14 | Accessibility | IWR meets WCAG 2.1 level AA. | Must | The page meets this level. |
| QE-16 | Accessibility | Severity and status are never shown by colour alone. They always carry a text label. | Must | Each incident's status is shown as a text label. |
| QE-18 | Devices | Desktop browsers come first. On a phone browser, responders can read an incident, add notes and update their tasks. | Must | STP-06: the page is readable on a phone browser. |
| QE-19 | Usability under pressure | The next important action is always visible without scrolling. Irreversible actions (send, merge, cancel, publish, redact) need a confirmation that says exactly what will happen. IWR never asks for information it already has. Wording is plain, with no jargon in anything stakeholders see. | Must | Everything on the page is plain language: stakeholder-facing titles and approved text, no internal titles or codes. |
| QE-21 | Language and formats | English only. Dates and times appear as `dd MMM yyyy, HH:mm` (24-hour) in IST, with the elapsed time since the incident started shown alongside on the timeline. | Must | Every time on the page is IST, 24-hour; the footer says so (STP-M-02). |
| QE-22 | Scale | Up to 300 staff users, about 40 incidents a month, up to 5 open incidents at once and up to 50 people viewing one incident. IWR handles ten times this comfortably: 3,000 users, 400 incidents a month, 50 open at once and 500 viewers of one incident, with the expectations above still met. | Must | With 50 open incidents listed and 3,000 staff able to open it, the page still loads in about 2 seconds and updates within 60 seconds. |

## 15. Success metrics

| ID | Metric | Target | Goal | How this module feeds it |
|---|---|---|---|---|
| KPI-14 | Restricted-incident content shown on the status page or sent to audiences nobody chose | 0, always | G-04 | STP-R-03: restricted incidents never appear and are removed at once when restricted. |
| KPI-07 | Updates that reached stakeholders without a recorded approval | 0, always | G-04 | STP-R-01: only sent (approved) updates are shown. |

## 16. Dependencies on other modules

| Module | What this module needs from it / gives to it | IDs |
|---|---|---|
| [08-stakeholder-updates](../08-stakeholder-updates/spec.md) | Needs: each sent update that included the status page, at the moment it is sent; the stakeholder-facing title and its changes; corrections and what they correct. | UPD-06, UPD-R-05, UPD-R-09, UPD-R-10, UPD-R-11, UPD-E-07, LC-UPD-03, LC-UPD-05, N-11 |
| [05-incident-management](../05-incident-management/spec.md) | Needs: current status, affected services, restricted flag (and the moment it is set), resolution time, reopen, cancel and merge (with the surviving incident). | INC-R-09, INC-R-11, INC-R-12, INC-R-15, LC-INC-07 to LC-INC-10 |
| [07-ai-situation-summary](../07-ai-situation-summary/spec.md) | Gives and needs nothing: the summary never appears here. | SUM-R-07 |
| [03-service-catalog](../03-service-catalog/spec.md) | Needs: the names of affected services. | STP-01 |
| [15-system-settings](../15-system-settings/spec.md) | Nothing configurable: the 7-day resolved window is fixed. | §9.15 fixed values |

## 17. Assumptions, open questions and risks

**Root items that touch this module**

| ID | Gist |
|---|---|
| AS-12 | All stakeholders are company staff, and the status page is reachable only inside the company. |
| OQ-17 | Should an incident appear before its first approved update? Default: no. |
| OQ-18 | Does the status page need sign-in? Default: no sign-in, reachable only inside the company. |
| OQ-23 | Availability target. Default: 99.9% per month. |
| OQ-26 | Should the status page show severity? Default: no; only the details in STP-01. |
| RK-01 | IWR is hit by the same outage it manages; the status page must stay up (QE-10). |
| RK-11 | Restricted information leaks; restricted incidents never appear on the status page (STP-R-03). KPI-14 monitored. |
| RK-12 | Staff in other time zones misread times; the footer says all times are IST (STP-M-02). |

**New open questions (to be raised in root §14.2)**

| ID | Question | Suggested default | Who decides |
|---|---|---|---|
| STP-OQ-01 | §7.1 says Closed incidents are not shown on the status page, while STP-02 and STP-R-05 show resolved incidents for 7 days after resolution. If an incident is closed within 7 days of being resolved (for example a SEV3 closed by hand the next day, or a postmortem published on day 3), does it leave the page when it closes? | It stays under "Resolved in the last 7 days" until 7 days after resolution, even if it is closed in the meantime, so stakeholders see a consistent recent history. §7.1 would say "Closed: shown until 7 days after resolution". | Communications |
| STP-OQ-02 | "For a merged incident, the surviving incident is shown" (STP-R-05). What if the surviving incident has no sent update that included the status page yet, or is restricted? | The merged incident leaves the page at once. The surviving incident appears only under its own rules: from its first sent update that included the status page (STP-R-02), and never if restricted (STP-R-03). | Communications |
| STP-OQ-03 | When the restriction on an incident is lifted, does it reappear on the status page, and with which updates? | It reappears only when a new update that includes the status page is sent after the restriction is lifted. From then on its history shows only updates that included the status page. | Security, Communications |
| STP-OQ-04 | STP-01 shows the "latest sent update". If an update was sent only to audiences and not to the status page (UPD-OQ-12), is it shown on the page? And is a resolved incident whose updates never included the status page listed under "Resolved in the last 7 days"? | Only updates that included the status page are shown, as the latest update and in the history. An incident with no such update appears in neither list. | Communications |
| STP-OQ-05 | Cancelled incidents are removed "after any final update" (STP-R-05). Because the final "false alarm" update must be sent before cancelling (INC-R-09), it would be visible only for moments. Should a cancelled incident stay on the page for a while with its final update? | No extra period: removed within 60 seconds of becoming Cancelled, as STP-R-05 and §7.1 say. Stakeholders who were sent updates also received the final update directly. | Communications |
