# Access Control Labs

## Lab#1: Unprotected admin functionality (Level: APPRENTICE)

### Description of Lab:
This lab has an unprotected admin panel.
Solve the lab by deleting the user `carlos`.

### What I did Payload/technique:
The lab was simple. I opened `robots.txt` at `web-security-academy.net/robots.txt` and saw an endpoint disallowed for SEO crawlers: `/administrator-panel`. Navigating to `web-security-academy.net/administrator-panel` gave me administrative access without authentication, where I deleted the user `carlos`.

### What I learned:
Hiding sensitive administrative endpoints inside publicly accessible files (such as `robots.txt`) relies on security through obscurity. Access control mechanisms must be actively enforced on the server side; simply keeping a URL hidden is not a security measure.

### Secure fix:

**Vulnerable Code:**
```javascript
// Server route missing authentication and authorization checks
app.get('/administrator-panel', (req, res) => {
    res.render('admin-panel');
});

```

**Secure Code:**




```JavaScript
// Server route enforcing role-based access control (RBAC)
app.get('/administrator-panel', authenticateUser, requireRole('admin'), (req, res) => {
    res.render('admin-panel');
});

```

**Explanation:**

Endpoints performing sensitive or administrative actions must explicitly verify that the requesting user is authenticated and possesses the necessary administrative role (`admin`) before returning protected pages or executing administrative operations.




## Lab#2: Unprotected admin functionality with unpredictable URL (Level: APPRENTICE)

### Description of Lab:

This lab has an unprotected admin panel located at an unpredictable location, disclosed somewhere within the application source code.

Solve the lab by accessing the admin panel and using it to delete the user `carlos`.




### What I did Payload/technique:

I inspected the client-side JavaScript source files rendered by the application. I discovered a variable containing the admin panel path (`/admin-d5skxw`). Navigating directly to `web-security-academy.net/admin-d5skxw` gave me administrative privileges without authentication, allowing me to delete `carlos`.




### What I learned:

Sending sensitive URLs or routing paths to the client side within scripts exposes them to any user inspecting the browser's developer tools. Security through obscurity fails because client-side code is fully readable by attackers.




### Secure fix:

**Vulnerable Code:**




```JavaScript
// Client-side script exposing administrative routing to all users
var adminEndpoint = "/admin-d5skxw";
if (user.isAdmin) {
    showAdminLink(adminEndpoint);
}

```

**Secure Code:**





```JavaScript
// Server-side authorization check; routing is handled exclusively on the backend
app.get('/admin', authenticateUser, requireRole('admin'), (req, res) => {
    res.render('admin-panel');
});

```

**Explanation:**

Do not send administrative routing paths or sensitive control logic to the browser in client-side code. The application should handle access control on the server side and only render administrative options or allow access after verifying server-side session credentials.




## Lab#3: User role controlled by request parameter (Level: APPRENTICE)

### Description of Lab:

This lab has an admin panel at `/admin` which identifies administrators using a forgeable cookie.

Solve the lab by accessing the admin panel and deleting user `carlos`.

Credentials: `wiener:peter`.




### What I did Payload/technique:

I logged in with `wiener:peter` and intercepted the login response using Burp Suite. I noticed the response set a cookie `Admin=false`. I altered the cookie in Burp Suite to `Admin=true` and forwarded the request. Navigating to `/admin` granted access to the admin panel because the backend relied entirely on the client-supplied cookie to verify administrative privilege. I then deleted user `carlos`.




### What I learned:

Client-controlled parameters, HTTP headers, and cookies must never be trusted for authorization decisions. Anything stored or transmitted by the client can be manipulated by an attacker.




### Secure fix:

**Vulnerable Code:**





```JavaScript
// Authorization check trusting client-controlled cookie
app.get('/admin', (req, res) => {
    if (req.cookies.Admin === 'true') {
        res.render('admin-panel');
    } else {
        res.status(403).send('Access Denied');
    }
});

```

**Secure Code:**





```JavaScript
// Authorization check reading server-side session state
app.get('/admin', (req, res) => {
    if (req.session.user && req.session.user.role === 'admin') {
        res.render('admin-panel');
    } else {
        res.status(403).send('Access Denied');
    }
});

```

**Explanation:**

User roles and privileges must be tracked within server-side session storage or securely signed tokens (e.g., HMAC-signed JWTs verified on the backend) rather than plain, modifiable client cookies.




## Lab#4: User role can be modified in user profile (Level: APPRENTICE)

### Description of Lab:

This lab has an admin panel at `/admin` accessible only to users with a `roleid` of 2.

Solve the lab by modifying your user profile to escalate privileges, accessing the admin panel, and deleting user `carlos`.

Credentials: `wiener:peter`.




### What I did Payload/technique:

I logged in using `wiener:peter` and updated my account email address. Intercepting the POST request in Burp Suite, I noticed the JSON response returned user attributes including `"roleid": 1`. I sent the request to Burp Repeater, added `"roleid": 2` into the request JSON payload, and submitted it. The server blindly accepted the field and updated my role. I then navigated to `/admin` and deleted `carlos`.




### What I learned:

Mass assignment (or over-posting) vulnerabilities occur when application frameworks bind un-sanitized client input directly to internal data models, allowing normal users to overwrite sensitive fields such as privilege levels.




### Secure fix:

**Vulnerable Code:**





```JavaScript
// Blindly assigning client JSON body to the database model
app.post('/user/update', async (req, res) => {
    Object.assign(req.user, req.body); // Allows modifying roleid
    await req.user.save();
    res.json(req.user);
});

```

**Secure Code:**





```JavaScript
// Strictly binding only allowed profile fields
app.post('/user/update', async (req, res) => {
    req.user.email = req.body.email; // Allowlist strategy
    await req.user.save();
    res.json({ email: req.user.email });
});

```

**Explanation:**

Implement explicit field allowlisting during data binding operations so that users can only modify designated profile parameters (e.g., `email`), preventing modification of security-critical attributes like `roleid`.

