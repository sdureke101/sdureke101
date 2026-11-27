Hi, I'm Sean 👋

I'm working towards a role in security operations and detection engineering. I like building the whole loop: collecting telemetry, writing detections, attacking my own systems to prove they work, and writing up what I find.

🎓 Master's student; my thesis applies machine learning to intrusion detection
🛡️ Interested in: SIEM engineering, threat detection, incident response, ML for security
📫 Reach me: https://www.linkedin.com/in/sean-dureke-a23769338/
🔭 Featured project
Azure SOC Detection Lab
A cloud SOC built from code, attacked on purpose, and tested on every push.

Infrastructure as code: Terraform builds a Wazuh SIEM, a Windows endpoint (Sysmon) and a Linux endpoint (auditd + Suricata) on Azure, locked to one admin IP, with nightly auto-shutdown.
16 detections mapped to MITRE ATT&CK, covering credential dumping, persistence, discovery, ransomware precursors, reverse shells and port scans.
Adversary simulation with Atomic Red Team, logged as a timeline for incident reports.
ML flow detector that scores Suricata network flows and raises Wazuh alerts.
LLM alert triage: high-severity alerts get a structured summary, with prompt-injection-aware handling of attacker-controlled fields.
Detection CI: 28 test events run through a real Wazuh engine on every push (20 must fire, 8 benign look-alikes must stay quiet). The tests caught three silent detection failures, which are documented in the repo.
Wazuh Sysmon auditd Suricata Terraform Azure Python MITRE ATT&CK Atomic Red Team GitHub Actions

🧰 Tools and skills
Security: Wazuh · Sysmon · auditd · Suricata · MITRE ATT&CK · Atomic Red Team · incident response Cloud & infrastructure: Azure · Terraform · Linux · Windows Server · Docker Programming: Python · Bash · PowerShell · scikit-learn Practices: detection-as-code · CI testing with GitHub Actions · technical writing

📌 Currently
Running live attack simulations in the SOC lab and writing the incident report
Plugging my thesis model into the lab as a live network detector

<!--
**sdureke101/sdureke101** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
