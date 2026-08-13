# Cross-Site Scripting (XSS) Labs

## Lab#1: Reflected XSS into HTML context with nothing encoded (Level: APPRENTICE)

### Description of Lab:
This lab contains a reflected cross-site scripting vulnerability in its search functionality. The search input is reflected directly into the HTML response without output encoding.
Solve the lab by performing a reflected cross-site scripting attack that calls `alert(0)`.

### What I did Payload/technique:
I submitted `<script>alert(0)</script>` into the application search query field. The server reflected the payload directly into the response HTML without sanitization, causing the browser to parse the payload as an executable script tag and execute `alert(0)`.

### What I learned:
Reflected XSS occurs when an application receives user data in an HTTP request and includes that data within the immediate response without encoding or escaping. This allows attackers to execute arbitrary JavaScript within the victim's session context.

### Secure fix:

**Vulnerable Code:**
```javascript
// Unsafe DOM manipulation rendering user input as HTML markup
const searchInput = new URLSearchParams(window.location.search).get('search');
document.getElementById('searchResults').innerHTML = searchInput;
```

**Secure Code:**
```javascript
// Safe DOM manipulation treating input strictly as text
const searchInput = new URLSearchParams(window.location.search).get('search');
document.getElementById('searchResults').textContent = searchInput;
```

**Explanation:**
Using `innerHTML` interprets input strings as HTML tags, allowing injected `<script>` tags to execute. Assigning input to `textContent` forces the browser to treat data as plain text, rendering control characters safely as text nodes without executing scripts.

## Lab#2: Stored XSS into HTML context with nothing encoded (Level: APPRENTICE)

### Description of Lab:
This lab contains a stored cross-site scripting vulnerability in the blog comment submission feature. Solve the lab by submitting a blog comment that executes `alert(0)` when viewed.

### What I did Payload/technique:
I submitted `<script>alert(0)</script>` into the comment field of a blog post. The application stored the comment string in its backend database without encoding. When any user loaded the blog post page, the server rendered the stored script tag into the response, executing `alert(0)` in the user's browser.

### What I learned:
Stored XSS is a persistent vulnerability where malicious input is stored on the target server (for example, in a database) and served to subsequent users. Every visitor accessing the infected resource executes the script within their browser session.

### Secure fix:

**Vulnerable Code:**
```javascript
// Unsafe rendering of stored database strings into the DOM
comments.forEach(comment => {
    const commentElement = document.createElement('div');
    commentElement.innerHTML = comment.text; // Interprets HTML/scripts
    commentContainer.appendChild(commentElement);
});
```

**Secure Code:**
```javascript
// Safe text rendering preventing script execution
comments.forEach(comment => {
    const commentElement = document.createElement('div');
    commentElement.textContent = comment.text; // Renders strictly as plain text
    commentContainer.appendChild(commentElement);
});
```

**Explanation:**
Stored user content rendered in HTML contexts must be contextual-encoded or rendered strictly using safe APIs like `textContent` to prevent execution of injected scripts.

