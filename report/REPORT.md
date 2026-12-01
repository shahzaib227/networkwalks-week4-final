# Mediroza General Hospital — Penetration Testing Report

**Prepared by:** Shahzaib Memon · Networkwalks Batch B083 **Date:** Dec 1, 2026 **Target:** https://medirozahospital.com **Engagement type:** Black-box Penetration Test

## 1. Executive Summary

Networkwalks conducted a 5-day black-box penetration test against Mediroza General Hospital's public web infrastructure (https://medirozahospital.com), with written authorisation from the client. The objective was to assess the real-world exploitability of the hospital's patient-facing web application and to determine the business impact of any vulnerabilities found.

The assessment identified a **critical chain of vulnerabilities** that, together, allowed an unauthenticated external attacker to:

- Bypass patient portal authentication through SQL injection
- Access and download three confidential, password-protected patient pathology reports
- Crack the encryption on all three reports using weak, dictionary-guessable passwords
- Pivot from a clue left in a decrypted report's metadata to an exposed legacy database backup, publicly accessible under `/old/`
- Extract that backup to recover the salaries of all 29+ hospital employees and the full shareholder register (10 shareholders, shareholding percentages, shares held)

These findings represent a **severe breach of patient confidentiality (PHI), employee privacy, and corporate financial data**, driven by basic, well-understood weaknesses: unsanitised user input, directory listing left enabled, an orphaned backup file never removed after migration, and predictable passwords. No single finding required advanced tooling or custom exploit development — all were identified using standard, freely available reconnaissance and password-recovery tools.

**Overall risk to the client: Critical.** Immediate remediation is recommended before any further exposure, given the regulatory and reputational implications of a healthcare provider leaking patient lab results, salary data, and ownership structure.

## 2. Scope and Methodology

| Item | Detail |
| --- | --- |
| Target | https://medirozahospital.com |
| Engagement type | Black-box penetration test |
| Duration | 5 days |
| Rules of engagement | Testing limited to the target domain; no social engineering; no denial of service; no testing outside agreed scope |
| Authorisation | Written client authorisation confirmed prior to testing |

Testing followed a standard black-box methodology, moving from passive reconnaissance to active exploitation:

1. **Reconnaissance** — reviewed `robots.txt`, which disclosed three sensitive, disallowed paths (`/patient/`, `/staff/`, `/old/`). Disallowing a path in `robots.txt` only asks well-behaved crawlers not to index it; it does not restrict access, and in this case it functioned as a map of interesting directories for an attacker.
2. **Enumeration** — browsing to `/old/` revealed directory listing was enabled on the web server, exposing a forgotten file, `mediroza_db_backup_2019.sql`.
3. **Authentication testing** — the patient portal login (`/patient/login.php`) was tested for injection flaws by submitting crafted input in the username field.
4. **Exploitation** — a SQL injection payload was used to bypass authentication and reach the authenticated patient portal area.
5. **Data extraction** — three encrypted PDF lab reports were downloaded from the compromised portal session.
6. **Offline cracking** — password hashes were extracted from each PDF and attacked with dictionary-based password recovery.
7. **Metadata analysis** — `exiftool` was used to inspect the decrypted PDFs for hidden metadata, which led to a second critical finding.
8. **Secondary exploitation** — the exposed legacy database backup was downloaded and parsed to recover sensitive HR and shareholder data.

**Tools used:** a Kali Linux testing environment; `curl` (HTTP/robots.txt review); a web browser for portal interaction and manual SQL injection testing; a PDF hash-extraction tool (pdf2john/hashcat-compatible format); a dictionary-based password cracker; `qpdf` (decryption once passwords were recovered); `exiftool` (metadata analysis); Thunar/Mousepad for file handling and review.

**Limitations:** per the engagement rules, testing was restricted to the stated target domain; no social engineering or denial-of-service techniques were used; the assessment reflects the state of the application during the 5-day testing window only.

## 3. Findings and Proof of Exploitation

### Finding 1 — Sensitive paths disclosed via robots.txt

`curl https://medirozahospital.com/robots.txt` returned:

```
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
```

`robots.txt` is a convention respected only by well-behaved crawlers; it provides no access control. Listing `/old/` here effectively announced the existence of a directory the client did not intend the public to browse, and gave the first lead in the attack chain.

### Finding 2 — Directory listing enabled, exposing a legacy database backup

Browsing to `/old/` returned a full directory index rather than a 403/404, showing a single file: `mediroza_db_backup_2019.sql` (7KB, last modified 2026-09-04). This is a classic misconfiguration — directory listing should be disabled on production web servers — and it directly exposed a sensitive backup file that should never have been web-accessible in the first place.

### Finding 3 — SQL Injection in Patient Portal login (`/patient/login.php`)

The login form's username field does not sanitise or parameterise user input. Submitting `admin'--` as the username returned a verbose database error:

```
Warning: mysqli_query(): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near " OR '1'='1'" at line 1
```

This confirms: (a) the input reaches the SQL query unsanitised, (b) the application discloses raw database errors to the client, revealing query structure and the backend engine (MySQL), and (c) a boolean-based injection (`' OR '1'='1' --`) is sufficient to manipulate the authentication logic. This flaw was used to bypass the login and reach the authenticated "My Reports" area of the patient portal.

### Finding 4 — Unauthorised access to confidential patient lab reports

Once authenticated via the SQL injection bypass, the portal's **My Reports** page was reached, listing three encrypted PDF lab reports: Pathology Report – S. Dlamini (Lab Ref LR-2024-1187), Pathology Report – P. Reddy (Lab Ref LR-2024-1192), and Pathology Report – E. Thompson (Lab Ref LR-2024-1205). All three were downloaded, satisfying the Milestone 1 deliverable (proof of access + 3 retrieved PDF files).

