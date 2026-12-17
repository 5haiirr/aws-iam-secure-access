# AWS IAM Secure Access

A hands-on AWS Cloud Engineering lab that demonstrates least-privilege access to company reports and separation of fictional payroll data. IAM users inherit group permissions, and an EC2 workload accesses S3 through a role rather than manually configured access keys.

## Architecture

![AWS IAM and EC2-to-S3 architecture](architecture/architecture.png)

**Region:** Europe (Stockholm), eu-north-1. IAM is a global service.

## Objectives

- Define scoped customer-managed IAM policies for two teams.
- Use an explicit deny on the payroll bucket and its objects.
- Give an EC2 workload read-only access to reports through an instance profile.
- Verify policy decisions and live workload access; troubleshoot access and connectivity.

## Access design

| Identity | List reports | Read reports | Upload reports | Delete reports | Payroll objects |
|---|---|---|---|---|---|
| Developer | Allow | Allow | Allow | Implicit deny | Explicit deny |
| Analyst | Allow | Allow | Implicit deny | Implicit deny | Explicit deny |
| EC2 role | Allow | Allow | Implicit deny | Implicit deny | Explicit deny |

This table describes the intended IAM design, not a guarantee that every combination has been tested or that organization-level controls permit it. See [test results](tests/test-results.md) for the observed outcomes.

## Implementation

1. Created two general-purpose S3 buckets, `kh-company-reports-2026` and `kh-company-payroll-2026`, with fictional files. Intended settings: block public access, ACLs disabled, SSE-S3. Project tags: `Project=secure-company`, `Environment=training`.
2. Created IAM users `kh-developer` and `kh-analyst` and assigned them to `KH-Developers` and `KH-Analysts`, respectively.
3. Created and attached customer-managed policies for the two groups. The shared payroll deny targets both the bucket ARN and its objects.
4. Evaluated selected permissions with IAM Policy Simulator.
5. Created `KH-EC2-Reports-Role` with scoped read permissions and the payroll deny, and associated it with the `KH-Reports-Server` EC2 instance.
6. Used EC2 Instance Connect (temporary SSH authentication), restricting inbound SSH to the regional service prefix list after correcting the security group. The AWS CLI on the instance used the associated assumed role to access S3.

## Policy files

| File | Purpose |
|---|---|
| [developers-policy.json](policies/developers-policy.json) | List, read and upload reports |
| [analysts-policy.json](policies/analysts-policy.json) | List and read reports |
| [deny-payroll.json](policies/deny-payroll.json) | Explicit deny on the payroll bucket and objects |
| [ec2-reports-policy.json](policies/ec2-reports-policy.json) | Workload read-only access |
| [ec2-trust-policy.json](policies/ec2-trust-policy.json) | EC2 service trust policy |

The EC2 permissions policy was supplied as a non-empty JSON file. The other policy documents were reconstructed from the configuration used in the training walkthrough; they are not direct exports from AWS. For reuse, substitute your own bucket names before applying.

## Verification

[Full test results](tests/test-results.md)

| Evidence | Screenshot |
|---|---|
| S3 buckets | [Bucket list](screenshots/s3-buckets.png) |
| IAM users and groups | [Users](screenshots/iam-users.png) · [Groups](screenshots/iam-groups.png) |
| Group policies | [Developers](screenshots/developers-permissions.png) · [Analysts](screenshots/analysts-permissions.png) |
| Payroll guardrail | [Attached entities](screenshots/deny-payroll-attached.png) |
| Policy simulator | [Developer reports](screenshots/developer-reports-test.png) · [Analyst payroll](screenshots/analyst-payroll-test.png) |
| EC2 configuration | [Role permissions](screenshots/ec2-role-permissions.png) · [Instance association](screenshots/ec2-instance-role.png) |
| Live tests | [EC2 CLI output](screenshots/ec2-access-tests.png) |

Screenshots were captured at different stages and redact account identifiers, IP addresses and unrelated resources. The EC2 security screenshot predates the SSH prefix-list correction.

## Troubleshooting

- **Denied by AWS Organizations:** The simulator initially denied all tested requests. Specifying the object ARN and excluding SCP evaluation in the simulator allowed the IAM policies to be tested in isolation. The actual organization controls were not changed, and the exact cause within the organization policy was not identified.
- **Security group source type:** AWS would not change an existing IPv4 CIDR rule to a prefix list. Replacing the old SSH rule with a new SSH rule targeting the Stockholm EC2 Instance Connect managed prefix list resolved the connection issue.
- **AccessDenied on PutObject:** Expected: no identity-based policy grants the EC2 role write access.
- **403 on payroll download:** Expected denial. The CLI reported a forbidden HeadObject operation; the response alone does not prove which policy caused the denial.

## Cleanup

After collecting evidence, stop the project EC2 instance. When no longer needed, terminate it and confirm its EBS root volume is removed. Remove the project-specific security group if unused, detach and delete the project role and policies, delete the project users and groups, and empty and delete only the two project buckets. Keep previous training resources untouched. Check Billing for remaining charges. Cleanup is a recommended follow-up, not verified in this repository.

## Lessons learned

- Scope bucket-level operations to bucket ARNs and object-level operations to object ARNs.
- Explicit denies override applicable allows; missing allows result in implicit deny.
- SCPs restrict permissions but do not grant them.
- Separate trust from permissions and prefer temporary workload credentials.
- Distinguish policy simulation from successful real service calls.

This is a learning project, not a production deployment. In production, prefer federated human access rather than long-lived IAM user credentials.
