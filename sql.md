# SQL — Complete Practical & Interview Revision Notes

> A practical reference for learning SQL, working with relational databases, building backend applications, and preparing for software engineering interviews.

---

## 1. What is SQL?

**SQL (Structured Query Language)** is a language used to communicate with relational databases.

It is used to:
- Create databases and tables.
- Insert, retrieve, update, and delete data.
- Filter, sort, and aggregate records.
- Join multiple tables.
- Define relationships and constraints.
- Manage transactions.
- Control access to data.

SQL is declarative: you specify **what data you want**, and the database engine determines how to retrieve it.

### SQL vs Database vs DBMS

| Term | Meaning |
|---|---|
| SQL | Language used to query and manipulate relational data |
| Database | Organized collection of data |
| DBMS | Software that manages databases |
| RDBMS | DBMS based on relational tables and relationships |

Examples of relational databases:

- PostgreSQL
- MySQL
- SQLite
- Microsoft SQL Server
- Oracle Database

---

## 2. How a relational database stores data

Data is organized into tables consisting of rows and columns.

Example: `Users`

| id | name | email | age |
|---|---|---|---|
| 1 | Kajal | kajal@example.com | 22 |
| 2 | Aman | aman@example.com | 23 |
| 3 | Riya | riya@example.com | 21 |

- **Table:** collection of related records.
- **Row / Record:** one entry.
- **Column / Attribute:** one property of an entry.
- **Schema:** structure and definition of the database.

A relational database connects different tables using keys.

Example:

`Users → Orders → Products`

Instead of storing a user's information repeatedly in every order, we store the user's ID as a reference.

---

## 3. SQL command categories

### DDL — Data Definition Language

Defines or modifies database structures.

```sql
CREATE
ALTER
DROP
TRUNCATE
```

### DML — Data Manipulation Language

Modifies the data inside tables.

```sql
INSERT
UPDATE
DELETE
```

### DQL — Data Query Language

Retrieves data.

```sql
SELECT
```

### DCL — Data Control Language

Controls permissions.

```sql
GRANT
REVOKE
```

### TCL — Transaction Control Language

Controls transactions.

```sql
BEGIN
COMMIT
ROLLBACK
SAVEPOINT
```

---

## 4. Creating a database and table

```sql
CREATE DATABASE college;
```

Connect to the database using your database client.

Create a table:

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    age INT CHECK (age >= 16),
    department VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Understanding column definitions

| Definition | Meaning |
|---|---|
| `INT` | Integer |
| `VARCHAR(n)` | Variable-length string with maximum length |
| `TEXT` | Text data |
| `BOOLEAN` | True/false |
| `DATE` | Date |
| `TIMESTAMP` | Date and time |
| `DECIMAL(p,s)` | Exact decimal number |
| `FLOAT` | Approximate floating-point number |

For money, prefer `DECIMAL`/`NUMERIC` over floating-point types.

Example:

```sql
price DECIMAL(10,2)
```

This allows up to 10 digits, including 2 decimal places.

---

## 5. Keys and constraints

Constraints enforce rules on the data.

### Primary Key

Uniquely identifies every row.

```sql
id INT PRIMARY KEY
```

A primary key must be unique and cannot be NULL.

### Foreign Key

Creates a relationship between two tables.

```sql
FOREIGN KEY (department_id)
REFERENCES departments(id)
```

### UNIQUE

Prevents duplicate values.

```sql
email VARCHAR(255) UNIQUE
```

### NOT NULL

Prevents missing values.

```sql
name VARCHAR(100) NOT NULL
```

### CHECK

Enforces a condition.

```sql
salary DECIMAL(10,2) CHECK (salary >= 0)
```

### DEFAULT

Sets a value automatically when one is not supplied.

```sql
status VARCHAR(20) DEFAULT 'active'
```

### Example with constraints

```sql
CREATE TABLE departments (
    id INT PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2) CHECK (salary > 0),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(id)
);
```

---

