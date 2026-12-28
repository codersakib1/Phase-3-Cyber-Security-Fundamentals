# STRIDE Threat Model

Twelve prioritized threats to LedgerLoom (fictional), two per STRIDE category. Component and flow IDs refer to the [architecture overview](architecture-overview.md).

## Scoring

**Risk score = Likelihood × Impact**

| Value | Likelihood | Impact |
|---:|---|---|
| 1 | Rare: needs unusual access or several failures | Negligible |
| 2 | Unlikely: possible, but difficult | Minor: brief disruption, one customer |
| 3 | Possible: known technique, realistic weakness | Moderate: several customers or hours of disruption |
| 4 | Likely: common and easy to attempt | Major: financial loss or sensitive data exposure |
| 5 | Almost certain: attempted continuously | Severe: many tenants, large loss or regulatory action |

| Score | 1–4 | 5–9 | 10–16 | 17–25 |
|---|---|---|---|---|
| **Rating** | Low | Medium | High | Critical |

Inherent scores assume baseline TLS, patching and encryption at rest, but none of the controls listed below. Residual scores are targets that apply once those controls are in place and tested.

## Threat summary

| ID | STRIDE | Threat | Component | L | I | Score | Rating | Residual (L×I) |
|---|---|---|---|---:|---:|---:|---|---|
| T-01 | Spoofing | Customer account takeover by credential stuffing | OIDC provider, C2 | 5 | 4 | 20 | Critical | 2×4 = 8 Medium |
| T-02 | Spoofing | Forged payment processor webhook | C2 | 2 | 4 | 8 | Medium | 1×4 = 4 Low |
| T-03 | Tampering | Payout destination or amount changed through the API | C2, C5 | 3 | 5 | 15 | High | 1×5 = 5 Medium |
| T-04 | Tampering | Malicious code introduced through the supply chain | C10 | 3 | 5 | 15 | High | 2×5 = 10 High |
| T-05 | Repudiation | Customer disputes authorizing a payout | C2, C8 | 3 | 3 | 9 | Medium | 2×2 = 4 Low |
| T-06 | Repudiation | Privileged insider alters or deletes audit logs | C8 | 2 | 5 | 10 | High | 1×5 = 5 Medium |
| T-07 | Information disclosure | Cross-tenant data access through a missing ownership check | C2, C5 | 4 | 5 | 20 | Critical | 2×5 = 10 High |
| T-08 | Information disclosure | Identity documents exposed from storage | C6 | 3 | 5 | 15 | High | 1×5 = 5 Medium |
| T-09 | Denial of service | API exhausted by request floods or expensive queries | C1, C2, C5 | 4 | 3 | 12 | High | 2×3 = 6 Medium |
| T-10 | Denial of service | Database and backups destroyed or encrypted | C5 | 2 | 5 | 10 | High | 2×3 = 6 Medium |
| T-11 | Elevation of privilege | Support access misused to act as a customer | C9 | 3 | 4 | 12 | High | 2×3 = 6 Medium |
| T-12 | Elevation of privilege | Webhook feature abused to steal cloud credentials (SSRF) | C3 | 3 | 5 | 15 | High | 2×3 = 6 Medium |

## Threat details and mitigation controls

### Spoofing

#### T-01: Customer account takeover | Critical (20)

**Scenario:** An attacker replays passwords leaked from other sites, signs in as a finance manager, and tries to redirect a payout.

**Controls**
- Require MFA for every user; offer passkeys and avoid SMS where possible.
- Reject known-breached passwords and rate-limit by account, IP and device.
- Require fresh MFA before payouts or changes to security settings.
- Use short-lived access tokens, rotate refresh tokens, and notify users of new devices.

**Verify:** A replay of test credentials is throttled and alerts within 5 minutes. A stolen password alone cannot create a payout.

#### T-02: Forged processor webhook | Medium (8)

**Scenario:** An attacker posts a fake "payment succeeded" event so an unpaid invoice is marked paid.

**Controls**
- Verify the processor's signature over the raw request body.
- Reject events outside a 5-minute window and ignore repeated event IDs.
- Confirm status with the processor's API before posting high-value ledger entries.

**Verify:** Unsigned, altered, expired and replayed events all leave the ledger unchanged.

### Tampering

#### T-03: Payout manipulation | High (15)

**Scenario:** A user adds unexpected fields such as `status` or `destination_id` to an API request, or a compromised account swaps the supplier's bank details.

**Controls**
- Accept only allow-listed fields; set status and tenant on the server.
- Require a different user in the same tenant to approve each payout.
- Bind the approval to the exact amount and destination; any change cancels it.
- Hold new payout destinations for 24 hours and notify all tenant owners.

**Verify:** Extra fields are rejected, creators cannot approve their own payouts, and an edited payout returns to pending.

#### T-04: Supply chain compromise | High (15)

**Scenario:** A malicious dependency or compromised CI action adds code that steals secrets from production.

**Controls**
- Pin dependencies and CI actions; scan dependencies, code and images.
- Require peer review and protected branches.
- Use OIDC federation for deployments instead of stored cloud keys.
- Sign images and block unsigned ones at deployment.

**Verify:** An unsigned image fails to deploy, and an unreviewed change cannot reach the main branch.

**Residual note:** Scanning cannot reliably catch a new malicious release from a trusted maintainer, so this stays High.

### Repudiation

#### T-05: Disputed payout authorization | Medium (9)

**Scenario:** A customer claims they never approved a payout, and the platform cannot show who did.

