# File Upload Labs

## Lab#1: Remote code execution via web shell upload (Level: APPRENTICE)

### Description of Lab:
This lab contains an unrestricted image upload function that stores user files on the server's filesystem without proper validation.
Solve the lab by uploading a PHP web shell to read `/home/carlos/secret` and submit the secret key.
Credentials: `wiener:peter`.

### What I did Payload/technique:
1. Logged in using `wiener:peter` and inspected the avatar upload functionality.
2. Verified that uploaded images are served directly from `/files/avatars/`.
3. Created a local PHP file `exploit.php` containing:
   `<?php echo file_get_contents('/home/carlos/secret'); ?>`
4. Uploaded `exploit.php` via the avatar upload form. The server accepted the file without extension or MIME validation.
5. Sent a GET request to `GET /files/avatars/exploit.php HTTP/1.1` via Burp Repeater.
6. The web server executed the PHP code and returned Carlos's secret string in the HTTP response body.

### What I learned:
Unrestricted file upload vulnerabilities occur when applications allow users to upload executable file extensions (like `.php`) to web-accessible directories. If the web server is configured to execute scripts in that directory, attackers can achieve full Remote Code Execution (RCE).

### Secure fix:

**Vulnerable Code:**
```javascript
// Saving user-supplied files directly into a web-accessible directory using original extension
const storage = multer.diskStorage({
    destination: './public/uploads/avatars/',
    filename: (req, file, cb) => {
        cb(null, file.originalname); // Accepts exploit.php directly
    }
});
```

**Secure Code:**
```javascript
const path = require('path');
const crypto = require('crypto');

// Strict server-side extension and storage configuration
const storage = multer.diskStorage({
    destination: '/var/non_web_root_uploads/', // Outside public web root
    filename: (req, file, cb) => {
        const allowedExtensions = ['.png', '.jpg', '.jpeg'];
        const ext = path.extname(file.originalname).toLowerCase();

        if (!allowedExtensions.includes(ext)) {
            return cb(new Error('Invalid file type'));
        }

        // Randomize file name to prevent direct execution/overwriting
        const randomName = crypto.randomUUID() + ext;
        cb(null, randomName);
    }
});
```

**Explanation:**
Validate uploaded files against a strict allowlist of extensions and MIME types. Store uploaded files in directories located outside the web root (or configure the web server to disable execution permissions in upload directories) and rename files randomly upon upload.