## 6. CRUD operations

CRUD stands for Create, Read, Update, Delete.

### Create — INSERT

```sql
INSERT INTO students (id, name, email, age, department)
VALUES (1, 'Kajal', 'kajal@example.com', 22, 'Computer Science');
```

Insert multiple rows:

```sql
INSERT INTO students (id, name, age, department)
VALUES
    (2, 'Aman', 23, 'Electronics'),
    (3, 'Riya', 21, 'Computer Science'),
    (4, 'Sam', 22, 'Mathematics');
```

### Read — SELECT

```sql
SELECT * FROM students;
```

Select specific columns:

```sql
SELECT name, age
FROM students;
```

### Update — UPDATE

```sql
UPDATE students
SET age = 23
WHERE id = 1;
```

**Never forget the `WHERE` clause** unless you intentionally want to update every row.

### Delete — DELETE

```sql
DELETE FROM students
WHERE id = 3;
```

Delete every row:

```sql
DELETE FROM students;
```

The table still exists.

### Drop a table

```sql
DROP TABLE students;
```

This removes the table structure itself along with its data.

---

## 7. Filtering data — WHERE

```sql
SELECT *
FROM students
WHERE age > 21;
```

### Comparison operators

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `<>` or `!=` | Not equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |

### AND / OR / NOT

```sql
SELECT *
FROM students
WHERE age >= 21 AND department = 'Computer Science';
```

```sql
SELECT *
FROM students
WHERE department = 'Electronics'
   OR department = 'Mathematics';
```

```sql
SELECT *
FROM students
WHERE NOT department = 'Electronics';
```

Use parentheses when combining multiple logical conditions.

```sql
SELECT *
FROM students
WHERE age >= 22
AND (department = 'Computer Science' OR department = 'Mathematics');
```

### BETWEEN

Inclusive range.

```sql
SELECT *
FROM students
WHERE age BETWEEN 20 AND 23;
```

Equivalent to:

```sql
WHERE age >= 20 AND age <= 23
```

### IN

```sql
SELECT *
FROM students
WHERE department IN ('Computer Science', 'Electronics');
```

### LIKE

Pattern matching.

```sql
SELECT *
FROM students
WHERE name LIKE 'K%';
```

| Pattern | Meaning |
|---|---|
| `'K%'` | Starts with K |
| `'%a'` | Ends with a |
| `'%aj%'` | Contains aj |
| `'K_jal'` | `_` matches exactly one character |

`LIKE` is case-sensitive in some database systems. PostgreSQL provides `ILIKE` for case-insensitive matching.

```sql
SELECT *
FROM students
WHERE name ILIKE 'k%';
```

### NULL

NULL means a missing, unknown, or unavailable value.

Incorrect:

```sql
WHERE email = NULL
```

Correct:

```sql
WHERE email IS NULL;
```

Or:

```sql
WHERE email IS NOT NULL;
```

NULL is not equal to zero, an empty string, or another NULL.

---

## 8. Sorting and limiting

### ORDER BY

```sql
SELECT *
FROM students
ORDER BY age ASC;
```

Descending:

```sql
SELECT *
FROM students
ORDER BY age DESC;
```

Multiple sorting conditions:

```sql
SELECT *
FROM students
ORDER BY department ASC, age DESC;
```

First sort by department, then age within each department.

### LIMIT

```sql
SELECT *
FROM students
ORDER BY age DESC
LIMIT 5;
```

Returns the five oldest students.

### OFFSET

```sql
SELECT *
FROM students
ORDER BY id
LIMIT 10 OFFSET 20;
```

Skips 20 records and returns the next 10.

Common pagination pattern:

```sql
-- Page 1
LIMIT 10 OFFSET 0

-- Page 2
LIMIT 10 OFFSET 10

-- Page 3
LIMIT 10 OFFSET 20
```

For very large datasets, keyset pagination is usually more efficient than large offsets.

---

## 9. Aggregate functions

Aggregate functions calculate values across multiple rows.

