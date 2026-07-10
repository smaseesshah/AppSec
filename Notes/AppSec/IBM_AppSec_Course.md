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
