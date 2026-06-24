# Exception Handling – Java Learning Material

---

## 1. Overview

### What it is and why it exists
When a Java program encounters an error at runtime — such as dividing by zero, accessing a null reference, or failing to open a file — it **throws an exception**: an object that signals something went wrong. Without a mechanism to intercept these signals, the program crashes immediately and ungracefully.

Exception handling gives you a structured, predictable way to:
- Detect that something went wrong
- Respond to it gracefully (log it, recover from it, or inform the user)
- Release resources safely regardless of whether an error occurred
- Communicate errors across layers of code using meaningful, domain-specific types

### Where it fits in the bigger picture
Exception handling sits at the intersection of **program correctness** and **robustness**. It is not just about preventing crashes — it is about writing code that behaves predictably under adverse conditions. Every non-trivial Java application relies on it, from file I/O, to database access, to REST APIs.

Java divides exceptions into two broad families:
- **Checked exceptions** — the compiler forces you to handle or declare them (e.g., `IOException`, `SQLException`)
- **Unchecked exceptions** — subclasses of `RuntimeException`; handling is optional (e.g., `NullPointerException`, `ArithmeticException`)

The four sub-topics covered in this session build on each other in this order:

| # | Sub-topic | What it addresses |
|---|---|---|
| 1 | `try/catch/finally` | The foundational mechanism for intercepting exceptions |
| 2 | `try-with-resources` | Automatic cleanup of external resources |
| 3 | `multi-catch` | Handling multiple exception types without code duplication |
| 4 | Custom exceptions | Creating domain-specific, meaningful exception types |

---

## 2. Sub-topics

---

### 2.1 try/catch/finally

#### Concept Explained
The `try/catch/finally` construct is the core of Java exception handling. Code that might throw an exception is placed in the `try` block. If an exception is thrown, execution jumps immediately to the matching `catch` block — any remaining code in `try` is skipped. The `finally` block, if present, runs unconditionally after either the `try` or the `catch` — whether an exception occurred or not, and even if a `return` statement was reached.

This guarantees that cleanup code (like closing connections or logging) is never accidentally skipped.

#### Syntax Rules
- The `try` block is **mandatory** and cannot stand alone — it must be followed by at least one `catch` block, a `finally` block, or both.
- A `catch` block specifies the type of exception it handles: `catch (ExceptionType variableName)`.
- Multiple `catch` blocks can follow a single `try` (covered further in sub-topic 3).
- The `finally` block is **optional** but always executes when present — including when a `return` is hit inside `try` or `catch`.
- `finally` does **not** execute only if `System.exit()` is called or the JVM crashes.

#### Code Example (Working)

```java
public class Main {
    public static void main(String[] args) {

        try {
            int result = 10 / 0;           // throws ArithmeticException
            System.out.println(result);    // this line is SKIPPED
        } catch (ArithmeticException e) {
            // e.getMessage() returns the detail message from the exception object
            System.out.println("Caught: " + e.getMessage()); // prints: Caught: / by zero
        } finally {
            System.out.println("Finally block always runs."); // always prints
        }

    }
}
```

**Output:**
```
Caught: / by zero
Finally block always runs.
```

#### Code Example (Broken)

```java
public class Main {
    public static void main(String[] args) {

        try {
            int result = 10 / 0;
        }
        System.out.println("Done");   // ❌ COMPILE ERROR
    }
}
```

**Error produced:**
> `error: 'try' without 'catch', 'finally' or resource declarations`

**Why it happens:**
A `try` block must be immediately followed by `catch`, `finally`, or both. Placing a standalone statement directly after the closing brace of `try` is a syntax violation. The compiler rejects it before the program ever runs.

**Fix:** Add a `catch` or `finally` block immediately after the `try` block.

#### Key Takeaways
- `try` cannot stand alone — it needs `catch`, `finally`, or both.
- Code in `try` after the line that throws is **skipped** — execution jumps directly to `catch`.
- `finally` runs **always**, making it the right place for cleanup code.
- `catch` only runs if its exception type **matches** what was thrown.

