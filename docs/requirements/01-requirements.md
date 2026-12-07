# Requirements baseline

**Status:** Draft for validation. **Scope:** Internal operations from job setup through official measurement, with supporting office workflows for discovery.

File administration is a baseline requirement. Its revision, access and record-linking rules support the automated utilities defined in [file administration and automation](06-files-and-automation.md).

## Outcomes and people

Engineering and planning need a common baseline for quantities, costs and work sequencing. Field teams need to record completed services and evidence. An authorized reviewer needs to turn accepted field records into an official, traceable measurement. Management needs to reconcile the result against the job budget.

Proposed participants are project administrator, planning engineer, field collaborator, measurement reviewer, procurement, stores, finance, HR and IT. Confirm who fills each role, who delegates and who owns the final decision.

## What the project shows

- The [project README](../../README.md) describes desktop administration, a field measurement app and a local collaborator server. It describes job registration, spreadsheet import, access by job, routines, schedules and camera evidence.
- The [route registry](../../frontend/src/pages/route-registry.js) includes purchases, inventory, visits, tickets, finance and HR. Treat route presence as evidence of a screen entry point.
- The [v51 audit](../PENDENCIAS_REQUISITOS_V51.md) records unfinished work in calendar interactions, purchase orders, HR and server persistence. Recheck each gap in the deployment used by the office.
- The [measurement implementation](../../frontend/src/core/work-metrics.js) uses the latest non-cancelled officialization for each item and weights the result by its budget. The [diary controller](../../frontend/src/core/app-controller.js) checks for diary closure before officialization.

## Proposed pilot requirements

All rows await office validation. The pilot priority applies to the end-to-end workflow below.

| ID | Proposed requirement | Observable acceptance |
|---|---|---|
| RF-01 | Administration creates a job and imports a budget or measurement spreadsheet with identified items, units, quantities and budget amounts. | Valid input produces a traceable item list and matching total. Invalid or duplicate input shows the affected rows and leaves the committed baseline consistent. |
| RF-02 | An administrator grants and revokes access by job. Field and office actions follow the agreed role permissions. | A collaborator assigned only to Job A can use Job A. Job B remains inaccessible through navigation and a direct request. Revocation follows the agreed session rule. |
| RF-03 | Planning schedules services by job and date and assigns field collaborators. Capture dependencies and release rules where the office uses them. | The assigned collaborator sees the service on the agreed day. A change follows the approved notification and conflict rules. |
| RF-04 | Field personnel record a service in the daily site diary with its job, date, item, quantity or progress, and linked evidence. | The reviewer can identify the service, author, date and associated photo from the submitted record. |
| RF-05 | An authorized reviewer closes the diary and officializes the cumulative measurement by item. Corrections follow an approved process. | Officialization is blocked for an open diary and for an unauthorized role. A successful action links the item to the closed diary and records the reviewer, date and value. |
| RF-06 | The system displays the budget share, cumulative measured percentage, executed value and overall weighted progress. | An independent calculation matches the item, job and exported figures at the agreed precision. Retrying the same submission preserves a consistent result. |
| RF-07 | The office issues the agreed measurement report with job, period, source records and issuing identity. | A reviewer can reconcile the report to the official item ledger and retrieve the agreed evidence. |
| RNF-01 | Preserve official records across the agreed device and server lifecycle, with visibility of failed saves. | After restart and from a second authorized device, records match the approved source of truth. |
| RNF-02 | Protect CPF, access records and site photos through approved permissions, storage, retention and disposal rules. | Access and export tests match the approved role matrix. The privacy owner confirms retention and deletion rules. |
| RNF-03 | Recover the agreed operational dataset and attachments from backup. | A restore drill reconciles the job, diary, official measurement and evidence within recovery limits agreed by IT and engineering. |

## Measurement and data decisions

Budget share = item budget ÷ job budget × 100. Executed value = item budget × official cumulative percentage ÷ 100. Overall progress = sum of executed values ÷ job budget × 100. Confirm rounding, denominator after amendments, zero-budget treatment, unit conversion, and who may correct a prior period. The [pilot script](03-pilot-acceptance.md) applies these rules to a synthetic job.

Link each job to its budget baseline and work items. Link each service to a scheduled activity and each diary entry to its author and evidence. Link officializations to the item, diary and reporting period. Confirm which identifiers survive export, reimport and amendment.

## Workflows to scope with the office

- **Procurement and stores.** Follow a request from the job through approval, purchase order, receipt, discrepancies and stock movement. Confirm approval limits, warehouse ownership and finance handoff.
- **Visits and tickets.** Identify who schedules visits, records a finding, owns corrective action and closes it with evidence.
- **Finance and HR.** Confirm system of record, shared data, reporting needs and access to personnel records before planning integrations.
- **Document control.** Confirm how drawings, revisions, as-built packages and technical records enter the file administration workflow, and which system owns each record.
- **Deployment.** Confirm connectivity at job sites, shared persistence, backups and whether Archive, OKF and the local Llama service have an operational owner or a pilot use case.
