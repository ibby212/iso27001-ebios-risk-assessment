# Workshop 3: Strategic scenarios

## 3.1 Ecosystem: stakeholder threat level

Each stakeholder (partie prenante) gets a 1–4 rating on four criteria:

- **Dependence:** how much the firm relies on them.
- **Penetration:** how much access they have into the firm's systems.
- **Cyber maturity:** how good their own security is.
- **Trust:** how far the firm can verify their intentions and behaviour.

Threat level = (dependence × penetration) / (maturity × trust). The bands below follow the example thresholds in the ANSSI guide: under 0.9 is *watch*, 0.9 to under 2.5 is *control*, and 2.5 or more is *danger*. A stakeholder in the danger band is a **critical stakeholder** and gets its own measures.

| ID | Stakeholder | Dep. | Pen. | Mat. | Trust | Threat level | Zone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PP1 | External IT contractor (admin access to every server) | 4 | 4 | 2 | 3 | 16 / 6 = **2.67** | **Danger** |
| PP2 | Clients (upload files through the portal and SFTP) | 3 | 2 | 1 | 2 | 6 / 2 = **3.00** | **Danger** |
| PP3 | AWS (hosting) | 4 | 2 | 4 | 4 | 8 / 16 = 0.50 | Watch |
| PP4 | Mailbox provider | 4 | 2 | 4 | 3 | 8 / 12 = 0.67 | Watch |
| PP5 | Payroll software vendor (SaaS) | 3 | 2 | 3 | 3 | 6 / 9 = 0.67 | Watch |
| PP6 | Government filing portals | 4 | 1 | 4 | 4 | 4 / 16 = 0.25 | Watch |

The result I did not expect: the **clients** are as dangerous as the contractor. They are small businesses with low maturity (rated 1), and they push files straight into the firm's portal and SFTP drop. An infected client laptop is a realistic way into the firm.

## 3.2 Strategic scenarios

| ID | Risk origin / objective | Attack path (high level) | Feared event | Severity |
| --- | --- | --- | --- | --- |
| SS1 | P1 Ransomware: encrypt + extort | Phishing email (or infected file from a client, PP2) gets a staff member to run malware. Attacker spreads to `win01`, steals then encrypts client data | ER1, ER2 | **G4** |
| SS2 | P1 Ransomware: encrypt + extort | Attacker steals the IT contractor's (PP1) credentials and uses the contractor's remote admin access to reach every server | ER2 | **G4** |
| SS3 | P2 Payment fraud: divert payments | Credential phishing takes over a staff mailbox. Fraudster sends a "new bank details" request and payroll payee details get changed | ER3 | **G3** |
| SS4 | P3 Access broker: foothold | Exploit the client portal (command injection, web shell), then pivot inward and exfiltrate | ER1, ER5 | **G4** |
| SS5 | P3 Access broker: foothold | Brute-force SSH on `lin01` from the internet, then sell or use the shell | ER1, ER2 | **G4** |
| SS6 | P4 Departing employee: client list | Ex-employee's accounts are not removed, so they download the client list after leaving | ER1 (limited) | **G3** |

## 3.3 Measures on the ecosystem

These come from the danger-zone stakeholders and feed workshop 5:

- **PP1 contractor:** MFA on all remote admin access, named accounts (no shared admin), security clause in the contract (Annex A 5.20), and logging of every contractor session.
- **PP2 clients:** scan every uploaded file before staff open it, block executable and disk-image types (`.iso`, `.exe`, `.js`) on the portal, and warn clients in the onboarding pack.
