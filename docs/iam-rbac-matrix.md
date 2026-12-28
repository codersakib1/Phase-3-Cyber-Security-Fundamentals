# IAM and RBAC Matrix

Who can do what in LedgerLoom (fictional), and the safeguards around it. Anything not explicitly allowed is denied.

## Principles

1. **Least privilege:** each role gets only what its daily work needs.
2. **Separation of duties:** no one person can both request and approve a sensitive action.
3. **No standing production access:** elevated access is temporary, approved and logged.
4. **Admin is not superuser:** administrators run the platform but cannot move customer money or erase evidence.

## Roles

| Role | Who | Identity source | Scope |
|---|---|---|---|
| **User** | Customer employee | Customer OIDC provider, MFA | Own tenant only |
| **Support** | Customer support agent | Workforce SSO, phishing-resistant MFA | Masked data for an assigned ticket |
| **Developer** | Product engineer | Workforce SSO, phishing-resistant MFA | Code and non-production |
| **Admin** | Platform operations | Workforce SSO, phishing-resistant MFA | Platform configuration, temporary elevation |
| **Auditor** | Internal or external auditor | Workforce SSO, phishing-resistant MFA | Read-only evidence, time-limited |

Within each tenant, "User" is refined by three permissions: **owner** (manage members and payout destinations), **creator** (invoices and payouts) and **approver** (approve payouts).

## Access matrix

**Key:** C = create, R = read, U = update, D = delete, A = approve, — = no access. Numbers refer to the conditions below.

| Resource or action | User | Support | Developer | Admin | Auditor |
|---|---|---|---|---|---|
| **Customer data** | | | | | |
| Invoices | C R U ¹ | R ² | — | — | R ² |
| Ledger entries | R ¹ | R ² | — | — | R ² |
| KYC documents | C ¹ | — | — | — | — |
| KYC decision status | R ¹ | R ² | — | — | R |
| **Money movement** | | | | | |
| Create payout | C ³ | — | — | — | — |
| Approve payout | A ³ ⁴ | — | — | — | — |
| Payout destinations | C R U ³ ⁵ | R ² | — | — | R ² |
| **Accounts** | | | | | |
| Tenant members | C R U D ¹ | R ² | — | — | R |
| Reset a customer's MFA | — | C (request) ⁴ | — | A ⁴ | R |
| Suspend a tenant | — | C (request) ⁴ | — | A ⁴ | R |
| Staff roles | — | — | — | C R U D ⁴ | R |
| **Engineering and platform** | | | | | |
| Source code | — | — | C R U ⁴ | R | R |
| Production deployment | — | — | C A ⁴ | R | R |
| Production infrastructure | — | — | R | R U ⁶ | R |
| Production database (direct) | — | — | — | R U ⁷ | — |
| Production secrets | — | — | — | U (rotate only) ⁶ | R (metadata only) |
| **Evidence** | | | | | |
| Application logs (redacted) | — | — | R | R | R |
| Audit logs | R ¹ | — | — | R | R |

**Conditions**

| # | Condition |
|---|---|
| 1 | Own tenant only, subject to the owner, creator or approver permission. Invoices are voided, never deleted. |
| 2 | Sensitive fields masked. Support also needs an assigned ticket and a 30-minute session. |
| 3 | Fresh MFA required. |
| 4 | A second person must approve; nobody can approve their own request. |
| 5 | Tenant owner only. New or changed destinations are held for 24 hours. |
| 6 | Temporary elevation of up to 1 hour, through reviewed infrastructure code where possible. |
| 7 | Break-glass emergency only; see below. |

No role can edit or delete audit logs or ledger entries. Ledger corrections are posted as reversing entries by the API service.

## Conflicting access

| Never combine | Reason |
|---|---|
| Payout creator and approver, for the same payout | Prevents one-person payment fraud |
| Change author and sole reviewer | Prevents unreviewed code reaching production |
| Admin and Auditor | Auditors must not review their own activity |
| Admin and log archive management | Prevents removal of evidence |

The log archive account is managed by the Security team outside these five roles.

## Break-glass access

1. An on-call Admin opens an incident ticket and states the reason.
2. A second Admin or the Security lead approves.
3. Access lasts 1 hour, with every session recorded.
4. Security is alerted immediately and reviews the session within 1 business day.
5. Any credentials exposed during the session are rotated.

## Access lifecycle

| Event | Requirement |
|---|---|
| Joiner | Role assigned from HR record with manager approval |
| Mover | Old access removed before or when new access starts |
| Leaver | SSO disabled and sessions revoked within 1 hour |
| Review | Privileged roles quarterly; all staff roles every 6 months |
| Auditor access | Expires automatically at the end of the engagement |

## Sample policies

These examples show how the matrix becomes enforceable. Account IDs and names are placeholders; test in a sandbox before use.

### API service role

The API can sign uploads for identity documents but cannot read them back.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "UploadKycDocumentsOnly",
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::ledgerloom-prod-kyc/uploads/*"
    },
    {
      "Sid": "EncryptKycUploads",
      "Effect": "Allow",
      "Action": "kms:GenerateDataKey",
      "Resource": "arn:aws:kms:us-east-1:111122223333:key/EXAMPLE-KYC-KEY-ID",
      "Condition": {
        "StringEquals": { "kms:ViaService": "s3.us-east-1.amazonaws.com" }
      }
    },
    {
      "Sid": "QueueJobs",
      "Effect": "Allow",
      "Action": "sqs:SendMessage",
      "Resource": "arn:aws:sqs:us-east-1:111122223333:ledgerloom-prod-jobs"
    },
    {
      "Sid": "ReadOwnDatabaseSecret",
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:us-east-1:111122223333:secret:prod/api/database-*"
    }
  ]
}
```

### Organization guardrail

This service control policy stops even production administrators from disabling CloudTrail. It does not apply to the AWS Organizations management account, so that account needs its own strict access controls.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectCloudTrail",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:UpdateTrail",
        "cloudtrail:PutEventSelectors"
      ],
      "Resource": "*"
    }
  ]
}
```

### Database tenant isolation

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON invoices
  USING (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid);

-- Per request, inside a transaction, using the tenant from the verified token:
-- SELECT set_config('app.tenant_id', $1, true);
```

If no tenant is set, the query returns no rows. The application's database role must not be a superuser or have `BYPASSRLS`, because either would skip the policy.

## Access tests

| Test | Expected result |
|---|---|
| User requests another tenant's invoice | `404` |
| Payout creator approves their own payout | `403` |
| Support changes a payout destination | `403` |
| Developer connects to the production database | Denied and alerted |
| Admin assigns a role to themselves | Denied and alerted |
| Admin stops CloudTrail | Denied and alerted |
| Auditor modifies any record | `403` |
