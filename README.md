# Networkwalks Cybersecurity Internship

Documentation, investigation reports, packet analysis artifacts, pentest reports and scorecards for the Cybersecurity Internship at Networkwalks.

---

## Internship Roadmap

| Track | Module / Focus Area | Documentation & Proofs | Status |
|:---:|:---|:---|:---:|
| **Week 1** | **SOC & Packet Forensics (Wireshark)** | [Week 1 Adv Project](Week1%20Adv%20Project/wireshark%20soc%20project_report.md) | **Completed (100%)** |
| **Week 2** | **Footprinting & Network Scanning (theHarvester, Zenmap)** | [Week 2 Pentest Report](Week2%20Project/readme.md) | **Completed** |
| **Week 3** | **Password Cracking (John the Ripper, NetworkWalks Tools)** | [Week 3 Password Cracking Report](Week3%20Project/Week3_Password_Cracking_Report.docx) | **Completed** |
| **Week 4** | **Black-Box Web App Pentest (SQLi, Password Cracking, Metadata Recon)** | [Week 4 Pentest Report](Week4%20Project/readme.md) | **Completed** |

---

## Week 1: Wireshark SOC Project Module (Score: 600 / 600)

Complete investigation write-up: **[Wireshark SOC Project Report](Week1%20Adv%20Project/wireshark%20soc%20project_report.md)**

| Lab | Investigation Objective | Protocol & Filter Focus | Score | Proof of Completion |
|:---:|:---|:---|:---:|:---:|
| **Lab 3** | Identify the Attacker's IP | Reconnaissance triage, TCP SYN port scanning, host discovery | 100/100 | [View Result](Week1%20Adv%20Project/Lab%203%20Result%20-%20Yash%20Kumar%20Kumawat.png) |
| **Lab 4** | Follow TCP Stream (Part 1) | TCP conversation stream reassembly, sensitive data exposure | 100/100 | [View Result](Week1%20Adv%20Project/Lab%204%20Result%20-%20Yash%20Kumar%20Kumawat.png) |
| **Lab 5** | Follow TCP Stream (Part 2) | Hidden payload discovery, backup server transfer analysis | 100/100 | [View Result](Week1%20Adv%20Project/Lab%205%20Result%20-%20Yash%20Kumar%20Kumawat.png) |
| **Lab 6** | HTTP Plain Text Credentials | Cleartext HTTP POST analysis, authentication credential snooping | 100/100 | [View Result](Week1%20Adv%20Project/Lab%206%20Result%20-%20Yash%20Kumar%20Kumawat.png) |
| **Lab 7** | Catch the Brute Force Attacker | Authentication spray detection, HTTP 401/403/200 status pattern mapping | 100/100 | [View Result](Week1%20Adv%20Project/Lab%207%20Result%20-%20Yash%20Kumar%20Kumawat.png) |
| **Lab 8** | Catch the Call Scammer | SIP call flow analysis, RTP G.711 PCMU voice stream audio replay | 100/100 | [View Result](Week1%20Adv%20Project/Lab%208%20Result%20-%20Yash%20Kumar%20Kumawat.png) |

---

## Week 2: Footprinting & Network Scanning (Pentest Phases 1 & 2)

Complete pentest write-up: **[Week 2 Penetration Testing Report](Week2%20Project/readme.md)** · Authorization: **[Letter of Authorization](Week2%20Project/Letter-of-Authorization.md)**

| Module | Objective | Tool & Technique | Key Result | Proof |
|:---:|:---|:---|:---|:---:|
| **W2-PM4** | Passive footprinting of networkwalks.com | theHarvester 4.11.1 using crtsh, duckduckgo, yahoo, hackertarget and rapiddns | 16 host records found; cPanel/Webmail/WebDisk portals all on one IP (192.232.216.135); no emails leaked | [View Result](Week2%20Project/screenshots/03-harvester-results.png) |
| **W2-PM5** | Network scanning of own lab subnet 192.168.46.0/24 | Zenmap / Nmap 7.99: Ping, Quick and Intense scans, Topology | 4 live hosts, no open TCP ports, DNS 53/tcp filtered on gateway, OS fingerprint blocked | [View Result](Week2%20Project/screenshots/11-zenmap-topology.png) |
| **W2-PM-FINAL** | Detailed pentest report | Findings, severity ratings, recommendations | 8 findings documented with remediation steps | [View Report](Week2%20Project/readme.md) |

---

## Week 3: Password Cracking (John the Ripper & NetworkWalks Tools)

Complete report: **[Week 3 Password Cracking Report](Week3%20Project/Week3_Password_Cracking_Report.docx)**

| Module | Objective | Tool & Technique | Key Result | Proof |
|:---:|:---|:---|:---|:---:|
| **W3-PM1** | Recover the password of My Locked PDF1.pdf | Online HashCrack extractor, Johnny 2.2 GUI, John the Ripper 1.9.0-jumbo-1 (`john`, `john --show`) | Password `good-luck`; flag `nw{cybersecurity_flag_captured_2608}` | [View Result](Week3%20Project/screenshots/05-johnny-cracked.png) |
| **W3-PM2** | Recover the password of My Locked PDF1 (for NW Tools Lab WK3-PM2).pdf | NetworkWalks Hash Calculator and Password Cracker (dictionary attack, built-in list of 100 passwords) | Password `password1`; flag `nw{networkwalks_flag1_jtr_270521_1}` | [View Result](Week3%20Project/screenshots/11-nw-cracking-match.png) |

