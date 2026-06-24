# Additional Essentials – Java Learning Material

---

## 1. Overview

### What This Topic Is and Why It Exists

This section covers two practical pillars of professional Java development that go beyond core language syntax:

1. **Java Logging API** — A built-in framework (`java.util.logging`) for recording application events with severity levels, replacing raw `System.out.println` calls with controllable, structured output.
2. **Built-in Annotations** — Metadata markers that communicate intent to the compiler, the JVM, or other developers. Java provides several standard annotations that enforce correctness, signal design decisions, and suppress known noise.

### Where It Fits in the Bigger Picture

These are **cross-cutting concerns** — they apply regardless of what kind of Java application you are building. Logging and annotations appear in every production codebase. Understanding them is essential before moving into frameworks like Spring or Jakarta EE, which rely heavily on annotation-driven configuration.

---

## 2. Sub-topics

---

### 2.1 Java Logging API Basics

#### Concept Explained

The Java Logging API (`java.util.logging`) is a built-in framework for recording messages about application behaviour — errors, warnings, informational events, and debug details. It exists as a structured alternative to `System.out.println`, which has no severity distinction, cannot be toggled without code changes, and produces no contextual metadata.

The API revolves around four core abstractions:
- **`Logger`** — the object you call to write log messages
- **`Level`** — defines the severity of a message
- **`Handler`** — determines where output goes (console, file, etc.)
- **`Formatter`** — determines how output is formatted

Log levels in order from highest to lowest severity:
```
SEVERE → WARNING → INFO → CONFIG → FINE → FINER → FINEST
```
By default, only `INFO` and above are displayed.

#### Syntax Rules

1. Always obtain a `Logger` via the factory method `Logger.getLogger(name)` — the constructor is `protected` and cannot be called directly.
2. Name the logger after the class using `ClassName.class.getName()`.
3. Declare the logger `private static final` — one per class, shared across all instances.
4. Use `logger.log(Level.X, "msg {0}", param)` instead of string concatenation — the string is only built if the level is active.
5. To see `FINE` and below, explicitly call `logger.setLevel(Level.FINE)`.
6. `System.out.println` prints always; the Logging API only outputs messages at or above the active level.

#### Code Example (Working)

```java
import java.util.logging.Logger;
import java.util.logging.Level;

public class AppDemo {

    // Best practice: one Logger per class, named after the class
    private static final Logger logger = Logger.getLogger(AppDemo.class.getName());

    public static void main(String[] args) {

        logger.info("Application started");                          // INFO level
        logger.warning("Low memory detected");                       // WARNING level
        logger.severe("Database connection failed");                 // SEVERE level

        // For FINE and below, you may need to set the level explicitly
        logger.setLevel(Level.FINE);
        logger.fine("This is a fine-grained debug message");        // FINE level

        // Logging with parameters (preferred over string concatenation)
        String user = "Alice";
        logger.log(Level.INFO, "User logged in: {0}", user);
    }
}
```

#### Code Example (Broken)

```java
import java.util.logging.Logger;

public class BrokenLogger {

    // ❌ WRONG: Using a hardcoded arbitrary string unrelated to the class
    private Logger logger = new Logger("myLogger"); // Does not compile!

    public static void main(String[] args) {
        logger.info("Starting...");
    }
}
```

**Error 1:** `new Logger("myLogger")`
`Logger`'s constructor is `protected` — it cannot be instantiated directly. You must use `Logger.getLogger(...)`.
```
error: Logger() has protected access in Logger
```

**Error 2:** `logger` accessed in `static` context
`logger` is an instance field. It cannot be referenced from the `static` `main` method without an object.
```
error: non-static variable logger cannot be referenced from a static context
```

#### Key Takeaways

- Never use `new Logger(...)` — always use `Logger.getLogger(ClassName.class.getName())`.
- By default, only `INFO`, `WARNING`, and `SEVERE` are visible; `FINE` and below require explicit level configuration.
- Prefer parameterised log calls (`{0}`) over string concatenation to avoid unnecessary object creation when the level is inactive.
- `@Deprecated` warnings in the build log can be silenced with `@SuppressWarnings("deprecation")` when the deprecated call is intentional.

#### MCQ Review

**Q1.** What is the correct way to obtain a `Logger` instance in Java?
- A) `new Logger("MyClass")` ❌ — constructor is `protected`; cannot be called directly
- **B) `Logger.getLogger(MyClass.class.getName())` ✅ — correct factory method**
- C) `Logger.createLogger(MyClass.class)` ❌ — method does not exist
- D) `LogManager.newLogger("MyClass")` ❌ — method does not exist

---

**Q2.** By default, which log level will NOT be visible in console output?
- A) `INFO` ❌ — visible by default
- B) `WARNING` ❌ — visible by default
- C) `SEVERE` ❌ — visible by default
- **D) `FINE` ✅ — below the default threshold of INFO; requires explicit level change**

---

**Q3.** Which is the preferred way to log a message with a variable?
- A) `logger.info("User: " + userName)` ❌ — string is always built, even if level is inactive
- **B) `logger.log(Level.INFO, "User: {0}", userName)` ✅ — string only built if level is active**
- C) `Logger.print("User: " + userName)` ❌ — `Logger` has no static `print` method
- D) `logger.severe(userName.toString())` ❌ — wrong level and no message context

