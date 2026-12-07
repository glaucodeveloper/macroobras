# File administration and automated utilities

File administration is a baseline requirement for MacroObras. Automated utilities operate on registered files and their revisions. The office interviews establish operating rules and automation priorities. The repository describes an installation archive and local transfer setup. Use that as a discovery starting point for the office workflows below. [MacroObras README](../../README.md)

## Requirements baseline

| ID | Requirement | Observable result |
|---|---|---|
| ARQ-01 | Register, classify, find and retrieve files by job, discipline, document type, status and identifier. Record the source name, responsible person and timestamps. | Staff find the intended drawing, spreadsheet, report or photo by its metadata and open the correct file. |
| ARQ-02 | Keep revision history and release an explicitly selected revision. Link each file to relevant job records, such as a diary, measurement, purchase or technical submission. | The current released revision is clear. Historical files remain retrievable by authorized users, and existing links resolve to their original revisions. |
| ARQ-03 | Enforce authorized actions by job and role for reading, writing, approving, exporting and archiving. Record who performed each controlled action and when. | A user can work within their assignment. Unauthorized access is denied through search, direct access, export and automation. |
| ARQ-04 | Preserve originals and file-to-record links during backup, restore and archival. Apply approved retention and recovery rules. | An authorized operator restores a sample job with the files, revisions, metadata and links reconciled. |
| AUT-01 | Validate incoming files and suggest classification and standard naming using approved rules. | The operator sees proposed metadata, destination and conflicts before committing changes. Missing or ambiguous inputs enter a review queue. |
| AUT-02 | Generate a document register and a package of selected released revisions with a manifest. | The package contains precisely the authorized file versions listed in the manifest. The job exposes completion, exceptions and the result location. |
| AUT-03 | Produce a measurement evidence package from the selected job and period, linking the official report to its diary evidence and revisions. | The reviewer reconciles the manifest with the official ledger and can identify missing evidence before issue. |
| AUT-04 | Track automation runs, input versions, output, status and errors. Recover after interruption and prevent duplicate effects on retry. | A partial run is visible. Retrying produces one accepted result with consistent references and leaves the originals recoverable. |

Candidate utilities for the first pilot are intake review, document package generation and measurement evidence packaging. Confirm their order during interviews. Every proposed utility has a manual start for initial validation. Confirm any scheduled or event-driven runs, approval rules and escalation owners during discovery.

## Individual interviews

| ID and participant | Walkthrough and questions | Decision to capture | Trace |
|---|---|---|---|
| INT-07 — Document control or administration | Open a recent job folder. Show how drawings, budgets, contracts and photos arrive, get named, get found and move to archive. Walk through a duplicate name and a missing classification. | Source of truth, mandatory metadata, naming, duplicate handling and historical migration. | UC-08, UC-09 |
| INT-08 — Engineering approver and field recipient | Follow a drawing from review to release. Show who received it, how they knew it was current and what happened when an older revision was referenced in the field. | Revision states, approval authority, links to specific revisions and release notifications. | UC-08 |
| INT-09 — Measurement and administrative staff | Show one package assembled by hand. Identify every file, where it came from, how the correct version is chosen, and what blocks issue. | First utility, inputs and outputs, manifest fields, missing evidence rules and review before issue. | UC-10 |
| INT-10 — IT and records owner | Walk through staff departure, interrupted jobs and file recovery. Show which users can download, archive or restore controlled records. | Scope of automation permissions, retention, restore targets, run ownership and escalation. | UC-08 through UC-11 |

Use the [individual interview form](04-interviews.md) for answers and evidence. Record utility volume, current handling time and error frequency so the office can prioritize against observed work.

## Formal use cases

### UC-08 — Register and release a file revision

**Actor:** Document controller, with an engineering approver. **Trigger:** A new file or revision arrives. **Preconditions:** The job exists and the controller can register files.

1. Register the file against its job and category. Enter the document identifier and revision.
2. Link the version to the relevant record. Submit it for review.
3. The authorized approver releases the reviewed version. The system records the action and identifies the current released revision.
4. Field staff open the released copy from the job or linked record.

**Exceptions:** Hold conflicting revisions for review. Deny release or retrieval outside the role and job scope.

**Success:** The intended revision is discoverable. Prior versions and historical links are intact. **Trace:** ARQ-01 through ARQ-03.

### UC-09 — Review automated intake

**Actor:** Document controller. **Trigger:** The controller starts a utility for an authorized batch. **Preconditions:** Candidate files and enabled rules are available.

1. The utility inspects candidates and proposes document types, metadata, names and destinations.
2. The controller reviews the preview, resolves ambiguity and approves eligible files.
3. The system commits the accepted records and reports what was processed or held for review.

**Exceptions:** Keep invalid or ambiguous candidates available for correction. Show run status after interruption and prevent duplicate records on retry.

**Success:** Approved candidates appear under the correct job and the run log explains every outcome. **Trace:** ARQ-01, ARQ-03, AUT-01, AUT-04.

### UC-10 — Generate a controlled package

**Actor:** Document controller or measurement reviewer. **Trigger:** An approved delivery or reporting period requires a package. **Preconditions:** The actor can export the selected records and the release rules are defined.

1. Select a job and package purpose. For measurement, select the reporting period.
2. Preview the manifest with file identifiers, revisions and record links. For measurement, reconcile it against the official ledger and diary evidence.
3. Resolve missing or unauthorized inputs before issue. Approve generation.
4. Retrieve the package and manifest from the completed run.

**Exceptions:** Surface missing files, access failures or ambiguous revisions. Preserve the selected revision set if a newer version is released during generation.

**Success:** The package contains exactly the approved revisions and can be traced to its inputs. **Trace:** ARQ-02, ARQ-03, AUT-02 through AUT-04.

### UC-11 — Restore controlled files

**Actor:** IT operator. **Trigger:** Recovery drill or file loss. **Preconditions:** An approved backup and isolated recovery location are available.

1. Restore the job’s file records, revisions and metadata.
2. Check historical links and access with the records owner.
3. Record the restore time, restore point and reconciliation results.

**Exceptions:** Keep incomplete recovery isolated and report the discrepancy.

**Success:** Restored records, files and revision links reconcile within agreed recovery limits. **Trace:** ARQ-04.

## Pilot acceptance

Use synthetic files from two jobs. Give the pilot user access to only one job. For that job, include a drawing with two revisions and an official measurement with two diary attachments.

| Test | Exercise the actual workflow | Required observation |
|---|---|---|
| AF-01 · UC-08 | Register and release the later drawing revision. Search by job and discipline. Open the earlier revision from a historical record. Attempt access from an unauthorized account. | Search exposes the current released copy to the right user. The historical link opens the earlier copy. Unauthorized access is denied. |
| AF-02 · UC-09 | Run intake on a valid file, a duplicate and an ambiguous file. Interrupt the run and retry. | Valid input is registered once. Conflicts are visible for review. The originals and audit history remain available. |
| AF-03 · UC-10 | Generate a document package and a period evidence package. Remove one required attachment in the test fixture and rerun. | Both completed manifests match their approved revision sets. The incomplete package exposes the missing attachment before issue. |
| AF-04 · UC-11 | Restore the pilot job from backup into an isolated location and open current and historical links. | Files, versions and links reconcile and satisfy the agreed restore targets. |

Record the assumed baseline as agreed scope. Record the selected utilities, rules, approvals and recovery targets as open decisions until confirmed by their owners. Pilot results remain pending.