**Controls**
- Record user, tenant, MFA method, time, IP, amount, destination and request ID for each action.
- Log creation and approval as separate events.
- Send confirmations to the creator, approver and tenant owner.

**Verify:** An analyst can reconstruct a sample payout end to end from logs alone.

#### T-06: Audit log tampering | High (10)

**Scenario:** An administrator misuses privileged access, then disables logging or deletes the evidence.

**Controls**
- Store logs in a separate account using S3 Object Lock in compliance mode.
- Give production services write-only access.
- Use organization policy to block disabling of CloudTrail.
- Alert on logging changes and gaps, and route alerts outside the admin team.

**Verify:** A production administrator's attempts to delete a log or stop CloudTrail are denied and generate an alert.

### Information disclosure

#### T-07: Cross-tenant data access | Critical (20)

**Scenario:** A signed-in user changes `/v1/invoices/{id}` to an ID owned by another business. The API checks that the user is signed in, but not that the invoice belongs to them.

**Controls**
- Take the tenant from the verified token, never from client input.
- Apply one central authorization check to every endpoint and deny by default.
- Enforce PostgreSQL row-level security as a second, independent layer.
- Run cross-tenant tests on every endpoint in CI; alert on repeated denied lookups.

**Verify:** Tenant A receives `404` for every Tenant B object, for read, update, delete, search and export. Tests still pass when the application-level filter is deliberately removed.

**Residual note:** Tenants share a database, so a rare failure would still have severe impact. This stays High.

#### T-08: Identity documents exposed | High (15)

**Scenario:** A storage misconfiguration or a leaked long-lived link exposes customers' identity documents.

**Controls**
- Enable S3 Block Public Access at account level.
- Use random object names and single-object links that expire after 5 minutes.
- Encrypt with a dedicated KMS key usable only by the document workflow.
- Scan for malware and delete documents when the approved retention period ends.

**Verify:** Anonymous, expired-link and wrong-role requests are denied. A public bucket policy is blocked.

### Denial of service

#### T-09: API resource exhaustion | High (12)

**Scenario:** A botnet floods sign-in, or one tenant repeatedly requests large exports and exhausts database connections.

**Controls**
- Apply WAF rate rules at the edge and per-tenant quotas in the API.
- Enforce pagination, query timeouts and connection limits.
- Run exports through the queue with a per-tenant concurrency limit.
- Autoscale within a cost ceiling and alert on saturation.

**Verify:** In a load test, one tenant exceeding its quota receives `429` while other tenants stay within the latency target.

#### T-10: Destructive loss of data | High (10)

**Scenario:** An attacker with production administrator access deletes the database and its snapshots.

**Controls**
- Copy backups to a separate account with a locked vault.
- Enable deletion protection and point-in-time recovery.
- Require temporary, approved access for destructive actions.
- Rehearse restores quarterly against a target of 4 hours to recover and 15 minutes of data loss.

**Verify:** A timed restore meets both targets and ledger totals reconcile. Production administrators cannot delete the vault copies.

### Elevation of privilege

#### T-11: Support access misuse | High (12)

**Scenario:** A support agent, or someone who phished one, uses a "view as customer" feature to change settings or browse unrelated accounts.

**Controls**
- Make customer view read-only, masked, tied to a ticket and limited to 30 minutes.
- Block payouts, credentials and security settings on the server during these sessions.
- Require SSO with phishing-resistant MFA for staff.
- Show each session to the customer and review unusual access weekly.

**Verify:** Every write request in a support session returns `403`. Access without a valid ticket fails.

#### T-12: SSRF to cloud credentials | High (15)

**Scenario:** A customer registers a webhook URL that resolves to an internal address, making the worker fetch its own temporary cloud credentials.

**Controls**
- Send customer webhooks from an isolated service whose role has no data access.
- Route traffic through an egress proxy that blocks private, loopback and link-local addresses.
- Check the resolved IP at connection time and do not follow redirects.
- Never return response bodies to the customer; alert on unusual role use.

**Verify:** URLs targeting `127.0.0.1`, `169.254.170.2` (the ECS credential endpoint), private ranges, redirects and DNS rebinding are all blocked.

## Framework mapping

| Threat | OWASP API Security Top 10 (2023) | NIST CSF 2.0 category |
|---|---|---|
| T-01 | API2 Broken Authentication | PR.AA |
| T-02 | API10 Unsafe Consumption of APIs | PR.DS |
| T-03 | API3 Broken Object Property Level Authorization | PR.AA |
| T-04 | Not directly covered | GV.SC, PR.PS |
| T-05 | Not directly covered | PR.PS, DE.AE |
| T-06 | Not directly covered | PR.DS, DE.CM |
| T-07 | API1 Broken Object Level Authorization | PR.AA, PR.DS |
| T-08 | API8 Security Misconfiguration | PR.DS |
| T-09 | API4 Unrestricted Resource Consumption | PR.IR |
| T-10 | Not directly covered | PR.DS, RC.RP |
| T-11 | API5 Broken Function Level Authorization | PR.AA |
| T-12 | API7 Server Side Request Forgery | PR.PS, PR.IR |

## Considered but not in the top 12

| Threat | Why it is lower priority | Baseline control |
|---|---|---|
| SQL injection | Framework defaults and row-level security limit likelihood and reach | Parameterized queries, code scanning |
| Cross-site scripting | Modern frontend framework escapes output by default | Content Security Policy, no unsafe HTML rendering |
| Processor or KYC provider outage | Mainly an availability and vendor issue | Queue and retry, status page, exit plan |

## When to revisit

Review quarterly, and whenever a new external integration, data type, role or trust boundary is added, or after any security incident.
