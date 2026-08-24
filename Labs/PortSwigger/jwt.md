# JWT Authentication Labs

## Lab#1: JWT authentication bypass via unverified signature (Level: APPRENTICE)

### Description of Lab:
This lab uses a JWT-based mechanism for handling sessions. Due to implementation flaws, the server doesn't verify the signature of any JWTs that it receives.

To solve the lab, modify your session token to gain access to the admin panel at `/admin`, then delete the user `carlos`.

You can log in to your own account using the following credentials: `wiener:peter`

### What I did Payload/technique:
This was my first practical lab dealing with JSON Web Tokens (JWT). I logged into the application with the provided credentials and intercepted the session cookie using Burp Suite. 

I used the JWT Editor extension in Burp Suite to inspect the token. Since the lab description stated the server does not verify signatures, I simply navigated to the payload section of the token and changed the `sub` (or username) claim from `wiener` to `administrator`. I then applied the changes without worrying about resigning the token, forwarded the modified request, and successfully accessed the `/admin` panel to delete the user `carlos`.

### What I learned:
I learned the critical difference between *decoding* a token and *verifying* it. Because a JWT is simply Base64Url encoded, anyone can decode and read its contents. If the backend server relies solely on the data inside the payload without cryptographically verifying the appended signature against its secret key, an attacker can easily forge administrative tokens. As an AppSec learner, I realize that strict implementation of signature verification is the most fundamental rule of using JWTs.

### Secure fix:

**Vulnerable Code:**
```javascript
// VULNERABILITY: Decoding the token without verifying its cryptographic signature
const jwt = require('jsonwebtoken');

app.get('/admin', (req, res) => {
    const token = req.cookies.session;
    
    // jwt.decode only reads the payload, it DOES NOT verify authenticity!
    const decodedPayload = jwt.decode(token); 
    
    if (decodedPayload.username === 'administrator') {
        res.render('admin-panel');
    }
});

```

**Secure Code:**

```javascript
// SECURE: Verifying the token using the server's secret key
const jwt = require('jsonwebtoken');
const SECRET_KEY = process.env.JWT_SECRET;

app.get('/admin', (req, res) => {
    const token = req.cookies.session;
    
    try {
        // jwt.verify cryptographically checks the signature before returning the payload
        const decodedPayload = jwt.verify(token, SECRET_KEY);
        
        if (decodedPayload.username === 'administrator') {
            res.render('admin-panel');
        }
    } catch (err) {
        res.status(403).send("Invalid or tampered token.");
    }
});

```

**Explanation:**
Never use functions like `jwt.decode()` for authorization checks, as they only parse the Base64Url string. Always use `jwt.verify()` (or your language's equivalent) combined with a strongly generated, securely stored secret key. This ensures the token was issued by your server and has not been tampered with in transit.


## Lab#2: JWT authentication bypass via flawed signature verification (Level: APPRENTICE)

### Description of Lab:

This lab uses a JWT-based mechanism for handling sessions. The server is insecurely configured to accept unsigned JWTs.

To solve the lab, modify your session token to gain access to the admin panel at `/admin`, then delete the user `carlos`.

You can log in to your own account using the following credentials: `wiener:peter`

### What I did Payload/technique:

I intercepted the HTTP request containing my session JWT. Using Burp Suite's JWT Editor, I accessed the token's header and changed the `alg` (algorithm) parameter from `HS256` to `none`.

Next, I modified the payload, changing the username from `wiener` to `administrator`. Because the `alg` was set to `none`, the token no longer required a valid signature. I removed the existing signature from the token (ensuring to leave the final trailing period `.` so the JWT structure remained `header.payload.`) and sent the request. The server accepted the unsigned token, granting me access to the admin panel where I deleted `carlos`.

### What I learned:

I learned about a classic logical flaw in older JWT libraries where the server blindly trusts the `alg` header provided by the client. The `none` algorithm is intended for debugging or situations where tokens are already secured by other means (like mutual TLS). If a server dynamically uses the algorithm specified in the header to verify the token, an attacker can simply set it to `none` to bypass signature verification completely.

### Secure fix:

**Vulnerable Code:**

```javascript
// VULNERABILITY: Trusting the algorithm provided in the JWT header
const jwt = require('jsonwebtoken');
const SECRET_KEY = process.env.JWT_SECRET;

app.post('/verify', (req, res) => {
    const token = req.cookies.session;
    // If the token says alg: "none", the library might skip verification
    const decoded = jwt.verify(token, SECRET_KEY); 
    // ... logic ...
});

```

**Secure Code:**

```javascript
// SECURE: Explicitly defining the allowed algorithms
const jwt = require('jsonwebtoken');
const SECRET_KEY = process.env.JWT_SECRET;

app.post('/verify', (req, res) => {
    const token = req.cookies.session;
    try {
        // Enforce that ONLY HS256 is accepted, rejecting "none" or other algorithms
        const decoded = jwt.verify(token, SECRET_KEY, { algorithms: ['HS256'] });
        // ... logic ...
    } catch (err) {
        res.status(403).send("Invalid token signature or algorithm.");
    }
});

```

**Explanation:**
To prevent "algorithm confusion" or "none algorithm" attacks, the backend must strictly define an allowlist of accepted cryptographic algorithms during the verification process (e.g., explicitly stating `algorithms: ['HS256']`). Never dynamically trust the `alg` header supplied by the client's token.
