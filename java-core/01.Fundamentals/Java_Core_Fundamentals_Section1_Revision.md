# Java Core Fundamentals – Section 1 Revision Material

> **Session Coverage:** Sub-topics 1–4 from Core Fundamentals
> **Sub-topics:** Data Types | Primitives vs Wrapper Classes | Type Promotion & Casting | Arithmetic & Boolean Expressions

---

## 1. Overview

### What this topic is and why it exists in Java

Java is a **statically typed**, **strongly typed** language. Every variable must have a declared type before it can be used, and Java enforces type compatibility at **compile time** — not at runtime. This means the compiler catches type mismatches before your program ever runs.

The Core Fundamentals section establishes the building blocks that every Java program is made of:
- What kinds of data exist and how Java stores them
- The difference between raw memory values (primitives) and objects (wrappers)
- How Java handles mixed-type expressions automatically, and when you must intervene manually
- How to perform calculations and make logical decisions

### Where it fits in the bigger picture

```
Variables & Data Types
        ↓
Primitives vs Wrappers  (How data is stored and passed)
        ↓
Type Promotion & Casting  (How types interact in expressions)
        ↓
Arithmetic & Boolean Expressions  (How you compute and decide)
        ↓
Control Flow, Methods, OOP ...
```

Everything in Java — collections, APIs, algorithms — builds on these four foundations.

---

## 2. Sub-topics

---

### Sub-topic 1: Data Types — Date, Time, Text, Numeric, Boolean

#### Concept Explained

Java requires every variable to have a declared type. The type tells the compiler:
- How much memory to allocate
- What operations are valid on that variable
- What values it can hold

Java's data types fall into four broad categories:

| Category | Types |
|---|---|
| **Numeric** | `byte`, `short`, `int`, `long`, `float`, `double` |
| **Boolean** | `boolean` |
| **Text** | `char`, `String` |
| **Date/Time** | `LocalDate`, `LocalTime`, `LocalDateTime` (from `java.time`) |

The numeric types differ in size and range:

| Type | Size | Range |
|---|---|---|
| `byte` | 8-bit | -128 to 127 |
| `short` | 16-bit | -32,768 to 32,767 |
| `int` | 32-bit | ~-2.1 billion to ~2.1 billion |
| `long` | 64-bit | Very large — needs `L` suffix |
| `float` | 32-bit decimal | Needs `f` suffix |
| `double` | 64-bit decimal | Default decimal type |

#### Syntax Rules

- `long` literals require an `L` suffix: `8_000_000_000L`
- `float` literals require an `f` suffix: `3.14f`
- `char` uses **single quotes**: `'A'`
- `String` uses **double quotes**: `"Alice"`
- `LocalDate`, `LocalTime`, `LocalDateTime` are **classes** — they need an `import` from `java.time`
- Underscores are allowed in numeric literals for readability: `1_000_000`

#### Code Example (Working)

```java
import java.time.LocalDate;
import java.time.LocalTime;

public class DataTypesDemo {
    public static void main(String[] args) {

        // Numeric
        int age = 25;
        double price = 19.99;
        long population = 8_000_000_000L;   // L suffix required for long literals

        // Boolean
        boolean isJavaFun = true;

        // Text
        char grade = 'A';                   // Single quotes for char
        String name = "Alice";              // Double quotes for String

        // Date & Time (from java.time package)
        LocalDate today = LocalDate.now();
        LocalTime now   = LocalTime.now();

        System.out.println(age);
        System.out.println(today);
        System.out.println(now);
    }
}
```

#### Code Example (Broken)

```java
public class Broken {
    public static void main(String[] args) {
        char letter = "B";   // ❌ ERROR
    }
}
```

**Error produced:**
```
incompatible types: String cannot be converted to char
```

**Why:** `"B"` (double quotes) creates a `String` object. `char` requires a single character in **single quotes**: `'B'`. These are two entirely different types in Java.

**Fix:**
```java
char letter = 'B';
```

#### Key Takeaways

- Java is statically typed — every variable needs a declared type
- `char` = single quotes, `String` = double quotes — mixing them is a compile error
- `long` needs `L`, `float` needs `f` — without the suffix, Java treats the literal as a different type
- `LocalDate` / `LocalTime` are classes from `java.time`, not primitives

#### MCQ Review

