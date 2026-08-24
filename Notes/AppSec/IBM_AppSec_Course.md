# Application Security for Developers and DevOps Professionals
# Module 1 Notes:
## Core Idea
Security should be built into the application from the start, not added at the end.

---

## 1. DevSecOps
- DevSecOps = Development + Security + Operations
- Adds security into every stage of the SDLC
- Focus: secure code, secure pipeline, secure deployment

### Benefits
- Faster secure releases
- Early vulnerability detection
- Lower fixing cost
- Automated security testing
- Better compliance and recovery

---

## 2. Security by Design
- Security is planned from the beginning
- Developers collaborate with security teams early
- Goal: prevent issues before production

### Secure SDLC Mapping
| SDLC Phase | Security Activity |
|---|---|
| Requirements | Risk assessment, security requirements |
| Design | Threat modeling, design review |
| Develop | Static analysis, secure coding |
| Test | Vulnerability scanning, security testing |
| Deploy | Secure deployment, rollback, production tests |

---

## 3. OSI Model
| Layer | Name | Developer Relevance |
|---|---|---|
| 7 | Application | Web apps, APIs, HTTPS |
| 6 | Presentation | Encryption, compression, data format |
| 5 | Session | Client-server sessions |
| 4 | Transport | TCP/UDP |
| 3 | Network | IP routing |
| 2 | Data Link | Frames, local network |
| 1 | Physical | Hardware, cables |

### Developer Focus
- Layer 7: Application
- Layer 6: Presentation
- Layer 5: Session

---

## 4. Application Security Layers
### Web Application Layer
- Frontend, backend, APIs
- Use scanners, tests, code reviews

### Cloud Infrastructure Layer
- Protect databases and cloud resources
- Use IAM, security groups, 2FA
- Avoid hardcoded credentials

### Communication Layer
- Use HTTPS, SSH, SSL/TLS
- Prevent man-in-the-middle attacks

### Code Delivery Pipeline Layer
- Secure GitHub/repositories
- Use permissions, audits, 2FA
- Store secrets in tools like Vault

### Logging and Detection
- Log security events
- Detect anomalies
- Use endpoint, network, and system-call monitoring

---

## 5. Security Patterns
- Reusable solutions for common security problems
- Help standardize secure design

### Examples
- Authentication
- Authorization
- Role-Based Access Control
- Firewalls
- Network filtering
- SAML / XACML

---

## 6. TLS / SSL
- TLS secures communication between client and server
- TLS is the modern successor to SSL
- Protects confidentiality and integrity

### Modern TLS Flow
1. Agree on TLS version
2. Agree on cipher
3. Verify server certificate
4. Generate session keys

### Best Practices
- Use modern TLS versions
- Avoid TLS 1.0 and 1.1
- Renew certificates early
- Prefer strong ciphers

---

## 7. OpenSSL
- Open-source cryptography toolkit/library
- Used for SSL/TLS, certificates, keys, hashes, encryption

### Key Concepts
- Confidentiality: keep data secret
- Integrity: ensure data is not changed
- Message digest: hash/checksum
- Public key cryptography: public/private key pair
- RSA: common public key algorithm

---

## 8. Vulnerability Scanning
- Finds security weaknesses in code and applications

### Common Vulnerabilities
- SQL injection
- Cross-site scripting
- Path traversal
- Weak dependencies
- Misconfiguration

### SAST Tools
- Coverity
- CodeSonar
- Snyk Code
- Static Reviewer

---

## 9. Threat Modeling
- Identify and categorize possible threats early
- Best done during the design phase

### Popular Models
| Model | Meaning |
|---|---|
| PASTA | Risk-based threat modeling |
| VAST | Agile threat modeling |
| STRIDE | Threat categories model |

### STRIDE
- Spoofing
- Tampering
- Repudiation
- Information disclosure
- Denial of service
- Elevation of privilege

---

## 10. Threat Monitoring
- Continuous scanning of repositories and containers
- Happens during Develop, Test, and Deploy stages

### Repository Scanning
- Scans GitHub/source code
- Checks pull requests
- Reports vulnerabilities
- May generate fix PRs

### Container Scanning
- Scans container images and layers
- Checks base images and dependencies
- Reduces container security risks

---