#### MCQ Review

**Q1. Which of the following is a valid structure?**
- A) `try { }` ❌ — `try` cannot stand alone; requires `catch` or `finally`.
- B) `try { } finally { }` ✅ — Valid. `catch` is not mandatory if `finally` is present.
- C) `catch { } finally { }` ❌ — `catch` and `finally` cannot exist without a preceding `try`.
- D) `finally { } try { }` ❌ — Invalid order; `try` must come first.

**Correct Answer: B**

---

**Q2. If an exception is thrown inside the `try` block and caught by `catch`, does the `finally` block run?**
- A) No — `finally` only runs if no exception occurs ❌
- B) Yes — `finally` always runs regardless ✅
- C) Only if you explicitly call it ❌ — `finally` is not a method; it cannot be called.
- D) Only if the exception is an `ArithmeticException` ❌ — `finally` is type-agnostic.

**Correct Answer: B**

---

**Q3. What will this code print?**
```java
try {
    System.out.println("A");
    int x = 5 / 0;
    System.out.println("B");
} catch (ArithmeticException e) {
    System.out.println("C");
} finally {
    System.out.println("D");
}
```
- A) A, B, C, D ❌ — `"B"` is after the throw; it is skipped.
- B) A, C, D ✅ — `"A"` prints, exception is thrown, `"B"` is skipped, `catch` prints `"C"`, `finally` prints `"D"`.
- C) A, D ❌ — `catch` would also run since the exception matches.
- D) A, C ❌ — `finally` always runs; `"D"` cannot be skipped.

**Correct Answer: B**

---

### 2.2 try-with-resources

#### Concept Explained
Some objects hold **external resources** — file handles, database connections, network sockets — that must be explicitly closed after use. Failing to close them causes resource leaks, which can exhaust system limits over time.

Before Java 7, developers had to close resources manually in a `finally` block, which was verbose and easy to get wrong (especially when the constructor itself could throw). `try-with-resources` (introduced in Java 7) solves this by **automatically closing** the resource when the `try` block finishes — whether it completed normally or threw an exception.

The only requirement: the resource class must implement the `AutoCloseable` interface (or its sub-interface `Closeable`).

#### Syntax Rules
- The resource is declared **inside parentheses** immediately after the `try` keyword.
- Multiple resources can be declared, separated by semicolons `;`.
- Resources are closed in **reverse order** of declaration (last declared, first closed).
- `catch` and `finally` blocks are **optional** — the resource still closes automatically without them.
- The resource variable is **scoped to the `try` block** — it is not accessible after the closing brace.
- Only classes implementing `AutoCloseable` (or `Closeable`) are valid as resources.

#### Code Example (Working)

```java
import java.io.*;

public class Main {
    public static void main(String[] args) {

        // BufferedReader implements AutoCloseable — valid as a resource
        try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
            System.out.println(br.readLine());
        } catch (IOException e) {
            System.out.println("Caught: " + e.getMessage());
        }
        // br is automatically closed here — no finally needed

    }
}
```

**Multiple resources:**

```java
try (
    FileInputStream in  = new FileInputStream("input.txt");
    FileOutputStream out = new FileOutputStream("output.txt")
) {
    // use both
    // out is closed first, then in (reverse order)
}
```

#### Code Example (Broken)

```java
public class Main {
    public static void main(String[] args) {

        try (String text = new String("hello")) {  // ❌ COMPILE ERROR
            System.out.println(text);
        }

    }
}
```

**Error produced:**
> `incompatible types: String cannot be converted to AutoCloseable`

**Why it happens:**
`String` does not implement `AutoCloseable`. The compiler requires that every resource declared in a `try-with-resources` header implements `AutoCloseable` (or `Closeable`). Since `String` has no `close()` method, it cannot be managed this way.

**Fix:** Only use classes that implement `AutoCloseable` — such as `BufferedReader`, `FileInputStream`, `Connection`, `PreparedStatement`, etc.