**Q1.** Which suffix is required when assigning a literal value to a `float` variable?
- A) `d` ❌ — `d` is for `double`, but `double` doesn't actually require it (it is the default)
- B) `L` ❌ — `L` is for `long`
- C) `f` ✅ — `float price = 3.14f;` — without `f`, Java treats the literal as `double` and throws a compile error
- D) No suffix needed ❌ — suffix is required

**Q2.** What is the output type of `LocalDate.now()`?
- A) A `String` representation ❌ — it is a `LocalDate` object, not a `String`
- B) A `LocalDate` object from `java.time` ✅
- C) A `long` timestamp ❌ — that would be `System.currentTimeMillis()`
- D) A `Date` object from `java.util` ❌ — `java.util.Date` is the older, deprecated API

**Q3.** Which of the following will cause a compile-time error?
- A) `int x = 100;` ❌ — valid
- B) `boolean flag = false;` ❌ — valid
- C) `char c = "Z";` ✅ — double quotes make it a `String`, incompatible with `char`
- D) `double d = 3.14;` ❌ — valid

---

### Sub-topic 2: Primitives vs Wrapper Classes

#### Concept Explained

Java has two categories of types:

| Category | Examples | Stored as |
|---|---|---|
| **Primitives** | `int`, `double`, `boolean`, `char`, etc. | Raw value directly in memory |
| **Wrapper Classes** | `Integer`, `Double`, `Boolean`, `Character`, etc. | Object on the heap |

**Why wrapper classes exist:**
1. Java collections (`ArrayList`, `HashMap`, etc.) can only hold **objects** — not primitives
2. Wrapper classes provide utility methods: `Integer.parseInt()`, `Double.isNaN()`, etc.
3. Wrapper variables can hold `null`; primitives cannot

**Autoboxing** — Java automatically converts a primitive to its wrapper class when needed.
**Unboxing** — Java automatically converts a wrapper class back to its primitive when needed.

Full primitive → wrapper mapping:

| Primitive | Wrapper Class |
|---|---|
| `int` | `Integer` |
| `double` | `Double` |
| `boolean` | `Boolean` |
| `char` | `Character` |
| `long` | `Long` |
| `float` | `Float` |
| `byte` | `Byte` |
| `short` | `Short` |

> Note the two exceptions to "just capitalize": `int → Integer` and `char → Character`

#### Syntax Rules

- Wrapper class names are capitalized
- Two exceptions: `int → Integer` (not `Int`), `char → Character` (not `Char`)
- `ArrayList` and all Java generics require wrapper types, not primitives
- Only wrapper types (objects) can be assigned `null`
- Autoboxing and unboxing happen automatically — but unboxing `null` throws `NullPointerException`

#### Code Example (Working)

```java
import java.util.ArrayList;

public class WrappersDemo {
    public static void main(String[] args) {

        // Primitive
        int primitiveAge = 25;

        // Wrapper Class
        Integer wrappedAge = 25;  // Autoboxing: int → Integer automatically

        // Wrapper can hold null; primitive cannot
        Integer nullableAge = null;  // ✅ valid
        // int cannotBeNull = null;  // ❌ would not compile

        // Useful wrapper methods
        int parsed = Integer.parseInt("42");       // String → int
        int maxVal = Integer.MAX_VALUE;            // 2147483647
        String asString = Integer.toString(100);  // int → String

        // Collections require wrapper types
        ArrayList<Integer> numbers = new ArrayList<>();
        numbers.add(10);   // Autoboxing happens here automatically
        int val = numbers.get(0);  // Unboxing happens here automatically

        System.out.println(parsed);
        System.out.println(maxVal);
        System.out.println(numbers);
    }
}
```

#### Code Example (Broken)

```java
import java.util.ArrayList;

public class Broken {
    public static void main(String[] args) {
        ArrayList<int> numbers = new ArrayList<>();  // ❌ ERROR
        numbers.add(5);
    }
}
```

**Error produced:**
```
unexpected type — found: int, required: reference type
```

**Why:** Java generics (`<>`) can only accept **reference types** (objects). `int` is a primitive, not an object. You must use its wrapper class instead.

**Fix:**
```java
ArrayList<Integer> numbers = new ArrayList<>();
```

#### Key Takeaways