## 11. Key Security Terms
| Term | Meaning |
|---|---|
| Authentication | Verify user identity |
| Authorization | Decide access rights |
| Encryption | Encode data to protect it |
| Symmetric Encryption | Same key for encrypt/decrypt |
| Asymmetric Encryption | Public/private key pair |
| Integrity | Data has not been changed |
| CI | Build, test, and merge code often |
| CD | Deliver or deploy tested code automatically |

---

## Quick Review Checklist
- [ ] Understand DevSecOps
- [ ] Know Secure SDLC phases
- [ ] Remember OSI layers 5, 6, 7
- [ ] Know security layers in app development
- [ ] Understand TLS/SSL basics
- [ ] Understand OpenSSL purpose
- [ ] Know vulnerability scanning
- [ ] Know threat modeling and STRIDE
- [ ] Know threat monitoring
- [ ] Know authentication vs authorization

---

## One-Line Summary
Build secure applications by integrating security into design, development, testing, deployment, and monitoring.

---

<br>

# Module 2 Notes:

## Core Idea

Security testing and continuous analysis must be integrated throughout the software development lifecycle to identify and mitigate vulnerabilities early.

---

## 1. Security Testing & Mitigation Strategies

* Security tests compare the states of an application to provide a secure code baseline.


* New code changes can create vulnerabilities in previously secure code.


* Functional security testing ensures code meets security requirements and behaves as expected.


* Two types of functional testing: ad hoc (upon vulnerability discovery) and exploratory (testing an idea outside formal testing).



### Key Mitigation Strategies

* Use JSON instead of XML for API data payloads for simpler, faster parsing.


* Implement and communicate secure coding practices across your organization.


* Use automated vulnerability scanners.


* Include threat modeling to understand bad actors and contain threats.


* Maintain awareness of the OWASP Top 10 security concerns.



---

## 2. Static Analysis (SAST)

* Examines source code or runtime binaries before execution.


* Occurs early in the SDLC, during the Develop stage.


* Establishes an automatic feedback loop for DevOps teams.



### Benefits

| Benefit | Description |
| --- | --- |
| **Depth** | Covers most conceivable avenues of code execution.
| **Speed** | Automated tools are faster than manual analysis, finding exact problem locations quickly.
| **Accuracy** | Examines every line of code using in-depth knowledge of the latest vulnerabilities.


---

## 3. Dynamic Analysis (DAST)

* Tests and evaluates an application while it is executing.


* Run against fully built applications in staging, pre-prod, or production.


* Acts like an attacker (black-box testing) evaluating inputs and outputs from the outside in.



### Benefits

* Crawls the interface to intentionally try to break into the system and find breakpoints.


* Provides insights into how the application reacts to various inputs.


* Flushes out faults in dynamic code paths that static analysis tests might miss.



---

## 4. Code Review

* Uses automated SAST and manual inspection to find logic flaws and verify style rules.


* Most effective when performed early in development.



### Automated vs. Manual

* **Automated Review:** Best for large codebases, runs fast during continuous integration before pull requests are merged.


* **Manual Review:** Requires a senior developer to comprehend complicated control/logic flows. Best done at every pull request to keep line counts low (e.g., reviewing 50-100 lines rather than thousands later).



---

## 5. Vulnerability Analysis & Evaluation

* Identifies possible application flaws, tracking everyday code changes and new third-party risks.


* Defect-tracking tools categorize the severity of vulnerabilities organization-wide.


* Mission-critical vulnerabilities must be handled as the highest priority.



### Vulnerability Tools

| Tool | Purpose |
| --- | --- |
| **Burp Suite** | Scans web apps in passive, active, and JavaScript analysis phases.
| **Nessus** | Uses scripting to write specific tests and detect particular viruses.
| **ZAP (OWASP)** | Open-source spider tool that actively or passively scans web apps.
| **Jira / Bugzilla** | Popular defect-tracking tools used to track vulnerability fixes.

---

## 6. Runtime Protection

* Shields applications against threats while they are actively running.



### IAST vs. RASP

* **IAST (Interactive Application Security Testing):** Scans for vulnerabilities during the testing process, producing low false-positives and enabling earlier, less expensive fixes.


* **RASP (Runtime Application Self-Protection):** Looks for assaults in the production environment, intercepts malicious traffic (e.g., SQL injections), and can immediately terminate user sessions.



---

## 7. Software Component Analysis (SCA)