#### Key Takeaways
- A class must implement `AutoCloseable` to be usable in `try-with-resources`.
- Resources close **automatically** at the end of the `try` block — no `finally` required.
- Multiple resources close in **reverse order** of declaration.
- `try-with-resources` replaces the old pattern of manually closing in `finally`, and is less error-prone.

#### MCQ Review

**Q1. What interface must a class implement to be used in a `try-with-resources` statement?**
- A) `Serializable` ❌ — unrelated to resource management.
- B) `Closeable` ❌ — partially correct but incomplete.
- C) `AutoCloseable` ❌ — partially correct but incomplete.
- D) Both B and C are valid answers ✅ — `Closeable` is a sub-interface of `AutoCloseable`; both qualify.

**Correct Answer: D**

---

**Q2. When exactly is the resource closed in a `try-with-resources` block?**
- A) Only if no exception is thrown ❌ — the resource closes regardless of exception.
- B) Only if the `catch` block is present ❌ — `catch` is optional and unrelated to close timing.
- C) Automatically when the `try` block exits, regardless of exception ✅
- D) Only when garbage collection runs ❌ — closing is deterministic, not GC-dependent.

**Correct Answer: C**

---

**Q3. Given this code, in what order are the resources closed?**
```java
try (
    FileInputStream a = new FileInputStream("a.txt");
    FileInputStream b = new FileInputStream("b.txt");
    FileInputStream c = new FileInputStream("c.txt")
) {
    // do work
}
```
- A) a → b → c ❌ — this is declaration order, not close order.
- B) c → b → a ✅ — resources close in reverse declaration order (stack-like behaviour).
- C) All closed simultaneously ❌ — Java closes them sequentially, one at a time.
- D) The order is undefined ❌ — the JLS specifies reverse declaration order.

**Correct Answer: B**

---

### 2.3 multi-catch

#### Concept Explained
Before Java 7, handling multiple exception types from a single `try` block required writing a separate `catch` block for each — even when the handling logic was identical. This produced duplicated code that was harder to maintain.

`multi-catch` (introduced in Java 7) allows you to catch multiple exception types in a **single `catch` block** using the `|` (pipe) operator, as long as the handling logic is the same for all of them.

#### Syntax Rules
- Exception types are separated by the `|` operator: `catch (TypeA | TypeB e)`.
- There is **one variable name** for the entire multi-catch clause.
- That variable is **implicitly `final`** — you cannot reassign it inside the block.
- You **cannot** include two exception types that have an inheritance relationship (e.g., `Exception | IOException` is illegal because `IOException` is already a subtype of `Exception`).
- Additional `catch` blocks (including regular single-type ones) can still follow a multi-catch.

#### Code Example (Working)

```java
import java.io.*;
import java.sql.*;

public class Main {
    public static void main(String[] args) {

        try {
            if (args.length == 0) throw new IOException("IO failed");
            else                  throw new SQLException("SQL failed");
        } catch (IOException | SQLException e) {
            // handles either exception type the same way
            System.out.println("Caught: " + e.getMessage());
        }

    }
}
```

#### Code Example (Broken)

```java
import java.io.*;

public class Main {
    public static void main(String[] args) {

        try {
            throw new FileNotFoundException("missing");
        } catch (IOException | FileNotFoundException e) {  // ❌ COMPILE ERROR
            System.out.println(e.getMessage());
        }

    }
}
```

**Error produced:**
> `Alternatives in a multi-catch statement cannot be related by subclassing`

**Why it happens:**
`FileNotFoundException` is a **subclass** of `IOException`. Including both is redundant — `IOException` already covers all `FileNotFoundException` instances. Java's compiler rejects this union to prevent ambiguity and unnecessary code.

**Fix:** Remove the subtype (`FileNotFoundException`) and keep only the parent (`IOException`), or separate them into individual `catch` blocks if you need different handling for each.