| Function | Purpose |
|---|---|
| `COUNT()` | Count |
| `SUM()` | Sum |
| `AVG()` | Average |
| `MIN()` | Minimum |
| `MAX()` | Maximum |

Examples:

```sql
SELECT COUNT(*) FROM students;
```

```sql
SELECT AVG(age) FROM students;
```

```sql
SELECT MIN(age), MAX(age)
FROM students;
```

```sql
SELECT COUNT(email)
FROM students;
```

Important distinction:

- `COUNT(*)` counts rows.
- `COUNT(column)` counts non-NULL values in that column.
- `COUNT(DISTINCT column)` counts unique non-NULL values.

```sql
SELECT COUNT(DISTINCT department)
FROM students;
```

---

## 10. GROUP BY

Groups rows sharing the same value.

Example: count students in every department.

```sql
SELECT department, COUNT(*) AS student_count
FROM students
GROUP BY department;
```

Calculate average age per department:

```sql
SELECT department, AVG(age) AS average_age
FROM students
GROUP BY department;
```

### GROUP BY multiple columns

```sql
SELECT department, age, COUNT(*)
FROM students
GROUP BY department, age;
```

Every selected column must either:
- Be included in `GROUP BY`, or
- Be used inside an aggregate function,

subject to the database's grouping rules.

---

## 11. HAVING vs WHERE

`WHERE` filters individual rows before grouping.

`HAVING` filters groups after aggregation.

```sql
SELECT department, COUNT(*) AS total
FROM students
WHERE age >= 21
GROUP BY department
HAVING COUNT(*) > 2;
```

Execution concept:

1. Filter students with age >= 21.
2. Group them by department.
3. Count students in each group.
4. Keep only groups with more than two students.

### Comparison

| WHERE | HAVING |
|---|---|
| Filters rows | Filters groups |
| Before aggregation | After aggregation |
| Generally doesn't use aggregate conditions | Commonly uses aggregate conditions |

---

## 12. Joins

Joins combine data from multiple tables using related columns.

Consider:

### Departments

| id | department_name |
|---|---|
| 1 | CS |
| 2 | ECE |
| 3 | Mathematics |

### Employees

| id | name | department_id |
|---|---|---|
| 101 | Kajal | 1 |
| 102 | Aman | 1 |
| 103 | Riya | 2 |
| 104 | Sam | NULL |

### INNER JOIN

Returns matching records from both tables.

```sql
SELECT employees.name, departments.department_name
FROM employees
INNER JOIN departments
ON employees.department_id = departments.id;
```

Only employees with a matching department appear.

### LEFT JOIN

Returns every row from the left table and matching rows from the right.

```sql
SELECT employees.name, departments.department_name
FROM employees
LEFT JOIN departments
ON employees.department_id = departments.id;
```

Sam appears with a NULL department.

### RIGHT JOIN

Returns every row from the right table and matching rows from the left.

```sql
SELECT employees.name, departments.department_name
FROM employees
RIGHT JOIN departments
ON employees.department_id = departments.id;
```

Departments with no employees are still included.

### FULL OUTER JOIN

Returns all matched and unmatched rows from both tables.

```sql
SELECT employees.name, departments.department_name
FROM employees
FULL OUTER JOIN departments
ON employees.department_id = departments.id;
```

### CROSS JOIN

Produces every possible combination of rows.

```sql
SELECT *
FROM employees
CROSS JOIN departments;
```

If one table has 4 rows and the other has 3, the result has 12 rows.

### Self JOIN

A table joined with itself.

Useful for employee-manager relationships.

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
ON e.manager_id = m.id;
```

### Join summary

| Join | Result |
|---|---|
| INNER | Only matches |
| LEFT | All left + matches |
| RIGHT | All right + matches |
| FULL | All rows from both |
| CROSS | Every combination |
| SELF | Table joined with itself |

---

## 13. Subqueries

A query inside another query.

### Subquery with IN

```sql
SELECT name
FROM employees
WHERE department_id IN (
    SELECT id
    FROM departments
    WHERE department_name = 'CS'
);
```

### Subquery with comparison

Find employees earning more than the average salary:

```sql
SELECT name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

