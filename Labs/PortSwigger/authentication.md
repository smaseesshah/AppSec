## Lab#1: Username enumeration via different responses (Level: APPRENTICE)

### Description of Lab:

This lab is vulnerable to username enumeration and password brute-force attacks. It has an account with a predictable username and password, which can be found in the following wordlists:

- [Candidate usernames](https://portswigger.net/web-security/authentication/auth-lab-usernames)
- [Candidate passwords](https://portswigger.net/web-security/authentication/auth-lab-passwords)

To solve the lab, enumerate a valid username, brute-force this user's password, then access their account page.

### What I did Payload/technique:

this was a simple lab first i checked the overall usernames with password 12345. for all the invalid usernames it gives me incorrect username but for "apps" username it gives me incorrect password.

so i then try the password list and the correct password was 131313 which logged me in to the account and the lab is solved.

### What I learned:

I learned that hacking is not about just strong technical skills it is also about strong information gathering about your target. just like the username and password lists they have created.

### Secure fix:

use same generic response for all failed logins just like incorrect username or password.

add rate limiting, account lockouts, recaptcha after failed attempts, MFA, Strong password policy etc