#### Key Takeaways
- Use `|` to separate exception types in a multi-catch; use only **one variable name**.
- The caught variable is **implicitly final** — reassigning it is a compile error.
- No two types in a multi-catch can have a **parent-child (inheritance) relationship**.
- Multi-catch is a readability and DRY (Don't Repeat Yourself) improvement — use it when handling logic is identical for multiple exception types.

#### MCQ Review

**Q1. Which of the following is a valid multi-catch statement?**
- A) `catch (IOException e | SQLException e)` ❌ — declares `e` twice; only one variable name allowed.
- B) `catch (IOException | SQLException e)` ✅ — correct syntax: types separated by `|`, one variable.
- C) `catch (IOException, SQLException e)` ❌ — comma is not the correct separator; must use `|`.
- D) `catch (IOException | SQLException)` ❌ — missing the variable name entirely.

**Correct Answer: B**

---

**Q2. Why is the following multi-catch illegal?**
```java
catch (Exception | IOException e)
```
- A) `Exception` is not a checked exception ❌ — `Exception` is the parent of all checked exceptions.
- B) `IOException` is a subtype of `Exception`, making the union redundant ✅ — Java disallows subtype relationships in multi-catch.
- C) You cannot use abstract classes in multi-catch ❌ — this is not a Java rule.
- D) The pipe `|` operator is not valid here ❌ — `|` is valid; the issue is the inheritance relationship.

**Correct Answer: B**

---

**Q3. What happens if you try to reassign the caught variable inside a multi-catch block?**
```java
catch (IOException | SQLException e) {
    e = new IOException("new");  // ?
}
```
- A) It works fine — the variable behaves normally ❌
- B) It throws a `RuntimeException` ❌ — this is a compile-time issue, not a runtime one.
- C) It causes a compile error — the variable is implicitly final ✅
- D) It silently ignores the reassignment ❌ — Java does not silently ignore this; it is a compile error.

**Correct Answer: C**

---

### 2.4 Custom Exceptions

#### Concept Explained
Java's built-in exceptions are general-purpose. In real applications, you often need exceptions that carry **domain-specific meaning** — something like `InsufficientBalanceException` or `InvalidAgeException` — that clearly communicates what went wrong in the context of your business logic.

Custom exceptions also allow you to:
- Carry **additional data** beyond a message string (e.g., the invalid value that caused the error)
- Distinguish your application's errors from generic Java library errors
- Give callers the ability to catch and handle your specific errors separately

You create a custom exception by **extending** either `Exception` (for a checked exception) or `RuntimeException` (for an unchecked exception).

#### Syntax Rules
- Extend `Exception` to create a **checked** custom exception — the compiler forces callers to handle or declare it.
- Extend `RuntimeException` to create an **unchecked** custom exception — handling is optional.
- Always call `super(message)` in the constructor to pass the message to the parent class — this is what `getMessage()` returns.
- A method that throws a checked custom exception **must declare it** with `throws ExceptionName` in its signature.
- A method that throws an unchecked custom exception does **not** need a `throws` declaration (though adding one for documentation is acceptable).
- You can add extra fields to carry additional context about the error.

#### Code Example (Working)

```java
// Custom checked exception definition
public class InsufficientBalanceException extends Exception {
    private double amount;

    public InsufficientBalanceException(double amount) {
        super("Insufficient balance. Attempted to withdraw: " + amount); // passes message up
        this.amount = amount;
    }

    public double getAmount() {
        return amount;  // caller can retrieve the bad value
    }
}

// Using it
public class BankAccount {
    private double balance = 100.0;

    // checked exception — must be declared with 'throws'
    public void withdraw(double amount) throws InsufficientBalanceException {
        if (amount > balance) {
            throw new InsufficientBalanceException(amount);
        }
        balance -= amount;
    }

    public static void main(String[] args) {
        BankAccount account = new BankAccount();
        try {
            account.withdraw(200.0);
        } catch (InsufficientBalanceException e) {
            System.out.println("Caught: " + e.getMessage());
            System.out.println("Attempted amount: " + e.getAmount());
        }
    }
}
```

**Output:**
```
Caught: Insufficient balance. Attempted to withdraw: 200.0
Attempted amount: 200.0
```

#### Code Example (Broken)

