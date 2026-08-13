# Week 1 - AppSec Identity and Foundation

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

