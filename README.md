# Incident War Room (IWR)

**An AI-first war room for production incidents, used only inside the company.**

> The full product specification is in **[spec.md](spec.md)**. This page is a summary. Where the two differ, the spec is right.

## What IWR is

IWR is an internal web application where engineering teams run production incidents from the first alert to the finished postmortem. An incident is either declared by hand or created automatically from an alert raised by a connected monitoring tool. Each incident gets a severity (SEV1–SEV4), the services it affects, one accountable Incident Commander, clear roles and a live timeline that everyone sees at the same moment.

An AI assistant works alongside the team. It keeps a running "what we know so far" summary, drafts stakeholder updates, suggests tasks from what people write, and drafts a blameless postmortem at the end. **People make every decision and approve every message that leaves IWR.** The AI only drafts and suggests.

## Why it exists

Today, incident response is improvised. Alerts are scattered across tools and nobody is clearly in charge. The right people join late, and the facts live in chat threads and people's heads. Stakeholder updates are late or inaccurate. Agreed actions get lost. Postmortems are written from memory, if at all, and often blame individuals.

IWR exists to make sure that:

- every significant problem has exactly one accountable Incident Commander within minutes;
- the right people are pulled in quickly;
- anyone joining understands the situation in under a minute without interrupting anyone;
- stakeholders get accurate, approved updates on a predictable cadence;
- no agreed action is lost;
- every SEV1 and SEV2 incident ends with a blameless postmortem whose follow-up actions are tracked to completion.

Measurable versions of these goals are in [spec.md §3](spec.md#3-goals) and [§13](spec.md#13-success-metrics).

## Who it is for

| Who | How they use IWR |
|---|---|
| **On-call engineers and responders** (Members) | Declare incidents, acknowledge alerts, work the problem, record findings and own tasks |
| **Incident roles**: Incident Commander, Tech/Ops Lead, Comms Lead, Scribe, Responder | Coordinate one incident. A person can hold several roles, and take part in several incidents at once. |
| **Platform/SRE managers** (Admins) | Manage people, services, alert sources, audiences and settings. Review reports and the audit trail. |
| **Stakeholders** such as leadership, support and customer success (no account) | Receive approved updates by email, Google Chat or Microsoft Teams, and read the internal status page |

## Modules at a glance

| # | Module | In one line |
|---|---|---|
| 1 | Sign-in and accounts | Email and password, or a one-time emailed link, with lockout, reset and invitations. |
| 2 | Users and roles | Admins manage people, their contact details for paging, and their account roles. |
| 3 | Service catalog | Services with owners, escalation contacts and dependencies, used to suggest who to pull in. |
| 4 | Alert intake | Alerts from monitoring tools become incidents, without duplicates, floods or unacknowledged alerts slipping through. |
| 5 | Incident declaration and management | Declare, set severity, assign roles, hand over command, merge, cancel, reopen, restrict and close. |
| 6 | War room and live timeline | One live page per incident: header, summary, timeline, tasks, updates and who is there. |
| 7 | AI situation summary | A sourced "what we know so far" that refreshes within a minute and that people can correct. |
| 8 | Stakeholder updates | AI-drafted, person-approved updates on a severity-based cadence, delivered to the chosen audiences. |
| 9 | Internal status page | A read-only view of approved updates for incidents that are not restricted. |
| 10 | Tasks and action tracking | AI-suggested and hand-made tasks, each with one owner, visible live. |
| 11 | Postmortem | A one-click blameless draft, reviewed, published, with follow-up actions tracked after closure. |
| 12 | Notifications | In-app, email, Google Chat and Teams: one message per person per channel per event. |
| 13 | Reports | Response times, update cadence, AI acceptance, and postmortem and follow-up completion. |
| 14 | Audit trail | An add-only, tamper-evident record of every action, AI output and export. |
| 15 | System settings | Severity definitions, cadences, timeouts, flood thresholds, audiences, retention, and an AI on/off switch. |

## Scope

**In this version:** everything in the modules above, for one company, in English, with all times in IST. IWR is used in desktop browsers, and on phone browsers for reading incidents, adding notes and updating tasks.

**Not in this version** (full list in [spec.md §4](spec.md#4-non-goals)):

- *Later:* on-call schedules and rotations; paging by phone, SMS or push; a public status page; two-way chat; Slack; automatic video calls or chat rooms; links to ticketing tools; single sign-on; more than one time zone or language.
- *Never:* the AI acting on production systems; the AI changing severity, status or roles by itself; native mobile apps; more than one organisation.

## Reading the spec

| If you want to know… | Read |
|---|---|
| The rules every AI feature follows | [§8 How AI assists](spec.md#8-how-ai-assists) |
| Which statuses an incident can be in and who moves it | [§7 The incident lifecycle](spec.md#7-the-incident-lifecycle) |
| Who can do what | [§5 Users and roles](spec.md#5-users-and-roles) |
| A module's capabilities, rules, stories and edge cases | [§9 Modules](spec.md#9-modules) |
| Who gets told what, and how | [§10 Notifications](spec.md#10-notifications) |
| What data is held, what the AI may read, and how long data is kept | [§11 Privacy](spec.md#11-privacy-confidentiality-and-data) |
| What is still undecided | [§14.2 Open questions](spec.md#142-open-questions) |

Every capability, rule and expectation in the spec has a stable ID (for example `INC-04`, `UPD-R-06` or `AI-P-01`), so it can be referred to exactly. Items tagged *(proposed)* were added to fill gaps in the original brief and need agreement.

## Status

**Draft 0.1, 07 Dec 2026.** The spec is ready for review by engineering managers, on-call engineers and communications staff. Twenty-seven open questions, each with a suggested default, are listed in [spec.md §14.2](spec.md#142-open-questions). The most important ones cover the severity wording, outside AI processing and retention periods.
