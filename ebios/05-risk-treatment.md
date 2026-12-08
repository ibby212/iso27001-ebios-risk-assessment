# Workshop 5: Risk treatment

## 5.1 Risk levels

Risk score = severity (G1–G4) × likelihood (V1–V4).

| Score | Level | Rule for this firm |
| --- | --- | --- |
| 12–16 | **Critical** | Not acceptable. Treat within 3 months. |
| 8–9 | **High** | Treat within 6 months. |
| 4–6 | **Medium** | Treat, or the managing partner accepts it in writing. |
| 1–3 | **Low** | Accept and review at the next cycle. |

## 5.2 Risk map, today

| | V1 | V2 | V3 | V4 |
| --- | --- | --- | --- | --- |
| **G4** | | R2, R5 | **R1, R4** | |
| **G3** | R6 | | R3 | |
| G2 | | | | |
| G1 | | | | |

Two risks are critical today: **R1** (ransomware through phishing) and **R4** (portal exploited).

## 5.3 Treatment plan

Each measure names the Annex A control it implements. That is the link to the [Statement of Applicability](../iso27001/statement-of-applicability.md).

| ID | Measure | Treats | Annex A | Owner | Due | Cost |
| --- | --- | --- | --- | --- | --- | --- |
| T1 | Daily backups to immutable storage, with a restore test every quarter (checked with a SHA-256 comparison) | R1, R2 | 8.13 | IT contractor | 3 months | Low |
| T2 | EDR on servers and laptops | R1, R2 | 8.7 | IT contractor | 3 months | Medium |
| T3 | Send critical alerts to a phone, plus an on-call rota or an MSSP for out-of-hours cover | R1, R4, R5 | 5.25, 8.16 | Managing partner | 3 months | Medium |
| T4 | Replace D1's path exclusion with an allowlist of one exact script, which still alerts on encoded, download or hidden options. Done 2026-12-08 | R1 | 8.16 | Security analyst | 1 month | None |
| T5 | MFA and named accounts for all remote admin, including the contractor | R2 | 8.5, 5.17, 8.2 | IT contractor | 3 months | Low |
| T6 | Security clause in the contractor's contract: MFA, incident notice within 24 h, right to audit | R2 | 5.19, 5.20 | Managing partner | 6 months | None |
| T7 | Bank-detail changes confirmed by calling a number already on file, never one given in the email | R3 | 5.14 | Office manager | 1 month | None |
| T8 | Mailbox logs into Splunk, with an alert on new forwarding or hide rules | R3 | 8.15, 8.16 | Security analyst | 6 months | Low |
| T9 | Phishing awareness session twice a year, with a "report phishing" button | R1, R3 | 6.3, 6.8 | Office manager | 6 months | Low |
| T10 | Fix the portal: patch it, have it tested before each release, and switch Suricata to blocking mode on the portal segment once the hardware can take it | R4 | 8.8, 8.29, 8.20 | IT contractor | 3 months | Medium |
| T11 | Block executable and disk-image uploads on the portal, and scan every upload | R4, PP2 | 8.7 | IT contractor | 3 months | Low |
| T12 | SSH key-only on `lin01` and disable password login | R5 | 8.5 | IT contractor | 1 month | None |
| T13 | AWS CloudTrail into Splunk, with alerts on logging being stopped and on public S3 buckets | R1, R2 | 8.15, 5.23 | Security analyst | 6 months | Low |
| T14 | Access review every quarter (as run in IAM lab 6) | R6 | 5.18 | Office manager | 3 months | None |

Cheapest first: T4, T7 and T12 cost nothing and can be done this month.

## 5.4 Residual risk after treatment

| Risk | Today | After treatment | Change | Decision |
| --- | --- | --- | --- | --- |
| R1 Ransomware via phishing | G4 × V3 = 12 Critical | G3 × V2 = 6 Medium | Backups cut severity, since data comes back within days. EDR and on-call cut likelihood | Accepted by managing partner |
| R2 Ransomware via contractor | G4 × V2 = 8 High | G3 × V1 = 3 Low | | Accepted |
| R3 Payment fraud | G3 × V3 = 9 High | G3 × V1 = 3 Low | The call-back step breaks the scenario even when the mailbox is compromised | Accepted |
| R4 Portal exploited | G4 × V3 = 12 Critical | G4 × V1 = 4 Medium | Severity stays at G4, since a breach still exposes data | Accepted, review in 1 year |
| R5 SSH brute force | G4 × V2 = 8 High | G4 × V1 = 4 Medium | | Accepted |
| R6 Ex-employee | G3 × V1 = 3 Low | G3 × V1 = 3 Low | Already treated | Retained |

No residual risk stays High or Critical. The full register is in [risk-register.csv](../register/risk-register.csv).

## 5.5 What this means for the ISO 27001 SoA

Every Annex A control named in 5.3 is marked **applicable** in the SoA, with risk IDs as the justification. Controls already backed by lab evidence are marked **implemented**. Controls that are planned in 5.3 are marked **planned**, with the treatment ID.