---

### 2.2 @Override

#### Concept Explained

`@Override` is a built-in Java annotation placed above a method to declare intent: "this method overrides a method from a parent class or implements a method from an interface." When this annotation is present, the compiler verifies the claim. If no matching method exists in the parent or interface, a compile-time error is thrown immediately.

Without `@Override`, a typo in a method name is silently treated as a brand-new method — the override never happens, the bug is invisible, and the parent's original behaviour remains active at runtime.

#### Syntax Rules

1. Place `@Override` directly above the method — nothing between the annotation and the method signature.
2. The method name, parameter types, and parameter order must **exactly** match the parent or interface.
3. Return type must be the same or a **covariant subtype** (a subclass of the parent's return type).
4. Cannot be used on constructors — constructors are never inherited.
5. The annotation is **optional** but strongly recommended whenever overriding is intended.
6. Valid for both class inheritance (`extends`) and interface implementation (`implements`).
7. Does **not** apply to `static` methods — static methods are *hidden*, not overridden.
8. Does **not** apply to `private` methods — private methods are not visible to subclasses.

#### Code Example (Working)

```java
class Animal {
    public String speak() {
        return "...";
    }
}

class Dog extends Animal {

    @Override                        // ← placed directly above the method
    public String speak() {          // must match parent's signature exactly
        return "Woof!";
    }
}

// Also valid when implementing an interface method
interface Greetable {
    String greet();
}

class Person implements Greetable {

    @Override
    public String greet() {          // implementing interface method
        return "Hello!";
    }
}
```

#### Code Example (Broken)

```java
class Shape {
    public double area() {
        return 0.0;
    }
}

class Circle extends Shape {

    private double radius;

    Circle(double radius) {
        this.radius = radius;
    }

    @Override
    public double Area() {       // ❌ Capital 'A' — does not match parent's area()
        return Math.PI * radius * radius;
    }
}
```

**Error:** `Area()` does not match `area()` in the parent class. Because `@Override` is present, the compiler throws:
```
error: method does not override or implement a method from a supertype
```
Without `@Override`, this would compile silently — `Area()` would be a new unrelated method and `area()` would still return `0.0` when called polymorphically.

#### Key Takeaways

- `@Override` converts a silent runtime bug (wrong method name) into an immediate compile-time error.
- Java uses **dynamic dispatch** — the actual object type at runtime determines which method runs, not the reference type.
- The annotation is optional but is considered best practice whenever overriding is intended.
- Static methods and private methods cannot be annotated with `@Override`.

#### MCQ Review

**Q1.** What happens if you misspell an overriding method name and do NOT use `@Override`?
- A) The compiler throws an error immediately ❌ — no annotation, no check
- B) The JVM throws an exception at runtime ❌ — no exception; the parent method silently runs instead
- **C) Java silently treats it as a new method — no error ✅ — this is the exact problem @Override solves**
- D) Java automatically corrects the spelling ❌ — Java does not auto-correct method names

---

**Q2.** Which of the following is a valid use of `@Override`?
- A) On a constructor that calls the parent constructor ❌ — constructors are never inherited
- **B) On a method that implements an interface method ✅ — fully valid**
- C) On a static method in a child class ❌ — static methods are hidden, not overridden
- D) On a private method in a child class ❌ — private methods are not visible to subclasses

---

**Q3.** What is the output?
```java
class Vehicle {
    public String type() { return "Vehicle"; }
}
class Car extends Vehicle {
    public String type() { return "Car"; }  // No @Override
}
public class Main {
    public static void main(String[] args) {
        Vehicle v = new Car();
        System.out.println(v.type());
    }
}
```
- A) `Vehicle` ❌ — the reference type does not determine which method runs
- **B) `Car` ✅ — dynamic dispatch uses the actual object type (Car) at runtime**
- C) Compile-time error ❌ — absence of @Override is not an error
- D) Runtime exception ❌ — no exception; override works correctly even without the annotation

---

### 2.3 @FunctionalInterface

#### Concept Explained

A **functional interface** is an interface with exactly one abstract method. This matters because Java's lambda expressions and method references can only be used where a functional interface is expected — the lambda provides the body for that single abstract method.

`@FunctionalInterface` enforces this constraint at compile time. Without it, nothing prevents a developer from accidentally adding a second abstract method to an interface intended for lambdas, silently breaking every lambda that targets it.

Important: only **abstract** methods count toward the "exactly one" rule. An interface annotated with `@FunctionalInterface` may additionally have:
- Any number of `default` methods (have a body — not abstract)
- Any number of `static` methods (have a body — not abstract)
- Abstract methods from `java.lang.Object` (e.g., `equals`, `toString`) — these are always provided by every object and do not count

#### Syntax Rules

1. The interface must have **exactly one abstract method** — no more, no less.
2. `default` and `static` methods do not count toward the abstract method limit.
3. Methods inherited from `java.lang.Object` do not count toward the abstract method limit.
4. The annotation is **optional** — an interface with one abstract method works with lambdas even without it.
5. Adding a second abstract method to a `@FunctionalInterface` is an immediate compile-time error.
6. Lambda expressions and method references are only valid where a functional interface is expected.

