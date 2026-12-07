# Pilot acceptance script

**Status:** Proposed scenarios. Results pending. Run the scenarios in the office’s intended desktop and field deployments with the approved access matrix. Record application revision, device, role, timestamp, evidence reference and observed result for each run.

## Synthetic fixture

Create Job A with a budget of R$ 100,000 and Job B for the access test. Assign a field collaborator to Job A only. Create distinct administrator and measurement reviewer accounts under the approved role model. Use test identities and test photos.

| Job A item | Budget | Official cumulative progress | Expected executed value |
|---|---:|---:|---:|
| Foundation | R$ 60,000 | 50.00% | R$ 30,000 |
| Structure | R$ 40,000 | 25.00% | R$ 10,000 |
| Job total | R$ 100,000 | 40.00% weighted | R$ 40,000 |

## Execute the operational workflow

| Case and trace | Action | Expected observation |
|---|---|---|
| AT-01 · RF-01 | Create Job A on desktop. Import the fixture and open the items view. Repeat in a test job with a duplicate code and invalid amount. | Job A shows two items and the expected total. Error details identify invalid rows and the invalid run leaves the committed data intact. |
| AT-02 · RF-02, RNF-02 | Sign in as the field user. Open Job A. Try Job B through navigation and a direct link or request. Revoke access and repeat under the agreed session rule. | Allowed actions are usable before revocation. Restricted data and actions are denied. Revocation takes effect as agreed. |
| AT-03 · RF-03, RF-04 | Assign both services for a test day on desktop. In the field app, open the day and submit a diary with progress and a test photo per service. | The reviewer sees both submissions on the correct day with identifying details and each photo on the corresponding service. |
| AT-04 · RF-05, RF-06 | Try officialization with the diary open and from an unauthorized account. As reviewer, close the diary and officialize both items. Retry the same action with the original values. | Invalid actions leave the official ledger unchanged. Successful actions match the fixture and preserve provenance. The retry creates no duplicate official effect. |
| AT-05 · RF-05, RF-06 | Follow the approved correction process to revise Foundation to 60%. Compare ledger history and current report. | History retains the initial measurement and correction reason. Current executed value is R$ 46,000 and current job progress is 46.00%. |
| AT-06 · RF-07, RNF-01 | Issue the period report. Restart the desktop and reopen the job from a second authorized device. | Export reconciles with the ledger. Both sessions show the same official values, diary and evidence under the agreed persistence model. |
| AT-07 · RF-04, RNF-01 | Interrupt the connection during a photo submission and reconnect. Follow the product’s visible recovery path. | Status is clear to the field user. Recovery follows D-03 and preserves one complete record or reports the failed attempt. |
| AT-08 · RNF-03 | Restore the test job from backup in an isolated environment. | Job, official ledger and diary evidence reconcile within the limits agreed in D-06. |

## File administration and automation

Run AF-01 through AF-04 from [file administration and automation](06-files-and-automation.md) using the same evidence and result format.

## Record the outcome

| Case | Revision, device and role | Expected and observed result | Evidence or issue | Result and owner |
|---|---|---|---|---|
| | | | | |

Use **Passed**, **Failed** or **Blocked**. Record the cause and retry date for any blocked case. The sponsor and engineering reviewer approve the pilot after required scenarios pass and open exceptions have a documented disposition. Store completed reports and attachments in the restricted office workspace.