- Primitives store raw values; wrappers are objects with utility methods
- Generics require wrapper types — you cannot use `ArrayList<int>`
- `int → Integer`, `char → Character` — two irregular wrapper names to memorize
- Unboxing `null` throws `NullPointerException` — a common silent bug

#### MCQ Review

**Q1.** Which is the correct wrapper class for `char`?
- A) `Char` ❌ — does not exist
- B) `CHARACTER` ❌ — Java is case-sensitive; this does not exist
- C) `Character` ✅ — one of the two irregular wrapper names
- D) `CharWrapper` ❌ — does not exist

**Q2.** What is autoboxing?
- A) Manually converting a `String` to `int` ❌ — that is `Integer.parseInt()`, a manual method call
- B) Java automatically converting a primitive to its wrapper class ✅
- C) Java automatically converting a wrapper to a `String` ❌ — that is not autoboxing
- D) Declaring a variable without a type ❌ — that would be `var` (type inference)

**Q3.** Which will cause a compile-time error?
- A) `Integer x = null;` ❌ — wrapper objects can hold `null`
- B) `int x = null;` ✅ — primitives cannot hold `null`; compile error
- C) `Integer x = 42;` ❌ — valid; autoboxing happens
- D) `int x = Integer.MAX_VALUE;` ❌ — valid; `MAX_VALUE` is an `int` constant

---

### Sub-topic 3: Type Promotion & Casting

#### Concept Explained

When Java evaluates expressions involving mixed types, it must resolve them to a single type.

**Type Promotion (Widening / Automatic):**
Java automatically converts a smaller type to a larger type when needed. No data is lost.

```
byte → short → int → long → float → double
```

Java promotes *up* this chain automatically. You do not need to write any code.

**Type Casting (Narrowing / Manual):**
Going *down* the chain requires you to explicitly cast. You are telling Java: "I know data may be lost — do it anyway." Casting **truncates**, it does not round.

**Special promotion rule for arithmetic:**
When you perform arithmetic on `byte` or `short` values, Java promotes both operands to `int` before the operation — even if both are the same type.

#### Syntax Rules

- Widening (promotion): happens automatically — no syntax needed
- Narrowing (casting): requires explicit cast syntax: `(targetType) value`
- `byte + byte` → result type is `int`, not `byte`
- `int * double` → result type is `double` (largest type wins)
- Casting truncates — `(int) 9.99` → `9`, not `10`
- Overflow from casting does not throw an exception — it produces unexpected values silently
- `char` can be automatically promoted to `int` (gives the Unicode/ASCII value)
- `int` can be cast to `char` manually: `(char) 66` → `'B'`

#### Code Example (Working)

```java
public class TypePromotionDemo {
    public static void main(String[] args) {

        // --- TYPE PROMOTION (automatic / widening) ---
        int x = 100;
        double y = x;   // ✅ int automatically promoted to double
        System.out.println(y);  // 100.0

        byte a = 10;
        byte b = 20;
        // byte result = a + b;  // ❌ won't compile — see explanation below
        int result = a + b;     // ✅ byte + byte is promoted to int automatically
        System.out.println(result); // 30

        // Mixed arithmetic: result type = largest type in expression
        int i = 5;
        double d = 2.5;
        double answer = i * d;  // int promoted to double, result is double
        System.out.println(answer); // 12.5


        // --- CASTING (manual / narrowing) ---
        double price = 9.99;
        int truncated = (int) price;  // ✅ manually cast — decimal part is DROPPED
        System.out.println(truncated); // 9  (not rounded, just truncated)

        int big = 130;
        byte small = (byte) big;  // ✅ compiles but data may be lost
        System.out.println(small); // -126 (overflow — see note below)

        // Casting between char and int
        char letter = 'A';
        int ascii = letter;         // automatic promotion — char → int
        System.out.println(ascii);  // 65
        char back = (char) 66;      // manual cast — int → char
        System.out.println(back);   // B
    }
}
```

#### Code Example (Broken)

```java
public class Broken {
    public static void main(String[] args) {
        double d = 9.99;
        int x = d;   // ❌ ERROR
    }
}
```

**Error produced:**
```
incompatible types: possible lossy conversion from double to int
```

**Why:** Assigning a `double` to an `int` is a narrowing conversion — the decimal part would be silently lost. Java refuses to do this without your explicit instruction, to protect you from accidental data loss.

