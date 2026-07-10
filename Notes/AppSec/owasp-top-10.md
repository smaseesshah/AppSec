# OWASP Top 10 Notes

## Study Focus

Study these three topics only this week:

- Injection
- Broken Access Control
- Authentication Failures

Do not try to study all OWASP deeply this week.

---

## Purpose

The OWASP Top 10 helps developers and security teams understand common web application security risks.

It is useful for:
- Learning common web vulnerabilities
- Improving secure coding
- Prioritizing security testing
- Building safer applications

---

# Risks I Studied This Week

## 1. Injection

Injection happens when untrusted input is interpreted as a command or query.

Common example:
- SQL Injection

Main cause:
- User input is placed directly into a query or command.

Example vulnerable idea:

```sql
SELECT * FROM products WHERE category = 'USER_INPUT' AND released = 1;
```

Example attack idea:

```sql
' OR 1=1--
```

Impact:
- Bypass login
- Read hidden data
- Modify data
- Delete data
- Access admin accounts

What I learned:
- Never trust user input.
- User input must be treated as data, not executable code.
- SQL logic can be manipulated using boolean logic and comments.

Secure fix:
- Use parameterized queries / prepared statements.
- Validate input.
- Avoid dynamic query construction.
- Use least-privilege database users.
- Do not expose detailed database errors.

Secure Python example:

```python
query = "SELECT * FROM products WHERE category = ? AND released = 1"
cursor.execute(query, (category,))
```

---

## 2. Broken Access Control

Broken Access Control happens when users can access actions or data they should not be allowed to access.

Common examples:
- Accessing an admin panel without being admin
- Changing another user's data
- Visiting hidden admin URLs directly
- Bypassing role checks
- Insecure direct object references

Main cause:
- The server does not properly check permissions.

Important lesson:
- Hiding a URL is not security.
- Sensitive endpoints must require authentication and authorization.
- Client-side JavaScript should not reveal sensitive admin routes to unauthorized users.

Example issue:
- `/administrator-panel` is accessible without proper admin checks.
- Admin URL is hidden in JavaScript but still reachable by attackers.

Impact:
- Unauthorized admin access
- User deletion
- Data exposure
- Privilege abuse

Secure fix:
- Enforce server-side authorization checks.
- Use strong RBAC.
- Require authentication for sensitive endpoints.
- Deny access by default.
- Do not rely on hidden or unpredictable URLs.
- Only expose admin routes/features to verified admin users.
- Log and monitor access-control failures.

---

## 3. Authentication Failures

Authentication Failures happen when login or identity verification is weak or incorrectly implemented.

Common examples:
- Username enumeration
- Weak password policy
- No rate limiting
- Brute-force login attacks
- Missing MFA
- Different error messages for valid and invalid users

Example issue:
- Invalid username returns: `Incorrect username`
- Valid username with wrong password returns: `Incorrect password`

Why this is dangerous:
- Attackers can discover valid usernames.
- After finding a valid username, attackers can brute-force passwords.

Impact:
- Account takeover
- Credential stuffing
- Brute-force success
- Unauthorized access

Secure fix:
- Use the same generic error for all failed logins.
- Example: `Invalid username or password`
- Add rate limiting.
- Add account lockout or temporary delays.
- Add CAPTCHA after failed attempts.
- Enforce MFA.
- Use strong password policy.
- Monitor suspicious login attempts.
- Do not reveal whether username or password was wrong.

---

## Quick Comparison

| Risk | Main Problem | Secure Fix |
|---|---|---|
| Injection | User input becomes executable code | Parameterized queries |
| Broken Access Control | User can access forbidden actions/data | Server-side authorization |
| Authentication Failures | Weak login/identity checks | Generic errors, rate limiting, MFA |

---

## Week 1 Review Checklist

- [ ] Understand SQL Injection basics
- [ ] Know why parameterized queries are important
- [ ] Understand Broken Access Control
- [ ] Know why hiding URLs is not security
- [ ] Understand Authentication Failures
- [ ] Know username enumeration basics
- [ ] Know common secure fixes
- [ ] Review only these three OWASP topics this week

---

## One-Line Summary

OWASP Top 10 helps me focus on common real-world web risks; this week I studied Injection, Broken Access Control, and Authentication Failures.