#### Code Example (Working)

```java
@FunctionalInterface
interface Transformer {
    String transform(String input);   // ← the ONE abstract method

    // These are allowed — they don't count as abstract methods
    default String transformAndLog(String input) {
        System.out.println("Transforming: " + input);
        return transform(input);
    }

    static Transformer identity() {
        return input -> input;        // lambda returning input unchanged
    }
}

public class Main {
    public static void main(String[] args) {

        // Lambda provides the body for the one abstract method
        Transformer upper = input -> input.toUpperCase();
        System.out.println(upper.transform("hello"));   // Output: HELLO

        // Method reference — also valid
        Transformer trimmer = String::trim;
        System.out.println(trimmer.transform("  hi  ")); // Output: hi
    }
}
```

#### Code Example (Broken)

```java
@FunctionalInterface
interface Processor {
    void process(String data);      // first abstract method

    void validate(String data);     // ❌ second abstract method
}
```

**Error:** Two abstract methods violate the functional interface contract:
```
error: Unexpected @FunctionalInterface annotation
Processor is not a functional interface
    multiple non-overriding abstract methods found in interface Processor
```

#### Key Takeaways

- `@FunctionalInterface` enforces at compile time that an interface has exactly one abstract method.
- `default` and `static` methods are explicitly allowed and do not break the rule.
- The annotation is optional — but without it, accidental addition of a second abstract method will compile silently and break all lambdas at their call sites.
- Java's own built-in functional interfaces (`Runnable`, `Comparator`, `Predicate`, `Function`, etc.) are all marked with `@FunctionalInterface`.

#### MCQ Review

**Q1.** Which would cause a compile-time error when marked with `@FunctionalInterface`?
- A) Interface with one abstract method + one `default` method ❌ — `default` methods don't count
- **B) Interface with two abstract methods ✅ — violates the single abstract method rule**
- C) Interface with one abstract method + one `static` method ❌ — `static` methods don't count
- D) Interface with one abstract method + `toString()` ❌ — `Object` methods don't count

---

**Q2.** What is the output?
```java
@FunctionalInterface
interface Multiplier {
    int multiply(int a, int b);
}
public class Main {
    public static void main(String[] args) {
        Multiplier m = (a, b) -> a * b;
        System.out.println(m.multiply(3, 4));
    }
}
```
- A) Compile-time error — lambdas cannot take two parameters ❌ — lambdas can take any number of parameters matching the abstract method
- B) `7` ❌ — `3 + 4`, not `3 * 4`
- **C) `12` ✅ — `3 * 4 = 12`**
- D) Runtime exception ❌ — no exception; lambda executes correctly

---

**Q3.** Which statement about `@FunctionalInterface` is true?
- A) An interface annotated with it cannot have any `default` methods ❌ — `default` methods are explicitly allowed
- B) It is required for an interface to be used with a lambda expression ❌ — the annotation is optional
- **C) It guarantees exactly one abstract method at compile time ✅ — this is its sole purpose**
- D) It prevents the interface from being implemented by a class ❌ — a class can still implement it normally

---

### 2.4 @Deprecated

#### Concept Explained

`@Deprecated` marks a method, class, constructor, or field as **no longer recommended for use**. It is used when a better alternative exists, when the element has a known flaw, or when it is scheduled for removal in a future version.

Because deleting old code immediately would break all existing users, `@Deprecated` provides a migration signal without forcing an immediate break. When you call a deprecated element, the compiler issues a **warning** — not an error. The code still compiles and runs.

Since Java 9, the annotation accepts two optional elements:
- `since` — the version in which it was deprecated
- `forRemoval = true` — signals the element **will** be deleted in a future release (stronger warning)

The annotation should always be paired with a Javadoc `@deprecated` tag (lowercase) explaining why and pointing to the replacement — the annotation alone gives no guidance to the developer.

#### Syntax Rules

1. Place `@Deprecated` directly above the element (method, class, constructor, or field).
2. Always pair with a Javadoc `@deprecated` tag explaining the reason and pointing to the alternative.
3. `since` — optional string, states the version that deprecated it.
4. `forRemoval = true` — optional, signals planned deletion; produces a stronger warning.
5. Deprecated code **still compiles and runs** — it is a warning, not an error.
6. `@Deprecated` (annotation) communicates to the compiler/IDE; `@deprecated` (Javadoc tag) communicates to the developer.

#### Code Example (Working)

```java
public class PaymentProcessor {

    /**
     * @deprecated Use {@link #processPayment(String, double, String)} instead.
     */
    @Deprecated(since = "2.0", forRemoval = true)   // since and forRemoval added in Java 9
    public void processPayment(String account, double amount) {
        System.out.println("Old payment flow");
    }

    // The recommended replacement
    public void processPayment(String account, double amount, String currency) {
        System.out.println("New payment flow with currency: " + currency);
    }
}

public class Main {
    public static void main(String[] args) {
        PaymentProcessor pp = new PaymentProcessor();

        pp.processPayment("ACC001", 100.0);              // ⚠ Compiler warning issued here
        pp.processPayment("ACC001", 100.0, "USD");       // ✅ No warning
    }
}
```