**Fix:**
```java
int x = (int) d;   // ✅ x = 9 (decimal dropped)
```

#### Key Takeaways

- Widening (small → large) is automatic; narrowing (large → small) requires explicit cast
- `byte + byte` produces `int` — Java promotes byte/short operands before arithmetic
- Casting truncates, it does not round: `(int) 7.9` → `7`
- Overflow from casting is silent — no exception, just wrong values

#### MCQ Review

**Q1.** What is the result type of `byte + int + long`?
- A) `byte` ❌ — byte is promoted up
- B) `int` ❌ — int is promoted up when combined with long
- C) `long` ✅ — Java promotes to the largest type in the expression
- D) `double` ❌ — no floating point types involved

**Q2.** What does `(int) 7.9` produce?
- A) `8` ❌ — casting truncates, it does not round
- B) `7` ✅ — the decimal is dropped entirely
- C) `7.9` ❌ — the result is an `int`, not a `double`
- D) Compile error ❌ — this is valid casting syntax

**Q3.** Which will not compile without an explicit cast?
- A) `int x = 'A';` ❌ — `char` widens to `int` automatically
- B) `double d = 100;` ❌ — `int` widens to `double` automatically
- C) `long l = 50;` ❌ — `int` widens to `long` automatically
- D) `int x = 9.0;` ✅ — `double` → `int` is narrowing; requires `(int) 9.0`

---

### Sub-topic 4: Arithmetic & Boolean Expressions

#### Concept Explained

**Arithmetic Expressions** perform mathematical calculations on numeric types and return a numeric result.

**Boolean Expressions** compare values or test conditions and always return either `true` or `false`. They are the foundation of all decision-making (if-statements, loops, etc.) in Java.

**Short-Circuit Evaluation:**
Java's `&&` and `||` operators are short-circuit operators:
- `&&` stops evaluating as soon as it finds a `false` — because `false && anything` is always `false`
- `||` stops evaluating as soon as it finds a `true` — because `true || anything` is always `true`

This is not just an optimization — it prevents runtime errors (e.g., division by zero) in the unevaluated part.

#### Syntax Rules

**Arithmetic operators:**
- `+`, `-`, `*`, `/`, `%` — standard arithmetic
- `int / int` always performs **integer division** — decimal is dropped, not rounded
- `%` returns the **remainder**: `17 % 5 = 2`
- `++x` (pre-increment): increments first, then uses value
- `x++` (post-increment): uses value first, then increments
- `--x` / `x--`: same logic for decrement
- Compound assignment: `+=`, `-=`, `*=`, `/=`, `%=`

**Comparison operators:** `==`, `!=`, `>`, `<`, `>=`, `<=` — always return `boolean`

**Logical operators:**
- `&&` — AND (both must be true)
- `||` — OR (at least one must be true)
- `!` — NOT (flips the boolean value)
- `&&` and `||` are short-circuit; `&` and `|` are non-short-circuit (evaluate both sides always)

#### Code Example (Working)

```java
public class ExpressionsDemo {
    public static void main(String[] args) {

        // --- ARITHMETIC ---
        int a = 10, b = 3;

        System.out.println(a + b);   // 13
        System.out.println(a - b);   // 7
        System.out.println(a * b);   // 30
        System.out.println(a / b);   // 3  ← integer division, decimal dropped
        System.out.println(a % b);   // 1  ← remainder of 10 / 3

        double x = 10.0, y = 3.0;
        System.out.println(x / y);   // 3.3333... ← double division, decimal kept

        // Pre vs Post Increment
        int i = 5;
        System.out.println(i++);  // prints 5, THEN increments → i is now 6
        System.out.println(++i);  // increments FIRST → i is now 7, prints 7

        // Compound assignment operators
        int n = 10;
        n += 5;   // same as n = n + 5  → 15
        n -= 3;   // same as n = n - 3  → 12
        n *= 2;   // same as n = n * 2  → 24
        n /= 4;   // same as n = n / 4  → 6
        n %= 4;   // same as n = n % 4  → 2
        System.out.println(n);  // 2

        // --- BOOLEAN EXPRESSIONS ---
        int age = 20;
        boolean isAdult = age >= 18;           // true
        boolean isTeenager = age >= 13 && age <= 19;  // false
        boolean canVote = age >= 18 || age == 16;     // true
        boolean isNotAdult = !isAdult;         // false

        System.out.println(isAdult);      // true
        System.out.println(isTeenager);   // false
        System.out.println(canVote);      // true
        System.out.println(isNotAdult);   // false
    }
}
```

