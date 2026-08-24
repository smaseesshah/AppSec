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


## Lab#2: Username enumeration via subtly different responses (Level: APPRENTICE)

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

## Lab#3: Username enumeration via response timing (Level: PRACTITIONER)

### Description of Lab:

This lab is vulnerable to username enumeration using its response times. To solve the lab, enumerate a valid username, brute-force this user's password, then access their account page.

Your credentials: `wiener:peter`

### What I did Payload/technique:

for the first time this lab seem difficult to solve because all the response times are same and upon 5-10 request they will lock request for 30 minutes so cannot be bruteforce easily. I then look for the hint in the portswigger lab description which says that it can be bypass with manipulating the http header so i added `X-Forwarded-For=127.0.0.<1-105>` and start a pitchfork attack which run in parallel with the username enumeration but still I cannot get clue from response time I was confused and was stock then I look up at the solution of the lab which says that use about 100 characters in the password. So when i used that then i get 3 usernames responses as different (administrator, administrador and affiliate) I tried all of 3 with the password list and thus get password for affiliate as 1111.

### What I learned:

Sometimes we have to think out of box in real pentesting maybe my mind says everything is ok but attacker come and think differently from us like thinking about how to bypass the lockout by bruteforcing then how can we enumerate usernames as in this example we add large string to password and look at the response which if for giving time to server processing if server found username match then the password should take much time to be processed and compare within the database

### Secure fix:

**Vulnerable Code:**

```javascript
app.post('/login', async (req, res) => {
    const { username, password } = req.body;
    
    // Database lookup
    const user = await db.collection('users').findOne({ username });

    if (!user) {
        // VULNERABILITY: Returns immediately if the user doesn't exist (Fast response)
        return res.status(401).send("Invalid username or password");
    }

    // Expensive hashing operation ONLY happens if the user exists (Slow response for long passwords)
    const isValid = await bcrypt.compare(password, user.passwordHash);
    
    if (!isValid) {
        return res.status(401).send("Invalid username or password");
    }
    
    // Login success
});

```

**Secure Code:**

```javascript
// Pre-calculated dummy hash for timing equality
const DUMMY_HASH = "$2b$12$someRandomDummyHashValueHere..."; 

app.post('/login', async (req, res) => {
    const { username, password } = req.body;
    
    const user = await db.collection('users').findOne({ username });

    if (!user) {
        // SECURE: Perform a dummy hash calculation so the processing time is identical
        await bcrypt.compare(password, DUMMY_HASH);
        return res.status(401).send("Invalid username or password");
    }

    const isValid = await bcrypt.compare(password, user.passwordHash);
    
    if (!isValid) {
        return res.status(401).send("Invalid username or password");
    }
    
    // Login success
});

```

**Explanation:**
To prevent timing-based username enumeration, the server must consume roughly the same amount of processing time regardless of whether the username is valid or invalid. In the vulnerable code, an invalid username fails immediately, whereas a valid username forces the server to process a computationally expensive password hash. Attackers exploit this by sending massive passwords to deliberately stall the server, making the time difference obvious.

The secure fix implements a "dummy hash" comparison for invalid users. This forces the server to perform the exact same heavy cryptographic operation even if the account doesn't exist, completely masking the timing difference. Additionally, rate-limiting systems should rely on the actual TCP connection IP rather than blindly trusting easily forged headers like `X-Forwarded-For`.


## Lab#4: Broken brute-force protection, IP block (Level: PRACTITIONER)

### Description of Lab:

This lab is vulnerable due to a logic flaw in its password brute-force protection. To solve the lab, brute-force the victim's password, then log in and access their account page.

Your credentials: `wiener:peter`
Victim's username: `carlos`

### What I did Payload/technique:

Initially, I attempted to automate the attack using Caido. However, I encountered HTTP 400 Bad Request errors when configuring null payloads, likely due to subtle protocol versioning or connection header mismatches when replaying the `/login` endpoint. 

Switching to Burp Suite, I analyzed the application's rate-limiting behavior and discovered a critical logic flaw. While the application blocks an IP address after multiple failed login attempts, it completely resets the IP block counter whenever *any* successful login occurs from that same IP.

To exploit this flaw, I used Burp Intruder (using 2 Sniper Attacks) to alternate between two requests:
1. A brute-force attempt against the victim's account (`carlos`).
2. A successful login to my own account (`wiener:peter`).

By interweaving these requests, every failed attempt against `carlos` was immediately followed by a valid login as `wiener`. This constantly reset the IP block counter back to zero, effectively neutralizing the brute-force protection. Through this continuous alternating attack, I successfully brute-forced Carlos's password (`matrix`) and logged into his account.

### What I learned:

I learned that implementing security controls without fully understanding their logical implications can introduce critical bypasses. In this case, the defense mechanism relied on a flawed state reset where a single valid login cleared the failure counter for the entire IP address, rather than just for the specific user account. 

This highlights why attackers constantly look for logical loopholes in security filters. I also learned about the complexities of defense in depth: while combining IP blocking with account lockouts is a stronger approach, defenders must implement these carefully. For instance, strict account lockouts can be weaponized by attackers to intentionally lock out legitimate users, leading to a Denial of Service (DoS) condition.

### Secure fix:

**Vulnerable Code:**

```javascript
app.post('/login', async (req, res) => {
    const { username, password } = req.body;
    const clientIp = req.ip;

    if (getFailedAttempts(clientIp) >= 3) {
        return res.status(403).send("IP Blocked due to too many failed attempts.");
    }

    const user = authenticate(username, password);

    if (user) {
        // VULNERABILITY: A successful login resets the block counter for the ENTIRE IP address.
        resetIpBlockCounter(clientIp); 
        return res.send("Login successful");
    } else {
        incrementIpBlockCounter(clientIp);
        return res.status(401).send("Invalid credentials");
    }
});

```

**Secure Code:**

```javascript
app.post('/login', async (req, res) => {
    const { username, password } = req.body;
    const clientIp = req.ip;

    // Check strict rate limiting (e.g., max 5 attempts per minute per IP)
    if (isRateLimited(clientIp)) {
        return res.status(429).send("Too many requests. Please try again later.");
    }

    const user = authenticate(username, password);

    if (user) {
        // SECURE: Only reset the failed attempt tracking for this specific account
        resetAccountFailedAttempts(username); 
        return res.send("Login successful");
    } else {
        // SECURE: Track failed attempts per IP (time-based) AND per user account
        incrementRateLimit(clientIp);
        incrementAccountFailedAttempts(username);
        return res.status(401).send("Invalid credentials");
    }
});

```

**Explanation:**
The vulnerability stems from tying the reset condition of a global security control (the IP block) to an unrelated local event (a successful login by *any* user). Attackers exploit this by using a known "good" account to act as a reset switch for the IP filter.

To secure this, the application must decouple IP-based rate limiting from user authentication states. A successful login should only reset the failure counter for that specific user account. For IP addresses, the server should implement strict time-based rate limiting (e.g., a rolling window that only allows a certain number of login attempts per minute, regardless of whether they succeed or fail), preventing an attacker from resetting the counter artificially.