```java
public class InvalidAgeException extends Exception {
    public InvalidAgeException(String message) {
        // super(message) is NOT called  ❌ silent bug
    }
}

public class Main {
    public static void main(String[] args) {
        try {
            throw new InvalidAgeException("Age cannot be negative");
        } catch (InvalidAgeException e) {
            System.out.println(e.getMessage());  // prints: null
        }
    }
}
```

**Error produced:**
No compile error. The output is:
```
null
```

**Why it happens:**
`super(message)` was not called. The message string is passed to the constructor but never forwarded to the parent `Exception` class, which is the one that stores it. `getMessage()` retrieves the value from the parent — which was never set — so it returns `null`. This is a **silent logic bug**, making it particularly dangerous.

**Fix:** Always call `super(message)` in your custom exception constructor.

#### Key Takeaways
- Extend `Exception` for checked custom exceptions; extend `RuntimeException` for unchecked.
- **Always call `super(message)`** — without it, `getMessage()` returns `null` with no compile warning.
- Checked custom exceptions must be declared with `throws` in the method signature.
- Custom exceptions can carry extra fields, giving callers richer information about the error.

#### MCQ Review

**Q1. You want to create a custom exception that the caller is NOT forced to handle. Which class should you extend?**
- A) `Exception` ❌ — this produces a checked exception, which callers must handle or declare.
- B) `Throwable` ❌ — extending `Throwable` directly is not recommended practice in application code.
- C) `RuntimeException` ✅ — unchecked; the compiler does not force callers to handle it.
- D) `Error` ❌ — `Error` is reserved for JVM-level failures (e.g., `OutOfMemoryError`), not application logic.

**Correct Answer: C**

---

**Q2. What is the purpose of calling `super(message)` inside a custom exception constructor?**
- A) It calls the `main` method of the parent class ❌ — `super()` calls the parent constructor, not `main`.
- B) It passes the error message to the parent class so `getMessage()` works correctly ✅
- C) It automatically logs the exception to the console ❌ — no automatic logging occurs.
- D) It is optional and has no effect ❌ — skipping it causes `getMessage()` to return `null`.

**Correct Answer: B**

---

**Q3. Which of the following method signatures is correct for a method that throws a checked custom exception called `InvalidAgeException`?**
- A) `public void setAge(int age)` ❌ — no `throws` declaration; the compiler will reject this for a checked exception.
- B) `public void setAge(int age) throws RuntimeException` ❌ — `InvalidAgeException` extends `Exception`, not `RuntimeException`; wrong declaration.
- C) `public void setAge(int age) throws InvalidAgeException` ✅ — correct; declares the exact checked exception type.
- D) `public void setAge(int age) catch InvalidAgeException` ❌ — `catch` is not valid in a method signature; it belongs in a method body.

**Correct Answer: C**

---

## 3. Important APIs & Methods

---

### `java.lang.Throwable`
- **Purpose:** The root class of all errors and exceptions in Java. Both `Error` and `Exception` extend it. Provides the core methods used on any caught exception.
- **Usage Example:**
  ```java
  catch (Exception e) {
      System.out.println(e.getMessage());    // human-readable message
      e.printStackTrace();                   // full stack trace to stderr
  }
  ```
- **Common Pitfall:** Calling `e.toString()` instead of `e.getMessage()` — `toString()` includes the class name prefix (e.g., `java.lang.ArithmeticException: / by zero`), which is rarely what you want in a user-facing message.

---

### `java.lang.Exception`
- **Purpose:** The base class for all **checked** exceptions. Extend this when you want the compiler to force callers to handle your exception.
- **Usage Example:**
  ```java
  public class AppException extends Exception {
      public AppException(String message) {
          super(message);
      }
  }
  ```
- **Common Pitfall:** Forgetting to call `super(message)` in the subclass constructor, causing `getMessage()` to return `null`.

---

### `java.lang.RuntimeException`
- **Purpose:** The base class for all **unchecked** exceptions. Extend this when handling is optional and enforcement would be unnecessarily burdensome.
- **Usage Example:**
  ```java
  public class InvalidInputException extends RuntimeException {
      public InvalidInputException(String message) {
          super(message);
      }
  }
  ```
