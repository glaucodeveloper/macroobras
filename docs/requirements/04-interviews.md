# Individual requirements interviews

Interview one person at a time. Ask them to reconstruct a recent job from the records they used. Capture the actual sequence, a recurring exception, and the handoff. Read your summary back to the participant for correction before proposing a change.

Allow 30–45 minutes per interview. Store completed forms and evidence in the office’s restricted workspace. The participants and questions below are proposed.

## Interview form

| Field | Record |
|---|---|
| Interview ID, role, date and interviewer | |
| Job or scenario discussed, using a reference code | |
| Trigger, inputs and source system | |
| Steps performed and handoff recipient | |
| Decision, approver and approval evidence | |
| Exception, frequency, impact and current workaround | |
| Desired outcome and how the participant would verify it | |
| Evidence reference and access owner | |
| Related UC and requirement IDs | |
| Unresolved question, owner and confirmation date | |
| Participant review date and corrections | |

Record each finding as **Reported**, **Observed in evidence** or **Proposed**. Keep conflicting answers attached to their interviews until the process owner resolves them. Use the relevant decision ID from the [decision log](02-workshops.md).

## Interview scripts

Use INT-07 through INT-10 in [file administration and automation](06-files-and-automation.md) for document control, release, automated packages and recovery.

### INT-01 — Budgeting and project administration

1. Open a recent budget and show which columns identify the job, item, unit, quantity and amount. Who assigns the item code?
2. Walk through a duplicate code, a missing field and a revised budget. Who decides whether to reject, correct or replace the baseline?
3. Show how you verify the imported total and link a changed item to earlier records.

**Capture:** Sanitized column layout, reconciliation rule and approval for amendments. **Trace:** UC-01, RF-01, D-01.

### INT-02 — Planning engineer

1. Show how you turn one budget item into a field assignment. Who gets the assignment, and how do they learn about changes?
2. Describe a dependency that blocked a service and a case where two crews competed for the same slot. What did you change and who approved it?
3. Show what counts as a released service eligible for a field diary.

**Capture:** One planned service, one exception and the field handoff. **Trace:** UC-03, RF-03.

### INT-03 — Field collaborator or site lead

1. Open a typical day. Show how you find your job and record the service, quantity, photo and any interruption.
2. What do you do if a photo fails to upload, there is no signal, or a colleague already recorded the same service?
3. What feedback tells you the office received the entry, and how do you correct a rejected entry?

**Capture:** Minimum evidence, retry expectations and correction handoff. **Trace:** UC-02, UC-04, RF-02, RF-04, D-02, D-03.

### INT-04 — Measurement reviewer and engineering approver

1. Show how you review evidence, close the diary and determine the cumulative percentage for one item.
2. Walk through a late correction after a report was issued. Who can authorize it, and which records must be preserved?
3. Reconcile a report with the budget and diary. Which fields and totals determine acceptance?

**Capture:** Closure authority, calculation example, reporting period and correction path. **Trace:** UC-05, UC-06, RF-05 through RF-07, D-04, D-05.

### INT-05 — Administration and IT

1. Show how access is granted, limited to a job and revoked. What should happen to sessions that are already active?
2. Which device or server owns the official record? Show how you would verify the same data on a second device.
3. Describe the last restore or walk through the expected recovery. Which roles can read, export or delete field photos and identity data?

**Capture:** Role matrix, revocation timing, data ownership and restore evidence. **Trace:** UC-02, UC-07, RNF-01 through RNF-03, D-02, D-06.

### INT-06 — Procurement, stores, finance and HR

Interview each role separately. Trace the role’s part in a recent request or record, the handoff to the next role, and a failed or delayed handoff. Ask which existing system owns the record, which fields can be shared and whether the pilot needs the workflow.

**Capture:** One handoff and one exception per role. **Trace:** D-07. Create a use case after the office confirms scope and ownership.
