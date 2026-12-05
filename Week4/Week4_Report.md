# Week 4 — Penetration Testing & Vulnerability Assessment Report

## Mediroza General Hospital

**Project:** Networkwalks Week 4 — Mediroza Penetration Testing  
**Target:** https://medirozahospital.com  
**Assessment Type:** Black-Box Penetration Testing

---

## 1. Executive Summary

The Week 4 project focused on assessing security weaknesses in the Mediroza General Hospital web application.

The work included website reconnaissance, authentication testing, PDF password security, and metadata analysis.

The assessment highlighted security concerns related to authentication, document protection, and information disclosure.

## 2. Scope and Methodology

### Scope
- Target: https://medirozahospital.com
- Testing limited to the target specified in the project brief.

### Methodology
1. Website reconnaissance.
2. Patient login page identification.
3. Authentication response analysis.
4. Authentication and input-handling assessment.
5. PDF hash extraction and password testing.
6. PDF metadata examination.
7. Further reconnaissance and analysis.

### Tools Used
- Kali Linux
- Firefox
- cURL
- Networkwalks Hash Calculator
- Networkwalks Password Cracker
- ExifTool
- qpdf

## 3. Tasks Performed

### Milestone 1 — Initial Access

**Task 1: Reconnaissance**

Examined the website's robots.txt file and identified the following paths:

- /patient/
- /staff/
- /old/

**Task 2: Login Page Identification**

Identified the patient login page.

**Task 3: Username Enumeration**

Observed different login responses for an invalid username and an existing username.

**Task 4: SQL Injection Assessment**

Performed the SQL injection assessment described in the project instructions.

**Task 5: Authentication Bypass**

Accessed the patient portal during the assessment.

**Task 6: Patient PDF Reports**

Retrieved the three patient PDF reports.

**Milestone Status: Completed**

### Milestone 2 — Data Extraction / Encryption

**Task 1: Hash Extraction**

Extracted the hashes of all three PDF reports using the Networkwalks Hash Calculator.

**Task 2: Password Testing**

Used the Networkwalks Password Cracker to assess the password protection of the three PDF reports.

The built-in wordlist did not recover the password for the third report, requiring a different wordlist.

**Task 3: PDF Decryption**

Prepared the third PDF for metadata examination.

**Milestone Status: Completed**

### Milestone 3 — Deep Reconnaissance

**Task 1: PDF Metadata**

Examined the metadata of the third PDF. The metadata contained an author entry and a comment referring to a database backup moved to the /old directory.

**Task 2: robots.txt Correlation**

Confirmed that the /old/ directory was also listed in robots.txt.

The metadata and robots.txt findings were documented. Further database-backup data extraction was excluded from the work documented in this report.

**Milestone Status: Completed — Reconnaissance findings documented within the assessment scope.**

### Milestone 4 — Report

Prepared this report to document the work performed, findings, risk ratings, and recommendations.

**Milestone Status: Completed**

## 4. Risk Rating Summary

The following ratings are based on the Networkwalks solution document.

| No. | Finding | Risk |
|---|---|---|
| 1 | Username enumeration | Medium |
| 2 | SQL injection / login bypass | Critical |
| 3 | Patient PDF access-control weakness | High |
| 4 | Weak PDF passwords | High |
| 5 | Sensitive PDF metadata | Medium |
| 6 | Directory listing / backup exposure | Critical |
| 7 | Sensitive information in database backup | Critical |

## 5. Recommendations and Remediation

### Username Enumeration
Use generic authentication error messages for invalid usernames and incorrect passwords.

### SQL Injection
Use parameterised queries and prepared statements.

### Authentication and PDF Access Control
Implement proper authentication and authorisation checks. Store confidential documents securely.

### PDF Password Security
Use strong and unique passwords for sensitive documents.

### PDF Metadata
Remove unnecessary metadata before distributing documents.

### Directory Listing and Backup Exposure
Disable directory listing and keep database backups outside publicly accessible directories.

### Database Backup Security
Restrict access to backups and apply suitable encryption and access controls.

## 6. Task Completion Summary

- Milestone 1 — Completed
- Milestone 2 — Completed
- Milestone 3 — Reconnaissance findings documented; further database-backup extraction excluded
- Milestone 4 — Report completed

## 7. Conclusion

The Week 4 project provided practical exposure to website reconnaissance, authentication assessment, PDF password security, and metadata analysis.

It highlighted the importance of secure authentication, proper access controls, strong document protection, and safe handling of sensitive information.

---

**End of Report**
