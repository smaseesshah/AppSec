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



## Lab#5: URL-based access control can be circumvented (Level: PRACTITIONER)

### Description of Lab:

This website has an unauthenticated admin panel at `/admin`, but a front-end system has been configured to block external access to that path. However, the back-end application is built on a framework that supports the `X-Original-URL` header.

To solve the lab, access the admin panel and delete the user `carlos`.

### What I did Payload/technique:

This was a straightforward lab demonstrating how front-end access controls can be bypassed. Based on the lab description, the back-end framework processes the custom HTTP header `X-Original-URL`, which instructs the server to discard the actual request path and serve the path specified in the header instead. 

First, I bypassed the front-end restriction by sending a `GET /` request while including the header `X-Original-URL: /admin`. The front-end proxy allowed `/` through, but the back-end served `/admin`, granting me access to the admin panel. 

Next, I needed to delete the user `carlos` via the endpoint `/admin/deleteUser?username=carlos`. When I tried putting the full path and query string into the custom header (`X-Original-URL: /admin/deleteUser?username=carlos`), the application returned a "missing parameter" error. This indicated that the back-end framework was only extracting the file path from the header, completely ignoring the query string. To solve this, I appended the target parameter to the actual request line (`GET /?username=carlos HTTP/1.1`) and placed only the endpoint path in the custom header (`X-Original-URL: /admin/deleteUser`). The backend combined the smuggled path with the parsed parameter, successfully executing the action and deleting the user.

### What I learned:

I learned that relying solely on front-end systems (like WAFs, load balancers, or reverse proxies) for access control is dangerous if there is a discrepancy in how the front-end and back-end interpret the HTTP request. 

Support for HTTP override headers like `X-Original-URL` or `X-Rewrite-URL` on the back-end allows attackers to route restricted requests past the front-end filters. This emphasizes the importance of defense-in-depth: access control checks must be enforced strictly on the back-end application itself, not just at the network perimeter.

### Secure fix:

**Vulnerable Code:**

```javascript
// A back-end middleware that blindly trusts HTTP override headers
app.use((req, res, next) => {
    // VULNERABILITY: Overriding the request URL based on an attacker-controlled header
    if (req.headers['x-original-url']) {
        req.url = req.headers['x-original-url']; 
    }
    next();
});

// Front-end blocked /admin, but back-end executes it without further authorization
app.get('/admin/deleteUser', (req, res) => {
    deleteUser(req.query.username);
    res.send("User deleted");
});

```

**Secure Code:**

```javascript
// Removed the URL-override middleware completely.

// SECURE: Enforcing access control directly on the back-end endpoint
app.get('/admin/deleteUser', authenticate, requireRole('admin'), (req, res) => {
    deleteUser(req.query.username);
    res.send("User deleted");
});

```

**Explanation:**
The application must not allow client-supplied HTTP headers (like `X-Original-URL` or `X-Rewrite-URL`) to override the request routing, as this easily bypasses path-based proxy rules. Furthermore, the back-end must never assume a request is safe simply because it reached the server. Strict Role-Based Access Control (RBAC) must be applied programmatically on every sensitive back-end endpoint to verify the user's actual session privileges before executing an action.


## Lab#6: User ID controlled by request parameter (Level: APPRENTICE)


### Description of Lab:

This lab has a horizontal privilege escalation vulnerability on the user account page.

To solve the lab, obtain the API key for the user `carlos` and submit it as the solution.
You can log in to your own account using the following credentials: `wiener:peter`

### What I did Payload/technique:

This was a simple Insecure Direct Object Reference (IDOR) lab resulting in horizontal privilege escalation. I first logged into my own account using the provided credentials (`wiener:peter`). Once logged in, I navigated to my account page and noticed that the URL used a predictable parameter to fetch my profile: `/my-account?id=wiener`.

To escalate my privileges and view another user's data, I simply modified the URL parameter in the browser, changing `id=wiener` to `id=carlos`. The server failed to verify if the currently authenticated session was authorized to view Carlos's profile. As a result, the application rendered Carlos's account page, allowing me to retrieve his API key and solve the lab.

### What I learned:

Horizontal privilege escalation occurs when an application relies entirely on user-supplied input (like a URL parameter or form field) to fetch database records, without checking if the active session actually belongs to that user.

Just because a user is authenticated does not mean they should have blanket access to every object in the database. Every time an object is requested directly by an identifier (IDOR), the server must validate authorization.

### Secure fix:

**Vulnerable Code:**

```javascript
app.get('/my-account', async (req, res) => {
    // VULNERABILITY: Fetching the user profile based purely on the URL query parameter
    const requestedUserId = req.query.id; 
    
    // Missing check to see if req.session.userId === requestedUserId
    const userProfile = await db.users.find({ username: requestedUserId });
    
    res.render('account', { profile: userProfile });
});

```

**Secure Code:**

```javascript
app.get('/my-account', async (req, res) => {
    // SECURE: Fetch the user profile using the authenticated session ID, ignoring URL parameters entirely
    const authenticatedUserId = req.session.username;
    
    if (!authenticatedUserId) {
        return res.status(401).send("Please log in");
    }

    const userProfile = await db.users.find({ username: authenticatedUserId });
    
    res.render('account', { profile: userProfile });
});

```

**Explanation:**
To prevent Insecure Direct Object Reference (IDOR) on profile pages, the application should not rely on client-controllable parameters (like `?id=`) to identify who is making the request. Instead, the backend should extract the user's identity securely from the server-side session object (`req.session.username`). If passing an ID is absolutely necessary (e.g., viewing public profiles), the server must implement an explicit access control check to ensure the logged-in user has the rights to view the requested data (e.g., hiding the API key if `req.session.username !== req.query.id`).