### EXISTS

Checks whether a subquery returns at least one row.

```sql
SELECT d.department_name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

### NOT EXISTS

Find departments without employees:

```sql
SELECT d.department_name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
);
```

`EXISTS` is especially useful for checking whether related records exist.

---

## 14. Common Table Expressions (CTEs)

A CTE creates a temporary named result for one query.

```sql
WITH high_salary AS (
    SELECT *
    FROM employees
    WHERE salary > 80000
)
SELECT name, salary
FROM high_salary;
```

Advantages:
- Improves readability.
- Breaks complex queries into logical steps.
- Can be referenced by subsequent parts of the query.
- Supports recursive queries.

### Multiple CTEs

```sql
WITH department_stats AS (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
),
high_paying_departments AS (
    SELECT department_id
    FROM department_stats
    WHERE avg_salary > 70000
)
SELECT *
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM high_paying_departments
);
```

### Recursive CTE

Useful for hierarchies, organizational charts, and tree structures.

```sql
WITH RECURSIVE hierarchy AS (
    SELECT id, name, manager_id
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id, e.name, e.manager_id
    FROM employees e
    JOIN hierarchy h
      ON e.manager_id = h.id
)
SELECT *
FROM hierarchy;
```

---

## 15. Window functions

Window functions perform calculations across related rows **without collapsing rows** like GROUP BY does.

### ROW_NUMBER

Assigns a unique sequential number.

```sql
SELECT
    name,
    department_id,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department_id
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

### RANK

Ties receive the same rank, with gaps afterward.

Example salaries: 100, 100, 90

Ranks: 1, 1, 3

```sql
RANK() OVER (ORDER BY salary DESC)
```

### DENSE_RANK

Ties receive the same rank without gaps.

Example salaries: 100, 100, 90

Ranks: 1, 1, 2

```sql
DENSE_RANK() OVER (ORDER BY salary DESC)
```

### PARTITION BY

Separates rows into groups for the window calculation.

```sql
SELECT
    name,
    department_id,
    salary,
    AVG(salary) OVER (
        PARTITION BY department_id
    ) AS department_avg
FROM employees;
```

Every employee remains in the output, but gets the average salary for their department.

### Running total

```sql
SELECT
    order_date,
    amount,
    SUM(amount) OVER (
        ORDER BY order_date
    ) AS running_total
FROM orders;
```

### Window vs GROUP BY

| GROUP BY | Window Function |
|---|---|
| Collapses rows | Preserves rows |
| One result per group | Result for every original row |
| Aggregates groups | Calculates across a window |

---

## 16. CASE expressions

Conditional logic inside SQL.

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 100000 THEN 'High'
        WHEN salary >= 50000 THEN 'Medium'
        ELSE 'Low'
    END AS salary_category
FROM employees;
```

Can be used in:
- SELECT
- ORDER BY
- Aggregations
- Some WHERE conditions

### Conditional aggregation

```sql
SELECT
    department_id,
    COUNT(*) AS total,
    SUM(CASE WHEN salary >= 80000 THEN 1 ELSE 0 END) AS high_earners