#### Code Example (Broken)

```java
public class Config {

    @Deprecated
    private static String getKey() {
        return "old-key";
    }

    @Deprecated
    public static String fetchConfig() {
        return getKey();     // ❌ calling a deprecated method from within the class
                             //    without suppressing the warning — not a compile error
                             //    but generates a compiler warning unnecessarily
    }
}

public class Main {
    public static void main(String[] args) {
        String value = Config.fetchConfig;   // ❌ Missing parentheses — not a method call
    }
}
```

**Error 1:** `Config.fetchConfig` without `()`
`fetchConfig` is a method, not a field. Missing parentheses cause:
```
error: cannot find symbol
    symbol: variable fetchConfig
```

**Error 2:** Calling a deprecated method inside the same class without `@SuppressWarnings`
Not a hard compile error, but produces an unnecessary warning that clutters build output.

#### Key Takeaways

- `@Deprecated` never blocks compilation or causes a runtime exception — it is purely a warning signal.
- Always pair the annotation with a Javadoc `@deprecated` tag — one talks to the compiler, the other talks to the developer.
- `forRemoval = true` escalates urgency: it signals the element will be deleted, not just discouraged.
- Use `@SuppressWarnings("deprecation")` when you intentionally call a deprecated method and want a clean build log.

#### MCQ Review

**Q1.** What does the compiler do when you call a `@Deprecated` method?
- A) Throws a compile-time error and refuses to build ❌ — deprecated calls always compile
- B) Throws a runtime exception when the method is called ❌ — no runtime exception
- **C) Issues a compile-time warning but still compiles and runs ✅ — warning only**
- D) Silently ignores the deprecated call with no indication ❌ — a warning is always issued

---

**Q2.** Which is the most complete and correct way to deprecate a method?
- A) Add only `@Deprecated` above the method ❌ — gives no guidance to the developer
- B) Add only a `@deprecated` Javadoc tag ❌ — compiler and IDE won't trigger warnings
- **C) Add `@Deprecated` above the method AND a `@deprecated` Javadoc tag with reason and alternative ✅ — complete approach**
- D) Rename the method to `deprecated_methodName()` ❌ — not a Java convention and breaks callers

---

**Q3.** What does `@Deprecated(forRemoval = true)` signal compared to plain `@Deprecated`?
- A) The method is immediately removed and cannot be called ❌ — code still compiles and runs
- **B) The method will be deleted in a future release — a stronger warning than plain `@Deprecated` ✅**
- C) The method is removed only when the caller explicitly opts in ❌ — no such opt-in mechanism exists
- D) It has no practical difference from plain `@Deprecated` ❌ — `forRemoval = true` produces a stronger warning

---

### 2.5 @SuppressWarnings

#### Concept Explained

`@SuppressWarnings` instructs the compiler to silence a specific category of warning for the annotated element. It does not fix the underlying issue — the code remains unchanged. It only prevents the warning from appearing in build output.

It exists to keep build output clean when a warning is **known, intentional, and unavoidable** in a given context. Suppressing all unimportant noise makes genuinely important warnings easier to spot.

Common warning keys:

| Key | Suppresses |
|---|---|
| `"unchecked"` | Unchecked cast / generic type warnings |
| `"deprecation"` | Using deprecated methods or classes |
| `"unused"` | Unused variables, methods, imports |
| `"rawtypes"` | Using raw types instead of parameterized generics |
| `"all"` | All warnings — use sparingly |

#### Syntax Rules

1. Takes a **string** (single warning) or an **array of strings** (multiple warnings): `{"unchecked", "deprecation"}`.
2. Multiple values must use array literal syntax with curly braces `{}` — comma-separated bare values are not valid.
3. Can be applied to: **classes, methods, fields, local variables, and parameters**.
4. Apply at the **smallest possible scope** to avoid hiding unintended warnings.
5. Suppresses warnings for the annotated element **and everything inside it**.
6. Does **not** fix the underlying issue — only hides the warning.
7. An unrecognised warning key (e.g., `"xyz"`) does **not** cause a compile error — the compiler silently ignores it.
8. Never use `"all"` carelessly — it can hide real, actionable problems.

#### Code Example (Working)

```java
import java.util.ArrayList;
import java.util.List;

public class DataMigration {

    // Suppresses a single warning type
    @SuppressWarnings("deprecation")
    public void runLegacyFlow() {
        LegacyService svc = new LegacyService();
        svc.oldMethod();             // deprecated — warning suppressed intentionally
    }

    // Suppresses multiple warning types at once
    @SuppressWarnings({"unchecked", "rawtypes"})
    public List loadRawData() {
        List data = new ArrayList();  // raw type — warning suppressed intentionally
        data.add("record1");
        return data;
    }

    // Applied at class level — suppresses for ALL methods in the class
    @SuppressWarnings("unused")
    private int internalCounter = 0;  // unused field — warning suppressed
}
```

