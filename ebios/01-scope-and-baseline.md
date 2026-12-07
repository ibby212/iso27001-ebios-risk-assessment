# Workshop 1: Scope and security baseline

> The firm is fictional. Its IT is modelled on four labs I built separately (see [the glossary](../docs/glossary.md)). Components that exist in no lab are marked **assumed**.

## 1.1 Study frame

| Item | Value |
| --- | --- |
| Organisation | Fictional chartered accounting firm, Paris, 15 staff, about 120 small-business clients |
| Scope | Client accounting services and the IT that supports them |
| Out of scope | Partners' personal devices, the building (shared serviced office) |
| Participants (role-played) | Managing partner (risk owner), office manager, external IT contractor, security analyst (me) |
| Strategic cycle | 3 years (workshops 1–3 re-run) |
| Operational cycle | 1 year (workshops 4–5 re-run, or after any new detection or incident) |

## 1.2 Missions

| ID | Mission |
| --- | --- |
| M1 | Keep clients' books and produce their annual accounts |
| M2 | File clients' tax, VAT and payroll declarations before legal deadlines |
| M3 | Exchange documents with clients through the client portal |

## 1.3 Business values (valeurs métier)

| ID | Business value | Type | Mission |
| --- | --- | --- | --- |
| VM1 | Client accounting data (ledgers, invoices, bank statements) | Information | M1, M2 |
| VM2 | Declaration process, including payroll personal data and payee bank details | Process | M2 |
| VM3 | Client document exchange service | Process | M3 |

## 1.4 Supporting assets (biens supports)

| ID | Supporting asset | Supports | Modelled on |
| --- | --- | --- | --- |
| BS1 | `win01`, Windows Server 2022: file shares + accounting application | VM1, VM2 | Glasshouse lab (AWS) |
| BS2 | `lin01`, Ubuntu 22.04: SSH/SFTP drop for large client files | VM1, VM3 | Glasshouse lab (AWS) |
| BS3 | Client web portal | VM3 | Suricata lab (DVWA stands in for it) |
| BS4 | OPNsense firewall + Suricata IDS on the office edge | VM1, VM3 | Suricata lab |
| BS5 | `splunk01`, Splunk SIEM | All (detection) | Glasshouse lab (AWS) |
| BS6 | Identity stack: Keycloak (SSO, MFA), midPoint (joiner/mover/leaver), OpenLDAP | All | IAM labs |
| BS7 | Email (hosted mailbox provider) | VM2, VM3 | **Assumed**; phishing triage lab covers reported emails only |
| BS8 | Staff laptops | All | **Assumed** |
| BS9 | AWS account hosting BS1, BS2, BS5 | VM1, VM2 | Glasshouse lab; CloudTrail not wired yet |
| BS10 | Staff (15) and the external IT contractor | All | People |

## 1.5 Severity scale (gravité), defined for this firm

| Level | Definition for the firm |
| --- | --- |
| G1 Minor | Internal disruption under 1 day. No client notices. |
| G2 Significant | Some clients delayed, no penalties, no data exposed. |
| G3 Serious | Clients pay penalties or lose money, or personal data of a few clients is exposed (CNIL notification likely). |
| G4 Critical | Data of many clients exposed, or data unavailable through a filing deadline. Clients leave and the firm's standing is at risk. |

## 1.6 Feared events (événements redoutés)

| ID | Business value | Feared event | Criterion | Impacts | Severity |
| --- | --- | --- | --- | --- | --- |
| ER1 | VM1 | Client accounting data disclosed outside the firm | Confidentiality | GDPR breach notification within 72 h, breach of professional secrecy, client loss | **G4** |
| ER2 | VM1, VM2 | Client data encrypted or destroyed, unavailable for more than 5 working days | Availability | Missed filing deadlines, late penalties for clients | **G4** |
| ER3 | VM2 | Declarations or payee bank details altered | Integrity | Payments diverted to a fraudster, client financial loss | **G3** |
| ER4 | VM3 | Client portal unavailable for more than 2 days | Availability | Documents arrive by email instead, delays | **G2** |
| ER5 | VM3 | Portal used to hand malicious files to clients | Integrity | Clients infected through a trusted channel, liability | **G3** |

## 1.7 Security baseline (socle de sécurité)

The baseline is what the firm must already follow, and where it stands.

| Reference | Why it applies | Status | Main gaps |
| --- | --- | --- | --- |
| GDPR | Payroll and client personal data | Partial | No processing register or breach procedure written |
| Professional secrecy of the accounting profession | Client data is covered by it | Partial | Relies on technical controls, no confidentiality clause in the IT contractor's contract |
| ANSSI computer hygiene guide (*Guide d'hygiène informatique*) | National good-practice baseline for small organisations | Partial | Inventory, MFA on the identity stack and logging are in place. Backup, admin MFA and patching are not |
| Client security questionnaires (banks under DORA, hospitals under NIS2) | Clients pass their supply-chain duties on to the firm | Not met | No ISMS, no SoA to show them |

This baseline is the reason the firm is running this analysis: two clients have asked for evidence of a managed security process.
