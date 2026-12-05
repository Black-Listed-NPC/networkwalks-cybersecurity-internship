# PENETRATION TESTING REPORT

### Mediroza General Hospital — Black-Box Web Application Pentest
**W4-PM-FINAL | CYBERSECURITY | NETWORKWALKS**

| Field | Detail |
|---|---|
| Pentester Name (Cybersecurity Professional) | Yash Kumar Kumawat |
| Program/Batch | B084D-Networkwalks |
| Target | `https://medirozahospital.com` (Networkwalks simulated lab environment) |
| Engagement type | Full black-box penetration test |
| Duration | 5 days |
| Authorization | Written authorisation granted by the client under the Networkwalks internship framework (same authorization model as [Week 2's Letter of Authorization](../Week2%20Project/Letter-of-Authorization.md)) |
| Full report | [Penetration Testing Report - Mediroza General Hospital.pdf](Penetration%20Testing%20Report%20-%20Mediroza%20General%20Hospital.pdf) |

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Scope and Methodology](#2-scope-and-methodology)
3. [Milestone 1: Initial Access](#3-milestone-1-initial-access)
4. [Milestone 2: Encryption Cracking](#4-milestone-2-encryption-cracking)
5. [Milestone 3: Deep Reconnaissance & Secondary Exposure](#5-milestone-3-deep-reconnaissance--secondary-exposure)
6. [Risk Rating](#6-risk-rating)
7. [Recommendations and Remediation](#7-recommendations-and-remediation)
8. [Conclusion and Lessons Learned](#8-conclusion-and-lessons-learned)

---

## 1. Executive Summary

Networkwalks conducted a 5-day authorised black-box penetration test against the web application of Mediroza General Hospital (`https://medirozahospital.com`) as the Week 4 capstone-style project of the Cybersecurity Internship (Batch B084D). The objective was to identify exploitable vulnerabilities, demonstrate real-world impact, and provide actionable remediation guidance.

The engagement uncovered a complete attack chain beginning with an information-disclosure misconfiguration (`robots.txt`) and ending in full exposure of confidential patient records, encrypted lab reports, internal staff salary data, and shareholder equity data. In total, **7 vulnerabilities** were identified, of which **3 were rated Critical**, 3 High, and 2 Medium. The most severe issue — a SQL injection flaw in the patient login portal — allowed complete authentication bypass with no valid credentials and directly enabled every subsequent compromise.

These findings represent a severe risk to patient confidentiality, regulatory compliance (healthcare data protection), and the hospital's financial/ownership information. Immediate remediation would be recommended before any such application is returned to production.

---

## 2. Scope and Methodology

| Item | Detail |
|---|---|
| Client | Mediroza General Hospital (simulated) |
| Target | `https://medirozahospital.com` |
| Engagement type | Full black-box penetration test |
| Duration | 5 days |
| Rules of engagement | Testing limited to the target domain only; no social engineering; no denial-of-service; no testing outside agreed scope |

**Methodology followed:**
1. Reconnaissance — passive enumeration of site structure via `robots.txt`
2. Entry-point identification — discovery of the patient login portal
3. Authentication testing — username enumeration and SQL injection probing
4. Exploitation — SQL injection login bypass
5. Data extraction — retrieval and decryption of confidential PDF reports
6. Deep reconnaissance — metadata analysis and secondary exposure discovery
7. Reporting — consolidation of findings into this report

**Tools used:** `curl`, web browser, Networkwalks Hash Calculator, Networkwalks Password Cracker (built-in wordlist + John the Ripper wordlist), `qpdf`, `exiftool`, `wget`.

---

## 3. Milestone 1: Initial Access

**Step 1 — Reconnaissance:** Running `curl https://medirozahospital.com/robots.txt` revealed three disallowed (hidden) directories: `/patient/`, `/staff/`, and `/old/`. Disclosing sensitive paths in `robots.txt` is itself a minor information-disclosure issue, as it tells an attacker exactly where to look.

![robots.txt disclosure](screenshots/ss01_robots.png)

**Step 2 — Entry point:** Navigating to `/patient/login.php` revealed a patient login portal — a natural target for authentication testing.

![Patient login page](screenshots/ss02_loginpage.png)

**Step 3 — Username enumeration:** Submitting a non-existent username (`bob`) returned *"Username not found"*, while submitting `admin` returned *"Incorrect password"*. This inconsistency confirms the `admin` account exists and constitutes a username enumeration vulnerability.

![Username not found](screenshots/ss03a_usernamenotfound.png)
![Incorrect password](screenshots/ss03b_incorrectpassword.png)

**Step 4 — SQL injection detection:** Submitting a single quote (`admin'`) in the username field triggered a raw MySQL syntax error (`mysqli_query()` warning), confirming the input was passed unsanitised into a SQL query.

![SQL syntax error](screenshots/ss04_sqlerror.png)

**Step 5 — Authentication bypass:** Using the payload `admin' --` as the username (with any password) successfully bypassed authentication, logging in as `admin` with no valid credentials. The `--` comment sequence nullified the password check entirely.

**Step 6 — Data retrieval:** Three confidential files were downloaded from the compromised portal: `patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`.

![Authenticated bypass and downloaded reports](screenshots/ss05_06_login_and_reports.png)

---

## 4. Milestone 2: Encryption Cracking

**Step 1 — Hash extraction:** Each PDF's password hash (format `$pdf$...`) was extracted using the Networkwalks Hash Calculator.

![Hash extracted - report 1](screenshots/ss07a_hash_report1.png)
![Hash extracted - report 2](screenshots/ss07b_hash_report2.png)
![Hash extracted - report 3](screenshots/ss07c_hash_report3.png)

**Step 2 — Cracking with the default wordlist:** Using the Networkwalks Password Cracker with its built-in top-100-passwords wordlist:
- `patient_report_1.pdf` → password **123456**
- `patient_report_2.pdf` → password **password**

![Report 1 cracked](screenshots/ss08a_crack_report1.png)
![Report 2 cracked](screenshots/ss08b_crack_report2.png)

**Step 3 — Cracking report 3:** The default wordlist failed against `patient_report_3.pdf` (*"Exhausted wordlist. No match."*). Switching to a larger John the Ripper (JTR) wordlist succeeded, recovering the password `!@#$%^&`. This demonstrates that weak-password cracking success depends heavily on wordlist coverage, and real attackers maintain multiple wordlists for this reason.

![Report 3 wordlist exhausted](screenshots/ss09a_report3_exhausted.png)
![Report 3 cracked with JTR wordlist](screenshots/ss09b_report3_jtr_success.png)

**Step 4 — Decryption:** The password-protected PDF was decrypted into a clean, unlocked copy using:
```bash
qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf
```
This unlocked copy was required so metadata tools could read all file properties.

---

## 5. Milestone 3: Deep Reconnaissance & Secondary Exposure

**Step 1 — Metadata analysis:** Running `exiftool report3_open.pdf` on the unlocked file revealed:
- **Author:** `j.malik`
- **Comments:** *"DB backup moved to /old before site migration, do not delete"*

This internal note, left in the file metadata, directly disclosed the location of a forgotten backup.

![exiftool metadata](screenshots/ss10_exiftool.png)

**Step 2 — Correlation with recon:** The `/old/` directory had already been flagged as disallowed in `robots.txt` during Milestone 1, confirming that thorough initial reconnaissance pays off later in an assessment.

**Step 3 — Directory listing exposure:** Navigating to `https://medirozahospital.com/old/` revealed that directory listing was enabled, exposing the backup file `mediroza_db_backup_2019.sql` for anyone to browse and download.

![/old/ directory listing](screenshots/ss11_old_directory.png)

**Step 4 — Backup retrieval:** The file was downloaded directly:
```bash
wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql
```

**Step 5 — Data extraction:** The raw SQL backup contained full `INSERT INTO` statements for the `staff` and `shareholders` tables, including employee names, job titles, departments, monthly salaries, and shareholder names, share percentages, and share classes — all stored and exposed in plain text.

![Staff salary table](screenshots/ss12a_staff_table_part1.png)
![Staff salary table (cont.)](screenshots/ss12b_staff_table_part2.png)
![Shareholder equity table](screenshots/ss12c_shareholder_table.png)

**Step 6 — Chain confirmation:** Cross-referencing the staff table confirmed that `j.malik` (Author field in the leaked PDF) corresponds to **Jameel Malik, IT Systems Administrator** — the same individual who moved the backup and left the note inside the file, completing the attack chain from metadata clue to root cause.

---

## 6. Risk Rating

| # | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration on login page | `/patient/login.php` | Medium |
| 2 | SQL injection — authentication bypass | `/patient/login.php` | **Critical** |
| 3 | Encrypted PDFs accessible after login bypass | `/patient/reports/` | High |
| 4 | Weak PDF passwords, crackable with a wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in patient PDF files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup folder with directory listing enabled | `/old/` | **Critical** |
| 7 | Confidential staff salaries and shareholder data exposed in plain text | `/old/mediroza_db_backup_2019.sql` | **Critical** |

**Justification highlights:**
- Finding #2 is rated Critical because it required no valid credentials and directly led to compromise of all patient records — a complete authentication bypass.
- Finding #6 is rated Critical because it exposed a full, unprotected database backup to any unauthenticated internet user.
- Finding #7 is rated Critical due to the sensitivity and regulatory implications of exposed personal/financial data (employee salaries, ownership/shareholder information) alongside patient data.

---

## 7. Recommendations and Remediation

- **Username enumeration:** Return an identical, generic error message (e.g. *"Invalid username or password"*) regardless of whether the username or password was incorrect.
- **SQL injection:** Replace dynamic/raw SQL string concatenation with parameterised queries or prepared statements across the entire application; never build queries using unsanitised user input.
- **PDF access control:** Store patient PDF reports outside the public web root, enforce authenticated/authorised access controls, and assign strong, unique passwords per file rather than common/weak passwords.
- **PDF metadata hygiene:** Strip all metadata from patient-facing documents before distribution (e.g. `exiftool -all= filename.pdf`) to prevent inadvertent disclosure of internal notes or authorship.
- **Directory listing & backup exposure:** Disable directory listing on all web-server folders, remove or relocate legacy backup files off the public web server entirely, and ensure database backups are never stored in a publicly accessible path.
- **General:** Conduct periodic authenticated and unauthenticated scans of the production web root for leftover/legacy files, and enforce a secure software development lifecycle (SDLC) review before deployment.

---

## 8. Conclusion and Lessons Learned

This engagement demonstrated how a single reconnaissance artifact (`robots.txt`) combined with a weak authentication mechanism can cascade into full compromise of a healthcare organisation's patient, employee, and ownership data. Remediating the Critical findings — SQL injection, the exposed backup directory, and the plaintext database backup — would be the highest priority, followed by the High and Medium findings.

Things I learned this week:
- A disallowed path in `robots.txt` isn't a security control — it's a map, and attackers read it first.
- Inconsistent login error messages are an easy, low-effort source of username enumeration, and usually the first clue that authentication logic is fragile.
- A single unsanitised input field (`admin' --`) can be worth more to an attacker than any other finding in the engagement, because it skips credential-based access entirely.
- Encrypting a file is only as strong as the password protecting it — weak PDF passwords fell to a 100-word default list, and even the stronger one fell once a bigger wordlist (rockyou-style) was used.
- Metadata is a frequently overlooked leak channel: an internal note left in a PDF's Comments field directly disclosed the location of a forgotten database backup.
- Small findings compound. No single step here (robots.txt, enumeration, SQLi, weak PDF passwords, metadata, directory listing) looks catastrophic alone, but chained together they produced full exposure of patient, staff, and shareholder data.

---

*This report is produced for educational purposes as part of a Networkwalks internship engagement (Batch B084D, Week 4). The target was a simulated lab environment authorised for security testing under the Networkwalks internship framework. These techniques must never be applied to any system without explicit written authorisation from the system owner.*

### References
- Full report (PDF): [Penetration Testing Report - Mediroza General Hospital.pdf](Penetration%20Testing%20Report%20-%20Mediroza%20General%20Hospital.pdf)
- Networkwalks Week 4 Project Modules and lab guides (W4-PM1 – W4-PM4)
- qpdf: https://qpdf.sourceforge.io/
- exiftool: https://exiftool.org/
