# SQL Injection Labs

## Lab#1: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data (Level: APPRENTICE)

### Description of Lab:
This lab contains a SQL injection vulnerability in the product category filter.
Query structure: `SELECT * FROM products WHERE category = 'Gifts' AND released = 1`
Solve the lab by performing a SQL injection attack that causes the application to display unreleased products.

### What I did Payload/technique:
I submitted `' OR 1=1--` into the category parameter, resulting in the endpoint request `web-security-academy.net/filter?category=Gifts'+OR+1=1--`. This altered the query logic to `SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1`. The `OR 1=1` condition evaluated to true for every database record, while `--` commented out the remaining restriction (`AND released = 1`), returning all items including unreleased products.

### What I learned:
Concatenating untrusted user input directly into database query strings allows attackers to inject SQL syntax, rewrite query logic, and bypass conditional filters.

### Secure fix:

**Vulnerable Code:**
```python
# Unsafe string formatting allows SQL injection
query = f"SELECT * FROM products WHERE category = '{category}' AND released = 1"
cursor.execute(query)
```

**Secure Code:**
```python
# Safe parameterized query (Prepared Statement)
query = "SELECT * FROM products WHERE category = ? AND released = 1"
cursor.execute(query, (category,))
```

**Explanation:**
Parameterized queries (prepared statements) ensure the database engine compiles the SQL query structure separately from the data inputs, treating user parameters strictly as literal values rather than executable syntax.

## Lab#2: SQL injection vulnerability allowing login bypass (Level: APPRENTICE)

### Description of Lab:
This lab contains a SQL injection vulnerability in the login function.

Solve the lab by performing a SQL injection attack that logs in as the `administrator` user.

### What I did Payload/technique:
The underlying database logic was `SELECT * FROM users WHERE username = 'username' AND password = 'password'`. I entered `administrator'--` into the username field and a dummy value into the password field. The query executed as `SELECT * FROM users WHERE username = 'administrator'--' AND password = 'abcdef'`. The comment delimiter (`--`) truncated the password validation clause, logging me in as `administrator`.

### What I learned:
Authentication queries relying on concatenated strings can be truncated using SQL comment indicators (`--`, `#`, or `/* */`), bypassing password checks entirely.

### Secure fix:

**Vulnerable Code:**
```python
# String concatenation vulnerable to SQL injection
query = f"SELECT * FROM users WHERE username = '{username}' AND password = '{password}'"
cursor.execute(query)
```

**Secure Code:**
```python
# Parameterized query securing authentication logic
query = "SELECT * FROM users WHERE username = ? AND password = ?"
cursor.execute(query, (username, password))
```

**Explanation:**
Prepared statements bind user parameters securely, ensuring character sequences such as `'--` are treated as literal strings rather than SQL control operators.

## Lab#3: SQL injection UNION attack, determining the number of columns returned by the query (Level: PRACTITIONER)

### Description of Lab:
This lab contains a SQL injection vulnerability in the product category filter.

Solve the lab by determining the number of columns returned by the query using a `UNION` attack with `NULL` values.

### What I did Payload/technique:
I submitted payloads with increasing numbers of `NULL` columns until the application accepted the request without throwing a database error:

`/filter?category=Gifts' UNION SELECT NULL,NULL,NULL--`.

The successful execution confirmed that the original database query returns three columns.

### What I learned:
For a `UNION` injection attack to succeed, the injected query must return the exact same number of columns as the original query and have compatible data types across corresponding columns. Testing with `NULL` values allows determining column counts because `NULL` converts to any data type.

### Secure fix:

**Vulnerable Code:**
```python
query = f"SELECT id, name, description FROM products WHERE category = '{category}'"
cursor.execute(query)
```

**Secure Code:**
```python
query = "SELECT id, name, description FROM products WHERE category = ?"
cursor.execute(query, (category,))
```

**Explanation:**
Using parameterized queries prevents attackers from altering the query structure or appending supplementary queries via `UNION` operators.

## Lab#4: SQL injection attack, querying the database type and version on MySQL and Microsoft (Level: PRACTITIONER)

### Description of Lab:
This lab contains a SQL injection vulnerability in the product category filter.

Solve the lab by retrieving and displaying the database version string on MySQL/Microsoft SQL Server.

### What I did Payload/technique:
First, I verified that the query returned two text-compatible columns using `'+UNION+SELECT+'abc','def'#`.

Next, I injected the system variable `@@version` using the payload `'+UNION+SELECT+@@version,+NULL#`. The `#` symbol commented out the remainder of the query (MySQL syntax), causing the database engine to output the database version string in the HTTP response.

### What I learned:
Database engines contain built-in functions and global variables (e.g., `@@version` in MySQL/MSSQL) that can be queried using `UNION` attacks to fingerprint the database version and system details.

### Secure fix:

**Vulnerable Code:**
```python
query = f"SELECT name, description FROM products WHERE category = '{category}'"
cursor.execute(query)
```

**Secure Code:**
```python
query = "SELECT name, description FROM products WHERE category = ?"
cursor.execute(query, (category,))
```

**Explanation:**
Enforce parameterized queries across all database access interfaces to block execution of arbitrary system commands or database metadata queries.

## Lab#5: SQL injection attack, listing the database contents on non-Oracle databases (Level: PRACTITIONER)

### Description of Lab:
This lab contains a SQL injection vulnerability in the product category filter.

Solve the lab by listing the schema, identifying the user credentials table and columns, exfiltrating the admin credentials, and logging in.

### What I did Payload/technique:
1. Confirmed two text-compatible columns using `'+UNION+SELECT+'abc','def'--`.
2. Enumerated database tables via `information_schema.tables`:

   `'+UNION+SELECT+table_name,+NULL+FROM+information_schema.tables--`

3. Identified credentials table `users_abcdef` and enumerated its columns using `information_schema.columns`:

   `'+UNION+SELECT+column_name,+NULL+FROM+information_schema.columns+WHERE+table_name='users_abcdef'--`

4. Extracted administrative credentials from columns `username_abcdef` and `password_abcdef`:

   `'+UNION+SELECT+username_abcdef,+password_abcdef+FROM+users_abcdef--`

5. Logged into the administrator account using the exfiltrated password.

### What I learned:
In relational databases (non-Oracle), the `information_schema` system tables store structural metadata. An unquoted SQL injection vulnerability allows complete schema enumeration and arbitrary exfiltration of sensitive table contents.

### Secure fix:

**Vulnerable Code:**
```python
query = f"SELECT name, description FROM products WHERE category = '{category}'"
cursor.execute(query)
```

**Secure Code:**
```python
query = "SELECT name, description FROM products WHERE category = ?"
cursor.execute(query, (category,))
```

**Explanation:**
Use parameterized queries to prevent SQL syntax injection. Additionally, apply the principle of least privilege to database service accounts so web applications cannot read sensitive system tables or unauthorized database schemas.

