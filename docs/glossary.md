# Glossary: the terms this project uses

Every term gets the same layout. **What it is** gives the definition. **Example** works through one concrete case from this project's fictional firm. **Why it matters** says what changes in practice because of it.

The firm is **fictional**: a 15-person accounting firm in Paris with about 120 small-business clients. Its IT is modelled on four labs that I actually built, each one separately:

| Firm component | Real lab it is modelled on |
| --- | --- |
| Cloud servers + SIEM (splunk01, win01, lin01 on AWS) | [cloud-splunk-detection-lab](https://github.com/ibby212/cloud-splunk-detection-lab) |
| Office firewall + network IDS, client web portal | [suricata-opnsense-detection-lab](https://github.com/ibby212/suricata-opnsense-detection-lab) (DVWA stands in for the portal) |
| Identity: SSO, MFA, joiner/mover/leaver | [iam-keycloak-midpoint-labs](https://github.com/ibby212/iam-keycloak-midpoint-labs) |
| Handling reported phishing emails | [phishing-triage-lab](https://github.com/ibby212/phishing-triage-lab) |

---

## Part 1: risk basics

### Asset
**What it is:** anything of value that needs protecting. That covers information (client ledgers), a process (filing VAT returns), and the things they run on (a server, a laptop, a person).
**Example:** the general ledgers of the firm's 120 clients, stored on `win01`.
**Why it matters:** you cannot rate a risk until you know what would be damaged. Every row of the risk register starts from an asset.

### Threat, vulnerability, risk
**What they are:**
- *Threat:* something that could cause harm, for example a criminal group running SSH brute force.
- *Vulnerability:* a weakness the threat can use, for example SSH on `lin01` accepting passwords from the internet.
- *Risk:* the chance that the threat uses the vulnerability, combined with how bad the result would be. Risk = likelihood × impact.

**Example:** on a 1–4 scale, likelihood 3 (SSH brute force is constant on the internet) × impact 3 (a shell on a server that holds client data) = 9 out of 16.
**Why it matters:** the score is how a firm decides what to fix first with a limited budget. A risk of 9 gets treated before a risk of 2.

### Inherent risk and residual risk
**What it is:** *inherent* risk is the score before any security measure is applied. *Residual* risk is what remains after the measures.
**Example:** SSH brute force starts at 3 × 3 = 9. Detection D2 alerts on 40 failures in one minute, which brings likelihood down to 2. Moving to key-only SSH would bring it to 1. With both, the residual risk is 1 × 3 = 3.
**Why it matters:** management signs off on the residual risk, not the inherent one. Being able to show the before and after numbers is most of what a GRC analyst does.

### Risk treatment options
**What it is:** there are four ways to handle a risk. You can *reduce* it (add a control), *retain* it (accept it, with a signed record), *avoid* it (stop the activity), or *share* it (with insurance or a supplier).
**Example:** brute force against the client portal is *reduced* with MFA and lockout. The risk that AWS's whole eu-north-1 region goes down is *retained*, because a 15-person firm cannot pay for multi-region hosting.
**Why it matters:** "accept" is a legitimate answer as long as someone with authority signs it. A register in which every risk is "reduce" looks naive to an auditor.

### Risk owner
**What it is:** the named person who is accountable for a risk and has the authority to accept it or fund its treatment.
**Example:** the managing partner owns "client ledgers leaked". The IT contractor owns none, because they cannot sign off spending.
**Why it matters:** a risk with no owner never gets fixed. ISO 27001 requires owners to be named (clause 6.1.2 c).

---

## Part 2: ISO/IEC 27001:2022

### ISO/IEC 27001
**What it is:** the international standard for an *information security management system* (ISMS). An organisation can be audited and certified against it. The current edition is 2022, and it replaced the 2013 edition.
**Example:** a client bank asks the firm "are you ISO 27001 certified?" because it wants proof that its financial data is handled under a managed process.
**Why it matters:** it is the most common security certification that European clients ask suppliers for. GRC consulting work in Paris is largely helping firms get it or keep it.

### ISMS (information security management system)
**What it is:** the management process around security: scope, policies, risk assessment, controls, internal audit, management review, and improvement. An ISMS is not a tool. It is the cycle that keeps the controls relevant.
**Example:** The firm's ISMS is scoped as "client accounting services and the IT that supports them". Each year it re-runs the risk assessment, audits a sample of controls, and the partners review the results.
**Why it matters:** the standard certifies the process, not perfect security. A firm with gaps can still be certified if it knows about them and has a plan to close them.

### Clauses 4–10 versus Annex A
**What it is:** the body of ISO 27001 (clauses 4 to 10) holds the *mandatory requirements* for running the ISMS: context, leadership, planning, support, operation, performance evaluation, improvement. **Annex A** is a *reference list of 93 controls* that you choose from, based on your risks.
**Example:** clause 6.1.2 ("perform a risk assessment") is mandatory for every certified firm. Annex A control 7.4 (physical security monitoring) can be excluded by a firm with no office of its own, as long as the exclusion is justified.
**Why it matters:** interviewers test whether you know that the clauses are compulsory and the Annex A controls are selected through risk. Mixing the two up is the most common junior mistake.

### Annex A themes (2022)
**What it is:** the 93 controls are grouped into four themes. 5 is organisational (37 controls), 6 is people (8), 7 is physical (14), and 8 is technological (34). A control ID is the theme number plus a position, for example 8.16.
**Example:** 8.16 *Monitoring activities* sits in the technological theme. 6.3 *Information security awareness, education and training* sits in the people theme.
**Why it matters:** you do not memorise 93 titles. You learn the four themes and look up the rest. That is how practitioners work.

### Control
**What it is:** a measure that changes a risk: a policy, a process, a technical setting, or a person's role.
**Example:** control 8.15 *Logging* is met in the lab by Sysmon and the Splunk Universal Forwarder, which ship Windows process-creation events (Event ID 1) to Splunk.
**Why it matters:** each control in this project points to a file or screenshot in a repo. A control with no evidence counts as not implemented.

### Statement of Applicability (SoA)
**What it is:** the document required by clause 6.1.3 d. It lists **every** Annex A control and records, for each one: whether it applies, why it applies or is excluded, and whether it is implemented.
**Example:** one row: `8.16 | Monitoring activities | Applicable | Risk R03 (undetected intrusion) | Implemented | detections/D1–D3, alert screenshot`.
**Why it matters:** it is the first document an auditor opens. It connects the risk assessment (why) to the controls (what) and the evidence (proof). Being able to explain one row of it out loud is the interview test.

### Evidence
**What it is:** something an auditor can inspect that shows a control is in operation: a config file, a log, a screenshot, a signed record.
**Example:** for 8.16, the evidence is `detections/D2_ssh_bruteforce.spl` together with the screenshot of the D2 alert firing on 40 hydra attempts.
**Why it matters:** "we do monitoring" is a claim. A saved search plus a fired alert is evidence. This project only marks a control "implemented" when evidence exists.

### ISO/IEC 27002 and 27005
**What they are:** 27002 is guidance on how to implement each Annex A control. 27005 is guidance on information security risk management. You cannot be certified against either of them.
**Example:** to understand what "good" looks like for 8.15 Logging, a practitioner reads 27002's guidance on 8.15.
**Why it matters:** junior job ads list "27001/27002/27005" together. You need to know which one is certifiable (only 27001).

### Nonconformity
**What it is:** an auditor's finding that a requirement is not met. *Major* nonconformities block certification. *Minor* ones need a corrective plan.
**Example:** the SoA says 8.13 *Information backup* is implemented, but no restore has ever been tested. That is a likely minor nonconformity.
**Why it matters:** this is why the SoA here marks backup as "not implemented". Claiming a control you cannot evidence is what audits catch.

---

## Part 3: EBIOS Risk Manager

### EBIOS RM
**What it is:** the risk analysis method published by ANSSI (France's national cybersecurity agency), released in 2018. The current guide is v1.5 (September 2024). It runs as five workshops ("ateliers"). ISO 27001 requires a risk assessment method but does not impose one, so EBIOS RM is a common choice in France for meeting clause 6.1.2.
**Example:** The firm uses EBIOS RM as its 27001 risk method. The output of workshop 5 feeds the SoA.
**Why it matters:** this is the interview line: *"ISO 27001 says you must assess risk; EBIOS RM is how French organisations usually do it."* Being able to say that sentence shows you understand how the two fit together.

### Workshop 1: Scope and security baseline (Cadrage et socle de sécurité)
**What it is:** you define the *missions*, the *business values* (valeurs métier), the *supporting assets* (biens supports), the *feared events* (événements redoutés) with a severity rating, and the *security baseline*, meaning the rules you must already follow and your gaps against them.
**Example:** mission: "file clients' VAT returns on time". Business value: "client VAT data". Supporting asset: `win01`. Feared event: "VAT data altered before filing", rated G3 because it brings financial penalties for clients.
**Why it matters:** EBIOS starts from what the business would lose, not from the technology. That is the main difference from a vulnerability scan.

### Severity scale (gravité G1–G4)
**What it is:** EBIOS's 4-level impact scale: G1 Minor, G2 Significant, G3 Serious, G4 Critical. Each organisation writes down what each level means for itself.
**Example:** for the firm, G4 is defined as "the firm loses clients or its professional standing". All 120 ledgers leaking is G4.
**Why it matters:** a level without a written definition is an opinion. Writing the definitions down is what makes two analysts give the same rating.

### Workshop 2: Risk origins (Sources de risque)
**What it is:** you list *risk origins* (sources de risque, SR: who could attack) and their *target objectives* (objectifs visés, OV: what they want). You pair them up and keep the most relevant pairs.
**Example:** SR "ransomware affiliate" with OV "encrypt data and extort money". SR "dishonest employee" with OV "steal client lists for a competitor".
**Why it matters:** it forces the question "who would actually come for this firm?" instead of listing every threat that exists.

### Workshop 3: Strategic scenarios (Scénarios stratégiques)
**What it is:** you map the *ecosystem*, meaning the stakeholders (parties prenantes) such as suppliers and clients, and rate how dangerous each one is. You then write high-level *attack paths* from a risk origin to a feared event, often passing through a stakeholder.
**Example:** "a ransomware affiliate compromises the IT contractor's remote access, then reaches the firm's servers and encrypts the ledgers" leads to a G4 feared event.
**Why it matters:** many real breaches come in through a supplier. This workshop is where supply-chain risk shows up, which NIS2 now requires firms to manage.

### Stakeholder threat level
**What it is:** each stakeholder is rated 1–4 on *dependence* and *penetration* (exposure) and on *cyber maturity* and *trust* (reliability). The 2018 guide computes the threat level as (dependence × penetration) / (maturity × trust).
**Example:** the IT contractor scores dependence 4, penetration 4 (it has admin access), maturity 2 and trust 3, so 16 / 6 = 2.7. That is above the "danger" threshold of 2.5, so the contractor becomes a critical stakeholder.
**Why it matters:** it turns "we trust our supplier" into a number you can defend, and it shows which suppliers need contract clauses (Annex A 5.19–5.22).

### Workshop 4: Operational scenarios (Scénarios opérationnels)
**What it is:** you break each strategic scenario into technical steps (the operating mode, mode opératoire) and rate the *likelihood* on V1 Unlikely, V2 Likely, V3 Very likely, V4 Near certain.
**Example:** phishing email, then encoded PowerShell runs on `win01` (MITRE T1059.001), then a shell spawned by WMI (T1047), then data staged and sent out. D1 and D3 cover steps 2 and 3, so the likelihood of the full chain *going unnoticed* drops from V3 to V2.
**Why it matters:** this is where your SOC work enters GRC. The ATT&CK chains and detections you built become the evidence that justifies a likelihood rating.

### Workshop 5: Risk treatment (Traitement du risque)
**What it is:** you place every scenario on a severity × likelihood map, choose a treatment option for each, list the security measures with owners and deadlines, and state the residual risk.
**Example:** "ransomware via contractor" sits at G4 × V3 (red). Treatment: reduce it with MFA on contractor access, tested offline backups, and EDR. Residual: G4 × V1 (yellow), accepted by the managing partner.
**Why it matters:** this output becomes the 27001 risk treatment plan (clause 6.1.3), and that plan drives which SoA controls are marked applicable.

### Strategic and operational cycles
**What it is:** EBIOS suggests re-running the business-level workshops on a *strategic cycle* (typically 3 years) and the technical workshops on an *operational cycle* (typically 1 year).
**Example:** The firm reviews its missions and risk origins every 3 years. It re-rates its operational scenarios each year once new detections are added.
**Why it matters:** risk analysis is repeated, not done once. Saying this matches ISO 27001's "continual improvement" (clause 10).

---

## Part 4: regulation (context only)

### NIS2
**What it is:** an EU directive that requires "essential" and "important" entities to manage cyber risk, report incidents and secure their supply chain. Each member state has to transpose it into national law.
**Example:** a hospital that is a client of an accounting firm falls under NIS2, so it asks its suppliers, including the accounting firm, about their security.
**Why it matters:** this is why small suppliers that are not covered themselves still get asked for ISO 27001 or a risk analysis.

### DORA
**What it is:** an EU regulation on digital operational resilience for the financial sector. It has applied since 17 January 2025.
**Example:** a bank client requires the firm to report incidents within an agreed time, because the bank must manage its ICT third-party risk under DORA.
**Why it matters:** it is the main driver of GRC hiring in banks and insurers in Paris.

---

Sources: [ANSSI, EBIOS RM method page](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/), [EBIOS RM guide v1.5 (FR, PDF)](https://cyber.gouv.fr/sites/default/files/document/20240901_Guide-EBIOS-RM-V1.5.pdf), [EBIOS RM guide 2018 (EN, PDF)](https://cyber.gouv.fr/sites/default/files/2019/11/anssi-guide-ebios_risk_manager-en-v1.0.pdf). The ISO standards are paywalled; only control IDs and titles are used here.
