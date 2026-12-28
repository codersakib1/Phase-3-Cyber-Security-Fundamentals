# FinTech SaaS Application Threat Model & Security Governance Package

**Phase 3: Cyber Security Fundamentals** | Author: [codersakib1](https://github.com/codersakib1) | Version 1.0

A design-stage security review of **LedgerLoom**, a fictional multi-tenant SaaS platform that small businesses use to send invoices, collect card payments and pay suppliers. It covers the architecture, the 12 threats that matter most, who may access what, and how each risk is owned and tracked.

> LedgerLoom, its data and its risk statuses are invented for this project. Nothing here describes a real company or a deployed system.

## Executive takeaway

**The largest risks are about identity and authorization, not infrastructure.** Two of the 12 threats rate Critical before controls:

1. **Cross-tenant data access (T-07):** one missing ownership check in the API could expose another customer's financial records.
2. **Customer account takeover (T-01):** reused passwords are attacked constantly, and an account here can move money.

| Rating | Before controls | After all planned controls |
|---|---:|---:|
| Critical | 2 | 0 |
| High | 8 | 2 |
| Medium | 2 | 8 |
| Low | 0 | 2 |

Two risks stay High even after treatment: **cross-tenant access (R-07)** and **software supply chain compromise (R-04)**. Their likelihood falls, but a single success would still be severe. They need formal acceptance by the CISO and a quarterly review, not a "closed" label.

**What I would fund first**

| Order | Action | Risks reduced |
|---:|---|---|
| 1 | Enforce tenant isolation in both the API and the database, with automated cross-tenant tests | R-07 |
| 2 | Require phishing-resistant or app-based MFA, with step-up for money movement | R-01, R-03 |
| 3 | Require a second approver and a 24-hour hold on new payout destinations | R-03 |
| 4 | Lock down the build pipeline: short-lived credentials, signed images, reviewed changes | R-04 |
| 5 | Block server-side requests to internal addresses and test backup restores | R-12, R-10 |

## Repository structure

```text
Phase-3-Cyber-Security-Fundamentals/
├── README.md                      # Scope, assumptions, executive takeaway
└── docs/
    ├── architecture-overview.md   # Data flows, trust boundaries, data classification
    ├── stride-threat-model.md     # 12 scored threats with mitigations and tests
    ├── iam-rbac-matrix.md         # Least-privilege roles and sample policies
    └── risk-register.csv          # Owned, trackable risk register
```

**Short on time?** Read the takeaway above, then threat T-07 in the [threat model](docs/stride-threat-model.md).

## Scope

| In scope | Out of scope |
|---|---|
| Customer web app and REST API | Payment processor's internal systems |
| Background worker and queue | KYC provider's internal systems |
| PostgreSQL database and document storage | Employee laptops and office network |
| Customer and workforce identity | Native mobile apps |
| CI/CD pipeline and cloud configuration | Physical security of cloud data centers |
| Inbound and outbound webhooks | Fraud analytics and credit decisions |

## Architecture assumptions

| # | Assumption | If it is wrong |
|---|---|---|
| A1 | Hosted on AWS, with separate accounts for production, non-production and log archive | Blast radius grows; re-score T-06 and T-10 |
| A2 | Tenants share one PostgreSQL database, separated by `tenant_id` | Isolation controls for T-07 change |
| A3 | Card data goes directly from the browser to the processor's hosted fields; LedgerLoom stores only tokens | PCI DSS scope expands significantly |
| A4 | The payment processor executes payouts; LedgerLoom sends instructions and keeps the ledger | Payout and settlement threats must be added |
| A5 | Customers sign in through a managed OpenID Connect (OIDC) provider; staff use separate workforce SSO | Re-score T-01 and T-11 |
| A6 | TLS, managed patching and encryption at rest are already in place | Every "before controls" score rises |

## Method

1. Map components, data flows and trust boundaries.
2. Apply STRIDE to each boundary crossing and shortlist the 12 most relevant threats.
3. Score each threat: **Likelihood (1–5) × Impact (1–5)**.
4. Select controls and define a test that would prove each one works.
5. Re-score, then assign an owner and status in the risk register.

Scores are qualitative judgments used to set priority. They are not loss forecasts or breach probabilities.

**Register statuses (simulated):** *Open* means not started, *In Progress* means partly in place, and *Mitigated* means controls are in place and tested. Until a risk is Mitigated, treat its inherent score as the current one.

## Skills demonstrated

| Skill | Evidence |
|---|---|
| Threat modeling (STRIDE) | [stride-threat-model.md](docs/stride-threat-model.md) |
| Cloud and API security architecture | [architecture-overview.md](docs/architecture-overview.md) |
| Identity, least privilege, separation of duties | [iam-rbac-matrix.md](docs/iam-rbac-matrix.md) |
| Governance and risk management | [risk-register.csv](docs/risk-register.csv) |

Reference frameworks: STRIDE, OWASP API Security Top 10 (2023) and NIST Cybersecurity Framework 2.0. The mappings are my own interpretation and do not claim compliance or certification.

## Limitations

- This is a paper review. No code was tested and no environment was deployed.
- Residual scores are **targets**. They apply only once a control is in place and its test passes.
- Legal retention periods and PCI DSS scope need confirmation from counsel and a qualified assessor.

**Next step:** build a small API with PostgreSQL row-level security and run the T-07 cross-tenant tests in CI, turning the top risk's control into working evidence.