- **Common Pitfall:** Overusing `RuntimeException` to bypass checked exception rules, which can leave callers unaware of possible failures.

---

### `java.lang.AutoCloseable` (interface)
- **Purpose:** Marks a class as a resource that can be automatically closed by `try-with-resources`. Any class that holds an external resource should implement this.
- **Usage Example:**
  ```java
  public class MyResource implements AutoCloseable {
      @Override
      public void close() {
          System.out.println("Resource closed.");
      }
  }

  try (MyResource r = new MyResource()) {
      // use r
  }
  // close() is called automatically
  ```
- **Common Pitfall:** Implementing `AutoCloseable` but throwing a checked exception from `close()` — this forces callers to handle it even when closing, which is often surprising. Prefer making `close()` silent or log-only.

---

### `java.io.Closeable` (interface)
- **Purpose:** A sub-interface of `AutoCloseable` used specifically by I/O classes. Its `close()` method is declared to throw `IOException`. All standard I/O streams implement this.
- **Usage Example:**
  ```java
  try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
      System.out.println(br.readLine());
  } catch (IOException e) {
      e.printStackTrace();
  }
  ```
- **Common Pitfall:** Assuming `Closeable` and `AutoCloseable` are the same — they are compatible but not identical. `AutoCloseable.close()` can throw any `Exception`; `Closeable.close()` is restricted to `IOException`.

---

### `java.lang.Throwable#getMessage()`
- **Purpose:** Returns the detail message string set when the exception was constructed.
- **Usage Example:**
  ```java
  catch (ArithmeticException e) {
      System.out.println(e.getMessage()); // "/ by zero"
  }
  ```
- **Common Pitfall:** Returns `null` if no message was passed to the constructor — always pass a meaningful message string.

---

### `java.lang.Throwable#getCause()`
- **Purpose:** Returns the underlying cause of this exception (the exception that caused this one to be thrown), or `null` if none. Used for **exception chaining**. ⚠️ Not covered in session — included for completeness.
- **Usage Example:**
  ```java
  catch (Exception e) {
      Throwable cause = e.getCause();
      if (cause != null) System.out.println("Caused by: " + cause.getMessage());
  }
  ```
- **Common Pitfall:** Not setting the cause when wrapping exceptions — always pass the original exception to `super(message, cause)` so the root cause is not lost.

---

### `java.lang.Throwable#printStackTrace()`
- **Purpose:** Prints the exception class, message, and full call stack to `System.err`. Useful for debugging.
- **Usage Example:**
  ```java
  catch (Exception e) {
      e.printStackTrace();
  }
  ```
- **Common Pitfall:** Using `printStackTrace()` in production code — it writes to `stderr` and is not structured. Use a logging framework (e.g., SLF4J, Log4j) instead.

---

### Exception chaining via `super(message, cause)` ⚠️ Not covered in session — included for completeness.
- **Purpose:** When catching one exception and throwing another (wrapping), pass the original as the `cause` so the full diagnostic chain is preserved.
- **Usage Example:**
  ```java
  catch (IOException e) {
      throw new AppException("File processing failed", e); // e is the cause
  }
  ```
- **Common Pitfall:** Wrapping exceptions without passing the original cause — this swallows the root error and makes debugging much harder.

---

### `java.lang.Throwable#getStackTrace()` ⚠️ Not covered in session — included for completeness.
- **Purpose:** Returns an array of `StackTraceElement` objects representing the call stack at the point the exception was thrown. Useful for programmatic stack trace inspection.
- **Usage Example:**
  ```java
  catch (Exception e) {
      for (StackTraceElement element : e.getStackTrace()) {
          System.out.println(element);
      }
  }
  ```
- **Common Pitfall:** Confusing this with `printStackTrace()` — `getStackTrace()` returns data for programmatic use; `printStackTrace()` prints it directly to stderr.

---

## 4. Common Mistakes & Pitfalls

