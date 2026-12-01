# Networkwalks Week 4 — Mediroza General Hospital Penetration Test

Final submission for the Networkwalks Batch B083, Week 4 penetration testing
project. This was a 5-day black-box penetration test against Mediroza
General Hospital's public web infrastructure, carried out under written
client authorisation as part of a controlled, educational engagement.

**Target:** `https://medirozahospital.com`
**Engagement type:** Black-box penetration test
**Duration:** 5 days

## What's in this repo

| Folder | Contents |
| --- | --- |
| [`report/REPORT.md`](report/REPORT.md) | The full penetration testing report: executive summary, scope & methodology, findings with proof of exploitation, risk ratings, and remediation recommendations |
| [`docs/project-brief.pdf`](docs/project-brief.pdf) | The original Networkwalks project brief (milestones M1–M4) |
| [`screenshots/`](screenshots) | Evidence screenshots, organized by milestone (see below) |
| [`evidence/pdf_hashes.txt`](evidence/pdf_hashes.txt) | Extracted pdf2john/hashcat-compatible hashes for the three encrypted patient reports, plus the recovered passwords |

## Attack chain summary

1. **Reconnaissance** — `robots.txt` disclosed sensitive, disallowed paths (`/patient/`, `/staff/`, `/old/`).
2. **Authentication bypass** — the patient portal login (`/patient/login.php`) was vulnerable to SQL injection, confirmed via a verbose MySQL error and exploited to reach the authenticated portal.
3. **Data extraction** — three encrypted patient pathology report PDFs were downloaded from the compromised session.
4. **Offline cracking** — PDF encryption on all three reports was broken via dictionary attack (two cracked instantly; the third required a larger wordlist).
5. **Metadata pivot** — `exiftool` on a decrypted report revealed an internal comment pointing to a legacy database backup left at `/old/` — confirmed exposed via directory listing.
6. **Critical exposure** — the recovered `mediroza_db_backup_2019.sql` contained the full employee salary register and the complete hospital shareholder register.

See [`report/REPORT.md`](report/REPORT.md) for full details, evidence, risk ratings (Critical/High/Low per finding), and remediation steps.

## Screenshot index

### `screenshots/M1-recon-and-access/` — Milestone 1: Initial Access
1. [`01-recon-robots-txt.png`](screenshots/M1-recon-and-access/01-recon-robots-txt.png) — `robots.txt` disclosing sensitive paths
2. [`02-patient-portal-login-clean.png`](screenshots/M1-recon-and-access/02-patient-portal-login-clean.png) — Patient portal login page (baseline)
3. [`03-sqli-test-sql-error-triggered.png`](screenshots/M1-recon-and-access/03-sqli-test-sql-error-triggered.png) — SQLi test triggering a verbose MySQL error
4. [`04-sqli-payload-admin-bypass.png`](screenshots/M1-recon-and-access/04-sqli-payload-admin-bypass.png) — Injection payload (`admin'--`) submitted against the login form
5. [`05-authenticated-my-lab-reports.png`](screenshots/M1-recon-and-access/05-authenticated-my-lab-reports.png) — Authenticated "My Reports" page showing the 3 target PDFs

### `screenshots/M2-cracking-and-extraction/` — Milestone 2: Data Extraction
6. [`06-hash-calculator-pdf1-hash-extracted.png`](screenshots/M2-cracking-and-extraction/06-hash-calculator-pdf1-hash-extracted.png) — pdf2john/hashcat-compatible hash extracted from report 1
7. [`07-cracker-success-pdf1-123456.png`](screenshots/M2-cracking-and-extraction/07-cracker-success-pdf1-123456.png) — Report 1 cracked (`123456`)
8. [`08-cracker-success-pdf2-password.png`](screenshots/M2-cracking-and-extraction/08-cracker-success-pdf2-password.png) — Report 2 cracked (`password`)
9. [`09-cracker-fail-pdf3-wordlist-exhausted.png`](screenshots/M2-cracking-and-extraction/09-cracker-fail-pdf3-wordlist-exhausted.png) — Report 3: built-in wordlist exhausted with no match
10. [`10-pdf-hashes-extracted-all3.png`](screenshots/M2-cracking-and-extraction/10-pdf-hashes-extracted-all3.png) — All three extracted hashes
11. [`11-qpdf-decrypt-report1-report2.png`](screenshots/M2-cracking-and-extraction/11-qpdf-decrypt-report1-report2.png) — `qpdf --decrypt` producing readable reports 1 and 2
12. [`12-downloads-folder-decrypted-files.png`](screenshots/M2-cracking-and-extraction/12-downloads-folder-decrypted-files.png) — Working directory showing encrypted + decrypted files

### `screenshots/M3-metadata-pivot-and-data-exposure/` — Milestone 3: Critical Exposure
13. [`13-exiftool-report3-metadata-pivot.png`](screenshots/M3-metadata-pivot-and-data-exposure/13-exiftool-report3-metadata-pivot.png) — Hidden metadata pointing to `/old`
14. [`14-old-directory-listing-db-backup.png`](screenshots/M3-metadata-pivot-and-data-exposure/14-old-directory-listing-db-backup.png) — Directory listing exposing `mediroza_db_backup_2019.sql`
15. [`15-salary-table-part1.png`](screenshots/M3-metadata-pivot-and-data-exposure/15-salary-table-part1.png) — Recovered employee salary data (part 1)
16. [`16-salary-table-part2-employees.png`](screenshots/M3-metadata-pivot-and-data-exposure/16-salary-table-part2-employees.png) — Recovered employee salary data (part 2)
17. [`17-shareholder-register.png`](screenshots/M3-metadata-pivot-and-data-exposure/17-shareholder-register.png) — Recovered hospital shareholder register

## Disclaimer

This engagement was conducted in a controlled environment for educational
purposes only, against a target explicitly authorised for security testing
by Networkwalks. These techniques must never be applied to any system
without explicit written permission from its owner.
