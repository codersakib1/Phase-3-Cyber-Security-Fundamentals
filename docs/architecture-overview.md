# Architecture Overview

LedgerLoom (fictional) is a multi-tenant invoicing and payments platform. This document shows where data moves, where trust changes, and how sensitive each type of data is.

## Components

| ID | Component | Technology | Purpose |
|---|---|---|---|
| C1 | Edge | CloudFront, AWS WAF | Serves the web app; filters and rate-limits traffic |
| C2 | API service | Load balancer, ECS Fargate | Business logic, authorization, ledger writes |
| C3 | Worker | ECS Fargate | Runs payouts and KYC checks; customer webhooks run as a separate, isolated service |
| C4 | Queue | Amazon SQS | Separates slow or external work from API requests |
| C5 | Database | RDS for PostgreSQL, Multi-AZ | Tenants, invoices, payouts, ledger |
| C6 | Document store | Amazon S3, KMS key | Identity (KYC) documents |
| C7 | Secrets | AWS Secrets Manager | Database and partner API credentials |
| C8 | Log archive | S3 Object Lock, separate AWS account | Tamper-resistant audit records |
| C9 | Staff console | Separate app behind workforce SSO | Support and administration |
| C10 | CI/CD | GitHub Actions, Amazon ECR | Builds, scans, signs and deploys |

## Data flow diagram

GitHub renders this Mermaid text as a diagram. Labels such as `F1` match the flow table below.

```mermaid
flowchart TB
    subgraph TB1["TB1: Internet (untrusted)"]
        U["Customer browser"]
        CW["Customer webhook endpoint"]
    end

    subgraph TB5["TB5: Third parties"]
        IDP["Customer OIDC provider"]
        PSP["Payment processor"]
        KYC["KYC provider"]
    end

    subgraph TB2["TB2: Edge"]
        EDGE["C1 CloudFront + WAF"]
    end

    subgraph TB3["TB3: Application (private subnets)"]
        API["C2 API service"]
        Q["C4 SQS queue"]
        W["C3 Worker"]
    end

    subgraph TB4["TB4: Data (restricted)"]
        DB[("C5 PostgreSQL")]
        S3[("C6 KYC documents")]
        SM["C7 Secrets Manager"]
    end

    subgraph TB6["TB6: Workforce and delivery"]
        ST["Staff via SSO + MFA"]
        CON["C9 Staff console"]
        CI["C10 CI/CD"]
    end

    subgraph TB7["TB7: Log archive account"]
        LOG[("C8 Immutable logs")]
    end

    U -->|"F1 sign-in"| IDP
    U -->|"F2 HTTPS + token"| EDGE
    EDGE -->|"F3 filtered requests"| API
    U -->|"F4 card data, hosted fields"| PSP
    U -->|"F5 presigned upload"| S3
    API -->|"F6 tenant-scoped SQL"| DB
    API -->|"F7 jobs"| Q
    Q --> W
    W -->|"F8 payout instructions"| PSP
    PSP -->|"F9 signed webhooks"| EDGE
    W -->|"F10 identity checks"| KYC
    W -->|"F11 event webhooks"| CW
    ST --> CON
    CON -->|"F12 scoped admin API"| API
    CI -->|"F13 signed images"| API
    API -->|"F14 audit events"| LOG
    W -->|"F14 audit events"| LOG
    API -.->|"F15 runtime secrets"| SM
    W -.->|"F15 runtime secrets"| SM
    W -->|"F16 read documents"| S3
    W -->|"F17 status updates"| DB
```

## Data flows and controls