**Short-circuit evaluation example:**

```java
int x = 0;

// && stops if first condition is false
if (x != 0 && 10 / x > 1) {   // ✅ safe — second part never evaluated if x == 0
    System.out.println("yes");
}

// || stops if first condition is true
if (x == 0 || 10 / x > 1) {   // ✅ safe — second part never evaluated if x == 0
    System.out.println("yes");
}
```

#### Code Example (Broken)

```java
public class Broken {
    public static void main(String[] args) {
        int a = 5;
        int b = 2;
        boolean result = (a / b) == 2.5;  // ❌ always false — not a compile error
        System.out.println(result);        // prints false
    }
}
```

**Error produced:** No compile error — this is a **logic error**.

**Why:** `a / b` is integer division (`int / int`) — result is `2`, not `2.5`. Comparing `2 == 2.5` is always `false`. The compiler cannot catch this — it is a silent logic bug.

**Fix:**
```java
boolean result = ((double) a / b) == 2.5;  // ✅ 2.5 == 2.5 → true
```

#### Key Takeaways

- `int / int` = integer division — to get a decimal result, cast at least one operand to `double`
- `%` gives the remainder — `x % 2 == 0` is the standard even/odd check
- `i++` uses then increments; `++i` increments then uses — in isolation the result is the same, in expressions they differ
- `&&` and `||` short-circuit — use this deliberately to guard against divide-by-zero or null access

#### MCQ Review

**Q1.** What does `System.out.println(x++); System.out.println(x);` print when `x = 5`?
- A) `5` then `5` ❌ — the second print sees the already-incremented value
- B) `6` then `6` ❌ — the first print uses value before incrementing
- C) `5` then `6` ✅ — post-increment: use first (`5`), then increment; next print sees `6`
- D) `6` then `5` ❌ — that would be pre-increment behavior reversed

**Q2.** What is `17 % 5`?
- A) `3` ❌ — `3` is the quotient, not the remainder
- B) `2` ✅ — `5 × 3 = 15`, `17 - 15 = 2`
- C) `1` ❌ — incorrect
- D) `0` ❌ — `0` would mean `17` is divisible by `5`

**Q3.** Given `int a = 0; boolean result = (a == 0) || (10 / a > 1);` — what is printed?
- A) `false` ❌ — the first condition is `true`
- B) Throws `ArithmeticException` ❌ — short-circuit prevents the second condition from being evaluated
- C) `true` ✅ — `(a == 0)` is `true`; `||` short-circuits and never evaluates `10 / a`
- D) Compile error ❌ — this is syntactically valid

---

## 3. Important APIs & Methods

---

### `Integer` — `java.lang.Integer`

| Method / Field | Purpose | Example | Common Pitfall |
|---|---|---|---|
| `Integer.parseInt(String)` | Converts a `String` to primitive `int` | `Integer.parseInt("42")` → `42` | Throws `NumberFormatException` if String is not a valid integer |
| `Integer.valueOf(int)` | Converts `int` to `Integer` object | `Integer.valueOf(5)` | Avoid using `new Integer(5)` — deprecated since Java 9 |
| `Integer.toString(int)` | Converts `int` to `String` | `Integer.toString(42)` → `"42"` | |
| `Integer.toBinaryString(int)` | Converts to binary `String` | `Integer.toBinaryString(5)` → `"101"` | Returns unsigned representation |
| `Integer.toHexString(int)` | Converts to hex `String` | `Integer.toHexString(255)` → `"ff"` | |
| `Integer.toOctalString(int)` | Converts to octal `String` | `Integer.toOctalString(8)` → `"10"` | |
| `Integer.max(a, b)` | Returns the larger of two ints | `Integer.max(3, 7)` → `7` | |
| `Integer.min(a, b)` | Returns the smaller of two ints | `Integer.min(3, 7)` → `3` | |
| `Integer.sum(a, b)` | Adds two ints | `Integer.sum(3, 7)` → `10` | |
| `Integer.compare(a, b)` | Compares two ints | `Integer.compare(3, 7)` → negative | Returns negative/zero/positive, not boolean |
| `Integer.MAX_VALUE` | Largest possible `int` value | `2147483647` | Overflowing this wraps to `MIN_VALUE` silently |
| `Integer.MIN_VALUE` | Smallest possible `int` value | `-2147483648` | |
| `.intValue()` | Unboxes `Integer` to `int` | `wrappedInt.intValue()` | Throws `NullPointerException` if object is `null` |
| `.equals(Object)` | Value equality between two `Integer` objects | `new Integer(5).equals(5)` → `true` | Do not use `==` to compare `Integer` objects — compares references, not values |
| `.compareTo(Integer)` | Compares two `Integer` objects | `a.compareTo(b)` | |