### Finding 5 — Weak PDF encryption passwords (all 3 reports cracked)

Each PDF was protected with standard PDF encryption (RC4/128-bit, Revision 3). Hashes were extracted in pdf2john/hashcat format and attacked with a dictionary-based cracker:

| File | Cracked password | Notes |
| --- | --- | --- |
| patient\_report\_1.pdf | `123456` | Cracked on first attempt |
| patient\_report\_2.pdf | `password` | Cracked on first attempt |
| patient\_report\_3.pdf | `123456` | Built-in 100-word list was exhausted with no match on the first run; succeeded once a different/larger wordlist was supplied, confirming the milestone's hint that a single approach would not work for all three files |

All three files were successfully decrypted with `qpdf --decrypt`, producing readable patient lab reports and satisfying the Milestone 2 deliverable.

### Finding 6 — Sensitive metadata disclosure leading to critical server-side exposure

Running `exiftool` against the decrypted `report3.pdf` revealed hidden document metadata that was not intended for patient viewing:

- **Author:** `j.malik`
- **Comments:** *"DB backup moved to /old before site migration, do not delete"*

This single metadata field directly identifies the location of the legacy database backup found during reconnaissance (Finding 2), turning two apparently separate issues into one confirmed exploitation chain: a careless internal comment embedded in a patient-facing document pointed straight at an exposed, unprotected database backup. Notably, `j.malik` also corresponds to **Jameel Malik, IT Systems Administrator**, identified later in the HR data (Finding 7) — corroborating that the comment was left by internal IT staff during the site migration.

### Finding 7 — Exposure of full employee salary data and shareholder register

Parsing `mediroza_db_backup_2019.sql` (retrieved via Finding 2) recovered two complete, unprotected datasets:

- **Employee salaries:** monthly salary (ZAR), job title, and department for all 29+ hospital staff, including senior roles such as the Medical Director (ZAR 160,000/month), CFO (ZAR 152,000/month), and Chief Pathologist (ZAR 138,000/month).
- **Shareholder register:** 10 shareholders with shareholding percentage, shares held, and share class, totalling 1,000,000 shares — including named individuals (e.g. Dr. Rajesh Naidoo, 18%) and corporate entities (e.g. Cedar Health Holdings (Pty) Ltd, 15%).

This satisfies the Milestone 3 deliverable: both required data points (staff salaries and shareholder details) were fully recovered and documented.

## 4. Risk Rating

| # | Finding | Risk | Justification |
| --- | --- | --- | --- |
| 1 | Sensitive paths disclosed via robots.txt | Low | No direct access gained, but materially aided reconnaissance by pointing to restricted areas |
| 2 | Directory listing enabled on `/old/` | High | Directly exposed a sensitive, unprotected database backup to any unauthenticated visitor |
| 3 | SQL Injection in patient login | Critical | Allowed full authentication bypass with no credentials, exposing verbose DB errors and granting access to confidential patient data |
| 4 | Unauthorised access to patient lab reports | Critical | Direct exposure of protected health information (PHI) for named patients — a severe regulatory and privacy breach |
| 5 | Weak PDF encryption passwords | High | Encryption was present but rendered ineffective by predictable, dictionary-guessable passwords, defeating the intended protection |
| 6 | Sensitive metadata left in patient-facing PDFs | High | Internal operational notes embedded in a public-facing document disclosed the exact location of a further critical exposure |
| 7 | Exposed employee salary and shareholder data | Critical | Full disclosure of confidential HR compensation data and the complete shareholder/ownership register — severe financial and reputational impact |

**Overall engagement risk rating: Critical** — the combination of an authentication bypass, weak cryptographic controls, and an exposed legacy backup constitutes a complete compromise of patient, employee, and corporate confidentiality.

## 5. Recommendations and Remediation

| Finding | Recommended remediation |
| --- | --- |
| robots.txt disclosure | Remove references to sensitive internal paths from `robots.txt`; rely on proper server-side access control, not obscurity, to protect restricted directories |
| Directory listing on `/old/` | Disable directory listing (autoindex) server-wide; immediately remove or securely archive `mediroza_db_backup_2019.sql` off the public web root; audit the server for any other orphaned files left over from migrations |
| SQL Injection | Rewrite the login query to use parameterised queries / prepared statements; apply strict server-side input validation; disable verbose database error output in production and log errors server-side only |
| Unauthorised access to patient reports | Remediated by fixing the SQL injection (above); additionally enforce session re-authentication and access logging on all patient-record endpoints; conduct a breach assessment to determine if real patient data was accessed prior to this engagement |
| Weak PDF passwords | Replace static, guessable passwords with system-generated, unique, high-entropy passwords per document; consider moving away from password-protected PDFs toward authenticated, access-controlled document delivery within the patient portal itself |
| Sensitive metadata in PDFs | Strip all document metadata (author, comments, software/version strings) before any patient-facing document is generated or published; review the CMS/reporting module's export settings to prevent internal notes from being embedded by default |
| Exposed salary/shareholder data | Immediately rotate storage of this file off any public-facing server; restrict all database backups to internal, access-controlled storage with encryption at rest; implement a formal data-retention and secure-disposal policy for backups created during migrations |

**Priority order:** 1) Take `mediroza_db_backup_2019.sql` offline and disable directory listing, 2) patch the SQL injection, 3) strip metadata from all patient-facing documents, 4) enforce strong, unique passwords on any encrypted deliverable, 5) conduct a full audit for other legacy/orphaned files on the web server.
