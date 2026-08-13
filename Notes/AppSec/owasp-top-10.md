# OWASP Top 10 Notes

## Study Focus

This week I continued the Week 1 topics and added two new vulnerability areas.

- A05:2025 – Injection
- A01:2025 – Broken Access Control
- A07:2025 – Authentication Failures
- A05:2025 – Injection (XSS)
- A06:2025 – Insecure Design (File Upload)

OWASP Top 10:2025 is the current released version. 

---

# Risks I Studied This Week

## 1. A05:2025 – Injection

Injection happens when untrusted input is interpreted as a command or query.

### New Week 2 Learning

- SQL Injection can use `UNION` attacks.
- Attackers can determine column counts with `NULL`.
- SQL Injection can reveal database version information.
- Database metadata can be enumerated.
- Excessive database privileges increase the impact.

### Secure Fix

- Use parameterized queries / prepared statements.
- Validate input.
- Use least-privilege database accounts.

---

## 2. A01:2025 – Broken Access Control

Broken Access Control happens when users can access actions or data they should not be allowed to access.

### New Week 2 Learning

- Admin panels must enforce authorization server-side.
- Hidden or unpredictable URLs are not security.
- Client-controlled role cookies must not determine privileges.
- Mass assignment can allow privilege escalation.
- Only explicitly allowed profile fields should be updated.

### Secure Fix

- Use server-side authorization.
- Use RBAC.
- Deny access by default.
- Allowlist user-editable fields.

---

## 3. A07:2025 – Authentication Failures

Authentication Failures happen when login, MFA, or session verification is weak or incorrectly implemented.

### New Week 2 Learning

- Username enumeration can happen through tiny response differences.
- MFA can be bypassed when the server does not verify the completed 2FA state.
- Protected pages must require completed authentication steps.

### Secure Fix

- Use uniform login responses.
- Rate-limit failed attempts.
- Enforce MFA server-side.
- Maintain secure authentication/session state.

---

## 4. A05:2025 – Injection (XSS)

Cross-Site Scripting (XSS) is included under Injection in OWASP Top 10:2025.

### Types Studied

- Reflected XSS
- Stored XSS

### Main Cause

Untrusted input is rendered as executable HTML/JavaScript.

### Example

```javascript
element.innerHTML = userInput;
```

### Secure Fix

```javascript
element.textContent = userInput;
```

- Use contextual output encoding.
- Treat user input as data.
- Avoid unsafe HTML rendering.

---

## 5. A06:2025 – Insecure Design (File Upload)

The Week 2 file-upload lab involved an upload function that accepted an executable file and stored it in a web-accessible location.

OWASP Top 10:2025 maps CWE-434, Unrestricted Upload of File with Dangerous Type, to A06:2025 Insecure Design. 

### Main Risk

- Executable uploads can lead to Remote Code Execution.
- Web-accessible upload directories increase the risk.

### Secure Fix

- Allowlist safe file types.
- Validate files server-side.
- Store uploads outside the web root.
- Disable script execution in upload directories.
- Generate random filenames.

---

# Quick Comparison

| OWASP | Risk | Main Problem | Secure Fix |
|---|---|---|---|
| A01 | Broken Access Control | Unauthorized access | Server-side authorization |
| A05 | Injection | Input becomes executable | Parameterized queries / safe output handling |
| A06 | Insecure Design | Unsafe file-upload design | Safe upload/storage controls |
| A07 | Authentication Failures | Weak login/MFA controls | Generic errors, rate limiting, MFA |

---

# Week 2 Review Checklist

- [ ] Understand SQL Injection UNION attacks
- [ ] Understand database enumeration
- [ ] Understand authorization failures
- [ ] Understand mass assignment
- [ ] Understand username enumeration
- [ ] Understand 2FA bypass through incomplete state checks
- [ ] Understand reflected XSS
- [ ] Understand stored XSS
- [ ] Understand dangerous file uploads
- [ ] Know the main secure fixes

---

## One-Line Summary

Week 2 expanded my knowledge of A05 Injection, A01 Broken Access Control, and A07 Authentication Failures, and added XSS and File Upload security concepts.
