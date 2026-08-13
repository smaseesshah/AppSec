# Secure Code Review Basics: Methodologies & Practical Application

This document outlines the real-world methodologies and processes used to conduct secure code reviews. The concepts here are mapped directly to our hands-on experience securing the **TaskVault** application, bridging the gap between security theory and practical developer workflows.

## 1. The DevSecOps Mindset

Modern code review is not a final audit done right before release. Security should be built into the application from the start, not added at the end. This methodology is known as DevSecOps (Development + Security + Operations), which adds security into every stage of the Software Development Life Cycle (SDLC).

By implementing "Security by Design," developers collaborate with security teams early to prevent issues before they reach production.

## 2. Code Review Methodologies

During the TaskVault project, we utilized a combination of manual and theoretical automated review processes to find vulnerabilities early.

* **Manual Code Review:** This requires a developer to comprehend complicated control and logic flows. Manual review is best done at every pull request to keep line counts low (e.g., reviewing 50-100 lines). In TaskVault, manual review was crucial for finding the **IDOR (Insecure Direct Object Reference)** vulnerability, as logic flaws regarding task ownership are often missed by automated scanners.


* **Static Application Security Testing (SAST):** SAST examines source code before execution. Tools like Snyk, Coverity, or Bandit establish an automatic feedback loop for DevOps teams during the Develop stage.


* **Dynamic Analysis (DAST):** DAST evaluates an application while it is executing, acting like an attacker evaluating inputs and outputs from the outside in. Tools like OWASP ZAP or Burp Suite can be used to crawl the interface and flush out faults in dynamic code paths.


* **Software Component Analysis (SCA):** SCA determines which open-source components and hidden dependencies are used in an application. Tools like OWASP Dependency-Check or Snyk Open Source find and fix vulnerabilities in third-party libraries.



## 3. Threat Modeling (Before the Review)

Before diving into the code, it is best practice to identify and categorize possible threats early during the design phase. For TaskVault, we utilized the **STRIDE** model to map our attack surface.

The STRIDE categories we looked for included:

* **Spoofing**

* **Tampering**

* **Repudiation**

* **Information disclosure**

* **Denial of service**

* **Elevation of privilege**


## 4. Mapping to the OWASP Top 10

The OWASP Top 10 is a globally recognized report that identifies current software security vulnerability concerns. Our TaskVault code review specifically targeted several of these industry-standard risks:

### A. Broken Access Control (OWASP #1)

* **Concept:** Occurs when attackers access, modify, or perform actions outside an application's intended permissions.


* **TaskVault Application:** Our API blindly allowed task deletion based on the Task ID alone. We prevented this by assigning limited user privileges and explicitly verifying ownership on the backend.



### B. Cryptographic Failures (OWASP #2)

* **Concept:** Occurs when sensitive data is exposed due to weak encryption.


* **TaskVault Application:** We initially used outdated, unsalted MD5 hashes. We fixed this by upgrading to Flask's Werkzeug security library to generate strong, salted hashes.

### C. Injection (OWASP #3)

* **Concept:** Happens when untrusted hostile data is transmitted to an interpreter, tricking it into executing unintended commands. A SQL injection attack exploits a relational database by submitting suspicious string inputs, such as single quotes or dashes.


* **TaskVault Application:** Our search feature concatenated raw strings. The most effective defense we implemented was replacing string concatenation with query parameters (placeholders like `?`). This forces the database engine to treat inputs strictly as data, not as executable commands.



## 5. Defense-in-Depth & Mitigation Strategies

Finding bugs is only half the code review process; the other half is implementing overlapping safety nets.

* **Mitigating Cross-Site Scripting (XSS):** XSS occurs when an application takes untrusted data and sends it to a web browser without proper validation, allowing attackers to execute scripts. We refactored our frontend code to remove references to unsafe sinks like `innerHTML` and used `textContent` instead. We also utilized the `he` JavaScript library for XSS prevention by safely encoding outputs.


* **Secrets Management:** Secrets management is the secure storage and handling of items like API encryption keys. Instead of hardcoding our SendGrid API key in `app.py`, we moved it to environment variables. In enterprise environments, tools like HashiCorp Vault are used to centralize key management and handle secrets securely.