| Flow | From → to | Data | Boundary | Key control | Threats |
|---|---|---|---|---|---|
| F1 | Browser → OIDC provider | Credentials, MFA | TB1 → TB5 | MFA, breached-password checks | T-01 |
| F2 | Browser → edge | Access token, business data | TB1 → TB2 | TLS 1.2+, WAF, rate limits | T-01, T-09 |
| F3 | Edge → API | Filtered requests | TB2 → TB3 | Origin accepts edge traffic only; API validates every token | T-03, T-07, T-09 |
| F4 | Browser → processor | Card number | TB1 → TB5 | Hosted fields; card data bypasses LedgerLoom | Reduces PCI scope |
| F5 | Browser → S3 | Identity documents | TB1 → TB4 | Single-object presigned URL, 5-minute expiry | T-08 |
| F6 | API → database | Tenant records, ledger | TB3 → TB4 | Row-level security, limited DB role | T-07, T-10 |
| F7 | API → queue → worker | Record IDs only | Within TB3 | Encrypted queue, no sensitive payloads | T-03 |
| F8 | Worker → processor | Payout token, amount | TB3 → TB5 | Idempotency key, approval check | T-03, T-05 |
| F9 | Processor → edge → API | Payment status | TB5 → TB2 → TB3 | Signature, timestamp, event ID check | T-02 |
| F10 | Worker → KYC provider | Identity data | TB3 → TB5 | Minimum fields, contract terms | T-08 |
| F11 | Worker → customer endpoint | Event notification | TB3 → TB1 | Egress proxy blocks internal addresses | T-12 |
| F12 | Staff console → API | Masked customer data | TB6 → TB3 | SSO, just-in-time access, full audit | T-11 |
| F13 | CI/CD → API runtime | Container image | TB6 → TB3 | Short-lived credentials, signature check | T-04 |
| F14 | API, worker → log archive | Audit events | TB3 → TB7 | Write-only access, Object Lock | T-05, T-06 |
| F15 | Secrets Manager → API, worker | Credentials | TB4 → TB3 | Per-service role, rotation | T-04, T-12 |
| F16 | S3 → worker | Identity documents | TB4 → TB3 | Worker role only, malware scan first | T-08 |
| F17 | Worker → database | Payout and KYC status | TB3 → TB4 | Separate DB role, row-level security | T-03, T-07 |

## Trust boundaries

| ID | Boundary | Why trust changes | Rule at the boundary |
|---|---|---|---|
| TB1 | Internet | Anyone can send anything | Treat all input as hostile, including from signed-in users |
| TB2 | Edge | Traffic is filtered but not yet trusted | Passing the WAF never replaces authorization |
| TB3 | Application | Code runs with cloud permissions | One least-privilege role per service |
| TB4 | Data | Holds the most valuable assets | No public route; access from named service roles only |
| TB5 | Third parties | Outside LedgerLoom's control | Verify signatures, share minimum data, plan for outage |
| TB6 | Workforce and delivery | Staff and pipelines hold elevated power | SSO, MFA, temporary access, peer review |
| TB7 | Log archive | Must survive a production compromise | Production can add records but not change or delete them |

## Data classification

| Class | Examples | Storage | Required handling |
|---|---|---|---|
| **Restricted** | KYC documents, API secrets, payout tokens | C5, C6, C7 | Dedicated KMS keys, named service roles, never logged, all access audited |
| **Confidential** | Names, emails, invoices, ledger entries, bank account last four digits | C5 | Encryption, tenant isolation, masked for staff |
| **Internal** | Redacted app logs, architecture documents, configuration | Logging tools, repository | Staff only, no secrets or personal data |
| **Public** | Marketing pages, public API documentation | C1 | Integrity protection and change review |

Audit logs are handled as Confidential and kept in C8. Full card numbers are **prohibited**: they must not be stored, processed or logged by LedgerLoom.

Retention periods should be set with legal counsel, since financial-record and identity-verification rules differ by country.

## Design decisions and trade-offs

| Decision | Benefit | Cost accepted |
|---|---|---|
| Shared database with row-level security, not one database per tenant | Lower cost and simpler operations | A policy error could affect many tenants, so R-07 stays High |
| Hosted payment fields | Card data stays out of the platform | Less control over checkout; reliance on the processor |
| Separate log archive account | Evidence survives a production compromise | Extra account and storage to manage |
| Hold on new payout destinations | Time to detect fraud before money leaves | Delays some legitimate first payouts |
