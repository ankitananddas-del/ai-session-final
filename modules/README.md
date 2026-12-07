# IWR module documents

Each module from [spec.md §9](../spec.md#9-modules) has its own folder with two documents:

- **spec.md**: the module's own specification. It covers purpose, scope, permissions, lifecycle, capabilities, rules, AI behaviour, stories, edge cases, messages, notifications, privacy, quality, dependencies and open questions.
- **test_case.md**: acceptance test cases (`TC-<PREFIX>-nnn`) written in Given / When / Then. Each module ends with a traceability matrix.

These documents follow the same rules as the root spec: no technology, behaviour rather than implementation, and the root's stable IDs reused exactly. **Where a module document and the root spec differ, the root spec is right.** Gaps found while splitting the spec into modules are listed in each module's §17 as `<PREFIX>-OQ-nn`, each with a suggested default, to be raised in [root §14.2](../spec.md#142-open-questions).

| # | Module | Spec | Test cases |
|---|---|---|---|
| 1 | Sign-in and accounts (`AUTH`) | [spec](01-auth/spec.md) | [tests](01-auth/test_case.md) |
| 2 | Users and roles (`USR`) | [spec](02-users-and-roles/spec.md) | [tests](02-users-and-roles/test_case.md) |
| 3 | Service catalog (`SVC`) | [spec](03-service-catalog/spec.md) | [tests](03-service-catalog/test_case.md) |
| 4 | Alert intake (`ALR`) | [spec](04-alert-intake/spec.md) | [tests](04-alert-intake/test_case.md) |
| 5 | Incident declaration and management (`INC`) | [spec](05-incident-management/spec.md) | [tests](05-incident-management/test_case.md) |
| 6 | War room and live timeline (`WR`) | [spec](06-war-room/spec.md) | [tests](06-war-room/test_case.md) |
| 7 | AI situation summary (`SUM`) | [spec](07-ai-situation-summary/spec.md) | [tests](07-ai-situation-summary/test_case.md) |
| 8 | Stakeholder updates (`UPD`) | [spec](08-stakeholder-updates/spec.md) | [tests](08-stakeholder-updates/test_case.md) |
| 9 | Internal status page (`STP`) | [spec](09-status-page/spec.md) | [tests](09-status-page/test_case.md) |
| 10 | Tasks and action tracking (`TSK`) | [spec](10-tasks/spec.md) | [tests](10-tasks/test_case.md) |
| 11 | Postmortem (`PM`) | [spec](11-postmortem/spec.md) | [tests](11-postmortem/test_case.md) |
| 12 | Notifications (`NTF`) | [spec](12-notifications/spec.md) | [tests](12-notifications/test_case.md) |
| 13 | Reports (`RPT`) | [spec](13-reports/spec.md) | [tests](13-reports/test_case.md) |
| 14 | Audit trail (`AUD`) | [spec](14-audit-trail/spec.md) | [tests](14-audit-trail/test_case.md) |
| 15 | System settings (`SET`) | [spec](15-system-settings/spec.md) | [tests](15-system-settings/test_case.md) |
