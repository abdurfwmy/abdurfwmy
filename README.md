# Hi, I'm Abdurrahman Fawmy

Final-year **BSc (Hons) Cyber Security & Digital Forensics** student in Sri Lanka, focused on **security operations (SOC)**, **detection & response** and **email / web application security**.

Open to SOC Analyst, Security Analyst and junior cybersecurity or cloud security roles in Sri Lanka or remote.

**Portfolio:** [abdurfwmy.github.io](https://abdurfwmy.github.io)

> "I learn security by building it: I attack a system, detect the attack, and write the fix."

---

### Featured projects

**[Home SOC Lab](https://github.com/abdurfwmy/home-soc-lab)** — Wazuh SIEM + Windows Active Directory + Sysmon
Ran real attacks from Kali (password spraying, brute force, Kerberoasting, post-exploitation) and detected them with **6 custom rules mapped to MITRE ATT&CK** — 5/6 validated end-to-end, with incident reports.

**[SOC Alert Triage Bot](https://github.com/abdurfwmy/soc-alert-triage-bot)** — AI-assisted Tier-1 triage
Ingests Wazuh alerts, enriches them (GeoIP, threat intel, asset/account context, MITRE ATT&CK), scores the risk, correlates bursts, and auto-decides **escalate / investigate / monitor / close** — with a written reason each time. Adds guardrailed analyst briefs (the model explains, never decides), a human-approval gate for closures, and an evaluation against 36 analyst-labelled alerts. 33 tests, no dependencies.

**[DetectForge](https://github.com/abdurfwmy/detection-as-code-pipeline)** — detection-as-code
Sigma-style YAML rules mapped to MITRE ATT&CK, where every rule carries its own tests. A Python engine and CLI validate rules, run the tests, replay sample logs and report coverage, with GitHub Actions re-checking on every commit. 10 rules, 25 tests, 0 false alerts on the benign sample.

**[Phishing Email Triage Analyzer](https://github.com/abdurfwmy/phish-triage-analyzer)** — reported-email first pass
Parses `.eml`, runs **SPF/DKIM/DMARC** + header checks, detects lookalike / impersonation senders, analyses URLs and attachments, and returns a verdict with an **IOC export**. Offline by design. 8 tests.

**[AEGIS: AI-Powered Web Vulnerability Scanner](https://github.com/abdurfwmy/AEGIS-AI-Web-Vulnerability-Scanner)** — final-year project
Combines Google Gemini, a custom scikit-learn model and a **fail-closed safety controller** to detect and verify **SQL injection, XSS and SSTI**. Gradient Boosting 0.85 F1 · 70 automated tests · HTML / JSON / PDF reports.

### Skills

| Area | Tools and topics |
|---|---|
| Security operations | SIEM (Wazuh), Sysmon, log analysis, alert triage, detection engineering, incident response, MITRE ATT&CK |
| Email & web security | Phishing analysis (SPF/DKIM/DMARC, IOCs), OWASP Top 10, SQL injection, XSS, DVWA |
| Programming & automation | Python (Requests, BeautifulSoup, scikit-learn, pandas, pytest), Bash, PowerShell, SQL, Git |
| Networking & systems | TCP/IP, DNS, Wireshark, Nmap, Kali Linux, Windows AD, VMware; Azure & AWS fundamentals |
| Forensics | Autopsy disk image analysis, evidence handling |

### Certifications

- **Fortinet NSE 1 Certified in Cybersecurity** · Fortinet · Dec 2026 · [Verify on Credly](https://www.credly.com/badges/86ee2c3a-3476-4dd9-bfe5-050e79579306/public_url)
- **Fortinet NSE 2 Certified in Cybersecurity** · Fortinet · Dec 2026 · [Verify on Credly](https://www.credly.com/badges/71686d45-4b53-471a-a242-b3a483b7e061/public_url)
- **Fortinet NSE 3 Certified in Cybersecurity** · Fortinet · Dec 2026 · [Verify on Credly](https://www.credly.com/badges/a6d762cc-3e6e-47c7-a5a2-42541c635aa9/public_url)
- **Fortinet FortiGate 7.6 Operator** · Fortinet · Dec 2026 · [Verify on Credly](https://www.credly.com/badges/04886a85-41b5-4056-a9a8-07878a31ad8d/public_url)
- **AI Fluency: Framework & Foundations** · Anthropic · Nov 2026 · [Verify](https://verify.skilljar.com/c/3ra378es5bu9)
- **Introduction to CIP** · OPSWAT Academy · Sep 2026
- **Microsoft Learn: Security, Compliance & Identity** · 2026

### Contact

[Website](https://abdurfwmy.github.io) · [LinkedIn](https://www.linkedin.com/in/abdurfwmy)