#### Code Example (Broken)

```java
import java.util.List;

public class Report {

    @SuppressWarnings("unused", "deprecation")   // ❌ Wrong syntax for multiple values
    public void generate(List data) {
        System.out.println("Generating...");
    }
}
```

**Error:** Multiple values must be passed as an array literal. Passing them as separate arguments is not valid annotation syntax:
```
error: annotation @SuppressWarnings is not applicable to this context
  — or —
error: annotation takes a single element, not multiple arguments
```

**Fix:**
```java
@SuppressWarnings({"unused", "deprecation"})   // ✅ array literal with {}
```

#### Key Takeaways

- Always apply `@SuppressWarnings` at the **smallest possible scope** — method or field level, not class level.
- Multiple warning keys require array literal syntax: `{"key1", "key2"}`.
- The annotation does not change code behaviour — it only silences the compiler message.
- An unrecognised warning key does not cause a compile error; the compiler ignores it silently.

#### MCQ Review

**Q1.** You are intentionally using a deprecated method in one method. What is the best approach?
- A) Add `@SuppressWarnings("deprecation")` at the top of the file ❌ — too broad; hides warnings in the whole file
- **B) Add `@SuppressWarnings("deprecation")` directly above that specific method ✅ — smallest scope**
- C) Add `@SuppressWarnings("all")` at the class level ❌ — suppresses everything, including real problems
- D) Delete the warning from the build log manually ❌ — not a valid or sustainable approach

---

**Q2.** What is the correct syntax to suppress both `"unchecked"` and `"unused"` warnings?
- A) `@SuppressWarnings("unchecked", "unused")` ❌ — annotation element syntax, not method argument syntax
- B) `@SuppressWarnings("unchecked" + "unused")` ❌ — string concatenation is not valid in annotation values
- **C) `@SuppressWarnings({"unchecked", "unused"})` ✅ — correct array literal syntax**
- D) `@SuppressWarnings(unchecked, unused)` ❌ — values must be quoted strings

---

**Q3.** Which statement about `@SuppressWarnings` is true?
- A) It fixes the underlying code issue that caused the warning ❌ — it only hides the message
- B) It causes a compile-time error if the warning type string is unrecognised ❌ — unrecognised keys are silently ignored
- **C) It hides the specified warning but does not change the code's behaviour ✅ — purely a compiler instruction**
- D) It can only be applied at the method level ❌ — it applies to classes, methods, fields, variables, and parameters

---

### 2.6 @SafeVarargs

#### Concept Explained

**Background — Varargs:**
Varargs (`...`) allow a method to accept a variable number of arguments. Java internally converts them into an array.

**Background — The Problem:**
When varargs are combined with **generics** (e.g., `T... items`), Java cannot fully verify type safety at compile time because of **type erasure** — generic type information is removed at runtime. This creates the risk of **heap pollution**: a variable of a parameterised type holds an object of the wrong type, potentially causing a `ClassCastException` at an entirely different point in the code.

Java warns about this at both the method declaration and every call site:
```
warning: Possible heap pollution from parameterized vararg type T
```

`@SafeVarargs` is a developer's manual promise to the compiler:
> "I have verified this method does not perform any unsafe operations on the varargs parameter. Suppress the heap pollution warning."

A method is safe when it **only reads** from the varargs array and does not write to it, assign it to a variable of a broader type, or return it.

#### Syntax Rules

1. Can only be applied to methods that are **`static`**, **`final`**, or **`private`** (Java 9+) — overridable methods could be unsafely overridden, breaking the guarantee.
2. Only valid on **varargs methods** — applying it to a non-varargs method is a compile error.
3. Suppresses the heap pollution warning both **at the declaration** and **at every call site**.
4. You are making a **manual promise** — if the method is genuinely unsafe, a real `ClassCastException` can occur at runtime. The compiler trusts your annotation.
5. A method that **returns the varargs array** or **assigns it to a variable of a wider type** is genuinely unsafe and must not be annotated with `@SafeVarargs`.

#### Code Example (Working)

```java
import java.util.ArrayList;
import java.util.List;

public class SafeUtil {

    // @SafeVarargs suppresses heap pollution warning
    // This method is safe — it only reads from the varargs array, never writes to it
    @SafeVarargs
    public static <T> List<T> listOf(T... items) {
        List<T> result = new ArrayList<>();
        for (T item : items) {
            result.add(item);        // only reading — safe
        }
        return result;
    }

    public static void main(String[] args) {
        List<String> names = SafeUtil.listOf("Alice", "Bob", "Charlie");
        System.out.println(names);   // Output: [Alice, Bob, Charlie]
    }
}
```

#### Code Example (Broken)

```java
public class Broken {

    @SafeVarargs                          // ❌ applied to a non-static, non-final,
    public <T> void process(T... items) { //    non-private overridable method
        for (T item : items) {
            System.out.println(item);
        }
    }
}
```

**Error:** `process` is a public instance method that is neither `static`, `final`, nor `private`. Java disallows `@SafeVarargs` here because a subclass could override it with an unsafe implementation:
```
error: @SafeVarargs annotation cannot be applied to non-final instance method process(T...)
```

