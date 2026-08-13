# 🛡️ Secure Code Review & Remediation Lab: TaskVault

**Project Link:** [Secure-Code-Review-PROJECT](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/)

TaskVault is a deliberately vulnerable Python/Flask application built to simulate the messy reality of rapid prototyping. I designed this lab to practice a complete Application Security lifecycle: threat modeling the architecture, hunting bugs via manual code review, exploiting them, and implementing production-grade, defense-in-depth remediations.

The project features a side-by-side architecture—a **Vulnerable Version** and a **Secure Version**—allowing for clear "before and after" comparisons of how modern security engineering is practically applied.

---

## 🎯 The Threat Landscape

Before reviewing the code, I conducted a STRIDE analysis to map the attack surface. The primary concerns were unauthorized data modification (Tampering), data exfiltration (Information Disclosure), and session hijacking via client-side execution (Elevation of Privilege).

You can read the full breakdown in the [Threat Model & Methodology](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/blob/main/threat-model.md).

---

## 🐞 Vulnerabilities Found & Remediated

Through manual "Source to Sink" code review, I identified five critical and high-severity flaws. Here is how I secured them.

### 1. SQL Injection (SQLi)

* **The Flaw:** The search API dynamically concatenated user input directly into the SQL query string.
* **The Fix:** Rewrote the data access layer to enforce **parameterized queries**, ensuring the database treats user input strictly as literal text, not executable SQL commands.
* **Deep Dive:** [Read the SQLi Report](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/blob/main/reports/finding-01-sqli.md)

### 2. Stored Cross-Site Scripting (XSS)

* **The Flaw:** The frontend rendered user comments using the dangerous `.innerHTML` sink without prior sanitization.
* **The Fix:** I implemented a 3-layer defense:
1. Neutralized data using context-aware encoding.
2. Migrated the frontend architecture to use safe DOM APIs (`.textContent`).
3. Injected a strict **Content Security Policy (CSP)** header to block inline script execution globally.


* **Deep Dive:** [Read the XSS Report](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/blob/main/reports/finding-02-stored-xss.md)

### 3. Insecure Direct Object Reference (IDOR)

* **The Flaw:** The API blindly trusted the task ID provided in the `DELETE` request, relying solely on the frontend to hide the delete button from non-owners.
* **The Fix:** Enforced strict backend authorization. The server now validates object ownership (`task["owner_username"] == current_user`) before executing the deletion, returning a `403 Forbidden` if validation fails.
* **Deep Dive:** [Read the IDOR Report](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/blob/main/reports/finding-03-missing-authorization.md)

### 4. Weak Password Cryptography

* **The Flaw:** User passwords were saved using unsalted MD5 hashes, leaving them highly vulnerable to Rainbow Table and brute-force attacks.
* **The Fix:** Upgraded the cryptographic implementation to use Flask's `werkzeug.security` module, enforcing automatically salted PBKDF2 hashes.
* **Deep Dive:** [Read the Cryptography Report](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/blob/main/reports/finding-05-weak-password-hashing.md)

### 5. Hardcoded API Secrets

* **The Flaw:** A third-party API key was stored in plaintext directly within the global application scope.
* **The Fix:** Migrated secrets management to environment variables using `python-dotenv`, ensuring sensitive keys remain isolated from version control.
* **Deep Dive:** [Read the Secrets Report](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/blob/main/reports/finding-04-hardcoded-secret.md)

---

## 💡 Key Takeaways

The most significant lesson from this lab is that **frameworks abstract risk, but they do not eliminate it.** While modern tools often default to secure configurations, developers bypass these protections daily to meet business requirements (e.g., needing to render rich HTML).

Security cannot rely on developers writing perfect code. It requires building architectural safety nets—like strict CSP headers and centralized backend authorization checks—to catch the inevitable human errors.

**Read the full retrospective:** [Lessons Learned: The AppSec Mindset](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/blob/main/lessons-learned.md).

---

To run the lab locally or explore the raw code differences, check out the [Setup Guide](https://github.com/smaseesshah/Secure-Code-Review-PROJECT/blob/main/setup.md) in the project repository.