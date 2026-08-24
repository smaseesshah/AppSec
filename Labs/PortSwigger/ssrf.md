
# Server-Side Request Forgery (SSRF) Labs

## Lab#1: Basic SSRF against the local server (Level: APPRENTICE)

### Description of Lab:
This lab has a stock check feature which fetches data from an internal system.

To solve the lab, change the stock check URL to access the admin interface at `http://localhost/admin` and delete the user `carlos`.

### What I did Payload/technique:
I navigated to a product page and clicked the "Check stock" button while intercepting the traffic in Burp Suite. I noticed the POST request contained a parameter called `stockApi`, which passed a full URL to the back-end server (e.g., `stockApi=http://stock.weliketoshop.net:8080/product/stock/check?productId=1`).

Since the application takes this URL and fetches it on the server-side, I modified the `stockApi` parameter to target the server's own loopback interface: `stockApi=http://localhost/admin/delete?username=carlos`. The back-end server executed the HTTP request locally, bypassing front-end access controls and successfully deleting the user.

### What I learned:
I learned that Server-Side Request Forgery (SSRF) occurs when a web application makes HTTP requests to arbitrary domains supplied by the user. Because the request originates from the server itself, attackers can use it to bypass firewalls and interact with internal interfaces (like `localhost` or internal subnets) that are normally hidden from the public internet.

### Secure fix:

**Vulnerable Code:**
```javascript
// VULNERABILITY: Fetching a user-supplied URL directly without validation
app.post('/stock-check', async (req, res) => {
    const userSuppliedUrl = req.body.stockApi; 
    
    // The server blindly requests whatever URL the user provided
    const response = await fetch(userSuppliedUrl); 
    const data = await response.text();
    res.send(data);
});

```

**Secure Code:**

```javascript
// SECURE: Using an indirect reference (ID mapping) instead of raw URLs
const internalApis = {
    "1": "[http://stock.internal-network.local:8080/product/1](http://stock.internal-network.local:8080/product/1)",
    "2": "[http://stock.internal-network.local:8080/product/2](http://stock.internal-network.local:8080/product/2)"
};

app.post('/stock-check', async (req, res) => {
    const productId = req.body.productId;
    
    // Look up the hardcoded internal URL based on a safe integer ID
    const targetUrl = internalApis[productId];
    
    if (!targetUrl) {
        return res.status(400).send("Invalid product ID");
    }

    const response = await fetch(targetUrl);
    const data = await response.text();
    res.send(data);
});

```

**Explanation:**
The most effective way to prevent SSRF is to stop passing full URLs from the client to the server. Instead, use an indirect reference map. The client should only send a safe identifier (like a `productId`), and the backend should map that ID to a hardcoded, trusted internal endpoint. If passing URLs is absolutely necessary, the server must validate the parsed URL against a strict allowlist of permitted hostnames and protocols.