**Fix — Option 1:** Make it `final`:
```java
@SafeVarargs
public final <T> void process(T... items) { ... }
```

**Fix — Option 2:** Make it `static`:
```java
@SafeVarargs
public static <T> void process(T... items) { ... }
```

**Fix — Option 3 (Java 9+):** Make it `private`:
```java
@SafeVarargs
private <T> void process(T... items) { ... }
```

#### Key Takeaways

- `@SafeVarargs` suppresses the heap pollution warning for generic varargs methods at both declaration and call sites.
- It can only be applied to `static`, `final`, or `private` methods — this ensures the safety promise cannot be broken by a subclass override.
- It is a **manual promise** — if the method is actually unsafe (e.g., returns the varargs array), using the annotation can cause a real `ClassCastException` at runtime.
- A method that only reads from the varargs array (iterating, adding to a new collection) is safe to annotate.

#### MCQ Review

**Q1.** Why can `@SafeVarargs` not be applied to a public, non-final instance method?
- A) Public methods cannot use generics ❌ — public methods can use generics freely
- **B) A subclass could override it with an unsafe implementation, breaking the safety guarantee ✅**
- C) Instance methods cannot use varargs ❌ — instance methods can use varargs
- D) The annotation only works with primitive types ❌ — it is specifically for generic types

---

**Q2.** Which method is a valid candidate for `@SafeVarargs`?
- A) `public <T> void display(T... items)` ❌ — non-final public instance method; rejected by compiler
- **B) `public static <T> List<T> collect(T... items)` ✅ — static method with safe read-only operation**
- C) `public <T> T[] expose(T... items) { return items; }` ❌ — returns the internal varargs array; genuinely unsafe
- D) `public final void show(String text)` ❌ — final but no varargs parameter; annotation is a compile error on non-varargs methods

---

**Q3.** What is heap pollution in the context of generic varargs?
- A) A memory leak caused by too many objects in the heap ❌ — heap pollution is a type safety issue, not a memory leak
- **B) A situation where a variable of a parameterised type holds an object of the wrong type, risking a `ClassCastException` ✅**
- C) A garbage collection failure caused by generic methods ❌ — no GC failure involved
- D) An overflow error caused by passing too many varargs arguments ❌ — no overflow; it is a type safety issue

---

## 3. Important APIs & Methods

---

### `java.util.logging.Logger`
**Purpose:** The primary object used to emit log messages. Obtained via a factory method, never constructed directly.
**Usage Example:**
```java
private static final Logger logger = Logger.getLogger(MyClass.class.getName());
logger.info("App started");
```
**Common Pitfall:** Declaring the logger as a non-static field. This creates one Logger per instance rather than one per class, and causes a compile error if accessed in a `static` method.

---

### `java.util.logging.Logger#getLogger(String name)`
**Purpose:** Factory method to obtain or create a Logger instance by name. The standard name is `ClassName.class.getName()`.
**Usage Example:**
```java
Logger logger = Logger.getLogger(AppDemo.class.getName());
```
**Common Pitfall:** Passing an arbitrary hardcoded string instead of `ClassName.class.getName()`. This disconnects the logger from the class hierarchy and makes log filtering unreliable.

---

### `java.util.logging.Logger#log(Level level, String msg, Object param)`
**Purpose:** Log a message at a specified level with a parameterised value. Preferred over string concatenation.
**Usage Example:**
```java
logger.log(Level.INFO, "User logged in: {0}", username);
```
**Common Pitfall:** Using `"Message: " + variable` instead. The string is always built even if the log level is inactive, wasting CPU and memory.

---

### `java.util.logging.Level`
**Purpose:** Defines the severity constants used to categorise and filter log messages.
**Usage Example:**
```java
logger.setLevel(Level.FINE);   // show FINE and above
logger.log(Level.WARNING, "Something looks wrong");
```
**Common Pitfall:** Forgetting that `setLevel` on the Logger alone is not always sufficient — the `Handler` attached to the logger also has its own level filter. Both must be configured to see FINE-level output.

---

### `java.util.logging.Handler` ⚠️ Not covered in session — included for completeness.
**Purpose:** Determines where log output is sent. `ConsoleHandler` outputs to `System.err`. `FileHandler` writes to a file. Multiple handlers can be attached to one logger.
**Usage Example:**
```java
FileHandler fh = new FileHandler("app.log");
logger.addHandler(fh);
```
**Common Pitfall:** Not closing `FileHandler` when the application exits, which can cause log records to be lost from the buffer.

---

### `java.util.logging.Formatter` ⚠️ Not covered in session — included for completeness.
**Purpose:** Controls the text format of log output. `SimpleFormatter` produces human-readable text; `XMLFormatter` produces XML. Can be subclassed for custom formats.
**Usage Example:**
```java
ConsoleHandler ch = new ConsoleHandler();
ch.setFormatter(new SimpleFormatter());
logger.addHandler(ch);
```
**Common Pitfall:** Attaching a custom formatter to the logger rather than to the handler. Formatters belong to handlers, not loggers.

---

