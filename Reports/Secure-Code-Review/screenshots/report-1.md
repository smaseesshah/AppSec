# Secure Code Review Finding

## SQL Injection Risk Fixed in `patient_slip.php`

### Project

Jasmine Nursery Unit

### File Reviewed

`patient_slip.php`

### Severity

High

### Status

Fixed

---

## Summary

While reviewing my own PHP/MySQL project, I noticed that the patient slip query was using the `$pid` variable directly inside the SQL statement.

The risky part was:

```php
WHERE p.id = {$pid}


```

This is not a safe pattern because if `$pid` ever comes from user input, such as a URL parameter, unexpected input could affect the SQL query. Since this page is used to display patient slip details, I decided to fix it properly using validation and a prepared statement.

---

## Vulnerable Code

```php
$sql = "
  SELECT
    p.id,
    p.parent_name,
    p.contact_number,
    p.dob,
    p.admit_date AS admit_raw,
    DATE_FORMAT(p.admit_date, '%d/%m/%Y') AS admit_date,
    IFNULL(DATE_FORMAT(p.discharge_date, '%d/%m/%Y'), '') AS discharge_date,
    p.sex,
    p.weight_kg,
    p.dr_name,
    p.ward_no,
    ei.code AS incubator_code,
    ec.code AS card_code,
    ew.code AS warmer_code,
    p.additional_info
  FROM patients p
  LEFT JOIN equipment ei ON p.incubator_id = ei.eq_id
  LEFT JOIN equipment ec ON p.card_id      = ec.eq_id
  LEFT JOIN equipment ew ON p.warmer_id    = ew.eq_id
  WHERE p.id = {$pid}
  LIMIT 1
";


```

---

## Why This Was a Problem

The query expected `$pid` to be a normal patient ID, but the value was directly added to the SQL string.

If the value was not properly checked, someone could try input like:

```text
5 OR 1=1


```

This could change the query logic and may expose a patient record that should not be returned.

Because the page contains patient-related details, even a small SQL injection risk should be fixed carefully.

---

## Fix Applied

I fixed the issue by:

- checking that the ID exists
- making sure the ID is numeric
- converting it to an integer
- using a prepared statement instead of direct SQL interpolation

---

## Fixed Code

```php
if (!isset($_GET['id']) || !ctype_digit($_GET['id'])) {
    die("Invalid patient ID.");
}

$pid = (int) $_GET['id'];

$stmt = $conn->prepare("
  SELECT
    p.id,
    p.parent_name,
    p.contact_number,
    p.dob,
    p.admit_date AS admit_raw,
    DATE_FORMAT(p.admit_date, '%d/%m/%Y') AS admit_date,
    IFNULL(DATE_FORMAT(p.discharge_date, '%d/%m/%Y'), '') AS discharge_date,
    p.sex,
    p.weight_kg,
    p.dr_name,
    p.ward_no,
    ei.code AS incubator_code,
    ec.code AS card_code,
    ew.code AS warmer_code,
    p.additional_info
  FROM patients p
  LEFT JOIN equipment ei ON p.incubator_id = ei.eq_id
  LEFT JOIN equipment ec ON p.card_id      = ec.eq_id
  LEFT JOIN equipment ew ON p.warmer_id    = ew.eq_id
  WHERE p.id = ?
  LIMIT 1
");

$stmt->bind_param("i", $pid);
$stmt->execute();

$result = $stmt->get_result();


```

---

## Why the Fix Is Better

The fixed query uses:

```php
WHERE p.id = ?


```

and then binds the value separately:

```php
$stmt->bind_param("i", $pid);


```

This means the database treats the patient ID as a value, not as part of the SQL command. This is much safer than placing the variable directly inside the query.

---

## Retesting

I tested the page again with:

```text
patient_slip.php?id=5
patient_slip.php?id=5 OR 1=1
patient_slip.php?id='
patient_slip.php?id=abc


```

Result:

- valid numeric IDs worked normally
- invalid input was rejected
- SQL-like input did not change the query behavior
- no database error was shown

---

## What I Learned

This was a small but useful secure code review finding. The feature was working, but the query style was not safe enough.

I learned that even when a value is expected to be numeric, it is better to validate it and use a prepared statement. This is the kind of issue I want to keep finding and fixing as I improve my Application Security skills.
