# Secure SDLC Notes

## Study Focus
- Secure SDLC
- Security by design
- DevSecOps basics
- Threat modeling basics

---

## What is Secure SDLC?

Secure SDLC means adding security into every phase of software development instead of testing only at the end.

Security is not a final checklist. It should be part of planning, design, coding, testing, deployment, and maintenance.

---

## DevSecOps Basics

DevSecOps = Development + Security + Operations

Main idea:
- Security should be automated inside DevOps workflows.
- Developers should write secure code.
- Security checks should run inside CI/CD pipelines.
- Vulnerabilities should be found early.

Benefits:
- Faster secure releases
- Lower cost of fixing bugs
- Early vulnerability detection
- Better collaboration between Dev, Sec, and Ops teams

---

## Security by Design

Security by design means thinking about security from the beginning of the project.

Main idea:
- Do not wait until production to think about security.
- Design the application to reduce risk.
- Work with the security team early.
- Build secure features from the start.

Examples:
- Secure authentication
- Proper authorization
- Data protection
- Logging and monitoring
- Secure error handling
- Secure configuration

---

## Secure SDLC Phases

### 1. Requirements

Security requirements should be defined early.

Examples:
- Authentication requirements
- Authorization requirements
- Data protection requirements
- Logging requirements
- Compliance requirements

---

### 2. Design

Threat modeling should be performed before development.

Questions:
- What are the assets?
- Who are the attackers?
- What are the trust boundaries?
- What can go wrong?
- What security controls are needed?

Common activity:
- Threat modeling
- Design review
- Attack profiling

---

### 3. Development

Developers should follow secure coding practices.

Examples:
- Input validation
- Output encoding
- Parameterized queries
- Proper error handling
- Secrets management
- Avoid hardcoded credentials
- Secure code review

Security tools:
- SAST
- Code scanners
- Secret scanners

---

### 4. Testing

Security testing should include:

- SAST
- DAST
- Manual testing
- Dependency scanning
- Secret scanning
- Vulnerability scanning
- Security unit tests

Goal:
- Find security issues before production.

---

### 5. Deployment

Deployment should include:

- Secure configuration
- Logging
- Monitoring
- Access control
- TLS certificates
- Rollback plans
- Production security tests

Goal:
- Release safely and recover quickly if something fails.

---

### 6. Maintenance

Security continues after release.

Important tasks:
- Patch vulnerabilities
- Monitor threats
- Scan repositories
- Scan containers
- Review logs
- Respond to incidents
- Rotate secrets and certificates

---

## Threat Modeling Basics

Threat modeling means identifying possible threats before attackers exploit them.

Best time:
- During the design phase

Purpose:
- Understand what can go wrong
- Reduce weaknesses early
- Build safer architecture

Popular models:
- STRIDE
- PASTA
- VAST

### STRIDE

| Letter | Threat |
|---|---|
| S | Spoofing |
| T | Tampering |
| R | Repudiation |
| I | Information Disclosure |
| D | Denial of Service |
| E | Elevation of Privilege |

---

## My Week 1 Learning

AppSec is not only penetration testing. It is about helping teams build secure software from the beginning.

Secure software comes from secure design, secure development, secure testing, secure deployment, and continuous monitoring.