### `java.util.logging.LogManager` ⚠️ Not covered in session — included for completeness.
**Purpose:** Manages the global namespace of Logger instances and can load configuration from a `logging.properties` file.
**Usage Example:**
```java
LogManager.getLogManager().readConfiguration(
    new FileInputStream("logging.properties")
);
```
**Common Pitfall:** Configuring individual loggers in code and then also using a `logging.properties` file — the file may override code-level configuration silently.

---

### `java.lang.Override` (annotation type)
**Purpose:** Instructs the compiler to verify that the annotated method genuinely overrides a parent class method or implements an interface method.
**Usage Example:**
```java
@Override
public String toString() { return "MyClass"; }
```
**Common Pitfall:** Using `@Override` on a `static` method. Static methods are *hidden*, not overridden. The compiler will reject this.

---

### `java.lang.FunctionalInterface` (annotation type)
**Purpose:** Enforces at compile time that an interface has exactly one abstract method, making it safe to use with lambdas and method references.
**Usage Example:**
```java
@FunctionalInterface
interface Converter<F, T> {
    T convert(F from);
}
```
**Common Pitfall:** Believing the annotation is required to use an interface with a lambda. It is optional — its sole purpose is compile-time enforcement.

---

### `java.lang.Deprecated` (annotation type)
**Purpose:** Marks a program element as no longer recommended, triggering compiler warnings at all usage sites.
**Usage Example:**
```java
@Deprecated(since = "3.0", forRemoval = true)
public void oldMethod() { }
```
**Common Pitfall:** Using `@Deprecated` without a Javadoc `@deprecated` tag. The annotation warns but gives no guidance; the Javadoc tag is where you explain *why* and point to the alternative.

---

### `java.lang.SuppressWarnings` (annotation type)
**Purpose:** Silences specific compiler warnings for the annotated element and everything within its scope.
**Usage Example:**
```java
@SuppressWarnings({"unchecked", "deprecation"})
public void migrate() { ... }
```
**Common Pitfall:** Applying `@SuppressWarnings("all")` at the class level. This suppresses every warning in the class, including real, actionable ones that should be investigated.

---

### `java.lang.SafeVarargs` (annotation type)
**Purpose:** Suppresses heap pollution warnings for generic varargs methods. A manual promise that the method does not unsafely write to or expose the varargs array.
**Usage Example:**
```java
@SafeVarargs
public static <T> List<T> asList(T... elements) {
    return new ArrayList<>(Arrays.asList(elements));
}
```
**Common Pitfall:** Annotating a method that returns the varargs array directly. This is genuinely unsafe — `@SafeVarargs` is a lie to the compiler and a real `ClassCastException` can result at runtime.

---

### `java.util.function.Predicate<T>` ⚠️ Not covered in session — included for completeness.
**Purpose:** A built-in functional interface representing a boolean-valued function of one argument. Commonly used with streams.
**Usage Example:**
```java
Predicate<String> notEmpty = s -> !s.isEmpty();
System.out.println(notEmpty.test("hello"));  // true
```
**Common Pitfall:** Chaining `and`, `or`, `negate` without parentheses when order of evaluation matters.

---

### `java.util.function.Function<T,R>` ⚠️ Not covered in session — included for completeness.
**Purpose:** A built-in functional interface representing a function that accepts one argument and produces a result.
**Usage Example:**
```java
Function<String, Integer> length = String::length;
System.out.println(length.apply("hello"));  // 5
```
**Common Pitfall:** Confusing `Function<T,R>` with `Consumer<T>` (no return value) and `Supplier<T>` (no input).

---

## 4. Common Mistakes & Pitfalls

1. **Instantiating `Logger` directly with `new`**
   `Logger`'s constructor is `protected`. The only valid way to obtain a logger is `Logger.getLogger(name)`. Attempting `new Logger(...)` causes a compile error.

2. **Non-static logger field accessed in a static method**
   Declaring `private Logger logger` (instance field) and then referencing it in `public static void main` causes a compile error. Always use `private static final Logger logger`.

