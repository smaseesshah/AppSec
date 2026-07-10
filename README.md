# AppSec & Product Security Learning Portfolio

I am Syed Muhammad Asees Shah, a BS Computer Science student focused on Application Security, Web Security, API Security, Secure Code Review, and security reporting.

This repository is my central AppSec learning and proof-of-work space. I use it to document notes, lab work, reports, templates, weekly progress, and links to my main security-related projects.

## Links

* Portfolio: https://smaseesshah.pages.dev
* GitHub: https://github.com/smaseesshah
* LinkedIn: https://www.linkedin.com/in/smaseesshah/
* X/Twitter: https://x.com/asees_shah

## Current Focus

* Application Security
* Web Security
* API Security
* Secure Code Review
* Security Reporting
* Secure SDLC
* OWASP Top 10
* Practical security documentation

## Current Status

I have completed Week 1 of my 90-day Application Security roadmap.

Week 1 was focused on setting up my public profile properly, completing foundational AppSec learning, documenting my progress, and reviewing my own code for security issues.

## Week 1 Work Completed

* IBM Application Security Module 1 completed
* Portfolio updated around Application Security
* LinkedIn, GitHub, and X profiles updated
* Certifications uploaded to LinkedIn
* Main projects added to LinkedIn
* AppSec repository structure created
* Week 1 progress documented
* Lab tracker created and updated
* Secure SDLC and OWASP notes started
* Self secure code review completed on my own PHP/MySQL project
* SQL injection risk found and fixed in `patient_slip.php`
* Fix applied using input validation and a prepared statement

## Week 1 Proof

| Proof                     | Link                                                                           |
| ------------------------- | ------------------------------------------------------------------------------ |
| Week 1 Progress           | [WEEKLY_PROGRESS.md](./WEEKLY_PROGRESS.md)                                     |
| Labs Tracker              | [LABS_TRACKER.md](./LABS_TRACKER.md)                                           |
| Secure Code Review Report | [Reports/Secure-Code-Review/report.md](./Reports/Secure-Code-Review/report-1.md) |
| AppSec Notes              | [Notes/AppSec](./Notes/AppSec)                                                 |
| Templates                 | [Templates](./Templates)                                                       |

## Secure Code Review Highlight

During Week 1, I reviewed `patient_slip.php` from my Jasmine Nursery Unit project.

I found that the patient ID was being used directly inside a SQL query. I fixed it by validating the patient ID and using a prepared statement.

Fixed file:

https://github.com/smaseesshah/Jasmine-Nursery-Unit/blob/main/patient_slip.php

## Featured Projects

| Project                     | Focus                                                  | Status                |
| --------------------------- | ------------------------------------------------------ | --------------------- |
| AppSec Learning Portfolio   | Notes, labs, reports, templates, weekly progress       | Active                |
| Jasmine Nursery Unit        | PHP/MySQL project used for secure code review practice | Reviewed and improved |
| SubEnum Recon Tool          | Authorized reconnaissance and security automation      | Built / Improving     |
| Secure Code Review Lab      | SQLi, XSS, authorization, secrets, insecure upload     | Planned for Week 2    |
| Advanced API Security Lab   | BOLA, JWT, mass assignment, rate limiting              | Planned               |
| DevSecOps Security Pipeline | SAST, DAST, secrets, dependency scanning               | Planned               |

## Repository Sections

* `Notes/` — AppSec, API Security, AI Security, Cloud Security, and DevSecOps notes
* `Labs/` — PortSwigger, HackTheBox, TryHackMe, CloudGoat, and CTF write-ups
* `Reports/` — security reports and secure code review findings
* `Templates/` — reusable templates for reports, findings, reviews, and weekly progress
* `Certificates/` — course and certificate proof
* `Resources/` — useful tools, blogs, books, and references
