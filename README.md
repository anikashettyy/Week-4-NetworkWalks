# Week 4 – Mediroza General Hospital Penetration Testing Assessment

## Overview

This repository documents my Week 4 practical work as part of the **NetworkWalks Cybersecurity Internship**.

The exercise involved conducting a penetration testing assessment of the Mediroza General Hospital lab environment to identify security weaknesses, analyze exposed information, and document appropriate remediation strategies.

## Objectives

- Understand common web application vulnerabilities.
- Investigate authentication-related security weaknesses.
- Analyze exposed files and document metadata.
- Identify information disclosure risks.
- Understand the security implications of publicly accessible database backups.
- Prepare a structured penetration testing report.

## Tools Used

- Kali Linux
- ExifTool
- QPDF
- Web browser and command-line utilities
- SQL file analysis tools

## Key Findings

| Finding | Severity |
|---|---|
| Username Enumeration | Medium |
| SQL Injection Login Bypass | Critical |
| Unauthorized Access to PDF Reports | High |
| Weak PDF Passwords | High |
| Sensitive PDF Metadata Exposure | Medium |
| Exposed Backup Directory | Critical |
| Confidential Database Information Exposure | Critical |

## Work Performed

1. Investigated login functionality and identified authentication-related weaknesses.
2. Analyzed PDF reports and examined document metadata using ExifTool.
3. Investigated encrypted PDF files and password protection.
4. Examined an exposed SQL database backup.
5. Reviewed the information disclosure risks associated with publicly accessible backup files.
6. Documented findings, severity levels, evidence, and recommended security controls.

## Recommendations

- Implement parameterized SQL queries and prepared statements.
- Use consistent authentication error messages to prevent username enumeration.
- Enforce server-side authorization for sensitive documents.
- Use strong, unique passwords where file encryption is required.
- Remove sensitive metadata before distributing documents.
- Disable directory listing.
- Store database backups outside publicly accessible web directories.
- Restrict access to confidential records.

## Project Documentation

The repository includes the penetration testing report and supporting evidence collected during the lab exercise.

**Report:** `Mediroza_Week_4_Penetration_Testing_Report.docx`

## Disclaimer

This project was completed as part of an educational cybersecurity lab exercise. Testing and documentation were performed within the scope of the assigned environment. The findings should not be interpreted as confirmation of current vulnerabilities in a live production system.

---

**Internship:** NetworkWalks Cybersecurity Internship  
**Instructor:** Waqas Karim (CCIE)