---

### `Double` — `java.lang.Double`

| Method / Field | Purpose | Example | Common Pitfall |
|---|---|---|---|
| `Double.parseDouble(String)` | String → double | `Double.parseDouble("3.14")` → `3.14` | Throws `NumberFormatException` on invalid input |
| `Double.valueOf(double)` | double → Double | `Double.valueOf(3.14)` | |
| `Double.toString(double)` | double → String | `Double.toString(3.14)` → `"3.14"` | |
| `Double.isNaN(double)` | Checks if value is Not-a-Number | `Double.isNaN(0.0/0.0)` → `true` | Do not use `==` to check NaN — `NaN == NaN` is always `false` |
| `Double.isInfinite(double)` | Checks if value is infinite | `Double.isInfinite(1.0/0.0)` → `true` | Division by zero does NOT throw for doubles — returns `Infinity` |
| `Double.max(a, b)` | Returns larger of two doubles | `Double.max(1.5, 2.5)` → `2.5` | |
| `Double.min(a, b)` | Returns smaller of two doubles | | |
| `Double.compare(a, b)` | Compares two doubles | | Prefer this over `==` for floating-point comparison |
| `Double.MAX_VALUE` | Largest double | `1.7976931348623157E308` | |
| `Double.MIN_VALUE` | Smallest positive double (not most negative) | `4.9E-324` | Often misunderstood — it is the smallest *positive* value, not the most negative |
| `.doubleValue()` | Unboxes Double to double | | Throws `NullPointerException` if null |

---

### `Boolean` — `java.lang.Boolean`

| Method / Field | Purpose | Example | Common Pitfall |
|---|---|---|---|
| `Boolean.parseBoolean(String)` | String → boolean | `Boolean.parseBoolean("true")` → `true` | Never throws — anything not `"true"` (case-insensitive) returns `false` silently |
| `Boolean.valueOf(boolean)` | boolean → Boolean | `Boolean.valueOf(true)` | |
| `Boolean.toString(boolean)` | boolean → String | `Boolean.toString(true)` → `"true"` | |
| `Boolean.compare(a, b)` | Compares two booleans | `Boolean.compare(true, false)` → positive | |
| `Boolean.logicalAnd(a, b)` | Logical AND | `Boolean.logicalAnd(true, false)` → `false` | Unlike `&&`, this is NOT short-circuit |
| `Boolean.logicalOr(a, b)` | Logical OR | `Boolean.logicalOr(true, false)` → `true` | Unlike `\|\|`, this is NOT short-circuit |
| `Boolean.logicalXor(a, b)` | Logical XOR | `Boolean.logicalXor(true, true)` → `false` | |
| `.booleanValue()` | Unboxes Boolean to boolean | | Throws `NullPointerException` if null |

---

### `Character` — `java.lang.Character`

| Method / Field | Purpose | Example | Common Pitfall |
|---|---|---|---|
| `Character.isLetter(char)` | Checks if alphabetic | `Character.isLetter('A')` → `true` | |
| `Character.isDigit(char)` | Checks if a digit | `Character.isDigit('5')` → `true` | `'5'` is the char, not the number `5` |
| `Character.isWhitespace(char)` | Checks if whitespace | `Character.isWhitespace(' ')` → `true` | |
| `Character.isUpperCase(char)` | Checks if uppercase | `Character.isUpperCase('A')` → `true` | |
| `Character.isLowerCase(char)` | Checks if lowercase | `Character.isLowerCase('a')` → `true` | |
| `Character.toUpperCase(char)` | Converts to uppercase | `Character.toUpperCase('a')` → `'A'` | Returns `char`, not `String` |
| `Character.toLowerCase(char)` | Converts to lowercase | `Character.toLowerCase('A')` → `'a'` | |
| `Character.isLetterOrDigit(char)` | Checks if alphanumeric | `Character.isLetterOrDigit('3')` → `true` | |
| `Character.getNumericValue(char)` | char → numeric value | `Character.getNumericValue('9')` → `9` | Returns `-1` if char has no numeric value |

