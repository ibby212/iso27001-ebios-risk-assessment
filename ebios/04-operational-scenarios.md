# Workshop 4: Operational scenarios

Each strategic scenario is broken into technical steps using the four phases from the EBIOS guide: **Know** (reconnaissance), **Enter** (initial access), **Find** (move to the target), **Exploit** (reach the objective). Each step is mapped to MITRE ATT&CK and to the control that covers it **today**, with a link to the evidence. Where nothing covers a step, the table says **none**.

Likelihood scale: V1 Unlikely, V2 Likely, V3 Very likely, V4 Near certain.

A rule I applied throughout: **a detection lowers likelihood only if someone acts on the alert in time.** The firm has no 24/7 monitoring, so an alert that fires at 2 a.m. on a Saturday is read on Monday. Detection alone rarely moves a rating by more than one level.

---

## OS1 (from SS1): ransomware through phishing

| Phase | Step | ATT&CK | Covered by (today) | Evidence |
| --- | --- | --- | --- | --- |
| Know | Collect staff email addresses from the website | T1589.002 | none | |
| Enter | Email with an ISO attachment | T1566.001 | Reported-email triage process | [phishing-triage-lab case 05](https://github.com/ibby212/phishing-triage-lab/blob/main/reports/en/case05.md) (GuLoader in an ISO) |
| Enter | User opens it, payload runs | T1204.002 | Microsoft Defender real-time protection | Glasshouse README, "Safe handling" |
| Enter | Encoded PowerShell downloads the next stage | T1059.001, T1027 | **D1** Suspicious PowerShell | [D1 rule](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/detections/D1_suspicious_powershell.spl), `evidence/S3-02-d1-encoded-powershell.jpg` |
| Find | Remote execution through WMI | T1047 | **D3** Shell from unusual parent | [D3 rule](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/detections/D3_unauthorized_shell_spawn.spl), `evidence/S3-05-d3-wmi-parent.jpg` |
| Exploit | Exfiltrate over HTTPS | T1567, T1048 | none (no egress anomaly detection on AWS) | |
| Exploit | Encrypt data, delete shadow copies | T1486, T1490 | none (no EDR, **no tested backup**) | |

**Likelihood:** V4 with no controls, **V3 today**. D1 and D3 do catch the execution steps (6/6 test runs detected, 0 baseline false positives: [scoring.md](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/notes/scoring.md)). It stays at V3 because nobody watches the alerts out of hours and there is no backup to fall back on.

**Weakness found while writing this:** D1 excluded any command line containing `\lab\` to silence the firm's own admin scripts. An attacker who dropped a script into a folder with `\lab\` in its path bypassed it. That is a path-based allowlist. Fixed 2026-12-08 (treatment T4): D1 now allowlists only `C:\lab\install_win_endpoint.ps1` run with `-File`, and still alerts if that command line has an encoding, download or hidden-window option ([before and after](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/notes/scoring.md#d1-tuning-before-and-after)).

## OS2 (from SS2): ransomware through the IT contractor

| Phase | Step | ATT&CK | Covered by (today) | Evidence |
| --- | --- | --- | --- | --- |
| Know | Identify the firm's IT contractor (LinkedIn, website footer) | T1591.002 | none | |
| Enter | Phish or buy the contractor's credentials | T1078 | none on the firm's side | |
| Enter | RDP to `win01` | T1021.001 | Firewall: `win01` reachable from one IP only | Glasshouse README, "Safe handling" |
| Find | Admin rights on all servers (shared contractor account) | T1078.003 | none | |
| Exploit | Encrypt data, delete backups and shadow copies | T1486, T1490 | none | |

**Likelihood:** V3 with no controls, **V2 today**. The single-IP restriction forces the attacker to compromise the contractor's own network first, which raises the cost. But no MFA on RDP and no alert on admin logons means that once inside, nothing stops them.

## OS3 (from SS3): payment fraud through a hijacked mailbox

| Phase | Step | ATT&CK | Covered by (today) | Evidence |
| --- | --- | --- | --- | --- |
| Know | Learn who handles payroll | T1591.004 | none | |
| Enter | Credential phishing with a fake Microsoft sign-in page | T1566.002 | Reported-email triage | [case 01](https://github.com/ibby212/phishing-triage-lab/blob/main/cases/case01/notes.md), [case 02](https://github.com/ibby212/phishing-triage-lab/blob/main/reports/en/case02.md) (passes SPF/DKIM/DMARC) |
| Find | Log into the mailbox, add a rule hiding replies | T1078.004, T1564.008 | none (mail logs not in the SIEM) | |
| Exploit | Send a "new bank details" request from the real mailbox | T1534 | none (no call-back procedure) | |

**Likelihood:** **V3 today**. Triage only helps when someone reports the email. Case 02 shows a phish that passes all three email authentication checks, so filtering will not stop every one of them.

## OS4 (from SS4): client portal exploited

This chain was run live against the lab by a teammate, unannounced, and reconstructed from `eve.json`.

| Phase | Step | ATT&CK | Covered by (today) | Evidence |
| --- | --- | --- | --- | --- |
| Know | Scan the portal | T1595 | none | |
| Enter | Command injection | T1190, T1059.004 | Suricata SID **9000011** | [rules](https://github.com/ibby212/suricata-opnsense-detection-lab/blob/main/rules/lab-custom.rules), [README](https://github.com/ibby212/suricata-opnsense-detection-lab#readme) |
| Enter | Upload and use a web shell | T1505.003 | SID **9000010** (tuned, 5 false positives down to 0) | same |
| Find | Bind shell on a raw TCP port | T1059.004, T1095 | SID **9000040** | same |
| Exploit | DNS tunnelling exfiltration | T1071.004, T1048 | SID **9000030** | same |
| Exploit | Exfiltration over HTTPS on 443 | T1071.001, T1573 | none (encrypted, so content rules cannot see it) | lesson recorded in the README |

**Likelihood:** V4 with no controls, **V3 today**. Every stage was detected, but Suricata runs in IDS mode (alert only, no block), and the portal itself is vulnerable (DVWA stands in for it). Detection without blocking, on an exploitable application, does not make this unlikely.

## OS5 (from SS5): SSH brute force on `lin01`

| Phase | Step | ATT&CK | Covered by (today) | Evidence |
| --- | --- | --- | --- | --- |
| Know | Internet-wide scan finds port 22 | T1595.001 | none | |
| Enter | Password guessing | T1110.001 | **D2** SSH brute force (fired on 40 attempts in one minute) | [D2 rule](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/detections/D2_ssh_bruteforce.spl), [runbook](https://github.com/ibby212/cloud-splunk-detection-lab/blob/main/runbooks/D2-ssh-bruteforce.md) |
| Exploit | Shell sold or used for SS1 | T1078 | none | |

**Likelihood:** **V2 today**. Password authentication is still allowed. The D2 runbook itself lists "disable password auth and require keys" as hardening still to do.

## OS6 (from SS6): ex-employee keeps access

| Phase | Step | ATT&CK | Covered by (today) | Evidence |
| --- | --- | --- | --- | --- |
| Enter | Log in after leaving | T1078 | HR-driven deprovisioning and emergency disable in midPoint | [IAM lab 4](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/04-identity-lifecycle-jml) |
| Find | Use access they should not still have | T1078 | Access certification campaign, audit log | [IAM lab 6](https://github.com/ibby212/iam-keycloak-midpoint-labs/tree/main/06-identity-governance) |
| Exploit | Download the client list | T1530 | none | |

**Likelihood:** **V1 today**. This is the scenario where the existing controls do the most work: disabling a leaver in midPoint cut their app access straight away in the lab.
