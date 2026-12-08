# Gap and remediation plan

Source: the [SoA](../iso27001/statement-of-applicability.md) has 87 applicable controls. 9 are implemented, 25 partial, 8 planned and 45 not implemented. This plan orders the work by **risk reduced per euro**, not by control number.

## Phase 1: this month, no cost

| Action | Closes | Risk | Owner |
| --- | --- | --- | --- |
| T7 Call-back check before any bank-detail change | 5.14 | R3 High to Low | Office manager |
| T12 SSH key-only on `lin01` | 8.5 (part) | R5 High to Medium | IT contractor |
| T4 Replace D1's `\lab\` path exclusion with an exact-script allowlist. **Done 2026-12-08**, Splunk re-run pending | 8.16 (part) | R1 | Security analyst |
| Write a one-page security policy, signed by the managing partner | 5.1, 5.4 | All | Managing partner |
| Contact list for incidents: CNIL (72 h breach notice), CERT-FR, police, AWS support | 5.5 | ER1 | Office manager |
| GDPR processing register for payroll data | 5.34 | ER1 | Office manager |
| Check NTP on every host, since incident timelines depend on it | 8.17 | All | IT contractor |

## Phase 2: within 3 months (the two Critical risks)

| Action | Closes | Risk | Owner |
| --- | --- | --- | --- |
| T1 Immutable daily backups + quarterly restore test | 8.13, 5.29, 5.30 | R1, R2 | IT contractor |
| T2 EDR on servers and laptops | 8.1, 8.7 | R1, R2 | IT contractor |
| T3 Critical alerts to a phone + on-call rota or MSSP | 5.25, 8.16 | R1, R4, R5 | Managing partner |
| T5 MFA + named accounts for all remote admin | 8.2, 8.5, 5.17 | R2 | IT contractor |
| T10 Patch and test the portal, IPS mode on the portal segment | 8.8, 8.29, 8.20 | R4 Critical to Medium | IT contractor |
| T11 Block executable/ISO uploads, scan all uploads | 8.7 | R4, PP2 | IT contractor |
| T14 Quarterly access review | 5.18 | R6 | Office manager |

## Phase 3: within 6 months

| Action | Closes | Risk |
| --- | --- | --- |
| T6 Security clauses in the contractor contract | 5.19, 5.20, 6.6 | R2 |
| T8 Mailbox logs into Splunk + inbox-rule alert | 8.15, 8.16 | R3 |
| T9 Awareness training twice a year + report button | 6.3, 6.8 | R1, R3 |
| T13 CloudTrail into Splunk | 8.15, 5.23 | R1, R2 |
| HR controls: screening, contract clauses, leaver obligations | 6.1, 6.2, 6.4, 6.5 | R6 |
| Office and laptop controls: clear desk, disk encryption, disposal | 7.3, 7.7, 7.9, 7.10, 7.14 | ER1 |
| Contract terms for the agency that builds the portal: secure coding, testing, separate environments | 8.25–8.28, 8.30, 8.31 | R4 |

## Gaps I can close for real in the lab

Some of these treatments match modules already planned for the Glasshouse lab. Building them turns a "planned" row in the SoA into an "implemented" row with evidence:

| Treatment | Lab work | SoA rows it upgrades |
| --- | --- | --- |
| T13 | AWS CloudTrail module (planned) | 8.15, 5.23 |
| T1 | Veeam backup and ransomware recovery drill (planned) | 8.13 |
| T4 | Fix D1's exclusion ([done](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/notes/scoring.md#d1-tuning-before-and-after)), re-run `validate_detections.py` (pending) | 8.16 |
| T12 | Key-only SSH on `lin01`, then show hydra failing | 8.5 |
| T3 | Add an email alert action to D1–D3 | 5.25 |
