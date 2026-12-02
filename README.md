# 🛡️ ApexPlanet Cybersecurity & Ethical Hacking Internship

![Internship](https://img.shields.io/badge/Internship-ApexPlanet%20Software-blue)
![Duration](https://img.shields.io/badge/Duration-60%20Days-green)
![Domain](https://img.shields.io/badge/Domain-Cybersecurity%20%26%20Ethical%20Hacking-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> 60-day AICTE-recognized cybersecurity and ethical hacking internship by ApexPlanet Software Pvt. Ltd.
> Completed by Manivel R | B.E. CSE (AI & ML) | Anna University, Tiruchirappalli | 2026

---

## 👨‍💻 About Me

| Field | Details |
|-------|---------|
| **Name** | Manivel R |
| **College** | University College of Engineering, BIT Campus, Anna University |
| **Degree** | B.E. Computer Science Engineering (AI & ML) |
| **GitHub** | [@manivelx](https://github.com/manivelx) |
| **Portfolio** | [manivelx.github.io](https://manivelx.github.io) |

---

## 📋 Internship Overview

| Detail | Info |
|--------|------|
| **Organization** | ApexPlanet Software Pvt. Ltd. |
| **Program** | Cybersecurity & Ethical Hacking |
| **Duration** | 60 Days (June – August 2026) |
| **Mode** | Remote |
| **Website** | [apexplanet.in](https://www.apexplanet.in) |

---

## 🗂️ Task Summary

| Task | Topic | Timeline | Status |
|------|-------|----------|--------|
| [Task 1](./Task%201/) | Foundation & Environment Setup | Days 1–12 | ✅ Completed |
| [Task 2](./Task%202/) | Network Security & Scanning | Days 13–24 | ✅ Completed |
| [Task 3](./Task%203/) | Web Application Security | Days 25–36 | ✅ Completed |
| [Task 4](./Task%204/) | Exploitation & System Security | Days 37–48 | ✅ Completed |
| [Task 5](./Task%205/) | Capstone Project & Incident Response | Days 49–60 | ✅ Completed |

---

## 🧪 Lab network changes across tasks

The private lab subnet changes between the task environments; the IP addresses below are task-specific and are not expected to remain identical throughout the internship.

| Tasks | VirtualBox network | Documented addressing |
|---|---|---|
| Tasks 1–3 | Host-Only Adapter | Task 1 describes the `192.168.56.x` network; Tasks 2–3 document Metasploitable2 at `192.168.56.101`. |
| Task 4 | NAT Network | Kali attacker: `192.168.93.128`; Metasploitable2 target: `192.168.93.129`. |
| Task 5 | Isolated VirtualBox lab network | The Task 5 README does not publish a fixed IP address. Refer to its report and network diagram for the capstone topology. |

Task 4's `192.168.93.0/24` addressing reflects a separate NAT Network configuration, not an error in the earlier Host-Only task records. Use the target address documented for the relevant task when following its commands.

---

## 📁 Repository Structure

```text
apexplanet-cybersecurity-internship/
├── README.md
├── Task 1/
│   ├── README.md
│   ├── Screenshots/
│   ├── task1-cheatsheet.md
│   └── task1-notes.md
├── Task 2/
│   ├── README.md
│   ├── ip-tables.png
│   ├── open-vas-report.pdf
│   ├── task2-cheatsheet.md
│   ├── task2-nmap-report.txt
│   └── task2-notes.md
├── Task 3/
│   ├── README.md
│   ├── csrf-demo.html
│   ├── screenshots/
│   ├── task3-cheatsheet.md
│   └── task3-notes.md
├── Task 4/
│   ├── README.md
│   ├── malware-analysis/
│   ├── screenshots/
│   ├── task4-cheatsheet.md
│   └── task4-notes.md
└── Task 5/
    ├── README.md
    └── DVWA-Pentest-Task5/
        ├── report/
        │   ├── DVWA_Pentest_Report.docx
        │   └── DVWA_Pentest_Report.pdf
        ├── diagrams/
        │   └── network_diagram.svg
        ├── scripts/
        │   └── log_detection.py
        ├── evidence/
        │   ├── sqli/
        │   ├── xss/
        │   ├── csrf/
        │   ├── file_inclusion/
        │   └── incident_response/
        ├── logs/
        │   └── sample_access.log
        └── docs/
            └── procedure.md
```

---

## 🧰 Tools & Technologies Used

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-0E83CD?style=flat&logo=nmap&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat&logo=burpsuite&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat&logo=metasploit&logoColor=white)

- **OS:** Kali Linux
- **Virtualization:** VirtualBox / VMware
- **Target VM:** Metasploitable2, DVWA
- **Tools:** Nmap, Wireshark, Burp Suite, Netcat, Metasploit, OpenSSL, Hydra

---

## 📚 Skills Covered

- ✅ CIA triad, threat types, and attack vectors
- ✅ Lab environment setup for Kali Linux and Metasploitable2
- ✅ Linux fundamentals and networking commands
- ✅ OSI model, TCP/IP, and subnetting
- ✅ Cryptography, hashing, and OpenSSL usage
- ✅ Tool familiarity with Nmap, Wireshark, Burp Suite, and Netcat
- ✅ Reconnaissance, scanning, and basic firewall analysis
- ✅ Web application security and OWASP Top 10 concepts
- ✅ Exploitation, post-exploitation, and incident response

---

## 📌 Disclaimer

> All activities in this repository were performed in a controlled lab environment for educational purposes only.
> Unauthorized use of these techniques on real systems without permission is illegal and unethical.
> This internship follows responsible disclosure and ethical hacking principles.

---

*© 2026 Manivel R | ApexPlanet Software Pvt. Ltd. Internship*