---

### `Long` — `java.lang.Long`

| Method / Field | Purpose | Example | Common Pitfall |
|---|---|---|---|
| `Long.parseLong(String)` | String → long | `Long.parseLong("9999999999")` | Throws `NumberFormatException` on invalid input |
| `Long.valueOf(long)` | long → Long | | |
| `Long.toBinaryString(long)` | long → binary String | | |
| `Long.MAX_VALUE` | Largest long | `9223372036854775807` | |
| `Long.MIN_VALUE` | Smallest long | `-9223372036854775808` | |

---

### `Float` — `java.lang.Float`

| Method / Field | Purpose | Example | Common Pitfall |
|---|---|---|---|
| `Float.parseFloat(String)` | String → float | `Float.parseFloat("3.14")` | Throws `NumberFormatException` |
| `Float.isNaN(float)` | Checks if NaN | | Do not use `==` for NaN |
| `Float.isInfinite(float)` | Checks if infinite | | |
| `Float.MAX_VALUE` | Largest float | `3.4028235E38` | Much smaller range than `double` |

---

### `Byte` and `Short` — `java.lang.Byte`, `java.lang.Short`

| Method / Field | Purpose | Common Pitfall |
|---|---|---|
| `Byte.parseByte(String)` | String → byte | Throws `NumberFormatException` if value > 127 |
| `Short.parseShort(String)` | String → short | Throws `NumberFormatException` if value > 32767 |
| `Byte.MAX_VALUE` | `127` | |
| `Short.MAX_VALUE` | `32767` | |

---

### ⚠️ `java.time.LocalDate` — Not covered in session — included for completeness

| Method | Purpose | Example |
|---|---|---|
| `LocalDate.now()` | Gets today's date | `LocalDate.now()` → `2026-04-29` |
| `LocalDate.of(year, month, day)` | Creates a specific date | `LocalDate.of(2026, 1, 1)` |
| `.getYear()` | Gets the year | |
| `.getMonth()` | Gets the month | Returns `Month` enum |
| `.getDayOfMonth()` | Gets the day | |
| `.plusDays(n)` | Adds days | |
| `.isBefore(date)` | Compares dates | |

**Common Pitfall:** `LocalDate` is immutable — methods like `plusDays()` return a **new** object; they do not modify the original.

---

### ⚠️ `java.time.LocalTime` — Not covered in session — included for completeness

| Method | Purpose |
|---|---|
| `LocalTime.now()` | Gets current time |
| `LocalTime.of(hour, minute)` | Creates a specific time |
| `.getHour()`, `.getMinute()`, `.getSecond()` | Gets components |
| `.isBefore(time)`, `.isAfter(time)` | Compares times |

---

## 4. Common Mistakes & Pitfalls