FROM employees
GROUP BY department_id;
```

---

## 17. Set operations

Combine results of multiple queries.

### UNION

Combines results and removes duplicates.

```sql
SELECT email FROM customers
UNION
SELECT email FROM employees;
```

### UNION ALL

Combines results while retaining duplicates.

```sql
SELECT email FROM customers
UNION ALL
SELECT email FROM employees;
```

### INTERSECT

Returns rows appearing in both results.

```sql
SELECT email FROM customers
INTERSECT
SELECT email FROM employees;
```

### EXCEPT

Returns rows in the first result but not the second.

```sql
SELECT email FROM customers
EXCEPT
SELECT email FROM employees;
```

Queries combined with set operations must have compatible column counts and data types.

---

## 18. Database normalization

Normalization organizes data to reduce redundancy and prevent anomalies.

### Why normalization?

Poorly designed table:

| student | department | department_head |
|---|---|---|
| Kajal | CS | Dr. A |
| Aman | CS | Dr. A |
| Riya | ECE | Dr. B |

Problems:
- Department details are repeated.
- Updating the department head requires multiple changes.
- Deleting the last student may accidentally remove department information.
- Inserting a department without students becomes difficult.

### 1NF — First Normal Form

- Each cell contains a single atomic value.
- No repeating groups or arrays of values within a column in a conventional relational design.

Bad:

| id | phone_numbers |
|---|---|
| 1 | 9999, 8888 |

Better:

| student_id | phone |
|---|---|
| 1 | 9999 |
| 1 | 8888 |

### 2NF — Second Normal Form

- Must satisfy 1NF.
- Every non-key attribute must depend on the entire candidate key, not just part of a composite key.

Primarily relevant when composite keys exist.

### 3NF — Third Normal Form

- Must satisfy 2NF.
- Non-key attributes should not depend transitively on other non-key attributes.

Example:

`student_id → department_id → department_name`

Store department information separately rather than repeating it in the student table.

### BCNF

A stronger version of 3NF.

Every determinant must be a candidate key.

### Practical goal

Normalization improves consistency and reduces duplication. Denormalization may sometimes be used intentionally for performance.

---

## 19. Indexes

An index helps the database find records faster without scanning the entire table in many cases.

```sql
CREATE INDEX idx_employees_name
ON employees(name);
```

Queries that may benefit:

```sql
SELECT *
FROM employees
WHERE name = 'Kajal';
```

### Composite index

```sql
CREATE INDEX idx_employee_dept_salary
ON employees(department_id, salary);
```

Useful for queries filtering by the leading column and potentially both columns:

```sql
SELECT *
FROM employees
WHERE department_id = 2;
```

```sql
SELECT *
FROM employees
WHERE department_id = 2
AND salary > 50000;
```

Column order matters.

### Unique index

```sql
CREATE UNIQUE INDEX idx_unique_email
ON users(email);
```

### Index trade-offs

Advantages:
- Faster searches.
- Faster joins in appropriate cases.
- Can improve sorting and filtering.
- Enforces uniqueness when using a unique index.

Disadvantages:
- Takes additional storage.
- Slows INSERT, UPDATE, and DELETE because indexes must be maintained.
- Too many indexes increase maintenance overhead.

Indexes are not automatically beneficial for every column.

---

## 20. Query execution order

SQL is written in one order but logically processed in another.

Typical logical order:

```text
FROM
JOIN
ON
WHERE
GROUP BY
HAVING
SELECT
DISTINCT
ORDER BY
LIMIT / OFFSET
```

Example:

```sql
SELECT department_id, COUNT(*) AS total
FROM employees
WHERE salary > 50000
GROUP BY department_id
HAVING COUNT(*) > 2
ORDER BY total DESC
LIMIT 5;
```

Conceptually:

1. Retrieve tables.
2. Perform joins.
3. Filter individual rows.
4. Group rows.
5. Filter groups.
6. Select output columns.
7. Remove duplicates if required.
8. Sort.
9. Limit results.

This helps explain why a SELECT alias generally cannot be used in WHERE: WHERE is evaluated logically before SELECT.

---

## 21. Transactions and ACID

A transaction is a group of operations treated as a single logical unit.

Example: transferring money between accounts.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

If something fails:

```sql
ROLLBACK;
```

### ACID properties

**Atomicity** — All operations succeed or none do.

**Consistency** — A transaction preserves database rules and integrity.

**Isolation** — Concurrent transactions should not interfere in ways that violate the selected isolation guarantees.

**Durability** — Committed data survives failures according to the database's durability guarantees.

### COMMIT

Permanently commits transaction changes.

### ROLLBACK

Undoes uncommitted transaction changes.

### SAVEPOINT

Creates a point within a transaction to which you can partially roll back.

```sql
BEGIN;

INSERT INTO students VALUES (...);

SAVEPOINT checkpoint1;

UPDATE students
SET age = 25
WHERE id = 1;

ROLLBACK TO checkpoint1;

COMMIT;
```

---

## 22. Isolation levels and concurrency

When multiple transactions run simultaneously, concurrency issues can occur.

### Dirty Read

A transaction reads data written by another transaction that hasn't committed.

### Non-repeatable Read

A transaction reads the same row twice and gets different values because another transaction modified it.

### Phantom Read

A repeated query returns a different set of rows because another transaction inserted or deleted matching records.

### Isolation levels

| Isolation level | General guarantee |
|---|---|
| Read Uncommitted | Lowest isolation; dirty reads may be possible |
| Read Committed | Reads only committed data |
| Repeatable Read | Repeated reads have stronger consistency guarantees |
| Serializable | Strongest standard isolation; transactions behave as if serialized |

Exact behavior differs by database engine.

PostgreSQL:

```sql
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

---

## 23. SQL injection

SQL injection occurs when untrusted input is incorporated into SQL statements in an unsafe manner.

Unsafe example:

```javascript
const query = `SELECT * FROM users WHERE email = '${email}'`;
```

An attacker could manipulate the query by providing malicious input.

### Use parameterized queries

```javascript
const result = await db.query(
  "SELECT * FROM users WHERE email = $1",
  [email]
);
```

For PostgreSQL, `$1`, `$2`, etc. are parameter placeholders.

For MySQL, placeholders commonly use `?`.

For Prisma:

```javascript
const user = await prisma.user.findUnique({
  where: {
    email: email
  }
});
```

Or parameterized raw queries:

```javascript
const users = await prisma.$queryRaw`
  SELECT * FROM users
  WHERE email = ${email}
`;
```

**Never concatenate untrusted input directly into SQL queries.**

---

## 24. Database relationships

### One-to-One

One user has one profile.

```text
User (1) ───── (1) Profile
```

### One-to-Many

One department has many employees.

```text
Department (1) ───── (N) Employees
```

Foreign key goes on the many side.

### Many-to-Many

Many students enroll in many courses.

```text
Students ─── StudentCourses ─── Courses
```

Junction table:

```sql
CREATE TABLE student_courses (
    student_id INT REFERENCES students(id),
    course_id INT REFERENCES courses(id),
    enrolled_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (student_id, course_id)
);
```

---

## 25. Referential integrity and cascading

Foreign keys protect relationships.

```sql
FOREIGN KEY (department_id)
REFERENCES departments(id)
```

### ON DELETE CASCADE

Deleting a parent also deletes dependent records.

```sql
FOREIGN KEY (user_id)
REFERENCES users(id)
ON DELETE CASCADE
```

### ON DELETE SET NULL

Sets the child reference to NULL when the parent is deleted.

```sql
FOREIGN KEY (department_id)
REFERENCES departments(id)
ON DELETE SET NULL
```

### ON DELETE RESTRICT

Prevents deleting a parent if dependent rows exist.

Choose cascading behavior carefully. Accidental cascades can destroy large amounts of data.

---

## 26. Views

A view is a saved query that behaves like a virtual table.

```sql
CREATE VIEW active_employees AS
SELECT id, name, department_id
FROM employees
WHERE status = 'active';
```

Query it:

```sql
SELECT *
FROM active_employees;
```

Advantages:
- Simplifies complex queries.
- Can restrict which columns users see.
- Helps maintain a reusable query abstraction.

A regular view generally stores the query definition, not the query's resulting data.

### Materialized View

Stores the query result physically.

Useful for expensive analytical queries.

In PostgreSQL:

```sql
CREATE MATERIALIZED VIEW department_summary AS
SELECT department_id, AVG(salary) AS avg_salary
FROM employees
GROUP BY department_id;
```

Refresh:

```sql
REFRESH MATERIALIZED VIEW department_summary;
```

---

## 27. Stored procedures, functions, and triggers

### Stored Procedure

A database-side routine that executes operations.

Availability and syntax differ across database systems.

### Function

A routine that returns a value or result.

### Trigger

Automatically executes in response to a database event.

Example events:
- INSERT
- UPDATE
- DELETE

Triggers are useful for auditing or enforcing certain database-side behaviors, but can make application logic harder to follow if overused.

---

## 28. SQL performance optimization

### 1. Avoid SELECT *

Instead:

```sql
SELECT id, name, email
FROM users;
```

Only retrieve what is needed.

### 2. Index frequently queried columns

Especially columns frequently used in:
- WHERE
- JOIN
- ORDER BY

Evaluate actual query patterns before creating indexes.

### 3. Avoid unnecessary functions on indexed columns

Potentially less index-friendly:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'kajal@example.com';
```

Consider an expression index in PostgreSQL:

```sql
CREATE INDEX idx_users_lower_email
ON users(LOWER(email));
```

### 4. Use EXPLAIN

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department_id = 3;
```

PostgreSQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department_id = 3;
```

`EXPLAIN` shows the query plan. `EXPLAIN ANALYZE` executes the query and reports actual runtime information.

### 5. Avoid N+1 queries

Bad application pattern:

1. Fetch 100 users.
2. Run a separate query for each user's orders.

That's potentially 101 database queries.

Better: fetch related data using joins, batching, or ORM eager-loading strategies.

### 6. Use pagination

Avoid fetching thousands or millions of rows at once.

### 7. Choose appropriate data types

Avoid storing numeric values as strings.

### 8. Use transactions for related operations

Maintain consistency when multiple updates must succeed together.

---

## 29. PostgreSQL vs MySQL vs SQLite

| Feature | PostgreSQL | MySQL | SQLite |
|---|---|---|---|
| Type | Server-based RDBMS | Server-based RDBMS | Embedded database |
| Complex queries | Excellent | Strong | Strong for its use cases |
| JSON | Powerful JSONB | JSON support | JSON functions |
| Concurrency | MVCC | MVCC with InnoDB | More limited write concurrency |
| Setup | Server | Server | Often a single file |
| Typical use | APIs, production apps, analytics | Web applications | Mobile, local apps, prototypes |

PostgreSQL is an excellent choice for learning advanced SQL and building modern backend applications.

---

## 30. SQL in a backend application

Typical architecture:

```text
Frontend
   |
   v
Backend API
   |
   v
Database driver / ORM
   |
   v
SQL query
   |
   v
Database
   |
   v
Query result
   |
   v
Backend response
```

Example using Node.js and PostgreSQL:

```javascript
import pg from "pg";

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL
});

const result = await pool.query(
  "SELECT id, name FROM users WHERE id = $1",
  [userId]
);

console.log(result.rows);
```

### Connection pooling

Instead of opening a new database connection for every request, the application reuses connections from a pool.

Benefits:
- Reduces connection overhead.
- Controls concurrent connections.
- Improves scalability.

---

## 31. SQL interview questions

### Beginner

1. What is SQL?
2. What is the difference between SQL and a DBMS?
3. What is a primary key?
4. What is a foreign key?
5. What is the difference between DELETE, TRUNCATE, and DROP?
6. What is NULL?
7. What is the difference between WHERE and HAVING?
8. What does GROUP BY do?
9. What is the difference between UNION and UNION ALL?
10. What are constraints?

### Intermediate

11. Explain INNER JOIN vs LEFT JOIN.
12. What is normalization?
13. Explain 1NF, 2NF, and 3NF.
14. What is an index?
15. What are the disadvantages of indexes?
16. What is a composite index?
17. What is a subquery?
18. What is a CTE?
19. What is a window function?
20. What is the difference between ROW_NUMBER, R