---

## Week 4: Mediroza General Hospital — Black-Box Pentest

Complete pentest write-up: **[Week 4 Penetration Testing Report](Week4%20Project/readme.md)** · Full report (PDF): **[Penetration Testing Report - Mediroza General Hospital.pdf](Week4%20Project/Penetration%20Testing%20Report%20-%20Mediroza%20General%20Hospital.pdf)**

| Milestone | Objective | Tool & Technique | Key Result | Proof |
|:---:|:---|:---|:---|:---:|
| **W4-PM1** | Initial access via the patient login portal | `robots.txt` enumeration, username enumeration, SQL injection (`admin' --`) | Full authentication bypass with no valid credentials; 3 encrypted patient PDFs downloaded | [View Result](Week4%20Project/screenshots/ss05_06_login_and_reports.png) |
| **W4-PM2** | Cracking the encrypted PDF reports | Networkwalks Hash Calculator + Password Cracker, John the Ripper (rockyou-style wordlist), `qpdf` | Reports 1 & 2 cracked (`123456`, `password`); Report 3 cracked (`!@#$%^&`) after default wordlist failed | [View Result](Week4%20Project/screenshots/ss09b_report3_jtr_success.png) |
| **W4-PM3** | Deep reconnaissance & secondary exposure | `exiftool` metadata analysis, directory-listing discovery on `/old/` | Leaked metadata pointed to a forgotten DB backup; full plaintext staff salary + shareholder data exposed | [View Result](Week4%20Project/screenshots/ss11_old_directory.png) |
| **W4-PM-FINAL** | Detailed pentest report | Findings, severity ratings, recommendations | 7 findings documented (3 Critical, 3 High, 2 Medium) with remediation steps | [View Report](Week4%20Project/readme.md) |

---

## Repository Structure

```text
networkwalks-cybersecurity-internship/
├── README.md
├── Week1 Adv Project/
│   ├── wireshark soc project_report.md
│   ├── Lab 3 Result - Yash Kumar Kumawat.png
│   ├── Lab 4 Result - Yash Kumar Kumawat.png
│   ├── Lab 5 Result - Yash Kumar Kumawat.png
│   ├── Lab 6 Result - Yash Kumar Kumawat.png
│   ├── Lab 7 Result - Yash Kumar Kumawat.png
│   └── Lab 8 Result - Yash Kumar Kumawat.png
├── Week2 Project/
│   ├── readme.md
│   ├── Letter-of-Authorization.md
│   └── screenshots/
│       ├── 01-harvester-help.png
│       ├── 02-harvester-scan.png
│       ├── 03-harvester-results.png
│       ├── 04-ip-a.png
│       ├── 05-nmap-version.png
│       ├── 06-zenmap-window.png
│       ├── 07-zenmap-ping-scan.png
│       ├── 08-zenmap-quick-scan.png
│       ├── 09-zenmap-intense-scan-1.png
│       ├── 09-zenmap-intense-scan-2.png
│       ├── 10-zenmap-ports-hosts.png
│       └── 11-zenmap-topology.png
├── Week3 Project/
│   ├── Week3 Password Cracking Report.pdf
│   └── screenshots/
│       ├── 01-john-folder.png
│       ├── 02-johnny-settings.png
│       ├── 03-onlinehashcrack-extract.png
│       ├── 04-johnny-settings-crop.png
│       ├── 05-johnny-cracked.png
│       ├── 06-pdf1-password-prompt.png
│       ├── 07-pdf1-flag.png
│       ├── 08-nw-password-cracker-empty.png
│       ├── 09-nw-hash-calculator-empty.png
│       ├── 10-nw-hash-copied.png
│       ├── 11-nw-cracking-match.png
│       ├── 12-nw-pdf2-password-prompt.png
│       ├── 13-nw-pdf2-flag.png
│       ├── 14-hash1-notepad.png
│       └── 15-john-cli-show.png
├── Week4 Project/
│   ├── readme.md
│   ├── Penetration Testing Report - Mediroza General Hospital.pdf
│   └── screenshots/
│       ├── ss01_robots.png
│       ├── ss02_loginpage.png
│       ├── ss03a_usernamenotfound.png
│       ├── ss03b_incorrectpassword.png
│       ├── ss04_sqlerror.png
│       ├── ss05_06_login_and_reports.png
│       ├── ss07a_hash_report1.png
│       ├── ss07b_hash_report2.png
│       ├── ss07c_hash_report3.png
│       ├── ss08a_crack_report1.png
│       ├── ss08b_crack_report2.png
│       ├── ss09a_report3_exhausted.png
│       ├── ss09b_report3_jtr_success.png
│       ├── ss10_exiftool.png
│       ├── ss11_old_directory.png
│       ├── ss12a_staff_table_part1.png
│       ├── ss12b_staff_table_part2.png
│       └── ss12c_shareholder_table.png
└── week-1-project/
```