| # | Mistake | Why it happens | How to avoid |
|---|---|---|---|
| 1 | `char c = "A";` | Confusing single vs double quotes | `char` = single quotes always; `String` = double quotes always |
| 2 | `long l = 8000000000;` | Missing `L` suffix | Always add `L` to long literals that exceed `int` range |
| 3 | `float f = 3.14;` | Missing `f` suffix | Java treats decimal literals as `double` by default; add `f` |
| 4 | `ArrayList<int> list` | Using primitives in generics | Generics only accept reference types; use `Integer` |
| 5 | `int x = null;` | Assigning `null` to a primitive | Only wrapper types can hold `null` |
| 6 | Unboxing `null` | `Integer x = null; int y = x;` | Throws `NullPointerException` silently during unboxing |
| 7 | `Integer.parseInt("abc")` | Parsing invalid String | Always validate or use try-catch for `NumberFormatException` |
| 8 | `byte result = a + b;` where a, b are bytes | Forgetting byte arithmetic promotes to int | Assign byte arithmetic results to `int` |
| 9 | `int x = 9.99;` | Assuming widening works both ways | `double → int` is narrowing; requires explicit cast `(int) 9.99` |
| 10 | Casting overflow: `(byte) 130` | Overflow is silent | Know the range of your target type before casting |
| 11 | `int / int` expecting decimal | Forgetting integer division | Cast one operand to `double`: `(double) a / b` |
| 12 | `i++` vs `++i` in expressions | Misunderstanding pre/post increment | `i++` uses then increments; `++i` increments then uses |
| 13 | `NaN == NaN` | NaN is never equal to anything including itself | Use `Double.isNaN(value)` to check for NaN |
| 14 | `Integer a == Integer b` | Using `==` on objects compares references, not values | Use `.equals()` for object value comparison |
| 15 | `Boolean.parseBoolean("yes")` returning `false` | Only `"true"` (case-insensitive) returns `true` | Validate string values before parsing booleans |

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| **Data Types** | Declare variables with the correct type | `int`, `double`, `boolean`, `char`, `String`, `LocalDate` | `char` = single quotes; `long` needs `L`; `float` needs `f` |
| **Primitives vs Wrappers** | Use primitives for performance, wrappers for objects/collections | `Integer`, `Double`, `Character`; `ArrayList<Integer>` | `int → Integer`, `char → Character` (irregular names); unboxing `null` → NPE |
| **Type Promotion & Casting** | Safely handle mixed-type expressions | Auto-widening; `(int)`, `(double)` explicit cast | `byte + byte → int`; casting truncates, does not round; silent overflow |
| **Arithmetic & Boolean Expressions** | Compute values and evaluate conditions | `+`, `-`, `*`, `/`, `%`, `++`, `--`; `==`, `!=`, `>`, `<`; `&&`, `\|\|`, `!` | `int / int` drops decimal; `i++` vs `++i`; `&&`/`\|\|` short-circuit |

---

## 6. Revision Checklist

Use this before an exam or interview to self-assess. Check off each item when you can explain it confidently without notes.

### Data Types
- [ ] I can name all 8 primitive types and their categories
- [ ] I know which literals require suffixes (`L` for long, `f` for float)
- [ ] I understand why `char` uses single quotes and `String` uses double quotes
- [ ] I know that `LocalDate` and `LocalTime` are classes from `java.time`, not primitives
- [ ] I can use underscore notation in numeric literals (`1_000_000`)

### Primitives vs Wrapper Classes
- [ ] I can list all 8 primitive-to-wrapper mappings
- [ ] I know the two irregular names: `int → Integer`, `char → Character`
- [ ] I understand what autoboxing and unboxing mean
- [ ] I know why generics require wrapper types, not primitives
- [ ] I understand that primitives cannot hold `null`, but wrappers can
- [ ] I know that unboxing a `null` wrapper throws `NullPointerException`
- [ ] I can use `Integer.parseInt()`, `Integer.MAX_VALUE`, `Integer.toBinaryString()`
- [ ] I know that `Boolean.parseBoolean()` never throws — non-`"true"` strings return `false`
- [ ] I can use `Character.isLetter()`, `Character.isDigit()`, `Character.toUpperCase()`

### Type Promotion & Casting
- [ ] I can draw the promotion hierarchy: `byte → short → int → long → float → double`
- [ ] I know that widening is automatic and narrowing requires an explicit cast
- [ ] I know that `byte + byte` produces `int`, not `byte`
- [ ] I understand that casting truncates, not rounds
- [ ] I know that casting overflow is silent — no exception is thrown
- [ ] I can cast `char` to `int` to get its Unicode value, and back

### Arithmetic & Boolean Expressions
- [ ] I know all arithmetic operators including `%` (modulus)
- [ ] I understand integer division: `int / int` drops the decimal
- [ ] I know the difference between `i++` (post) and `++i` (pre)
- [ ] I can use all compound assignment operators (`+=`, `-=`, etc.)
- [ ] I know all comparison operators and that they return `boolean`
- [ ] I can use `&&`, `||`, and `!` in logical expressions
- [ ] I understand short-circuit evaluation and can use it to prevent divide-by-zero or NPE
- [ ] I know how to force floating-point division: cast one operand to `double`
- [ ] I can identify logic errors caused by integer division (e.g., `5/2 == 2.5` is always false)

---

*End of Section 1 Revision Material — Sub-topics 1 through 4*
*Next: Section 1 continued — Sub-topics 5–9: Math API, Parentheses Precedence, String class, StringBuilder, Text Blocks*