3. **Expecting `FINE` logs without setting the level**
   The default level is `INFO`. `FINE`, `FINER`, and `FINEST` are silently filtered out unless `logger.setLevel(Level.FINE)` is called (and the Handler's level is also adjusted).

4. **Misspelling an overriding method without `@Override`**
   Without `@Override`, a typo in an overriding method name silently creates a new unrelated method. The parent's version continues to run. The bug is invisible. Always use `@Override` when intending to override.

5. **Using `@Override` on a static or private method**
   Static methods are *hidden*, not overridden. Private methods are not visible to subclasses. `@Override` on either causes a compile error.

6. **Adding a second abstract method to a `@FunctionalInterface`**
   This immediately fails compilation. Use `default` or `static` methods for additional behaviour.

7. **Believing `@FunctionalInterface` is required for lambda usage**
   It is optional. Any interface with exactly one abstract method works with lambdas. The annotation only adds compile-time enforcement.

8. **Using `@Deprecated` without a Javadoc `@deprecated` tag**
   The annotation triggers compiler warnings but gives no guidance. Without the Javadoc tag, developers have no idea *why* the element is deprecated or what to use instead.

9. **Assuming `@Deprecated` prevents the code from running**
   Deprecated code compiles and runs normally. It is a warning signal only.

10. **Wrong syntax for multiple `@SuppressWarnings` values**
    `@SuppressWarnings("unused", "deprecation")` is a compile error. The correct form is `@SuppressWarnings({"unused", "deprecation"})` using an array literal.

11. **Applying `@SuppressWarnings` at too broad a scope**
    Placing it at class level hides warnings everywhere in the class, including real problems. Always apply at the smallest possible scope.

12. **Applying `@SafeVarargs` to a non-final, non-static, non-private instance method**
    The compiler rejects this because a subclass could override the method unsafely. Use `static`, `final`, or `private`.

13. **Annotating an unsafe varargs method with `@SafeVarargs`**
    A method that returns the varargs array or assigns it to a broader type is genuinely unsafe. Annotating it suppresses the warning but does not fix the problem — a `ClassCastException` can occur at runtime in a completely different location.

14. **Confusing `@Deprecated` (annotation) with `@deprecated` (Javadoc tag)**
    They serve different audiences. The annotation talks to the compiler and IDE. The Javadoc tag talks to the developer reading the source. Both are needed.

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| Java Logging API | Record application events with controllable severity levels | `Logger.getLogger(ClassName.class.getName())` | Never use `new Logger()`; FINE and below are hidden by default |
| `@Override` | Compile-time verification that a method genuinely overrides a parent/interface method | `@Override` above the method | Cannot use on constructors, static, or private methods |
| `@FunctionalInterface` | Enforce exactly one abstract method on an interface intended for lambda use | `@FunctionalInterface` above the interface | `default` and `static` methods don't count; annotation is optional |
| `@Deprecated` | Signal that an element should no longer be used and may be removed | `@Deprecated(since="x", forRemoval=true)` | Always pair with Javadoc `@deprecated` tag; does not block compilation |
| `@SuppressWarnings` | Silence known, intentional compiler warnings | `@SuppressWarnings({"key1","key2"})` | Use smallest scope; multiple values need `{}`; doesn't fix underlying issue |
| `@SafeVarargs` | Suppress heap pollution warning for safe generic varargs methods | `@SafeVarargs` on `static`/`final`/`private` method | Only safe if method never writes to or exposes the varargs array |

---

## 6. Revision Checklist

### Java Logging API
- [ ] I can explain why the Logging API is preferred over `System.out.println`
- [ ] I know the four core abstractions: Logger, Level, Handler, Formatter
- [ ] I can correctly obtain a Logger using `Logger.getLogger(ClassName.class.getName())`
- [ ] I know why the logger should be `private static final`
- [ ] I can list the log levels in order of severity (SEVERE → FINEST)
- [ ] I know which levels are visible by default (INFO and above)
- [ ] I can explain why parameterised log calls are preferred over string concatenation
- [ ] I know that `Logger`'s constructor is `protected` and cannot be called directly

### @Override
- [ ] I can explain the problem `@Override` solves (silent method name typos)
- [ ] I know `@Override` is optional but strongly recommended
- [ ] I know it cannot be used on constructors, static methods, or private methods
- [ ] I can explain dynamic dispatch and why it produces `Car` not `Vehicle` in the MCQ example
- [ ] I know that method name, parameter types, and order must all match the parent

### @FunctionalInterface
- [ ] I can define a functional interface (exactly one abstract method)
- [ ] I know `default` and `static` methods do not count toward the abstract method limit
- [ ] I know `Object` methods (e.g., `toString`) do not count toward the abstract method limit
- [ ] I know the annotation is optional — it is only a compile-time enforcement tool
- [ ] I can write a lambda targeting a custom functional interface

### @Deprecated
- [ ] I know `@Deprecated` issues a warning — not a compile error and not a runtime exception
- [ ] I know the difference between `@Deprecated` (annotation) and `@deprecated` (Javadoc tag)
- [ ] I know what `since` and `forRemoval` mean and which Java version added them (Java 9)
- [ ] I know that `forRemoval = true` produces a stronger warning than plain `@Deprecated`
- [ ] I can suppress deprecation warnings using `@SuppressWarnings("deprecation")`

### @SuppressWarnings
- [ ] I know the correct syntax for multiple values: `{"key1", "key2"}`
- [ ] I know the annotation applies to classes, methods, fields, local variables, and parameters
- [ ] I can name at least four common warning keys: `unchecked`, `deprecation`, `unused`, `rawtypes`
- [ ] I know that an unrecognised key is silently ignored — no compile error
- [ ] I know the annotation does not fix the underlying issue
- [ ] I follow the principle of applying it at the smallest possible scope

### @SafeVarargs
- [ ] I can explain what heap pollution is in the context of generic varargs
- [ ] I know `@SafeVarargs` can only be applied to `static`, `final`, or `private` methods
- [ ] I know applying it to a non-varargs method is a compile error
- [ ] I can explain what makes a varargs method "safe" (reads only, does not expose the array)
- [ ] I know that misusing `@SafeVarargs` on an unsafe method can cause a `ClassCastException` at runtime
- [ ] I understand why overridable methods are excluded from using this annotation
