# Authentication Labs

## Lab#1: Username enumeration via different responses (Level: APPRENTICE)

### Description of Lab:
This lab is vulnerable to username enumeration and password brute-force attacks due to distinct error messages returned during failed login attempts.
Solve the lab by enumerating the valid username, brute-forcing the password, and logging in.

### What I did Payload/technique:
I performed an initial test using a candidate username list paired with a dummy password (`12345`). For invalid usernames, the application responded with `"Invalid username"`. However, submitting the username `apps` returned `"Incorrect password"`. Having confirmed `apps` as a valid user, I brute-forced the password parameter using the provided password list, discovered the correct password (`131313`), and logged in.

### What I learned:
Descriptive error messages provide detailed information about system state, enabling attackers to distinguish between non-existent accounts and valid accounts before focusing resources on targeted password brute-forcing.

### Secure fix:

**Vulnerable Code:**
```javascript
app.post('/login', (req, res) => {
    const { username, password } = req.body;
    if (!userExists(username)) {
        return res.send("Invalid username"); // Discloses username non-existence
    }
    if (!checkPassword(username, password)) {
        return res.send("Incorrect password"); // Confirms username existence
    }
    // Login success
});
```

**Secure Code:**
```javascript
app.post('/login', (req, res) => {
    const { username, password } = req.body;
    if (!userExists(username) || !checkPassword(username, password)) {
        return res.status(401).send("Invalid username or password"); // Generic error message
    }
    // Login success
});
```

**Explanation:**
Login mechanisms must return identical, generic error messages for all failure modes to prevent account enumeration.

## Lab#2: 2FA simple bypass (Level: APPRENTICE)

### Description of Lab:
This lab's two-factor authentication mechanism can be bypassed.

Solve the lab by accessing Carlos's account page (`/my-account`).

Your credentials: `wiener:peter`. Victim credentials: `carlos:montoya`.

### What I did Payload/technique:
I logged into my account (`wiener:peter`), completed 2FA, and noted the account page URL `/my-account`. I logged out and submitted the credentials for `carlos:montoya`. When prompted for Carlos's 2FA verification code, I altered the browser URL directly to `/my-account` and submitted the request. The application failed to verify if the 2FA stage was completed and granted access to Carlos's dashboard.

### What I learned:
Multi-factor authentication must be enforced as a state machine on the server side. Verifying step 1 (username/password) without enforcing completion of step 2 (2FA token verification) prior to granting session permissions allows direct URL navigation bypasses.

### Secure fix:

**Vulnerable Code:**
```javascript
// Middleware checking only primary user authentication ID
app.get('/my-account', (req, res) => {
    if (req.session.userId) {
        res.render('account'); // Missing 2FA verification check
    } else {
        res.redirect('/login');
    }
});
```

**Secure Code:**
```javascript
// Middleware enforcing complete 2FA verification
app.get('/my-account', (req, res) => {
    if (req.session.userId && req.session.is2faVerified === true) {
        res.render('account');
    } else {
        res.redirect('/login-2fa');
    }
});
```

**Explanation:**
Maintain a strict multi-stage session state on the server. Partially authenticated sessions (password correct, 2FA pending) must be restricted from accessing protected resources until the 2FA requirement is satisfied.

## Lab#3: Username enumeration via subtly different responses (Level: APPRENTICE)

### Description of Lab:
This lab is vulnerable to username enumeration due to subtle differences in the HTTP response when a valid username is submitted.

Solve the lab by enumerating the valid username, brute-forcing their password, and accessing the account page.

### What I did Payload/technique:
Initially, I attempted to brute-force all username and password combinations using Burp Intruder sequentially. After analyzing the response variations, I confirmed that submitting an invalid username returned `"Invalid username or password"` while submitting a valid username returned `"Invalid username or password."` (with a trailing period). Noticing this punctuation difference allowed me to isolate the valid username first before brute-forcing its password.

### What I learned:
Even minor variations in response string length, punctuation, HTML formatting, or HTTP status codes can be weaponized by automated scripts to enumerate valid users.

### Secure fix:

**Vulnerable Code:**
```javascript
if (!userExists(username)) {
    return res.send("Invalid username or password");  // Lacks trailing dot
}
if (!checkPassword(username, password)) {
    return res.send("Invalid username or password."); // Contains trailing dot
}
```

**Secure Code:**
```javascript
const GENERIC_ERROR = "Invalid username or password.";
if (!userExists(username) || !checkPassword(username, password)) {
    return res.send(GENERIC_ERROR); // Uniform string response
}
```

**Explanation:**
Ensure that all error response strings, HTTP response codes, and return headers are completely uniform regardless of whether the username or the password was incorrect.

