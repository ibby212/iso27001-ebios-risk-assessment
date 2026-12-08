# ISO 27001 + EBIOS RM risk assessment, built on my security labs

My other projects show I can **detect** attacks. This one asks the question a company asks first: **which attacks actually matter to us, and are we covered against them?** I answered it for a fictional 15-person accounting firm whose IT is modelled on the labs I built, using the two frameworks French companies use for this.

## The two frameworks, in two lines each

**ISO/IEC 27001** is the international standard companies get audited against to prove they manage security properly. Its Annex A is a list of 93 security controls (logging, access control, backups, and so on), and a company must state which ones apply to it and whether they are in place. That document is the **Statement of Applicability (SoA)**.

**EBIOS Risk Manager** is the risk analysis method of ANSSI, the French national cybersecurity agency. It works in five steps ("workshops"): what the business must protect, who would attack it, how, how likely that is, and what to do about it. ISO 27001 requires a risk analysis but does not say how to do one, so in France EBIOS RM is a common way to do it.

**How they fit:** EBIOS finds the risks, and the SoA shows which controls answer them and where the proof is.

## What I did

1. Described the firm: what it does, what data it holds, which servers run it (**workshop 1**).
2. Listed who would realistically attack it: ransomware gangs, payment fraudsters, automated scanners, a departing employee (**workshops 2–3**).
3. Broke each attack into technical steps mapped to MITRE ATT&CK, and checked which of my real detections would catch each step (**workshop 4**).
4. Scored every risk before and after fixes and wrote the treatment plan (**workshop 5** and the **risk register**).
5. Went through all 93 ISO controls and marked each one implemented, partial, planned, not implemented or excluded, with a link to the evidence (**SoA**).
6. Turned the gaps into a three-phase fix plan (**remediation plan**).

## Results

| | |
| --- | --- |
| Risk scenarios assessed | 6, from 4 types of attacker |
| Critical risks today | 2: ransomware through phishing, client portal hacked |
| After the fixes | None above Medium |
| ISO controls reviewed | 93: 87 apply, 6 excluded with a reason |
| In place with evidence | 9 fully, 25 partly |
| Fixes planned | 14, three of them free and doable in a month |

## What I found

- **Detecting an attack is not the same as being safe from it.** My detections caught 6 out of 6 test attacks, but a 15-person firm has nobody reading alerts at 2 a.m. Ransomware stays Critical until someone is on call and a backup has actually been restored.
- **The firm's clients are as risky as its IT contractor.** Small-business clients with weak security upload files straight into the firm's portal. In the EBIOS supplier scoring they rated 3.0, above the contractor who has admin access (2.67).
- **Writing this up found a hole in one of my own detections.** Rule D1 ignored any command containing `\lab\`, so an attacker who ran a script from a folder with that name got past it. I've since fixed it: the rule now allowlists one exact script and still alerts if that command line is encoded or hidden ([before and after](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/notes/scoring.md#d1-tuning-before-and-after)).
- **Payment fraud is the cheapest risk to fix.** Calling back a known phone number before changing anyone's bank details takes it from High to Low at no cost.

## Files

| File | What it is |
| --- | --- |
| [risk-register.csv](register/risk-register.csv) | The 6 risks, scored before and after fixes |
| [statement-of-applicability.md](iso27001/statement-of-applicability.md) | All 93 ISO controls with status and evidence (also as [CSV](iso27001/soa.csv)) |
| [remediation-plan.md](gaps/remediation-plan.md) | What to fix first, in three phases |
| [ebios/](ebios/) | The five EBIOS workshops: how I got to the register |
| [glossary.md](docs/glossary.md) | Every term defined, with an example |
| [resume-fr.md](docs/resume-fr.md) | Summary in French |

## How this connects to my other projects

Each of my labs answers a technical question. This project uses them as the firm's IT and treats their outputs as audit evidence:

| My lab | What it gives this project | Used in |
| --- | --- | --- |
| [cloud-splunk-detection-lab](https://github.com/ibby212/cloud-splunk-detection-lab): Splunk SIEM on AWS, 3 detections, runbooks | Proof of logging, monitoring and incident handling | Ransomware and SSH scenarios (workshop 4). SoA 8.15 Logging, 8.16 Monitoring, 5.24–5.26 Incident management |
| [suricata-opnsense-detection-lab](https://github.com/ibby212/suricata-opnsense-detection-lab): firewall + IDS, 5 custom rules, live attack chain | Proof of network security, plus a real attack chain to analyse | Portal attack scenario (workshop 4). SoA 8.20 Networks security, 8.12 Data leakage prevention |
| [phishing-triage-lab](https://github.com/ibby212/phishing-triage-lab): 4 real phishing emails analysed | Proof of email threat handling and threat intelligence | Phishing and payment fraud scenarios. SoA 5.7 Threat intelligence, 6.8 Event reporting |
| [iam-keycloak-midpoint-labs](https://github.com/ibby212/iam-keycloak-midpoint-labs): SSO, MFA, joiner/mover/leaver | Proof of access control | Ex-employee scenario. SoA 5.15–5.18 Access control, 8.5 Secure authentication |

It also works in the other direction. The risk analysis found what my labs **don't** cover: no tested backup, no out-of-hours alert response, no cloud audit logging. Those gaps are what I would build next.

## Scope and honesty

- The firm, its staff, clients and IT contractor are fictional. The four labs are real but were built separately, not as one network.
- Email and staff laptops exist in no lab. They are marked **assumed** and none of their controls are claimed.
- A control counts as "implemented" only if a linked file or screenshot shows it.
- Method: EBIOS RM as described in the [ANSSI guide](https://cyber.gouv.fr/securisation/analyse-des-risques/methode-ebios-rm/). Control IDs and titles come from ISO/IEC 27001:2022 Annex A. The standard's text is copyrighted and not reproduced.

**New to the vocabulary?** Every term is defined in the [glossary](docs/glossary.md).
