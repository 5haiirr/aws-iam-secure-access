# Security test results

## 1. IAM Policy Simulator

Organization SCP evaluation was excluded for the isolated IAM tests. No actual S3 requests were performed by the simulator.

| Identity | Resource | Action | Expected | Observed / evidence | Status |
|---|---|---|---|---|---|
| Developer | report.txt | GetObject | Allow | Allowed | PASS |
| Developer | report.txt | PutObject | Allow | Allowed | PASS |
| Developer | report.txt | DeleteObject | Implicit deny | Implicit deny | PASS |
| Developer | salaries.txt | GetObject, PutObject, DeleteObject | Explicit deny | Completion reported by learner; no screenshot | Reported, not independently verified |
| Analyst | report.txt | GetObject | Allow | Not tested | Expected only |
| Analyst | report.txt | PutObject | Implicit deny | Not tested | Expected only |
| Analyst | report.txt | DeleteObject | Implicit deny | Not tested | Expected only |
| Analyst | salaries.txt | GetObject | Explicit deny | Explicit deny | PASS |
| Analyst | salaries.txt | PutObject | Explicit deny | Explicit deny | PASS |
| Analyst | salaries.txt | DeleteObject | Explicit deny | Explicit deny | PASS |

Evidence: [developer reports](../screenshots/developer-reports-test.png) and [analyst payroll](../screenshots/analyst-payroll-test.png).

## 2. Live EC2 tests

Run inside the EC2 instance, not CloudShell.

| Test | Expected | Observed | Status |
|---|---|---|---|
| STS identity | KH-EC2-Reports-Role assumed role | Matching ARN | PASS |
| List reports | Allowed | report.txt listed | PASS |
| Download report | Allowed | Download succeeded | PASS |
| Read local report | Fictional report contents | Contents printed | PASS |
| Upload test file | Denied | AccessDenied: no identity-based allow for s3:PutObject | PASS |
| Download payroll | Denied | 403 Forbidden on HeadObject | PASS |

Evidence: [EC2 access tests](../screenshots/ec2-access-tests.png).

Commands:

```bash
aws sts get-caller-identity
aws s3 ls s3://kh-company-reports-2026
aws s3 cp s3://kh-company-reports-2026/report.txt /tmp/report.txt
cat /tmp/report.txt
aws s3 cp /tmp/report.txt s3://kh-company-reports-2026/test-upload.txt
aws s3 cp s3://kh-company-payroll-2026/salaries.txt /tmp/salaries.txt
```

The payroll test confirms access was blocked, not the specific cause of the 403. All six live checks shown in the screenshot produced their expected outcomes.