| # | Mistake | Why it's a problem | How to avoid it |
|---|---|---|---|
| 1 | Writing `try { }` with no `catch` or `finally` | Compile error | Always follow `try` with at least `catch` or `finally` |
| 2 | Assuming `finally` won't run after `return` | `finally` runs even after `return` inside `try` | Do not rely on `return` to skip `finally` |
| 3 | Using a class that doesn't implement `AutoCloseable` in `try-with-resources` | Compile error | Only use `AutoCloseable`/`Closeable` implementations |
| 4 | Assuming resources close in declaration order | They close in **reverse** order | Remember: last opened, first closed |
| 5 | Including a subtype alongside its parent in a multi-catch | Compile error: alternatives cannot be related by subclassing | Remove the subtype; the parent already covers it |
| 6 | Trying to reassign the variable in a multi-catch block | Compile error: variable is implicitly final | Treat the multi-catch variable as read-only |
| 7 | Forgetting `super(message)` in a custom exception constructor | `getMessage()` returns `null` — a silent bug with no compile warning | Always call `super(message)` as the first constructor statement |
| 8 | Not declaring `throws ExceptionName` for a checked custom exception | Compile error at the call site | Add `throws YourException` to the method signature |
| 9 | Extending `Error` for a custom application exception | `Error` is for JVM-level failures; callers will not expect it | Extend `Exception` or `RuntimeException` instead |
| 10 | Using `catch (Exception e)` to catch everything silently | Swallows exceptions you didn't intend to handle | Catch only the specific types you know how to handle |

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| `try/catch/finally` | Intercept runtime exceptions and guarantee cleanup code runs | `try { } catch (Type e) { } finally { }` | Code after a throw in `try` is skipped; `finally` always runs |
| `try-with-resources` | Automatically close `AutoCloseable` resources | `try (Resource r = new Resource()) { }` | Class must implement `AutoCloseable`; multiple resources close in reverse order |
| `multi-catch` | Handle multiple exception types without duplicating code | `catch (TypeA \| TypeB e)` | Types cannot have inheritance relationship; variable is implicitly final |
| Custom exceptions | Create domain-specific, meaningful exception types | `class MyEx extends Exception { super(message); }` | Always call `super(message)`; declare `throws` for checked exceptions |

---

## 6. Revision Checklist

Use this before an exam or interview to self-assess your understanding.

### try/catch/finally
- [ ] I can explain what `try`, `catch`, and `finally` each do.
- [ ] I know that `try` cannot stand alone — it must have `catch`, `finally`, or both.
- [ ] I understand that code in `try` after a thrown exception is skipped.
- [ ] I know that `finally` always runs, including after a `return` statement.
- [ ] I can write a working `try/catch/finally` block from memory.
- [ ] I can identify the compile error when `try` is not followed by `catch` or `finally`.

### try-with-resources
- [ ] I can explain why `try-with-resources` exists and what problem it solves.
- [ ] I know that a class must implement `AutoCloseable` (or `Closeable`) to be used as a resource.
- [ ] I understand that resources are closed automatically at the end of the `try` block.
- [ ] I know that multiple resources close in **reverse order** of declaration.
- [ ] I can write a `try-with-resources` block with multiple resources.
- [ ] I know the compile error produced when using a non-`AutoCloseable` class as a resource.

### multi-catch
- [ ] I can explain what multi-catch is and why it was introduced.
- [ ] I know the correct syntax: `catch (TypeA | TypeB e)` with one variable name.
- [ ] I know that the caught variable in a multi-catch is **implicitly final**.
- [ ] I understand why two exception types with an inheritance relationship cannot appear in the same multi-catch.
- [ ] I can identify the compile error produced by related types in a multi-catch.

### Custom Exceptions
- [ ] I can explain the difference between extending `Exception` and `RuntimeException`.
- [ ] I know that a checked custom exception requires `throws` in the method signature.
- [ ] I always call `super(message)` and understand why omitting it causes `getMessage()` to return `null`.
- [ ] I can write a custom checked exception class with an extra field from memory.
- [ ] I understand that the missing `super(message)` bug is silent — no compile error, just wrong runtime behaviour.
- [ ] I can correctly use `throw new MyException(...)` inside a method.