* Determines which open-source components and hidden dependencies are used in an application.


* Tracks open-source license compliance (e.g., avoiding GPL licenses that require you to give away your product's source code).



### Component Verification Standards & Tools

* **NIST CPE / SWID Tags:** Industry standards to identify software components.


* **OWASP SCVS / SLSA:** Frameworks to verify components and prevent tampering within the supply chain.


* **SCA Tools:** GitHub SCA, OWASP Dependency-Check, OWASP Dependency-Track, and Snyk.



---

## 8. Continuous Security Analysis

* Ongoing integration and testing of security from Requirements through Deployment and into production.


* Reduces risks and removes development bottlenecks, which actually accelerates new feature development.



### Best Practices

* Integrate continuous analysis directly into CI/CD pipelines.


* Develop code on up-to-date operating systems in secure environments.


* Implement SAST and SCA in addition to continuous security analysis for a layered approach.


* Use tools like Snyk Open Source to find and fix open-source library vulnerabilities via pull requests.



---

## Quick Review Checklist

- [ ] Understand Security Testing and the 5 Mitigation Strategies
- [ ] Differentiate SAST (pre-execution) and DAST (runtime)
- [ ] Know the benefits of automated vs manual Code Review
- [ ] Identify vulnerability tools like Burp Suite, Nessus, and ZAP
- [ ] Differentiate IAST (testing phase) and RASP (production phase)
- [ ] Understand the role of SCA in tracking open-source dependencies
- [ ] Grasp the importance of Continuous Security Analysis in CI/CD



---

## One-Line Summary

Ensure application security by applying automated static and dynamic tests, continuously tracking dependencies, and shielding applications actively during runtime.

---
<br>


# Module 3 Notes:

## Core Idea

Understanding the most common software vulnerabilities, such as those listed in the OWASP Top 10, is critical for developers to recognize threats like injections and XSS, and to implement proper defenses like secrets management and secure coding practices.

---

## 1. Introduction to the OWASP Top 10

* The Open Web Application Security Project (OWASP) is a foundation formed in 2003 that focuses on software security.


* The OWASP Top 10 is a globally recognized report that identifies current software security vulnerability concerns based on expert consensus and data.


* Developing the list takes five steps: planning the schedule, surveying the industry, analyzing the data, drafting categories for review, and reaching a final consensus.


* Developers use this list to identify risks, improve organizational processes, and secure their code.



---

## 2. OWASP Top 10

| Rank | Vulnerability | Description & Prevention |
| --- | --- | --- |
| **1** | **Broken Access Control** | Occurs when attackers access, modify, or perform actions outside an application's intended permissions. Prevent this by assigning limited user privileges and disabling directory listings in URLs.
| **2** | **Cryptographic Failures** | Occurs when sensitive data is exposed due to weak encryption or unencrypted transmission (like HTTP). Prevent this by using authenticated encryption for stored data, using HTTPS, and securing encryption keys instead of hardcoding them.
| **3** | **Injection** | Happens when untrusted hostile data is transmitted to an interpreter, tricking it into executing unintended commands. Prevent this by using secure APIs, parameterized interfaces, and sanitizing statements.
| **4** | **Insecure Design** | A lack of effective security controls implemented during the application's design phase. This includes improper error handling that reveals sensitive database structures to attackers. Prevent by designing security early and logging detailed errors safely while giving users generic error messages.
| **5** | **Security Misconfiguration** | Overlooked configuration weaknesses, such as leaving debug features active in production or using default credentials. Prevent by removing unneeded features, disabling default permissions, and working closely with System Administrators.
| **6** | **Vulnerable & Outdated Components** | Using unsupported or outdated frameworks, libraries, and nested dependencies. Prevent by maintaining a list of installed components and regularly updating them to the latest patched versions.
| **7** | **Identification & Authentication Failures** | Allows automated attacks like credential stuffing and reveals session IDs in URLs. Prevent by using multifactor authentication and server-side session managers that securely invalidate sessions upon timeout.
| **8** | **Software & Data Integrity Failures** | Occurs when apps download updates from untrusted sources without integrity verification, or when malicious updates hit an insecure CI/CD pipeline. Prevent by segregating CI/CD pipelines and using digital signatures to verify data sources.
| **9** | **Security Logging & Monitoring Failures** | Inadequate logging masks serious issues and delays forensic analysis. Prevent by capturing auditable events (like failed logins), centralizing logs, and implementing alerting systems.
| **10** | **Server-Side Request Forgery (SSRF)** | Allows external attackers to abuse internal system trust relationships to bypass firewalls and scan internal networks. Prevent by sanitizing input data and configuring web servers to disallow HTTP redirects.


---

## 3. SQL Injection Deep Dive

* A SQL injection attack exploits a relational database by submitting suspicious string inputs, such as single quotes, semicolons, and dashes.



### Types of SQL Injections

* **SQL Manipulation:** Modifies a statement using set operators or alters a `WHERE` clause (e.g., adding `OR 1=1`) so it always evaluates to TRUE.


* **Code Injection:** Inserts new database commands (like `DROP TABLE`) separated by semicolons so multiple statements execute as one.


* **Function Call Injection:** Inserts a custom function into a statement to perform unauthorized transactions or change passwords.


* **Buffer Overflow:** Exploits unpatched database functions by allocating more data than a buffer can store, causing crashes.



### Prevention

* **Use Placeholders:** The most effective defense is replacing string concatenation with query parameters (placeholders like `?`). This forces the database engine to treat inputs strictly as data, not as executable commands.


* **Server-Side Validation:** Validate data on the server side to identify untrusted inputs.



---

## 4. Cross-Site Scripting (XSS)

* XSS occurs when an application takes untrusted data and sends it to a web browser without proper validation or escaping, allowing attackers to execute scripts in the victim's browser.



### Types of XSS

* **Stored (Persistent):** The injected script becomes permanently stored in a database or server.


* **Blind:** The payload executes on the backend of an application by a user or administrator without their knowledge.


* **Reflected:** The script is reflected from a server to users, often delivered via malicious links in phishing emails.



### Prevention

* Refactor code to remove references to unsafe sinks like `innerHTML` and use `textContext` instead.


* Turn off HTTP TRACE support on web servers to prevent cookies from being sent to malicious servers.


* Look for suspicious HTTP requests and escape suspect keywords.



---

## 5. Secrets Management & Vault

* Secrets management is the secure storage and handling of items like passwords, certificates, and API encryption keys.


* **Vault:** A token-based storage solution developed by HashiCorp used to centralize key management and provide encryption-as-a-service.


* **The Four Stages of Vault:**
    1. **Authentication:** Users authenticate with internal or external systems.


    2. **Validation:** A trusted third party validates user credentials.


    3. **Authorization:** Security policies match with appropriate users.


    4. **Access:** The user is granted access to secrets based on established policies.




* Vault can be operated using a web-based GUI, a Command Line Interface (CLI), or an HTTP API.



---

## 6. Snyk Scanning (SAST)

* Snyk is an open-source static application security testing (SAST) platform.


* It integrates directly into GitHub and other development tools to identify, prioritize, and resolve vulnerabilities in code and dependencies.


* Snyk scans configuration files (like `Gemfile.lock` in Ruby) to find underlying dependencies that contain known vulnerabilities.



---

## Quick Review Checklist

* [ ] Understand the purpose of the OWASP Top 10


* [ ] Differentiate between Broken Access Control, Cryptographic Failures, and Injection


* [ ] Identify the dangers of Insecure Design, Misconfigurations, and Outdated Components


* [ ] Explain how SSRF attacks bypass firewalls


* [ ] Understand the severe risk of string concatenation in SQL queries


* [ ] Know the difference between Stored, Reflected, and Blind XSS


* [ ] Recall the four security stages of HashiCorp Vault


* [ ] Recognize the role of Snyk in scanning repository dependencies


---

## One-Line Summary

Developers must proactively defend against common web vulnerabilities—like injections, broken access controls, and XSS—by employing secure design patterns, parameterized queries, and robust secrets management.

---

<br>

# Module 4 Notes:

## Core Idea

Creating secure software requires not only secure coding practices but also a deeply secure development environment and strict management of all third-party dependencies.

---

## 1. Secure Development Environments

* A secure development environment is an ongoing process of securing the network, compute resources, and storage devices both on-premise and in the cloud.


* **The Risk:** If production systems are secure but the development environment is a free-for-all, attackers can compromise development machines to embed malicious code or steal intellectual property (like encryption keys).


* **Containers:** Developing in Docker containers provides an isolated, known environment. The containers are on a separate isolated network from the development computer, and all ports are closed to the outside by default.



### Best Practices for the Environment

* Secure the internet connection by closing unneeded ports and setting up strict firewalls.


* Implement multifactor authentication to protect against identity theft and prevent attackers from leveraging developer permissions.


* Monitor developer environments and track all commits and changes, but ensure developers still have the access needed to avoid them creating insecure "workarounds".


* Use pre-commit hooks to ensure developers aren't checking sensitive data (like credentials) into code repositories.



---

## 2. Managing Dependencies

* A dependency is reusable code found in a library package or module that your code makes calls to, allowing you to add functionality without writing it from scratch.


* **Risks:** Downloading code from the internet can expose software to vulnerabilities or licensing challenges.


* **Indirect Dependencies:** A dependency that relies on another dependency is an indirect dependency. Code problems within indirect dependencies can impact your code, so you must use a dependency manager to inspect all direct and indirect dependencies.



### Vetting Dependencies

Before implementation, thoroughly vet dependencies by checking:

* **Design & Quality:** Check the API design and code quality for undesired behavior.


* **Maintenance & Usage:** Review the commit history for bug fixes and avoid using dependencies that haven't been updated for over a year.


* **Security:** Look for weaknesses that allow malicious input.



---

## 3. General Code Practices

* Code practices are part of the software development process designed to mitigate vulnerabilities and attacks. Implementing them early in development is cost-effective because correcting insecure code later is expensive.


* **General Practices:** Establish secure coding standards, use tested and approved managed code, and build reusable object libraries for efficiency and risk reduction.



### Input Validation & Scrubbing

* **Server-Side Validation:** Always validate on the server side to check that the input provided is what you expect.


* **What to Check:** Check data types, ranges, lengths, and allow characters against a "white" list. Reject data that isn't the right type.


* **Scrubbing:** Remove malicious characters (e.g., `< > " ' % ( ) & + \`) that an attacker can use to make your application do something it wasn’t intended to do.



### Output Encoding & Error Handling

* **Output Encoding:** Translate input code to safe output code, encoding all characters unless any are unsafe for the interpreter. Sanitize all output of untrusted queries such as SQL, XML, and LDAP.


* **Error Handling:** Improper error handling provides attackers with valuable clues about potential flaws. Provide meaningful error messages to users and diagnostic information for troubleshooting, but provide no useful information to an attacker. Use custom error pages and generic messages.



---

## 4. CodeQL (GitHub Security Tool)

* CodeQL is a tool in GitHub that acts as a solution for security analysis by treating the repository code as data.


* When you add, push, and commit code, CodeQL runs queries on the database (the code itself) and displays the results as code scanning alerts.



### Supported Languages

CodeQL supports various compiled and interpreted languages, including:

* C, C++, C#
* Java and Kotlin
* Go
* Ruby
* Python
* JS/TS
* Swift

### Configuration

* **Default Mode:** Automatically finds the best configuration based on the detected language and runs a set of default queries.


* **Advanced Mode:** Allows you to manually create a YAML file to include more relevant, customized security checks.


* Once enabled, CodeQL runs whenever code is pushed or pulled, and it also runs a routine check on a weekly basis.



---

## Quick Review Checklist

* [ ] Understand why the development environment itself must be secured


* [ ] Recognize the benefits of using Docker for isolated development


* [ ] Know how to vet direct and indirect dependencies


* [ ] Understand server-side input validation and whitelisting


* [ ] Explain why generic error messages are safer than detailed ones


* [ ] Know how CodeQL treats code as data to run security queries


* [ ] Understand the difference between Default and Advanced CodeQL setup



---

## One-Line Summary

Develop on hardened, isolated environments, vet all third-party dependencies, strictly validate input data, and use tools like CodeQL to continuously scan code for vulnerabilities.

---

<br>


# Tools Used In This Couse
- Owasp Zap (server + application)
- SonarQube
- OpenSSL
- Nmap
- Pip Audit
- OWASP SCA (Dependency-checker tool & Dependency-Track tool)
- NVD API Key
- BurpSuite
- Nessus
- Snyk
- Bandit
- he javascript library for xss prevention
- Vault by hashicorps for secret management with hvax Python Library
- Flask-Talisman
- Flask-Cors
- CodeQL
- pass with gpg