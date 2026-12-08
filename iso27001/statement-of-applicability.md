# ISO/IEC 27001:2022 Statement of Applicability

> The firm is fictional. **Implemented** means evidence exists in one of my lab repos and is linked. **Partial** means some evidence exists but it does not cover the whole firm. **Planned** points to a treatment (T-number) in [workshop 5](../ebios/05-risk-treatment.md). Control titles only: the standard's text is copyrighted and not reproduced.

## Summary

| Status | Controls |
| --- | --- |
| Implemented | 9 |
| Partial | 25 |
| Planned | 8 |
| Not implemented | 45 |
| Excluded | 6 |
| **Total** | **93** |

The firm has no ISMS yet, so most organisational and people controls are **not implemented**. That is the honest starting point, and it is why the gap plan exists. The technical controls are stronger because they come from labs that were actually built.


## 5. Organisational controls

| Control | Title | Applicable | Justification | Status | Evidence | Gap / treatment |
| --- | --- | --- | --- | --- | --- | --- |
| 5.1 | Policies for information security | Yes | Required by the ISMS (clause 5.2) | Not implemented |  |  |
| 5.2 | Information security roles and responsibilities | Yes | Risk owners named in workshop 5 | Partial | Risk owners in [register](../register/risk-register.csv) |  |
| 5.3 | Segregation of duties | Yes | R6 | Partial | SoD rules enforced in midPoint: [IAM lab 6](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/06-identity-governance) | Contractor admin not separated (T5) |
| 5.4 | Management responsibilities | Yes | ISMS requirement | Not implemented |  |  |
| 5.5 | Contact with authorities | Yes | GDPR 72 h breach notice (ER1) | Not implemented |  | Contact list: CNIL, ANSSI/CERT-FR, police |
| 5.6 | Contact with special interest groups | Yes | Threat awareness | Not implemented |  |  |
| 5.7 | Threat intelligence | Yes | R1, R3 | Partial | IOC enrichment (VirusTotal, URLhaus, AbuseIPDB): [all-iocs.csv](https://github.com/ibby212/phishing-triage-lab/blob/main/iocs/all-iocs.csv) |  |
| 5.8 | Information security in project management | Yes | Portal changes (R4) | Not implemented |  |  |
| 5.9 | Inventory of information and other associated assets | Yes | All risks | Partial | Supporting assets list, [workshop 1](../ebios/01-scope-and-baseline.md) | Laptops not inventoried |
| 5.10 | Acceptable use of information and other associated assets | Yes | R1, R3 | Not implemented |  |  |
| 5.11 | Return of assets | Yes | R6 | Not implemented |  |  |
| 5.12 | Classification of information | Yes | ER1 | Not implemented |  |  |
| 5.13 | Labelling of information | Yes | ER1 | Not implemented |  |  |
| 5.14 | Information transfer | Yes | R3, R4 | Planned |  | T7 call-back check on bank-detail changes |
| 5.15 | Access control | Yes | R2, R6 | **Implemented** | RBAC, per-resource and per-scope permissions: [IAM lab 3](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/03-keycloak-authorization) |  |
| 5.16 | Identity management | Yes | R6 | **Implemented** | Accounts provisioned only from midPoint identities: [IAM lab 1](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/01-midpoint-ldap-keycloak), [lab 4](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/04-identity-lifecycle-jml) |  |
| 5.17 | Authentication information | Yes | R2, R5 | Partial | TOTP MFA in Keycloak: [IAM lab 2](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/02-keycloak-mfa); random forwarder admin password: [install_uf_linux.sh](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/scripts/install_uf_linux.sh) | T5 MFA on remote admin |
| 5.18 | Access rights | Yes | R6 | **Implemented** | Joiner/mover/leaver from HR feed, access certification: [IAM lab 4](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/04-identity-lifecycle-jml), [lab 6](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/06-identity-governance) | T14 quarterly review |
| 5.19 | Information security in supplier relationships | Yes | R2 (PP1 in danger zone) | Planned |  | T6 |
| 5.20 | Addressing information security within supplier agreements | Yes | R2 | Planned |  | T6 contract clause |
| 5.21 | Managing information security in the ICT supply chain | Yes | PP3–PP5 | Not implemented |  |  |
| 5.22 | Monitoring, review and change management of supplier services | Yes | R2 | Not implemented |  |  |
| 5.23 | Information security for use of cloud services | Yes | R1, R2 (AWS hosts BS1, BS2, BS5) | Partial | Splunk UI bound to localhost, SSH tunnel only: [Glasshouse README](https://github.com/ibby212/cloud-splunk-detection-lab#architecture) | T13 CloudTrail |
| 5.24 | Information security incident management planning and preparation | Yes | R1–R5 | Partial | Tier-1 runbooks per detection: [runbooks/](https://github.com/ibby212/cloud-splunk-detection-lab/tree/main/runbooks) | No firm-wide incident plan |
| 5.25 | Assessment and decision on information security events | Yes | R1, R4, R5 | Partial | Severity and triage steps per runbook; verdict and severity per phishing case: [phishing results](https://github.com/ibby212/phishing-triage-lab#results) | T3 out-of-hours cover |
| 5.26 | Response to information security incidents | Yes | R1–R5 | Partial | Ordered containment steps in runbooks and phishing reports: [case 05 report](https://github.com/ibby212/phishing-triage-lab/blob/main/reports/en/case05.md) |  |
| 5.27 | Learning from information security incidents | Yes | R1, R4 | Partial | Rules tuned after false positives (SID 9000010: 5 FPs to 0; D1): [scoring.md](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/notes/scoring.md) |  |
| 5.28 | Collection of evidence | Yes | ER1 (breach notification) | Partial | Incident timeline rebuilt from eve.json: [Suricata lab](https://github.com/ibby212/suricata-opnsense-detection-lab) | No chain-of-custody procedure |
| 5.29 | Information security during disruption | Yes | R1, R2 | Not implemented |  | Depends on T1 |
| 5.30 | ICT readiness for business continuity | Yes | ER2 | Not implemented |  | Depends on T1 |
| 5.31 | Legal, statutory, regulatory and contractual requirements | Yes | Baseline | Partial | Requirements listed in [workshop 1 baseline](../ebios/01-scope-and-baseline.md) |  |
| 5.32 | Intellectual property rights | Yes | Software licences | Not implemented |  |  |
| 5.33 | Protection of records | Yes | Legal retention of accounting records | Not implemented |  |  |
| 5.34 | Privacy and protection of PII | Yes | Payroll data (VM2) | Not implemented |  | No GDPR processing register |
| 5.35 | Independent review of information security | Yes | ISMS requirement | Not implemented |  |  |
| 5.36 | Compliance with policies, rules and standards for information security | Yes | ISMS requirement | Not implemented |  |  |
| 5.37 | Documented operating procedures | Yes | R1–R5 | **Implemented** | Runbooks, install scripts and build guide: [Glasshouse](https://github.com/ibby212/cloud-splunk-detection-lab#how-it-was-built) |  |

## 6. People controls

| Control | Title | Applicable | Justification | Status | Evidence | Gap / treatment |
| --- | --- | --- | --- | --- | --- | --- |
| 6.1 | Screening | Yes | Staff handle client data | Not implemented |  |  |
| 6.2 | Terms and conditions of employment | Yes | Professional secrecy | Not implemented |  |  |
| 6.3 | Information security awareness, education and training | Yes | R1, R3 | Planned |  | T9 |
| 6.4 | Disciplinary process | Yes | R6 | Not implemented |  |  |
| 6.5 | Responsibilities after termination or change of employment | Yes | R6 | Not implemented |  |  |
| 6.6 | Confidentiality or non-disclosure agreements | Yes | ER1, PP1 | Not implemented |  | Partly T6 |
| 6.7 | Remote working | Yes | Staff work from home | Not implemented |  |  |
| 6.8 | Information security event reporting | Yes | R1, R3 | Partial | Triage process for emails reported by staff: [phishing-triage-lab](https://github.com/ibby212/phishing-triage-lab) | T9 report button |

## 7. Physical controls

| Control | Title | Applicable | Justification | Status | Evidence | Gap / treatment |
| --- | --- | --- | --- | --- | --- | --- |
| 7.1 | Physical security perimeters | No | Shared serviced office; perimeter run by the building operator; no servers on site | Excluded |  |  |
| 7.2 | Physical entry | No | Same as 7.1 | Excluded |  |  |
| 7.3 | Securing offices, rooms and facilities | Yes | Paper client files, laptops | Not implemented |  |  |
| 7.4 | Physical security monitoring | No | Same as 7.1 | Excluded |  |  |
| 7.5 | Protecting against physical and environmental threats | No | Servers hosted by AWS (covered by 5.23) | Excluded |  |  |
| 7.6 | Working in secure areas | No | No secure areas | Excluded |  |  |
| 7.7 | Clear desk and clear screen | Yes | Shared office | Not implemented |  |  |
| 7.8 | Equipment siting and protection | Yes | Edge firewall (BS4) on site | Not implemented |  |  |
| 7.9 | Security of assets off-premises | Yes | Laptops (BS8) | Not implemented |  |  |
| 7.10 | Storage media | Yes | USB transfers from clients | Not implemented |  |  |
| 7.11 | Supporting utilities | Yes | Edge firewall power | Not implemented |  |  |
| 7.12 | Cabling security | No | Building cabling owned by the operator | Excluded |  |  |
| 7.13 | Equipment maintenance | Yes | Edge firewall, laptops | Not implemented |  |  |
| 7.14 | Secure disposal or re-use of equipment | Yes | Laptops hold client data | Not implemented |  |  |

## 8. Technological controls

| Control | Title | Applicable | Justification | Status | Evidence | Gap / treatment |
| --- | --- | --- | --- | --- | --- | --- |
| 8.1 | User endpoint devices | Yes | R1 | Planned |  | T2 EDR |
| 8.2 | Privileged access rights | Yes | R2 | Partial | Splunk admin UI reachable only through SSH tunnel: [Glasshouse README](https://github.com/ibby212/cloud-splunk-detection-lab#architecture) | T5 |
| 8.3 | Information access restriction | Yes | R6 | **Implemented** | Nextcloud access driven by LDAP groups: [IAM lab 4](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/04-identity-lifecycle-jml); Keycloak permissions: [lab 3](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/03-keycloak-authorization) |  |
| 8.4 | Access to source code | Yes | Detection rules and scripts are code | Partial | Detection content version-controlled in a private repo | Portal code is outsourced (8.30) |
| 8.5 | Secure authentication | Yes | R2, R5 | Partial | MFA + lockout after 3 failures: [IAM lab 2](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/02-keycloak-mfa) | T5, T12 (SSH still accepts passwords) |
| 8.6 | Capacity management | Yes | Sensor stability | Partial | IPS dropped after netmap overflow under load: [Suricata lab caveats](https://github.com/ibby212/suricata-opnsense-detection-lab#scope-and-caveats) |  |
| 8.7 | Protection against malware | Yes | R1, R4 | Partial | Defender real-time protection on win01; sandbox detonation in ANY.RUN: [case 05](https://github.com/ibby212/phishing-triage-lab/blob/main/reports/en/case05.md) | T2, T11 |
| 8.8 | Management of technical vulnerabilities | Yes | R4 | Planned |  | T10 |
| 8.9 | Configuration management | Yes | R1–R5 | Partial | Forwarder configs in git, re-runnable install scripts: [config/](https://github.com/ibby212/cloud-splunk-detection-lab/tree/main/config) | Only SIEM and forwarding are covered |
| 8.10 | Information deletion | Yes | GDPR retention | Not implemented |  |  |
| 8.11 | Data masking | Yes | Payroll data in test copies | Not implemented |  |  |
| 8.12 | Data leakage prevention | Yes | ER1 | Partial | DNS tunnelling detection, SID 9000030: [rules](https://github.com/ibby212/suricata-opnsense-detection-lab/blob/main/rules/lab-custom.rules) | HTTPS exfiltration not covered |
| 8.13 | Information backup | Yes | R1, R2 (ER2) | Planned |  | T1. No restore has been tested, so not claimed |
| 8.14 | Redundancy of information processing facilities | Yes | ER2 | Not implemented |  | Single AWS region: risk retained |
| 8.15 | Logging | Yes | R1–R5 | **Implemented** | Sysmon + Windows Security via Universal Forwarder, Linux auth.log: [inputs.conf](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/config/win01-inputs.conf); Suricata eve.json | T8 mail logs, T13 CloudTrail |
| 8.16 | Monitoring activities | Yes | R1, R4, R5 | **Implemented** | D1–D3 alerts, 6/6 attack runs detected, 0 baseline FPs: [scoring.md](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/notes/scoring.md); Suricata SIDs 9000010–40 | T3 (T4 D1 path exclusion fixed 2026-12-08) |
| 8.17 | Clock synchronization | Yes | Timelines depend on it | Not implemented |  | Not evidenced in any repo |
| 8.18 | Use of privileged utility programs | Yes | R2 | Not implemented |  |  |
| 8.19 | Installation of software on operational systems | Yes | R1 | Not implemented |  |  |
| 8.20 | Networks security | Yes | R4, R5 | **Implemented** | OPNsense firewall + Suricata IDS: [Suricata lab](https://github.com/ibby212/suricata-opnsense-detection-lab); win01 reachable from one IP, forwarders on private network | T10 blocking mode |
| 8.21 | Security of network services | Yes | R4 | Partial | Splunk web never exposed, SSH tunnel only | No TLS check on forwarder traffic |
| 8.22 | Segregation of networks | Yes | R4 | Partial | Portal behind OPNsense on the office LAN | Cloud servers share one VPC |
| 8.23 | Web filtering | Yes | R1 (second-stage download) | Not implemented |  |  |
| 8.24 | Use of cryptography | Yes | ER1 | Partial | Admin access over SSH | Forwarder-to-indexer TLS not verified |
| 8.25 | Secure development life cycle | Yes | R4 (portal) | Not implemented |  |  |
| 8.26 | Application security requirements | Yes | R4 | Not implemented |  |  |
| 8.27 | Secure system architecture and engineering principles | Yes | R4 | Not implemented |  |  |
| 8.28 | Secure coding | Yes | R4 | Not implemented |  | Portal is vulnerable to command injection |
| 8.29 | Security testing in development and acceptance | Yes | R4 | Planned |  | T10 test before each release |
| 8.30 | Outsourced development | Yes | Portal built by an agency | Not implemented |  |  |
| 8.31 | Separation of development, test and production environments | Yes | R4 | Not implemented |  |  |
| 8.32 | Change management | Yes | R1–R5 | Partial | Rule changes tracked in git with before/after: [D1 tuning](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/notes/scoring.md) |  |
| 8.33 | Test information | Yes | Client data | Partial | No real credentials, IPs or account numbers in repos; samples not published |  |
| 8.34 | Protection of information systems during audit testing | Yes | Attack testing | **Implemented** | Attack tests confined to win01, Defender kept on, the one exclusion recorded: [build-log.md](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/notes/build-log.md) |  |
