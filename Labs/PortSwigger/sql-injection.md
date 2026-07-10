## Lab#1: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data (Level: APPRENTICE)

### Description of Lab:

This lab contains a SQL injection vulnerability in the product category filter. When the user selects a category, the application carries out a SQL query like the following:

`SELECT * FROM products WHERE category = 'Gifts' AND released = 1`

To solve the lab, perform a SQL injection attack that causes the application to display one or more unreleased products.

### What I did Payload/technique:

As the Lab says the vulnerabilty is within the Category filter  [web-security-academy.net/filter?category=Gifts](http://web-security-academy.net/filter?category=Clothing%2c+shoes+and+accessories)

I use ' OR 1=1-- with the Category and it perform a query like `Select * From products WHERE category = 'Gifts' OR 1=1--' AND released = 1 `which comment out the remaining SQL command after 1=1.

[web-security-academy.net/filter?category=Gifts'+OR+1=1--](http://web-security-academy.net/filter?category=Gifts%27+OR+1=1--)

### What I learned:

I learned about how taking input directly from user within sql query will lead to sql injection vulnerability.

Manipulating Logic of SQL Query (Boolean LogiC)

Commenting SQL Queries

**Main Lesson is **Never Trust user input when the user input is treated as executable code rather then plain text data.

### Secure fix:

Do not use user input directly in SQL Queries. Sanitize it first and then send them to Database to execute query.

These are known as **Parameterized Queries** (also known as Prepared Statements).

By implementing this method the Database first compile the SQL Code first and then insert the user input into the placeholder strictly as a data value not  an executable code.

**Secure Python Fix:**

Vulnerable Code (String Formatting):

```python
query = f"SELECT * FROM products WHERE category = '{category}' AND released = 1"
cursor.execute(query)
```

Secure Fix (Parameterized Query):

```python
query = "SELECT * FROM products WHERE category = ? AND released = 1"
cursor.execute(query, (category,))
```

## Lab#2: SQL injection vulnerability allowing login bypass (Level: APPRENTICE)

### Description of Lab:

This lab contains a SQL injection vulnerability in the login function.

To solve the lab, perform a SQL injection attack that logs in to the application as the `administrator` user.

### What I did Payload/technique:

it was a challenge for logging in with administrator user.  
i use simple commenting technique which comment out the password and lead to login of the account without any password.

for example the SQL Query was `SELECT * FROM users WHERE username = 'username' AND password = 'password'`  by using `administrator'-- `in the username field and entering random abcdef in password field i login to the application. the query was executed like `SELECT * FROM users WHERE username = 'administrator'--' AND password = 'abcdef'`  which comment out the password condition check and lead to login as admin

### What I learned:

same as lab1

### Secure fix:

same as lab1

## Lab#3: SQL injection UNION attack, determining the number of columns returned by the query (Level: PRACTITIONER)

### Description of Lab:

This lab contains a SQL injection vulnerability in the product category filter. The results from the query are returned in the application's response, so you can use a UNION attack to retrieve data from other tables. The first step of such an attack is to determine the number of columns that are being returned by the query. You will then use this technique in subsequent labs to construct the full attack.

To solve the lab, determine the number of columns returned by the query by performing a SQL injection UNION attack that returns an additional row containing null values.

### What I did Payload/technique:

`/filter?category=Gifts' UNION SELECT NULL,NULL,NULL--`

### What I learned:

For a `UNION` query to work, two key requirements must be met:

- The individual queries must return the same number of columns.
- The data types in each column must be compatible between the individual queries.

### Secure fix:

same fix  as the above

## Lab#: (Level:)

### Description of Lab:

### What I did Payload/technique:

### What I learned:

### Secure fix:

## Lab#: (Level:)

### Description of Lab:

### What I did Payload/technique:

### What I learned:

### Secure fix:

## Lab#: (Level:)

### Description of Lab:

### What I did Payload/technique:

### What I learned:

### Secure fix:
