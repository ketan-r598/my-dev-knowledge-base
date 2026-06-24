# Java Database Connectivity (JDBC) – Java Learning Material

---

## 1. Overview

### What JDBC is and why it exists in Java

JDBC (Java Database Connectivity) is a standard Java API that provides a uniform interface for connecting Java applications to relational databases (MySQL, PostgreSQL, Oracle, SQL Server, etc.). It is part of the `java.sql` package and ships with the Java Standard Edition.

Before JDBC, Java had no standardised way to talk to a database. Each database vendor required proprietary code. JDBC solved this by defining a common set of interfaces — your Java code stays the same regardless of which database sits behind it; only the driver JAR changes.

### Where it fits in the bigger picture

```
Java Application
      │
      ▼
  JDBC API  (java.sql.*)          ← you write code here
      │
      ▼
  JDBC Driver  (vendor JAR)       ← database-specific translation layer
      │
      ▼
  Relational Database             ← MySQL / PostgreSQL / Oracle / etc.
```

JDBC sits between your application logic and the database engine. It is the foundation that higher-level frameworks (Hibernate, JPA, Spring Data) build on top of. Understanding JDBC directly means you understand what those frameworks do under the hood.

---

## 2. Sub-topics

---

### 2.1 Connection Creation

#### Concept Explained

Before any SQL can be executed, Java must establish a live session with the database. This session is represented by a `Connection` object. Think of it as a phone call: you must dial and connect before you can have a conversation. `DriverManager.getConnection()` is the method that dials. It accepts a JDBC URL (identifying the database), a username, and a password, and returns a `Connection` if successful.

#### Syntax Rules

- Import `java.sql.Connection`, `java.sql.DriverManager`, and `java.sql.SQLException`
- JDBC URL format: `jdbc:<subprotocol>://<host>:<port>/<database>`
  - Example (MySQL): `jdbc:mysql://localhost:3306/mydb`
  - Example (PostgreSQL): `jdbc:postgresql://localhost:5432/mydb`
- `DriverManager.getConnection(url, username, password)` is a **checked exception** — `SQLException` must be caught or declared
- Always close the `Connection` — use **try-with-resources** (preferred) or `finally`
- The database driver JAR must be on the classpath at runtime

#### Code Example (Working)

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class ConnectDemo {
    public static void main(String[] args) {
        // 1. URL format: jdbc:<subprotocol>://<host>:<port>/<database>
        String url      = "jdbc:mysql://localhost:3306/mydb";
        String username = "root";
        String password = "secret";

        // 2. DriverManager.getConnection() returns a Connection object
        try (Connection conn = DriverManager.getConnection(url, username, password)) {

            System.out.println("Connected! AutoCommit: " + conn.getAutoCommit());

        } catch (SQLException e) {
            // 3. Always handle SQLException — checked exception
            System.out.println("Connection failed: " + e.getMessage());
        }
        // 4. try-with-resources auto-closes the connection
    }
}
```

#### Code Example (Broken)

```java
public class BrokenConnect {
    public static void main(String[] args) {
        String url      = "jdbc:mysql://localhost:3306/mydb";
        String username = "root";
        String password = "secret";

        // ❌ NO try-catch around a checked exception
        Connection conn = DriverManager.getConnection(url, username, password);
        System.out.println("Connected!");
    }
}
```

**Error:** Compile-time error — `Unhandled exception type SQLException`

**Why:** `DriverManager.getConnection()` declares `throws SQLException`, which is a checked exception. Java requires all checked exceptions to be either caught with `try-catch` or declared with `throws` on the method signature. Without either, the code does not compile.

#### Key Takeaways

- The JDBC URL must always begin with `jdbc:` — omitting it causes a `No suitable driver found` error
- `SQLException` is a checked exception — the compiler enforces handling it
- `try-with-resources` works because `Connection` implements `AutoCloseable` — it auto-closes when the block exits
- `DriverManager` is not suitable for production — it creates a new connection on every call with no pooling

#### MCQ Review

**Q1.** What is the correct JDBC URL format for connecting to a MySQL database named `school` on localhost at port 3306?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) `mysql://localhost:3306/school` | ❌ | Missing the mandatory `jdbc:` prefix |
| B) `jdbc:mysql://localhost:3306/school` | ✅ **Correct** | Correct format: `jdbc:` + subprotocol + `://` + host:port + `/` + dbname |
| C) `jdbc://mysql/localhost:3306/school` | ❌ | Subprotocol must come after `jdbc:`, not after `://` |
| D) `java:mysql://localhost:3306/school` | ❌ | JDBC URLs start with `jdbc:`, not `java:` |

---

**Q2.** Which exception must always be handled when calling `DriverManager.getConnection()`?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) `IOException` | ❌ | `IOException` is for I/O streams, not JDBC database operations |
| B) `ClassNotFoundException` | ❌ | Relevant in older JDBC (Class.forName()), not required in modern JDBC 4.0+ |
| C) `SQLException` | ✅ **Correct** | The standard checked exception for all JDBC failures |
| D) `RuntimeException` | ❌ | RuntimeExceptions are unchecked and do not require handling |

---

**Q3.** What is the advantage of using try-with-resources when working with a `Connection` object?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) It automatically retries the connection if it fails | ❌ | No retry behaviour is built in |
| B) It guarantees faster query execution | ❌ | Resource management has no effect on query speed |
| C) It automatically closes the connection when the block exits, even if an exception occurs | ✅ **Correct** | Because `Connection` implements `AutoCloseable`, try-with-resources calls `close()` automatically |
| D) It removes the need to provide a username and password | ❌ | Credentials are always required |

---

### 2.2 Basic Statements (`Statement`)

#### Concept Explained

Once a `Connection` is established, you need a mechanism to send SQL to the database. The `Statement` interface is the simplest such mechanism. It executes **static SQL** — SQL strings that are fully written in code, with no external input inserted at runtime.

`Statement` provides three execution methods depending on what type of SQL you're running. It is the baseline tool and is appropriate only when the SQL has no user-supplied values. Because it works by concatenating raw strings, using it with dynamic input opens the door to SQL Injection.

#### Syntax Rules

- Create a `Statement` using `conn.createStatement()`
- Three execution methods:
  - `executeQuery(sql)` → for `SELECT` → returns `ResultSet`
  - `executeUpdate(sql)` → for `INSERT`, `UPDATE`, `DELETE`, DDL → returns `int` (rows affected)
  - `execute(sql)` → for DDL or unknown return type → returns `boolean`
- Using the wrong method for the SQL type causes a `SQLException` at runtime
- Always close the `Statement` — use try-with-resources

#### Code Example (Working)

```java
import java.sql.*;

public class StatementDemo {
    public static void main(String[] args) {

        String url  = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret");
             Statement stmt  = conn.createStatement()) {  // 1. Create Statement

            // 2a. executeQuery() — for SELECT → returns ResultSet
            ResultSet rs = stmt.executeQuery("SELECT id, name FROM students");
            while (rs.next()) {
                System.out.println(rs.getInt("id") + " - " + rs.getString("name"));
            }

            // 2b. executeUpdate() — for INSERT / UPDATE / DELETE → returns row count
            int rowsAffected = stmt.executeUpdate(
                "INSERT INTO students (name) VALUES ('Alice')"
            );
            System.out.println("Rows inserted: " + rowsAffected);

            // 2c. execute() — for DDL or when return type is unknown → returns boolean
            boolean hasResultSet = stmt.execute(
                "CREATE TABLE IF NOT EXISTS logs (id INT, msg VARCHAR(100))"
            );
            System.out.println("Returned a ResultSet: " + hasResultSet);

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

#### Code Example (Broken)

```java
public class BrokenStatement {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret");
             Statement stmt  = conn.createStatement()) {

            // ❌ Using executeQuery() for an INSERT
            ResultSet rs = stmt.executeQuery(
                "INSERT INTO students (name) VALUES ('Bob')"
            );
            System.out.println("Done.");

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Error:** `SQLException` at runtime — the driver rejects an INSERT through `executeQuery()`

**Why:** `executeQuery()` is contracted to return a `ResultSet`. An INSERT does not produce rows of data — it produces a row count. The JDBC driver throws a `SQLException` because the result type is incompatible. The correct method is `executeUpdate()`.

#### Key Takeaways

- `executeUpdate()` covers all data-changing operations (INSERT, UPDATE, DELETE) — not just UPDATE as the name implies
- The integer returned by `executeUpdate()` tells you exactly how many rows were affected
- Never use `Statement` with user-supplied input — use `PreparedStatement` instead
- Not closing a `Statement` leaks server-side cursor resources

#### MCQ Review

**Q1.** You want to run `DELETE FROM orders WHERE status = 'cancelled'`. Which method should you call?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) `executeQuery()` | ❌ | `executeQuery()` is only for SELECT — it expects a ResultSet back |
| B) `execute()` | ❌ | Valid but not the best choice; `execute()` is for DDL or ambiguous types |
| C) `executeUpdate()` | ✅ **Correct** | DELETE is a DML operation that modifies rows — correct method |
| D) `executeDelete()` | ❌ | No such method exists in the JDBC API |

---

**Q2.** What does `executeUpdate()` return when you run an INSERT that successfully inserts 3 rows?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) A ResultSet containing the 3 inserted rows | ❌ | executeUpdate() never returns a ResultSet |
| B) The integer `3` | ✅ **Correct** | Returns the count of rows affected |
| C) `true` | ❌ | `true`/`false` is returned only by `execute()` |
| D) `void` | ❌ | executeUpdate() always returns an int |

---

**Q3.** Why is `Statement` considered unsafe for handling user-supplied input?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) It does not support SELECT statements | ❌ | Statement fully supports SELECT |
| B) It closes the connection after every query | ❌ | Statement does not affect connection lifecycle |
| C) It concatenates raw strings, making it vulnerable to SQL Injection | ✅ **Correct** | Malicious input can alter the SQL structure when concatenated |
| D) It cannot handle SQLException | ❌ | SQLException handling is independent of Statement |

---

### 2.3 Prepared Statements (`PreparedStatement`)

#### Concept Explained

`PreparedStatement` is the standard, safe, and efficient replacement for `Statement` when SQL involves dynamic values. It solves two problems:

1. **SQL Injection** — Instead of concatenating user input into the SQL string, `PreparedStatement` uses `?` placeholders. Values are bound separately via `setXxx()` methods. The driver sends the SQL structure and the data independently to the database, so malicious input can never alter the query's structure.

2. **Performance** — The SQL is pre-compiled once by the database engine. When the same statement is executed many times (e.g., inserting 1000 rows in a loop), only the bound values change — the database does not re-parse the SQL on every call.

#### Syntax Rules

- Create using `conn.prepareStatement(sql)` — SQL is written with `?` for each dynamic value
- Never concatenate user input into the SQL string — always use `?`
- Bind values using `setXxx(parameterIndex, value)`:
  - `parameterIndex` is **1-based** — the first `?` is index `1`, the second is `2`, etc.
  - Common setters: `setString()`, `setInt()`, `setDouble()`, `setDate()`, `setBoolean()`
- Execute with `executeQuery()` (SELECT) or `executeUpdate()` (INSERT/UPDATE/DELETE) — same as `Statement`
- After execution, call `setXxx()` again with new values and re-execute — no need to re-prepare
- `setDate()` requires `java.sql.Date`, not `java.util.Date`

#### Code Example (Working)

```java
import java.sql.*;

public class PreparedStatementDemo {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret")) {

            // 1. SQL written with ? placeholders — NOT string concatenation
            String insertSQL = "INSERT INTO students (name, age) VALUES (?, ?)";

            // 2. prepareStatement() pre-compiles the SQL
            try (PreparedStatement pstmt = conn.prepareStatement(insertSQL)) {

                // 3. Bind values using setXxx(parameterIndex, value)
                //    parameterIndex is 1-based (first ? = 1, second ? = 2)
                pstmt.setString(1, "Alice");
                pstmt.setInt(2, 21);
                int rows = pstmt.executeUpdate();
                System.out.println("Inserted: " + rows + " row(s)");

                // 4. Reuse the same PreparedStatement with new values
                pstmt.setString(1, "Bob");
                pstmt.setInt(2, 23);
                rows = pstmt.executeUpdate();
                System.out.println("Inserted: " + rows + " row(s)");
            }

            // 5. SELECT with PreparedStatement
            String selectSQL = "SELECT id, name FROM students WHERE age > ?";
            try (PreparedStatement pstmt = conn.prepareStatement(selectSQL)) {
                pstmt.setInt(1, 20);
                ResultSet rs = pstmt.executeQuery();
                while (rs.next()) {
                    System.out.println(rs.getInt("id") + " - " + rs.getString("name"));
                }
            }

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

#### Code Example (Broken)

```java
public class BrokenPrepared {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret")) {

            String sql = "INSERT INTO students (name, age) VALUES (?, ?)";

            try (PreparedStatement pstmt = conn.prepareStatement(sql)) {

                // ❌ Wrong: parameter index starts at 0
                pstmt.setString(0, "Alice");
                pstmt.setInt(1, 21);
                pstmt.executeUpdate();
            }

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Error:** `SQLException` at runtime — `Parameter index out of range (0 < 1)`

**Why:** JDBC parameter indexes are 1-based, not 0-based. Passing `0` to `setString()` is out of the valid range. The first `?` is always index `1`. This is an extremely common mistake for developers used to 0-based Java array indexing.

#### Key Takeaways

- The second `?` in any SQL string is always index `2` — positional and always 1-based
- The placeholder mechanism is the core of the security benefit — SQL structure and data are sent separately to the database
- Prepare once, execute many — reusing the same `PreparedStatement` in a loop is the intended pattern
- Still vulnerable to SQL Injection if you concatenate strings instead of using `?` — the `?` usage is non-negotiable

#### MCQ Review

**Q1.** In `"UPDATE products SET price = ? WHERE id = ?"`, what is the correct index for the `id` placeholder?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) `0` | ❌ | JDBC is 1-based — index 0 throws SQLException |
| B) `1` | ❌ | Index 1 is the `price` placeholder (first `?`) |
| C) `2` | ✅ **Correct** | `id` is the second `?`, so its index is `2` |
| D) `3` | ❌ | There are only two `?` placeholders in this SQL |

---

**Q2.** Which correctly describes the key security advantage of `PreparedStatement` over `Statement`?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) It encrypts the database password automatically | ❌ | Password encryption is a connection/driver concern, not PreparedStatement |
| B) It uses placeholders so user input is never directly embedded in the SQL string | ✅ **Correct** | The driver sends SQL structure and data separately — input cannot alter the query |
| C) It closes the connection after each query to prevent unauthorized access | ❌ | PreparedStatement does not manage connection lifecycle |
| D) It only allows SELECT statements, blocking harmful DML | ❌ | PreparedStatement supports all SQL types |

---

**Q3.** After executing a PreparedStatement once, how do you insert a second row with different values?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) Create a brand new PreparedStatement for every insert | ❌ | Defeats the performance benefit of pre-compilation |
| B) Call `conn.prepareStatement()` again with the same SQL | ❌ | Same as above — unnecessary and expensive |
| C) Call `setXxx()` with new values on the same PreparedStatement and execute again | ✅ **Correct** | Reusing the prepared statement is the intended and efficient pattern |
| D) Call `reset()` on the PreparedStatement before setting new values | ❌ | No `reset()` method exists in the PreparedStatement API |

---

### 2.4 Callable Statements (`CallableStatement`)

#### Concept Explained

A `CallableStatement` is used to execute **stored procedures** — named blocks of SQL logic saved inside the database (written in PL/SQL, T-SQL, etc.). Instead of sending complex SQL from Java every time, you call the procedure by name and pass arguments.

`CallableStatement` is the only JDBC type that handles **OUT parameters** — values that the stored procedure sends back to Java after execution. Stored procedures can have three parameter directions: IN (Java → DB), OUT (DB → Java), and IN OUT (both directions).

#### Syntax Rules

- Create using `conn.prepareCall("{call procedure_name(?, ?)}")`
- The `{ }` curly brace escape syntax is mandatory — it signals a stored procedure call to the JDBC driver
- **IN parameters** → bind with `setXxx(index, value)` — same as `PreparedStatement`
- **OUT parameters** → register before execution with `registerOutParameter(index, Types.XXX)`
- **IN OUT parameters** → both `setXxx()` and `registerOutParameter()` on the same index
- Execute with `execute()` when OUT parameters are involved
- Read OUT values with `getXxx(index)` **after** `execute()` — not before
- Parameter index is 1-based — same rule as `PreparedStatement`

#### Code Example (Working)

```java
import java.sql.*;

public class CallableStatementDemo {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret")) {

            // --- Example 1: Stored procedure with only IN parameters ---
            // Assume procedure: CREATE PROCEDURE add_student(IN sname VARCHAR(50), IN age INT)
            String sql1 = "{call add_student(?, ?)}";  // 1. Escape syntax: {call proc_name(?)}

            try (CallableStatement cstmt = conn.prepareCall(sql1)) {
                cstmt.setString(1, "Alice");   // 2. Bind IN params just like PreparedStatement
                cstmt.setInt(2, 21);
                cstmt.executeUpdate();
                System.out.println("Procedure executed.");
            }

            // --- Example 2: Procedure with an OUT parameter ---
            // Assume procedure: CREATE PROCEDURE get_student_count(OUT total INT)
            String sql2 = "{call get_student_count(?)}";

            try (CallableStatement cstmt = conn.prepareCall(sql2)) {

                // 3. Register OUT parameter — tell JDBC what SQL type to expect back
                cstmt.registerOutParameter(1, Types.INTEGER);

                cstmt.execute();  // 4. Use execute() when OUT params are involved

                // 5. Retrieve the OUT parameter value after execution
                int count = cstmt.getInt(1);
                System.out.println("Total students: " + count);
            }

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

#### Code Example (Broken)

```java
public class BrokenCallable {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret")) {

            // Procedure: get_student_count(OUT total INT)
            String sql = "{call get_student_count(?)}";

            try (CallableStatement cstmt = conn.prepareCall(sql)) {

                // ❌ OUT parameter is NOT registered before execute()
                cstmt.execute();

                // Trying to read the OUT value
                int count = cstmt.getInt(1);
                System.out.println("Total students: " + count);
            }

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Error:** `SQLException` at runtime — driver has no type information for the OUT parameter

**Why:** `registerOutParameter()` is mandatory for every OUT parameter before `execute()`. It tells the JDBC driver what SQL type to expect from the database for that parameter position. Without it, the driver cannot map the database output back into a Java value and rejects the operation entirely.

#### Key Takeaways

- `prepareCall()` is the exclusive method for stored procedures — `prepareStatement()` does not understand the `{call ...}` syntax
- The `{ }` curly braces are not decoration — they are JDBC escape syntax making the call portable across database vendors
- `registerOutParameter()` is always required before `execute()` for any OUT parameter — skipping it causes a runtime `SQLException`
- Read OUT parameter values only after `execute()` completes — reading before execution returns garbage or throws

#### MCQ Review

**Q1.** Which method is used to create a `CallableStatement` object from a `Connection`?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) `conn.prepareStatement()` | ❌ | Used for PreparedStatement, not stored procedures |
| B) `conn.createStatement()` | ❌ | Used for basic Statement |
| C) `conn.prepareCall()` | ✅ **Correct** | The dedicated method for CallableStatement |
| D) `conn.callProcedure()` | ❌ | No such method exists in the JDBC API |

---

**Q2.** A procedure has the signature `calculate_bonus(IN emp_id INT, OUT bonus DECIMAL)`. Which setup is correct?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) Call `setInt(1, empId)` only — OUT parameters are handled automatically | ❌ | OUT parameters are never automatic — registerOutParameter() is always required |
| B) Call `registerOutParameter(1, Types.INTEGER)` for the IN parameter | ❌ | IN parameters don't need registerOutParameter — and index 1 is the IN param |
| C) Call `setInt(1, empId)` and `registerOutParameter(2, Types.DECIMAL)` | ✅ **Correct** | IN param at index 1 uses setXxx(); OUT param at index 2 uses registerOutParameter() |
| D) Call `registerOutParameter(2, Types.DECIMAL)` only — IN parameters don't need to be set | ❌ | IN parameters must always be bound with setXxx() |

---

**Q3.** What is the correct JDBC escape syntax to call a stored procedure `update_salary` with two parameters?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) `"call update_salary(?, ?)"` | ❌ | Missing the mandatory `{ }` escape braces |
| B) `"{call update_salary(?, ?)}"` | ✅ **Correct** | Correct JDBC escape syntax — curly braces are required |
| C) `"EXEC update_salary(?, ?)"` | ❌ | EXEC is T-SQL syntax, not JDBC-portable |
| D) `"{execute update_salary(?, ?)}"` | ❌ | The keyword is `call`, not `execute` |

---

### 2.5 Result Processing (`ResultSet`)

#### Concept Explained

When a `SELECT` query is executed, the database sends back tabular data. A `ResultSet` is the Java object that holds this data and provides row-by-row access to it via a **cursor** mechanism.

The cursor starts **before the first row** — positioned on no data at all. You must call `rs.next()` to move it to the first row before reading any values. Each subsequent call to `rs.next()` advances to the next row. When no more rows remain, `rs.next()` returns `false` and the loop ends.

Column values are extracted using typed `getXxx()` methods, either by column name (recommended — safer if column order changes) or by 1-based column index.

#### Syntax Rules

- `rs.next()` must be called before any `getXxx()` call — cursor starts before row 1
- `rs.next()` returns `true` if a row exists, `false` if no more rows remain
- Retrieve by column name: `rs.getString("name")` — recommended
- Retrieve by column index (1-based): `rs.getString(1)` — fragile if columns reorder
- Common getters: `getInt()`, `getString()`, `getDouble()`, `getDate()`, `getBoolean()`, `getObject()`
- Primitive `getXxx()` methods (e.g., `getInt()`) return `0` or `false` for DB NULL values — not `null`
- Use `rs.wasNull()` immediately after a `getXxx()` call to check whether the returned value was actually NULL in the database
- Closing the parent `Statement` automatically closes the `ResultSet`
- Default `ResultSet` is **forward-only** — `rs.previous()` is not supported unless a scrollable ResultSet is created

#### Code Example (Working)

```java
import java.sql.*;

public class ResultSetDemo {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret");
             Statement stmt = conn.createStatement()) {

            String sql = "SELECT id, name, age, enrolled_date FROM students";
            ResultSet rs = stmt.executeQuery(sql);

            // 1. rs.next() moves cursor to next row — returns false when no more rows
            while (rs.next()) {

                // 2. Retrieve by column name (recommended — readable, order-independent)
                int    id   = rs.getInt("id");
                String name = rs.getString("name");
                int    age  = rs.getInt("age");
                Date   date = rs.getDate("enrolled_date");

                // 3. Retrieve by column index (1-based) — faster but fragile
                // int id = rs.getInt(1);

                System.out.println(id + " | " + name + " | " + age + " | " + date);
            }

            // 4. Check for NULL values from DB using wasNull()
            //    Call it immediately after a getXxx() to check if that value was NULL
            ResultSet rs2 = stmt.executeQuery("SELECT age FROM students WHERE id = 1");
            if (rs2.next()) {
                int age = rs2.getInt("age");
                if (rs2.wasNull()) {
                    System.out.println("Age is NULL in the database.");
                }
            }

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

#### Code Example (Broken)

```java
public class BrokenResultSet {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret");
             Statement stmt = conn.createStatement()) {

            ResultSet rs = stmt.executeQuery("SELECT id, name FROM students");

            // ❌ Reading data WITHOUT calling rs.next() first
            int id      = rs.getInt("id");
            String name = rs.getString("name");
            System.out.println(id + " - " + name);

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

**Error:** `SQLException` at runtime — cursor is not positioned on a valid row

**Why:** When a `ResultSet` is first returned, the cursor sits before the first row — on no data at all. Calling `getXxx()` before `rs.next()` attempts to read from a position where no row exists. The driver throws a `SQLException` because the cursor is not on a valid row.

#### Key Takeaways

- The cursor starting before row 1 enables the `while (rs.next())` pattern to work correctly even when the result set is empty — the loop simply never executes
- `rs.next()` returning `false` is what terminates the loop naturally — no manual row counting needed
- Primitive `getXxx()` methods cannot return `null` — a DB NULL silently becomes `0` or `false`, making `wasNull()` the only reliable detection mechanism
- Default `ResultSet` is forward-only — calling `rs.previous()` throws an exception unless a scrollable ResultSet type was requested at statement creation

#### MCQ Review

**Q1.** When a `ResultSet` is first returned from `executeQuery()`, where is its cursor?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) On the first row of results | ❌ | The cursor does not start on row 1 automatically |
| B) On the last row of results | ❌ | No — cursor always begins before the first row |
| C) Before the first row — no row is selected yet | ✅ **Correct** | The cursor must be explicitly advanced with rs.next() |
| D) On a middle row, determined by the database | ❌ | Cursor position is defined by JDBC, not the database engine |

---

**Q2.** What does `rs.next()` return when there are no more rows left to read?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) `null` | ❌ | `rs.next()` returns a primitive `boolean`, never `null` |
| B) `0` | ❌ | `0` is not a boolean return value |
| C) It throws a `SQLException` | ❌ | Running out of rows is not an error — it's the normal end condition |
| D) `false` | ✅ **Correct** | `false` signals no more rows, naturally terminating the while loop |

---

**Q3.** You retrieve an `int` column that contains NULL in the database using `rs.getInt("score")`. What value does Java receive, and how do you detect the NULL?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) Java receives `-1`; check with `rs.getInt("score") == -1` | ❌ | -1 is not the sentinel — 0 is returned for NULL with primitive getters |
| B) Java receives `0`; check with `rs.wasNull()` immediately after the `getInt()` call | ✅ **Correct** | Primitive getters return 0 for NULL; wasNull() is the correct detection method |
| C) Java receives `null`; check with `rs.getInt("score") == null` | ❌ | `int` is a primitive and cannot be null; this won't compile |
| D) A `NullPointerException` is thrown automatically | ❌ | JDBC silently substitutes 0 — no exception is thrown |

---

### 2.6 Transactions

#### Concept Explained

A **transaction** is a group of SQL operations that are treated as a single atomic unit — all must succeed or none take effect.

By default, JDBC operates in **auto-commit mode** (`true`), where every SQL statement commits immediately to the database the moment it executes. This is safe for single, independent statements, but dangerous when multiple statements are logically connected.

**Classic example:** Transferring money between two accounts:
1. Deduct 500 from Account A
2. Add 500 to Account B

If statement 1 commits immediately and statement 2 then fails, 500 is permanently lost. A transaction wraps both operations: if either fails, `rollback()` undoes all changes back to the last committed state.

Transactions guarantee the **ACID** properties: Atomicity, Consistency, Isolation, Durability.

#### Syntax Rules

- Disable auto-commit with `conn.setAutoCommit(false)` before the first statement — this starts manual transaction control
- Execute all related SQL statements
- On success: `conn.commit()` — makes all changes permanent
- On failure (in the `catch` block): `conn.rollback()` — undoes all changes since the last commit
- `rollback()` undoes **all changes since the last commit**, not just the failed statement
- Always restore with `conn.setAutoCommit(true)` in `finally` when reusing pooled connections
- Always close the connection in `finally` — do not use try-with-resources for transactional connections (you need manual control in catch/finally)
- **Savepoints:** `conn.setSavepoint("name")` marks a partial rollback point within a transaction
  - `conn.rollback(savepoint)` rolls back to that point only — earlier changes are preserved
  - You must still call `conn.commit()` after rolling back to a savepoint to commit what remains
  - Release with `conn.releaseSavepoint(savepoint)` to free server memory in long transactions

#### Code Example (Working)

```java
import java.sql.*;

public class TransactionDemo {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        Connection conn = null;
        try {
            conn = DriverManager.getConnection(url, "root", "secret");

            // 1. Disable auto-commit — this starts manual transaction control
            conn.setAutoCommit(false);

            Statement stmt = conn.createStatement();

            // 2. Execute multiple statements as one atomic unit
            stmt.executeUpdate(
                "UPDATE accounts SET balance = balance - 500 WHERE id = 1"
            );
            stmt.executeUpdate(
                "UPDATE accounts SET balance = balance + 500 WHERE id = 2"
            );

            // 3. commit() — makes all changes permanent if everything succeeded
            conn.commit();
            System.out.println("Transaction committed successfully.");

        } catch (SQLException e) {
            // 4. rollback() — undoes all changes in the transaction on failure
            System.out.println("Error: " + e.getMessage());
            if (conn != null) {
                try {
                    conn.rollback();
                    System.out.println("Transaction rolled back.");
                } catch (SQLException ex) {
                    System.out.println("Rollback failed: " + ex.getMessage());
                }
            }
        } finally {
            // 5. Restore auto-commit and close connection
            if (conn != null) {
                try {
                    conn.setAutoCommit(true);
                    conn.close();
                } catch (SQLException e) {
                    System.out.println("Cleanup failed: " + e.getMessage());
                }
            }
        }
    }
}
```

#### Savepoints — Code Example (Working)

```java
conn.setAutoCommit(false);

Statement stmt = conn.createStatement();
stmt.executeUpdate("INSERT INTO logs (msg) VALUES ('Step 1')");

// Create a savepoint after step 1
Savepoint sp = conn.setSavepoint("afterStep1");

try {
    stmt.executeUpdate("INSERT INTO logs (msg) VALUES ('Step 2')");
    conn.commit();  // Both steps committed
} catch (SQLException e) {
    // Roll back only to the savepoint — Step 1 is preserved
    conn.rollback(sp);
    conn.commit();  // Commit Step 1 only
    System.out.println("Rolled back to savepoint. Step 1 preserved.");
}
```

#### Code Example (Broken)

```java
public class BrokenTransaction {
    public static void main(String[] args) {

        String url = "jdbc:mysql://localhost:3306/mydb";

        try (Connection conn = DriverManager.getConnection(url, "root", "secret");
             Statement stmt = conn.createStatement()) {

            // ❌ auto-commit is never disabled
            // Each statement below commits immediately on its own

            stmt.executeUpdate(
                "UPDATE accounts SET balance = balance - 500 WHERE id = 1"
            );

            // Simulated failure
            if (true) throw new SQLException("Network error!");

            stmt.executeUpdate(
                "UPDATE accounts SET balance = balance + 500 WHERE id = 2"
            );

            conn.commit();

        } catch (SQLException e) {
            System.out.println("Error: " + e.getMessage());
            // ❌ No rollback — first UPDATE is already permanently committed
        }
    }
}
```

**Error:** No exception is thrown — but data is permanently corrupted. 500 is deducted from Account 1 and never added to Account 2.

**Why:** `setAutoCommit(false)` was never called. The first `UPDATE` committed instantly and permanently before the exception occurred. The second `UPDATE` never ran. There is no way to recover the lost 500. The fix is `setAutoCommit(false)` before the first statement and `rollback()` in the `catch` block.

#### Key Takeaways

- Auto-commit `true` is the default — always the first thing to disable when writing transactional code
- `rollback()` undoes everything since the last commit — not just the failed statement — restoring the database to a known good state
- A `Savepoint` is a checkpoint inside a transaction — rolling back to it preserves earlier changes without committing the full transaction
- Restore `setAutoCommit(true)` in `finally` when using connection pools — a pooled connection left in auto-commit=false state will corrupt subsequent users of that connection

#### MCQ Review

**Q1.** What is the default auto-commit behaviour of a JDBC Connection, and why is it a problem for multi-step operations?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) Auto-commit is `false` by default — you must manually commit every statement | ❌ | The default is `true`, not false |
| B) Auto-commit is `true` by default — each statement commits immediately, making partial failures unrecoverable | ✅ **Correct** | Immediate commit means no opportunity to roll back if a later step fails |
| C) Auto-commit is `true` by default — but JDBC automatically rolls back on any SQLException | ❌ | JDBC never rolls back automatically — you must do it explicitly |
| D) Auto-commit is `false` by default — JDBC batches all statements and commits at connection close | ❌ | Neither part of this is true |

---

**Q2.** An exception occurs after the 3rd of 5 SQL statements. You call `conn.rollback()` in the catch block. What is the result?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) Only the 3rd statement (the one that failed) is undone | ❌ | rollback() undoes all uncommitted changes, not just the last one |
| B) All 5 statements are undone, including those that hadn't executed yet | ❌ | Statements 4 and 5 never ran — they can't be rolled back |
| C) All changes made in the transaction since the last commit are undone | ✅ **Correct** | Statements 1, 2, and partial 3 are all rolled back |
| D) The rollback only works if setAutoCommit(false) was called after the 3rd statement | ❌ | setAutoCommit(false) must be called once before all statements — not repeatedly |

---

**Q3.** What is the purpose of a `Savepoint` in a JDBC transaction?

| Option | Answer | Explanation |
|--------|--------|-------------|
| A) It permanently commits all statements executed up to that point | ❌ | A savepoint does not commit — it only marks a rollback point |
| B) It allows you to roll back to a specific point within a transaction without undoing all prior changes | ✅ **Correct** | Partial rollback — earlier work is preserved, later work is undone |
| C) It creates a backup copy of the entire database at that moment | ❌ | Savepoints are lightweight in-memory markers, not database backups |
| D) It pauses the transaction so another transaction can execute first | ❌ | Savepoints have no effect on transaction scheduling or isolation |

---

## 3. Important APIs & Methods

---

### `java.sql.DriverManager`

- **Purpose:** Entry point for obtaining a `Connection` to a database. Selects the correct driver from those registered on the classpath.
- **Key Method:** `DriverManager.getConnection(String url, String user, String password)`
- **Usage Example:**
```java
Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/mydb", "root", "secret"
);
```
- **Common Pitfall:** `DriverManager` creates a new physical connection on every call with no pooling. In production, use `javax.sql.DataSource` backed by a connection pool (HikariCP, c3p0, DBCP) instead.

---

### `java.sql.Connection`

- **Purpose:** Represents an active session with the database. Parent of all statement types. Manages transaction control.
- **Key Methods:** `createStatement()`, `prepareStatement()`, `prepareCall()`, `setAutoCommit()`, `commit()`, `rollback()`, `setSavepoint()`, `close()`
- **Usage Example:**
```java
try (Connection conn = DriverManager.getConnection(url, user, pass)) {
    conn.setAutoCommit(false);
    // ... statements ...
    conn.commit();
}
```
- **Common Pitfall:** `Connection` is not thread-safe. Never share a single `Connection` instance across multiple threads — each thread must have its own.

---

### `java.sql.Statement`

- **Purpose:** Executes static, fixed SQL strings with no parameters. Baseline statement type.
- **Key Methods:** `executeQuery(String sql)`, `executeUpdate(String sql)`, `execute(String sql)`, `close()`
- **Usage Example:**
```java
try (Statement stmt = conn.createStatement()) {
    ResultSet rs = stmt.executeQuery("SELECT * FROM students");
}
```
- **Common Pitfall:** Never use with user-supplied input — concatenating strings makes it vulnerable to SQL Injection. Use `PreparedStatement` for any dynamic value.

---

### `java.sql.PreparedStatement`

- **Purpose:** Pre-compiled, parameterized SQL. The standard for any SQL involving dynamic values. Prevents SQL Injection and improves performance for repeated execution.
- **Key Methods:** `setString()`, `setInt()`, `setDouble()`, `setDate()`, `setBoolean()`, `setNull()`, `executeQuery()`, `executeUpdate()`, `addBatch()`, `executeBatch()`
- **Usage Example:**
```java
PreparedStatement pstmt = conn.prepareStatement(
    "INSERT INTO students (name, age) VALUES (?, ?)"
);
pstmt.setString(1, "Alice");
pstmt.setInt(2, 21);
pstmt.executeUpdate();
```
- **Common Pitfall:** Using a 0-based index (e.g., `setString(0, ...)`) causes a `SQLException` at runtime. JDBC indexes are always 1-based.

---

### `java.sql.CallableStatement`

- **Purpose:** Executes stored procedures. The only JDBC type that handles OUT and IN OUT parameters — values passed from the database back to Java.
- **Key Methods:** `setXxx()`, `registerOutParameter(int index, int sqlType)`, `execute()`, `getXxx()`
- **Usage Example:**
```java
CallableStatement cstmt = conn.prepareCall("{call get_count(?)}");
cstmt.registerOutParameter(1, Types.INTEGER);
cstmt.execute();
int count = cstmt.getInt(1);
```
- **Common Pitfall:** Forgetting `registerOutParameter()` before `execute()` for an OUT parameter causes a `SQLException`. It is mandatory — the driver has no type information to map the returned value without it.

---

### `java.sql.ResultSet`

- **Purpose:** Holds the tabular data returned by a `SELECT` query and provides row-by-row cursor-based access to it.
- **Key Methods:** `next()`, `getInt()`, `getString()`, `getDouble()`, `getDate()`, `getBoolean()`, `getObject()`, `wasNull()`, `close()`
- **Usage Example:**
```java
ResultSet rs = stmt.executeQuery("SELECT id, name FROM students");
while (rs.next()) {
    System.out.println(rs.getInt("id") + " - " + rs.getString("name"));
}
```
- **Common Pitfall:** The default `ResultSet` is forward-only (`TYPE_FORWARD_ONLY`). Calling `rs.previous()`, `rs.first()`, or `rs.last()` throws a `SQLException` unless a scrollable type was requested via `conn.createStatement(ResultSet.TYPE_SCROLL_INSENSITIVE, ResultSet.CONCUR_READ_ONLY)`.

---

### `java.sql.SQLException`

- **Purpose:** The checked exception thrown by virtually every JDBC operation. Carries a human-readable message, a standard 5-character SQL state code, and a vendor-specific error code.
- **Key Methods:** `getMessage()`, `getSQLState()`, `getErrorCode()`, `getNextException()`
- **Usage Example:**
```java
catch (SQLException e) {
    System.out.println("Message:   " + e.getMessage());
    System.out.println("SQLState:  " + e.getSQLState());
    System.out.println("ErrorCode: " + e.getErrorCode());
}
```
- **Common Pitfall:** A single JDBC operation can chain multiple `SQLException`s. Ignoring `getNextException()` means you may miss the root cause. Always traverse the full chain when debugging.

---

### `java.sql.Savepoint`

- **Purpose:** Marks a named or unnamed point within a transaction, enabling partial rollback — undoing only the work done after the savepoint while preserving earlier changes.
- **Key Methods:** `conn.setSavepoint(String name)`, `conn.rollback(Savepoint sp)`, `conn.releaseSavepoint(Savepoint sp)`
- **Usage Example:**
```java
Savepoint sp = conn.setSavepoint("checkpoint1");
try {
    stmt.executeUpdate("INSERT INTO logs VALUES ('step2')");
    conn.commit();
} catch (SQLException e) {
    conn.rollback(sp);
    conn.commit();
}
```
- **Common Pitfall:** Rolling back to a savepoint does not automatically commit the remaining changes. You must still call `conn.commit()` explicitly for the work done before the savepoint to be permanently saved.

---

### ⚠️ `javax.sql.DataSource` — Not covered in session — included for completeness

- **Purpose:** Production-grade replacement for `DriverManager`. Provides connection pooling — reuses existing connections instead of creating new ones on every call. Used with HikariCP, Apache DBCP, or c3p0.
- **Usage Example:**
```java
// Using HikariCP
HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
config.setUsername("root");
config.setPassword("secret");
DataSource ds = new HikariDataSource(config);

try (Connection conn = ds.getConnection()) {
    // use connection
}
```
- **Common Pitfall:** Not configuring pool size correctly — too small causes thread starvation; too large overwhelms the database server.

---

### ⚠️ `PreparedStatement.addBatch()` / `executeBatch()` — Not covered in session — included for completeness

- **Purpose:** Sends multiple SQL statements to the database in a single round trip. Dramatically improves performance for bulk INSERT/UPDATE operations.
- **Usage Example:**
```java
PreparedStatement pstmt = conn.prepareStatement("INSERT INTO students (name) VALUES (?)");
for (String name : names) {
    pstmt.setString(1, name);
    pstmt.addBatch();         // Queue the statement
}
int[] results = pstmt.executeBatch();  // Send all at once
```
- **Common Pitfall:** Not wrapping `executeBatch()` in a transaction. If one statement in the batch fails partway through, earlier ones may have committed and there is no automatic rollback.

---

### ⚠️ `ResultSet` Scrollable Types — Not covered in session — included for completeness

- **Purpose:** Creates a `ResultSet` that can move in both directions (forward and backward) and/or detect concurrent changes by other transactions.
- **Usage Example:**
```java
Statement stmt = conn.createStatement(
    ResultSet.TYPE_SCROLL_INSENSITIVE,  // Scrollable, doesn't see concurrent changes
    ResultSet.CONCUR_READ_ONLY
);
ResultSet rs = stmt.executeQuery("SELECT * FROM students");
rs.last();    // Move to last row
rs.first();   // Move back to first row
```
- **Common Pitfall:** Scrollable ResultSets consume more memory and server resources than the default forward-only type. Only use when bidirectional navigation is genuinely required.

---

### ⚠️ `java.sql.Types` — Not covered in session — included for completeness

- **Purpose:** A constants class holding integer codes for SQL data types. Used with `registerOutParameter()` in `CallableStatement` and `setNull()` in `PreparedStatement`.
- **Common constants:** `Types.INTEGER`, `Types.VARCHAR`, `Types.DECIMAL`, `Types.DATE`, `Types.BOOLEAN`, `Types.NULL`
- **Usage Example:**
```java
cstmt.registerOutParameter(1, Types.DECIMAL);
pstmt.setNull(2, Types.VARCHAR);  // Explicitly set a column to NULL
```
- **Common Pitfall:** Mismatching `Types.XXX` with the actual database column type causes type conversion errors or silent data truncation.

---

## 4. Common Mistakes & Pitfalls

| # | Mistake | Impact | Fix |
|---|---------|--------|-----|
| 1 | Using `Statement` with user input | SQL Injection vulnerability | Always use `PreparedStatement` with `?` placeholders |
| 2 | 0-based parameter index in `setXxx()` | `SQLException` at runtime | JDBC indexes are always 1-based — first `?` is index `1` |
| 3 | Calling `getXxx()` before `rs.next()` | `SQLException` — cursor not on a valid row | Always call `rs.next()` before reading any column values |
| 4 | Not calling `registerOutParameter()` | `SQLException` — driver has no type info | Always register all OUT parameters before `execute()` |
| 5 | Forgetting `setAutoCommit(false)` | Partial commits — unrecoverable data corruption | Set it as the very first action in any transactional block |
| 6 | No `rollback()` in the `catch` block | Failed transaction leaves partial changes permanently committed | Always `rollback()` on `SQLException` in transactional code |
| 7 | Not closing Connection/Statement/ResultSet | Resource leaks — server-side cursors and connections exhausted | Use try-with-resources or explicit `close()` in `finally` |
| 8 | Missing curly braces in `{call proc(?)}` | `SQLException` — driver cannot identify the call as a stored procedure | Always use the `{ }` escape syntax for `CallableStatement` |
| 9 | Using `executeQuery()` for INSERT/UPDATE/DELETE | `SQLException` at runtime | Use `executeUpdate()` for data-modifying statements |
| 10 | Using `executeUpdate()` for SELECT | `SQLException` at runtime | Use `executeQuery()` for SELECT statements |
| 11 | Primitive `getXxx()` returning `0` for NULL | Silent data corruption — 0 and NULL are treated identically | Call `rs.wasNull()` immediately after `getXxx()` when NULLs are possible |
| 12 | Using `DriverManager` in production | No connection pooling — severe performance degradation under load | Use `DataSource` with a connection pool (HikariCP, c3p0) |
| 13 | Sharing a `Connection` across threads | Race conditions and data corruption | Never share a Connection — each thread must have its own |
| 14 | Not restoring `setAutoCommit(true)` after transaction | Subsequent pooled connection users receive a connection in wrong state | Restore in `finally` block when using connection pools |
| 15 | Calling `rollback(savepoint)` and not committing | Work done before the savepoint is never persisted | Always call `conn.commit()` after rolling back to a savepoint |
| 16 | Creating a new `PreparedStatement` inside a loop | Defeats pre-compilation performance benefit | Prepare outside the loop, execute inside |
| 17 | Using `java.util.Date` with `setDate()` | Compile or runtime type error | `setDate()` requires `java.sql.Date` |
| 18 | Empty `catch (SQLException e) { }` | Errors swallowed silently — no visibility into failures | Always log or rethrow — never leave catch blocks empty |
| 19 | Ignoring `getNextException()` | Root cause of chained exceptions missed | Traverse the exception chain when debugging JDBC failures |
| 20 | Using column index instead of column name in `ResultSet` | Code breaks if SELECT column order changes | Prefer `rs.getString("column_name")` over `rs.getString(1)` |

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| Connection Creation | Open a live session with the database | `DriverManager.getConnection(url, user, pass)` | Missing `jdbc:` prefix in URL; uncaught `SQLException`; not closing the connection |
| Basic Statement | Execute static, fixed SQL | `stmt.executeQuery()` / `executeUpdate()` / `execute()` | Never use with user input; wrong execute method for SQL type |
| Prepared Statement | Safe, efficient parameterized SQL | `conn.prepareStatement(sql)` + `setXxx(index, val)` | 0-based index; string concatenation instead of `?`; re-preparing in loops |
| Callable Statement | Execute stored procedures; handle OUT params | `conn.prepareCall("{call proc(?)}")` + `registerOutParameter()` | Missing `registerOutParameter()`; missing `{ }` braces; reading OUT before `execute()` |
| Result Processing | Read rows returned by SELECT | `rs.next()` + `rs.getXxx("col")` | Reading before `next()`; NULL returns 0 not null — use `wasNull()`; forward-only by default |
| Transactions | Atomic multi-step DB operations | `setAutoCommit(false)` → `commit()` / `rollback()` | Forgetting `setAutoCommit(false)`; no `rollback()` in catch; not restoring auto-commit |

---

## 6. Revision Checklist

Use this before an exam or interview to self-assess your understanding.

### Connection Creation
- [ ] I can explain what a `Connection` object represents and why it is needed
- [ ] I know the correct JDBC URL format and can write one for MySQL and PostgreSQL
- [ ] I know that `DriverManager.getConnection()` throws a checked `SQLException`
- [ ] I can explain why `try-with-resources` works with `Connection` (`AutoCloseable`)
- [ ] I know why `DriverManager` is not suitable for production use

### Basic Statement
- [ ] I can create a `Statement` from a `Connection`
- [ ] I know which execute method to use for SELECT, INSERT, UPDATE, DELETE, and DDL
- [ ] I know what each execute method returns (`ResultSet`, `int`, `boolean`)
- [ ] I can explain why `Statement` is vulnerable to SQL Injection
- [ ] I know that using the wrong execute method causes a runtime `SQLException`

### Prepared Statement
- [ ] I can write a SQL string with `?` placeholders and explain why they are used
- [ ] I know that JDBC parameter indexes are 1-based and can apply this correctly
- [ ] I can use `setString()`, `setInt()`, `setDouble()`, and `setDate()` correctly
- [ ] I can explain the two advantages of `PreparedStatement` over `Statement` (security and performance)
- [ ] I know that `setDate()` requires `java.sql.Date`, not `java.util.Date`
- [ ] I know to prepare once and execute many times inside a loop

### Callable Statement
- [ ] I know the JDBC escape syntax `{call procedure_name(?)}` and why it is required
- [ ] I can distinguish between IN, OUT, and IN OUT parameters
- [ ] I know to use `registerOutParameter(index, Types.XXX)` for OUT parameters before `execute()`
- [ ] I know to read OUT parameter values with `getXxx(index)` after `execute()`
- [ ] I know that `prepareCall()` is the correct method (not `prepareStatement()`)

### Result Processing
- [ ] I can explain the cursor model and why `rs.next()` must be called first
- [ ] I know that `rs.next()` returns `false` when no more rows remain
- [ ] I can retrieve values by column name and by 1-based column index
- [ ] I know why primitive `getXxx()` methods return `0` for NULL and how to use `wasNull()`
- [ ] I know that the default `ResultSet` is forward-only
- [ ] I know that closing the `Statement` automatically closes its `ResultSet`

### Transactions
- [ ] I can explain what a transaction is and why it is needed with a concrete example
- [ ] I know the default auto-commit state and why it is dangerous for multi-step operations
- [ ] I know the three-step transaction pattern: `setAutoCommit(false)` → `commit()` → `rollback()` in catch
- [ ] I understand that `rollback()` undoes all changes since the last commit — not just the last statement
- [ ] I know what a `Savepoint` is and how it enables partial rollback
- [ ] I know to restore `setAutoCommit(true)` in `finally` when using connection pools
- [ ] I can explain the ACID properties and what each letter stands for

### APIs & General
- [ ] I know the difference between `DriverManager` and `DataSource` and when to use each
- [ ] I know how to use `getSQLState()` and `getErrorCode()` to diagnose `SQLException`
- [ ] I know that `getNextException()` traverses chained `SQLException`s
- [ ] I never leave a `catch (SQLException e) { }` block empty
- [ ] I always close `Connection`, `Statement`, and `ResultSet` — preferably with try-with-resources
