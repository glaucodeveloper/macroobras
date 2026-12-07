# MacroObras use cases

Proposed pilot behavior. Confirm actors, rules and exception handling in the [individual interviews](04-interviews.md). Use the [pilot script](03-pilot-acceptance.md) to record observed results.

| Use case | Primary actor | Requirements | Pilot cases |
|---|---|---|---|
| UC-01 — Set up a job and import its budget | Project administrator | RF-01 | AT-01 |
| UC-02 — Manage and verify job access | Project administrator | RF-02, RNF-02 | AT-02 |
| UC-03 — Assign a planned service | Planning engineer | RF-03 | AT-03 |
| UC-04 — Submit a site diary with evidence | Field collaborator | RF-04, RNF-01 | AT-03, AT-07 |
| UC-05 — Officialize a measurement | Measurement reviewer | RF-05, RF-06 | AT-04, AT-05 |
| UC-06 — Issue a measurement report | Measurement reviewer | RF-07, RNF-01 | AT-06 |
| UC-07 — Restore job records | IT operator | RNF-03 | AT-08 |

See [file administration and automation](06-files-and-automation.md) for UC-08 through UC-11.

## UC-01 — Set up a job and import its budget

**Trigger:** The office accepts a budget for a job. **Preconditions:** The administrator has permission and the file uses the agreed layout.

1. The administrator creates or opens the job and selects the spreadsheet.
2. The system validates identifiers, units, quantities, amounts and total.
3. The administrator reviews the item list and total, then confirms import.
4. The system saves the baseline and displays the imported items.

**Exceptions:** Show invalid rows and retain the committed baseline. Route changes to an existing baseline through the amendment rule in D-01.

**Success:** The job total reconciles with the accepted source and the items are available for planning.

## UC-02 — Manage and verify job access

**Trigger:** A collaborator joins, changes or leaves a job. **Preconditions:** The administrator can manage job assignments, and the collaborator has a testable identity.

1. The administrator selects the collaborator, job and permitted role.
2. The system saves the assignment and applies it to job data and actions.
3. The collaborator signs in and opens the assigned job.
4. The administrator revokes the assignment when it ends.

**Exceptions:** Deny restricted jobs and actions through navigation and direct requests. Apply the approved rule for sessions active during revocation.

**Success:** Allowed work is accessible and revoked access expires as agreed in D-02.

## UC-03 — Assign a planned service

**Trigger:** A service is ready to enter the schedule. **Preconditions:** The work item exists and the collaborator is eligible for the job.

1. The planner selects the job and item, defines the service and schedules a date.
2. The planner assigns the collaborator and saves the plan.
3. The field app displays the assignment on the scheduled day.

**Exceptions:** Apply the agreed rules for a blocked dependency, scheduling conflict or reassignment. Confirm who receives schedule changes in INT-02.

**Success:** The planner and collaborator see the same assignment and scheduled date.

## UC-04 — Submit a site diary with evidence

**Trigger:** A collaborator records work performed. **Preconditions:** The collaborator has job access and opens the applicable day and service.

1. The collaborator records the quantity or progress, observations and required evidence.
2. The collaborator checks which service the photo belongs to, then submits the entry.
3. The app reports the submission state and the office reviewer opens the entry and evidence.

**Exceptions:** Show upload failure or interruption and follow the agreed recovery path. A retry must produce one complete record or show the failed attempt. Send a rejected entry through the correction path agreed in D-03.

**Success:** The office can identify the job, service, date, author, reported value and associated evidence.

## UC-05 — Officialize a measurement

**Trigger:** The office reviews a submitted diary for official measurement. **Preconditions:** The entry and item exist and the reviewer has permission.

1. The reviewer checks the service evidence and closes the diary through the approved workflow.
2. The reviewer enters or confirms the cumulative percentage and officializes it.
3. The system records the diary, item, percentage, actor and date, then recalculates the weighted job progress.
4. The reviewer reconciles the result against the budget and item ledger.

**Exceptions:** Block an open diary or unauthorized action. A retry preserves one official effect. Apply the approved correction procedure while preserving prior history and the reason.

**Success:** The item and job show the official values and the reviewer can trace them to the supporting diary.

## UC-06 — Issue a measurement report

**Trigger:** The office needs to issue a report for a measurement period. **Preconditions:** Officializations for the period are available and the issuing role is approved.

1. The reviewer selects the job and reporting period.
2. The system assembles the official item measurements and related evidence references.
3. The reviewer reconciles the totals, then issues the report.
4. The reviewer checks the official record from a second authorized device.

**Exceptions:** Follow D-05 for missing approvals, a mismatch or a correction after issue. Preserve enough context to identify the report and source records reviewed.

**Success:** The issued report reconciles with the official ledger and the agreed data persists across devices.

## UC-07 — Restore job records

**Trigger:** The office runs a recovery drill or needs to recover records. **Preconditions:** IT has an approved backup, authorized access and an isolated restore destination.

1. IT records the restore point and restores the test dataset and attachments.
2. Engineering compares the restored budget, diary, evidence and measurement against known records.
3. IT records elapsed time, data loss relative to the restore point and any discrepancy.

**Exceptions:** If the backup is incomplete or reconciliation fails, keep the restored data isolated and log the discrepancy for the backup owner.

**Success:** The recovered records reconcile within the limits approved in D-06.
