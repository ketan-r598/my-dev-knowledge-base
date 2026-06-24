# Functional Programming (Modern Java) – Java Learning Material

---

## 1. Overview

### What this topic is and why it exists in Java

Java was originally a purely object-oriented language — behavior could only be passed around by wrapping it in objects and classes. Java 8 (released 2014) introduced **functional programming features** to allow behavior to be treated as a value: stored in a variable, passed as an argument, or returned from a method — without the ceremony of full class declarations.

The functional programming additions in Java include:
- **Lambda expressions** — anonymous functions expressed concisely
- **Functional interfaces** — the type system that gives lambdas their shape
- **Streams API** — a declarative pipeline for processing sequences of data
- **Collectors** — ready-made strategies for accumulating stream results

### Where it fits in the bigger picture

Before Java 8, passing behavior required **anonymous inner classes** — verbose, hard-to-read, and error-prone. Functional programming in Java addresses this directly:

```
Anonymous Inner Class (pre-Java 8)       Lambda (Java 8+)
─────────────────────────────────        ────────────────
new Comparator<String>() {               (a, b) -> a.compareTo(b)
    public int compare(String a,
                       String b) {
        return a.compareTo(b);
    }
}
```

Functional programming in Java sits on top of the existing OOP model — it does not replace classes or objects, it complements them by making common data-processing patterns (filtering, transforming, grouping, reducing) concise and readable.

---

## 2. Sub-topics

---

### 2.1 Lambda Expressions

#### Concept Explained

A **lambda expression** is a concise, anonymous function. It has parameters, a body, and an implied return type — but no name and no class declaration. Lambdas exist to replace anonymous inner classes when all you need is to pass a small piece of behavior somewhere.

Before lambdas, passing behavior required creating a named class or anonymous inner class just to implement one method. Lambdas eliminate all that boilerplate, letting you express the logic directly.

#### Syntax Rules

- Basic form: `(parameters) -> expression`
- Multi-line form: `(parameters) -> { statements; }`
- Parentheses around a **single parameter** are optional: `x -> x * 2`
- Parentheses are **required** for zero or multiple parameters: `() -> 42`, `(a, b) -> a + b`
- Curly braces `{ }` are required only when there are **multiple statements**
- The `return` keyword is **required** inside `{ }` blocks if a value is returned
- The `return` keyword is **not used** in single-expression lambdas
- Parameter types are usually **inferred** by the compiler from context
- Mixing explicit and inferred types in the same parameter list is **not allowed**: `(int a, b) -> a + b` is invalid

| Form | Example |
|---|---|
| No parameters | `() -> System.out.println("Hi")` |
| One parameter | `x -> x * 2` |
| Multiple parameters | `(a, b) -> a + b` |
| Multi-line body | `(a, b) -> { int sum = a + b; return sum; }` |

#### Code Example (Working)

```java
import java.util.Arrays;
import java.util.List;

public class LambdaDemo {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

        // Lambda passed to forEach — replaces anonymous inner class
        names.forEach(name -> System.out.println(name));
    }
}
```

Output:
```
Alice
Bob
Charlie
```

#### Code Example (Broken)

```java
List<Integer> numbers = Arrays.asList(1, 2, 3);

numbers.forEach((int x) -> {
    System.out.println(x * 2)   // ← MISSING SEMICOLON
});
```

**Error:** `';' expected`

**Why it breaks:** Inside a `{ }` block, every statement must end with a semicolon. Without it, the compiler cannot determine where the statement ends. This is different from single-expression lambdas like `x -> x * 2`, which don't use braces and don't need a semicolon inside.

#### Key Takeaways

- Lambdas are anonymous functions — no name, no class, just parameters and a body
- They are a shorthand replacement for anonymous inner classes
- Curly braces and `return` are only needed when the body has multiple statements
- Mixing explicit and inferred parameter types in the same lambda is not allowed

#### MCQ Review

**Q1.** Which of the following is a valid lambda expression?

- A) `(int a, b) -> a + b` ❌ — Mixes explicit (`int a`) and inferred (`b`) types; not allowed
- B) `(a, b) -> { return a + b }` ❌ — Missing semicolon inside `{ }` block
- C) `(a, b) -> a + b` ✅ — Valid: two inferred parameters, single-expression body
- D) `int a, int b -> a + b` ❌ — Missing parentheses around the parameter list

**Q2.** What is the primary problem that lambda expressions solve in Java?

- A) They allow lambdas to replace class definitions entirely ❌ — Lambdas don't replace classes; they replace anonymous inner classes in specific use cases
- B) They eliminate the need for verbose anonymous inner classes when passing behavior ✅ — This is the exact motivation for lambdas in Java 8
- C) They make Java dynamically typed ❌ — Java remains statically typed; lambdas are assigned to typed functional interfaces
- D) They allow methods to have multiple return values ❌ — Lambdas do not change Java's single-return-value rule

**Q3.** Which of the following lambda expressions requires curly braces `{ }`?

- A) `x -> x + 1` ❌ — Single expression, no braces needed
- B) `() -> 42` ❌ — Single expression, no braces needed
- C) `(a, b) -> { int result = a * b; return result; }` ✅ — Two statements require braces and explicit `return`
- D) `name -> name.toUpperCase()` ❌ — Single expression, no braces needed

---

### 2.2 Functional Interfaces Usage

#### Concept Explained

A **functional interface** is an interface with **exactly one abstract method**. This is what gives a lambda expression its **type** — without a functional interface, the compiler would not know what kind of behavior the lambda represents.

The `@FunctionalInterface` annotation explicitly marks an interface as functional and causes the compiler to enforce the one-abstract-method rule. Java 8 ships with a set of built-in functional interfaces in `java.util.function` to cover the most common patterns, so you don't need to define your own for simple use cases.

The four core built-in functional interfaces are:

| Interface | Abstract Method | Takes Input? | Returns Output? | Use Case |
|---|---|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | ✅ | boolean | Testing a condition |
| `Function<T, R>` | `R apply(T t)` | ✅ | ✅ | Transforming a value |
| `Consumer<T>` | `void accept(T t)` | ✅ | ❌ | Doing something with a value |
| `Supplier<T>` | `T get()` | ❌ | ✅ | Producing a value |

#### Syntax Rules

- A functional interface must have **exactly one abstract method**
- The `@FunctionalInterface` annotation is optional but recommended — it makes the compiler enforce the rule
- A lambda is assigned to a functional interface type: `Predicate<Integer> isEven = n -> n % 2 == 0;`
- A functional interface **may** have default or static methods — those do not count toward the abstract method limit
- If two or more abstract methods exist, `@FunctionalInterface` causes a **compile-time error**

```java
// Defining your own functional interface
@FunctionalInterface
interface MyInterface {
    returnType methodName(parameters);
    // Only ONE abstract method allowed
}

// Assigning a lambda to a functional interface type
MyInterface ref = (params) -> body;
```

#### Code Example (Working)

```java
import java.util.function.*;

public class FunctionalDemo {
    public static void main(String[] args) {

        // Predicate — tests a condition, returns boolean
        Predicate<Integer> isEven = n -> n % 2 == 0;
        System.out.println(isEven.test(4));   // true
        System.out.println(isEven.test(7));   // false

        // Function — transforms input to output
        Function<String, Integer> strLength = s -> s.length();
        System.out.println(strLength.apply("Hello"));  // 5

        // Consumer — takes input, returns nothing
        Consumer<String> printer = s -> System.out.println(">> " + s);
        printer.accept("Java");   // >> Java

        // Supplier — takes nothing, returns a value
        Supplier<String> greeting = () -> "Good morning!";
        System.out.println(greeting.get());   // Good morning!
    }
}
```

#### Code Example (Broken)

```java
@FunctionalInterface
interface Transformer {
    String transform(String s);
    String reverse(String s);   // ← SECOND abstract method
}
```

**Error:** `Unexpected @FunctionalInterface annotation — Transformer is not a functional interface`

**Why it breaks:** A functional interface must have **exactly one abstract method**. Adding a second abstract method violates this rule. The `@FunctionalInterface` annotation causes the compiler to enforce this explicitly. Without the annotation, the interface would compile — but you would not be able to assign a lambda to it.

#### Key Takeaways

- A functional interface has exactly one abstract method — this is what a lambda implements
- `@FunctionalInterface` is a compile-time safety annotation, not a runtime feature
- The four core built-ins cover most use cases: `Predicate`, `Function`, `Consumer`, `Supplier`
- You can define custom functional interfaces for domain-specific behavior shapes

#### MCQ Review

**Q1.** What is the return type of `Predicate<T>`'s abstract method?

- A) `void` ❌ — `void` is the return type of `Consumer<T>`
- B) `T` ❌ — `T` would mean returning the same type as the input, which is not what `Predicate` does
- C) `boolean` ✅ — `Predicate<T>` has method `boolean test(T t)` — always returns a boolean
- D) `Object` ❌ — Not a return type of any core functional interface's abstract method

**Q2.** Which built-in functional interface would you use to model this lambda: `() -> new ArrayList<>()`?

- A) `Consumer<ArrayList>` ❌ — `Consumer` takes input and returns void; this lambda takes no input
- B) `Supplier<ArrayList>` ✅ — `Supplier<T>` takes no input and produces a value, matching `() -> new ArrayList<>()`
- C) `Function<Void, ArrayList>` ❌ — Technically possible but unidiomatic; `Supplier` is the correct choice
- D) `Predicate<ArrayList>` ❌ — `Predicate` returns boolean, not an object

**Q3.** What happens if you add a second abstract method to an interface annotated with `@FunctionalInterface`?

- A) The second method is silently ignored ❌ — The compiler does not ignore it
- B) The interface becomes a regular interface automatically ❌ — The annotation is not removed automatically
- C) A compile-time error is thrown ✅ — `@FunctionalInterface` enforces the one-abstract-method rule at compile time
- D) The lambda assigned to it must implement both methods ❌ — A lambda can only implement one method by definition

---

### 2.3 Object & Primitive Streams

#### Concept Explained

A **Stream** in Java is a sequence of elements that supports a **pipeline of operations**. Streams don't store data — they pull it from a source and process it on demand. You describe *what* you want done, not *how* to iterate.

Java provides two categories:

- **Object Streams** — `Stream<T>` — works with any reference type
- **Primitive Streams** — `IntStream`, `LongStream`, `DoubleStream` — work directly with primitive values

**Why primitive streams exist:** If you use `Stream<Integer>`, every `int` value gets **boxed** into an `Integer` object — wasteful for large datasets. `IntStream` works directly with raw `int` values and provides numeric-specific operations like `sum()`, `average()`, `min()`, `max()` that `Stream<Integer>` does not have natively.

An important rule: **streams are single-use**. Once a terminal operation is called, the stream is consumed and cannot be reused.

#### Syntax Rules

- Create an object stream from a collection: `collection.stream()`
- Create an object stream from values: `Stream.of(val1, val2, val3)`
- `IntStream.range(start, end)` — exclusive end: produces `start` to `end - 1`
- `IntStream.rangeClosed(start, end)` — inclusive end: produces `start` to `end`
- Convert object stream to primitive: `stream.mapToInt(fn)`, `stream.mapToLong(fn)`, `stream.mapToDouble(fn)`
- Convert primitive stream back to object stream: `intStream.boxed()`
- A stream **cannot be reused** after a terminal operation — a new one must be created

```java
// Object Stream — from a collection
Stream<T> stream = collection.stream();

// Object Stream — from explicit values
Stream<T> stream = Stream.of(val1, val2, val3);

// Primitive Streams
IntStream    is = IntStream.of(1, 2, 3);
IntStream    ir = IntStream.range(1, 5);       // 1, 2, 3, 4  (exclusive end)
IntStream    ic = IntStream.rangeClosed(1, 5); // 1, 2, 3, 4, 5 (inclusive end)
LongStream   ls = LongStream.of(100L, 200L);
DoubleStream ds = DoubleStream.of(1.1, 2.2);

// Converting between Object and Primitive streams
IntStream       fromObject = Stream.of("a","bb","ccc").mapToInt(String::length);
Stream<Integer> boxed      = IntStream.range(1, 4).boxed();
```

#### Code Example (Working)

```java
import java.util.Arrays;
import java.util.List;
import java.util.stream.*;

public class StreamDemo {
    public static void main(String[] args) {

        // --- Object Stream ---
        List<String> names = Arrays.asList("Alice", "Bob", "Charlie");
        Stream<String> nameStream = names.stream();
        nameStream.forEach(System.out::println);

        // --- IntStream with numeric operations ---
        IntStream numbers = IntStream.rangeClosed(1, 5);
        System.out.println("Sum: " + numbers.sum());         // 15

        // --- IntStream range ---
        System.out.print("Range: ");
        IntStream.range(1, 5).forEach(n -> System.out.print(n + " ")); // 1 2 3 4
        System.out.println();

        // --- DoubleStream average ---
        OptionalDouble avg = DoubleStream.of(10.0, 20.0, 30.0).average();
        avg.ifPresent(a -> System.out.println("Average: " + a)); // 20.0

        // --- Converting Object stream to IntStream ---
        int totalLength = Stream.of("Hi", "Hello", "Hey")
                                .mapToInt(String::length)
                                .sum();
        System.out.println("Total length: " + totalLength);  // 10
    }
}
```

Output:
```
Alice
Bob
Charlie
Sum: 15
Range: 1 2 3 4
Average: 20.0
Total length: 10
```

#### Code Example (Broken)

```java
import java.util.stream.IntStream;

public class Main {
    public static void main(String[] args) {
        IntStream numbers = IntStream.of(1, 2, 3);
        System.out.println(numbers.sum());      // works fine

        System.out.println(numbers.average()); // ← BROKEN
    }
}
```

**Error:** `IllegalStateException: stream has already been operated upon or closed`

**Why it breaks:** Once `sum()` is called, it is a **terminal operation** — it consumes and closes the stream. Calling `average()` on the same stream reference after that throws an `IllegalStateException` at **runtime** (not compile time). A new stream must be created for each pipeline.

#### Key Takeaways

- `IntStream`, `LongStream`, `DoubleStream` exist to avoid boxing overhead and provide numeric operations
- `IntStream.range(a, b)` is exclusive of `b`; `IntStream.rangeClosed(a, b)` is inclusive
- Streams are single-use — calling a second terminal operation on a consumed stream throws `IllegalStateException` at runtime
- Use `mapToInt()`, `mapToLong()`, `mapToDouble()` to convert object streams to primitive streams; use `boxed()` to go back

#### MCQ Review

**Q1.** What is the primary reason `IntStream` exists separately from `Stream<Integer>`?

- A) `IntStream` supports more operations than `Stream<Integer>` ❌ — Not the primary reason; it's about performance
- B) `IntStream` avoids boxing overhead and provides numeric-specific operations ✅ — Correct; raw primitives avoid the cost of wrapping into objects
- C) `Stream<Integer>` cannot be used with collections ❌ — `Stream<Integer>` works with collections just fine
- D) `IntStream` is faster because it runs in parallel by default ❌ — Neither stream type runs in parallel by default

**Q2.** What does `IntStream.range(2, 6)` produce?

- A) `2, 3, 4, 5, 6` ❌ — `range` end is exclusive; `6` is not included
- B) `2, 3, 4, 5` ✅ — `range(2, 6)` produces 2 up to but not including 6
- C) `1, 2, 3, 4, 5, 6` ❌ — Does not start from 1
- D) `2, 4, 6` ❌ — These are even numbers; `range` does not filter

**Q3.** What kind of error do you get when you call a terminal operation on an already-consumed stream?

- A) A compile-time error ❌ — The compiler cannot detect stream consumption through static analysis
- B) A `NullPointerException` at runtime ❌ — The stream reference is not null; it is closed
- C) An `IllegalStateException` at runtime ✅ — Java throws `IllegalStateException` when a stream is reused
- D) The operation silently returns an empty result ❌ — Java does not silently ignore this; it throws an exception

---

### 2.4 Stream Operations: filter, map, consume, sort

#### Concept Explained

Stream operations are the building blocks of a stream pipeline. They fall into two categories:

- **Intermediate operations** — transform the stream and return a new stream. They are **lazy** — they don't execute until a terminal operation is called.
- **Terminal operations** — trigger the pipeline and produce a result or side effect. After this, the stream is consumed.

| Operation | Type | Method | Purpose |
|---|---|---|---|
| `filter` | Intermediate | `filter(Predicate<T>)` | Keep only elements matching a condition |
| `map` | Intermediate | `map(Function<T,R>)` | Transform each element into something else |
| `sorted` | Intermediate | `sorted()` / `sorted(Comparator)` | Sort elements |
| `forEach` | Terminal | `forEach(Consumer<T>)` | Consume each element (side effect) |

**Laziness** means that no work is done until a terminal operation is reached. You can chain multiple intermediate operations and none execute until `forEach`, `collect`, `reduce`, etc., is called.

#### Syntax Rules

- `filter` keeps elements where the predicate returns `true`; elements where it returns `false` are discarded
- `map` transforms each element and **can change the type** of the stream (e.g., `Stream<String>` → `Stream<Integer>`)
- `sorted()` with no arguments sorts in **natural order** (requires elements to implement `Comparable`)
- `sorted(Comparator)` sorts using a custom comparator
- `forEach` is a **terminal operation** — it returns `void` and **nothing can be chained after it**
- Intermediate operations must come **before** terminal operations in the pipeline

```java
// filter — keeps elements where predicate returns true
stream.filter(element -> condition)

// map — transforms each element, can change type
stream.map(element -> transformation)

// sorted — natural order
stream.sorted()
// sorted — custom order via Comparator
stream.sorted((a, b) -> a.compareTo(b))

// forEach — terminal, consumes each element
stream.forEach(element -> action)
```

#### Code Example (Working)

```java
import java.util.Arrays;
import java.util.List;

public class StreamOpsDemo {
    public static void main(String[] args) {

        List<String> names = Arrays.asList(
            "Charlie", "Alice", "Bob", "Amanda", "Brian"
        );

        names.stream()
             .filter(n -> n.startsWith("A"))       // keep Alice, Amanda
             .map(String::toUpperCase)              // ALICE, AMANDA
             .sorted()                             // ALICE, AMANDA (alphabetical)
             .forEach(System.out::println);         // print each
    }
}
```

Output:
```
ALICE
AMANDA
```

#### Code Example (Broken)

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

        names.stream()
             .filter(n -> n.length() > 3)
             .forEach(System.out::println)   // ← missing semicolon
             .sorted();                      // ← chaining after terminal
    }
}
```

**Error:** `Cannot invoke sorted() on void`

**Why it breaks:** `forEach` is a **terminal operation** that returns `void`. You cannot chain anything after it. Intermediate operations like `sorted()` must come **before** the terminal operation. The correct order is: `filter → sorted → forEach`.

#### Key Takeaways

- Intermediate operations are lazy — nothing executes until a terminal operation is called
- `forEach` is terminal and returns `void` — nothing can be chained after it
- `map` can change the type of the stream entirely, not just the values
- Pipeline order matters: intermediate operations before terminal; `sorted` before `forEach`

#### MCQ Review

**Q1.** Which of the following correctly describes an intermediate operation?

- A) It triggers the pipeline and consumes the stream ❌ — That describes a terminal operation
- B) It returns a new stream and is only executed when a terminal operation is called ✅ — This is the definition of a lazy intermediate operation
- C) It always returns a `boolean` ❌ — `filter` uses a boolean predicate internally, but intermediate operations return a `Stream`
- D) It modifies the original collection in place ❌ — Streams never modify the source; they produce new streams

**Q2.** What will this code print?
```java
Arrays.asList(3, 1, 4, 1, 5)
      .stream()
      .filter(n -> n > 2)
      .map(n -> n * 10)
      .sorted()
      .forEach(System.out::println);
```

- A) `30 40 50` ✅ — `filter` keeps 3, 4, 5; `map` produces 30, 40, 50; `sorted` keeps ascending order
- B) `1 1 3 4 5` ❌ — This would be the result without filter or map
- C) `10 30 40 50` ❌ — `1` is filtered out by `n > 2`
- D) `30 50 40` ❌ — `sorted()` would put them in ascending order; this is unsorted

**Q3.** You want to transform a `Stream<String>` into a `Stream<Integer>` containing the length of each string. Which operation do you use?

- A) `filter` ❌ — `filter` keeps or removes elements; it does not transform them
- B) `forEach` ❌ — `forEach` is terminal and returns `void`; it cannot produce a new stream
- C) `sorted` ❌ — `sorted` reorders elements; it does not transform them
- D) `map` ✅ — `map` transforms each element and can change the stream's type entirely

---

### 3.1 Reduction

#### Concept Explained

A **reduction** is a terminal operation that collapses all elements of a stream into a **single result**. Instead of manually accumulating in a loop, reduction expresses the same logic declaratively through the stream pipeline.

Java provides:
- **Built-in reductions** — `sum()`, `count()`, `min()`, `max()`, `average()` — convenient for specific numeric use cases
- **General-purpose reduction** — `reduce()` — lets you define any custom accumulation logic

`reduce` has three forms:
1. **With identity** — takes a starting value and always returns `T`
2. **Without identity** — returns `Optional<T>` because the stream may be empty
3. **With identity + combiner** — used in parallel streams

The **identity value** is the neutral starting value for the operation — `0` for addition, `1` for multiplication — a value that does not affect the result when combined with any element.

#### Syntax Rules

```java
// Built-in reductions (mostly on primitive streams)
intStream.sum()
intStream.count()
intStream.min()       // returns OptionalInt
intStream.max()       // returns OptionalInt
intStream.average()   // returns OptionalDouble

// reduce — Form 1: with identity (starting value) — always returns T
stream.reduce(identity, (accumulated, current) -> result)

// reduce — Form 2: without identity — returns Optional<T> (stream may be empty)
stream.reduce((accumulated, current) -> result)

// reduce — Form 3: with identity + combiner (used in parallel streams)
stream.reduce(identity, accumulator, combiner)
```

#### Code Example (Working)

```java
import java.util.Arrays;
import java.util.List;
import java.util.Optional;

public class ReductionDemo {
    public static void main(String[] args) {

        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

        // Built-in — sum via IntStream
        int sum = numbers.stream()
                         .mapToInt(Integer::intValue)
                         .sum();
        System.out.println("Sum: " + sum);           // 15

        // reduce — Form 1 (with identity)
        int product = numbers.stream()
                             .reduce(1, (acc, curr) -> acc * curr);
        System.out.println("Product: " + product);   // 120

        // reduce — Form 2 (without identity, returns Optional)
        Optional<Integer> max = numbers.stream()
                                       .reduce((a, b) -> a > b ? a : b);
        max.ifPresent(m -> System.out.println("Max: " + m));  // 5

        // reduce — concatenating strings
        List<String> words = Arrays.asList("Java", "is", "powerful");
        String sentence = words.stream()
                               .reduce("", (acc, word) -> acc + " " + word)
                               .trim();
        System.out.println(sentence);  // Java is powerful
    }
}
```

Output:
```
Sum: 15
Product: 120
Max: 5
Java is powerful
```

#### Code Example (Broken)

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

        int result = numbers.stream()
                            .reduce((acc, curr) -> acc + curr); // ← returns Optional
        System.out.println(result);
    }
}
```

**Error:** `incompatible types: Optional<Integer> cannot be converted to int`

**Why it breaks:** `reduce` without an identity value returns `Optional<Integer>`, not `int` directly, because the stream could be empty. Assigning it directly to `int` fails at compile time. The fix is either to provide an identity value (`reduce(0, (acc, curr) -> acc + curr)`) or handle the `Optional` correctly:

```java
// Safe fix
Optional<Integer> result = numbers.stream()
                                  .reduce((acc, curr) -> acc + curr);
result.ifPresent(System.out::println);  // ✅
```

#### Key Takeaways

- The identity value is the neutral starting value for the accumulator — `0` for addition, `1` for multiplication
- `reduce` without an identity returns `Optional<T>` to handle the empty-stream case safely
- `reduce` processes elements one at a time, carrying a running result (the accumulator) through each step
- Built-in reductions (`sum`, `average`, `min`, `max`) are convenience methods that cover the most common numeric use cases

#### MCQ Review

**Q1.** What is the identity value in `reduce(0, (acc, curr) -> acc + curr)`?

- A) The first element of the stream ❌ — The identity is a fixed starting value, not taken from the stream
- B) `0` — the starting value that the accumulator begins with ✅ — The identity is the initial value before any elements are processed
- C) The last accumulated result ❌ — The identity is the first input, not the final output
- D) A neutral element that is only used when the stream is empty ❌ — The identity is always used as the starting point, not only when empty

**Q2.** Why does `reduce` without an identity value return `Optional<T>` instead of `T`?

- A) Because `reduce` always boxes primitive results into objects ❌ — Boxing is a separate concern unrelated to `Optional`
- B) Because the stream may be empty and there would be no valid result to return ✅ — `Optional` forces explicit handling of the no-result case
- C) Because `Optional` is faster than returning a raw type ❌ — `Optional` exists for correctness, not performance
- D) Because `T` cannot be inferred without an identity value ❌ — Type inference is not the reason

**Q3.** What does this code print?
```java
Arrays.asList(2, 3, 4)
      .stream()
      .reduce(10, (acc, curr) -> acc - curr);
```

- A) `9` ❌
- B) `-9` ❌
- C) `1` ✅ — Step by step: 10-2=8, 8-3=5, 5-4=1
- D) `24` ❌ — That would be a multiplication result

---

### 3.2 Grouping

#### Concept Explained

**Grouping** splits stream elements into **multiple buckets** based on a classifier function — equivalent to SQL's `GROUP BY`. The result is a `Map` where:
- The **key** is the value returned by the classifier
- The **value** is a `List` of all elements that produced that key (by default)

This is done via `Collectors.groupingBy()`, used as the argument to the terminal `collect()` operation.

`collect()` is a general-purpose terminal operation that accumulates elements into a container using a **Collector**. `Collectors` is a utility class providing ready-made collectors. A **downstream collector** can be added as a second argument to `groupingBy` to apply further processing to each bucket (e.g., counting, averaging, joining).

**Important:** `groupingBy` only creates keys for values that **actually appear** in the data. If no element maps to a key, that key does not exist in the map — accessing it returns `null`.

#### Syntax Rules

```java
// Basic grouping — groups elements into List buckets by default
Map<K, List<T>> result = stream.collect(
    Collectors.groupingBy(element -> classifierExpression)
);

// Downstream collector — apply further reduction to each bucket
Map<K, R> result = stream.collect(
    Collectors.groupingBy(
        element -> classifierExpression,
        Collectors.downstreamCollector()
    )
);
```

Common downstream collectors:

| Downstream Collector | What it produces per bucket |
|---|---|
| `Collectors.counting()` | `Long` count of elements |
| `Collectors.toList()` | `List` of elements (default behavior) |
| `Collectors.toSet()` | `Set` of elements |
| `Collectors.joining(", ")` | Concatenated `String` |
| `Collectors.summingInt(fn)` | `Integer` sum of a numeric field |
| `Collectors.averagingInt(fn)` | `Double` average of a numeric field |

#### Code Example (Working)

```java
import java.util.*;
import java.util.stream.*;

public class GroupingDemo {
    public static void main(String[] args) {

        List<String> names = Arrays.asList(
            "Alice", "Bob", "Amanda", "Brian", "Charlie", "Anna"
        );

        // Basic grouping — by first letter
        Map<Character, List<String>> grouped = names.stream()
            .collect(Collectors.groupingBy(name -> name.charAt(0)));

        grouped.forEach((letter, list) ->
            System.out.println(letter + " → " + list)
        );
    }
}
```

Output:
```
A → [Alice, Amanda, Anna]
B → [Bob, Brian]
C → [Charlie]
```

#### Code Example (Broken)

```java
import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

        Map<Integer, List<String>> grouped = names.stream()
            .collect(Collectors.groupingBy(name -> name.length()));

        System.out.println(grouped.get(5).get(0).toUpperCase());
        System.out.println(grouped.get(4).get(0).toUpperCase()); // ← BROKEN
    }
}
```

**Error:** `NullPointerException` at runtime

**Why it breaks:** `grouped.get(4)` returns `null` because no name in the list has length `4`. The map is `{5=[Alice], 3=[Bob], 7=[Charlie]}` — key `4` does not exist. Calling `.get(0)` on `null` throws a `NullPointerException`. Always use `getOrDefault()` for safe access:

```java
// Safe access
List<String> bucket = grouped.getOrDefault(4, Collections.emptyList());
```

#### Key Takeaways

- `groupingBy` default value type is `List<T>` — not a single element
- Keys are only created for values that actually appear in the data — missing keys return `null`
- Use `getOrDefault()` or `containsKey()` before accessing a bucket to avoid `NullPointerException`
- Downstream collectors allow further processing of each bucket (count, average, join, etc.)

#### MCQ Review

**Q1.** What is the default type of the value in a `Map` produced by `Collectors.groupingBy()`?

- A) `Set<T>` ❌ — Set is available as a downstream collector but is not the default
- B) `T` ❌ — A single element `T` would not allow multiple elements per group
- C) `List<T>` ✅ — By default, all elements sharing a key are collected into a `List`
- D) `Optional<T>` ❌ — `Optional` is used in reduction, not grouping

**Q2.** Given this code, what does the resulting map look like?
```java
List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5, 6);
Map<String, List<Integer>> result = nums.stream()
    .collect(Collectors.groupingBy(n -> n % 2 == 0 ? "even" : "odd"));
```

- A) `{true=[2,4,6], false=[1,3,5]}` ❌ — The classifier returns Strings "even"/"odd", not booleans
- B) `{even=[2,4,6], odd=[1,3,5]}` ✅ — The classifier produces String keys "even" and "odd"
- C) `{even=3, odd=3}` ❌ — That would require `Collectors.counting()` as a downstream collector
- D) `{0=[2,4,6], 1=[1,3,5]}` ❌ — These would be keys if the classifier was `n % 2` (an int), not a ternary returning strings

**Q3.** Which downstream collector would you use to count the number of elements in each group?

- A) `Collectors.summingInt()` ❌ — `summingInt` sums a numeric field of each element, not the count of elements
- B) `Collectors.toList()` ❌ — `toList` is the default behavior; it collects elements, not counts them
- C) `Collectors.joining()` ❌ — `joining` concatenates strings
- D) `Collectors.counting()` ✅ — Produces a `Long` count of elements per bucket

---

### 3.3 Partitioning

#### Concept Explained

**Partitioning** is a special case of grouping where the classifier is always a **boolean condition** (a `Predicate`). The result is always a `Map` with exactly **two keys** — `true` and `false`.

The key distinction from `groupingBy`:
- `partitioningBy` **always** produces both `true` and `false` keys, even if one bucket is empty
- `groupingBy` only creates keys that actually appear in the data — a missing key returns `null`

This makes `partitioningBy` safer when you know you always need both halves of a split.

**Grouping vs Partitioning at a glance:**

| | `groupingBy` | `partitioningBy` |
|---|---|---|
| Number of buckets | Any number | Always exactly 2 |
| Key type | Any type `K` | Always `Boolean` |
| Classifier | Any function | Must be a `Predicate` |
| Empty bucket | Not created | Always present (even if empty) |

#### Syntax Rules

```java
// Basic partitioning — values are List<T> by default
Map<Boolean, List<T>> result = stream.collect(
    Collectors.partitioningBy(element -> condition)
);

// With downstream collector
Map<Boolean, R> result = stream.collect(
    Collectors.partitioningBy(
        element -> condition,
        Collectors.downstreamCollector()
    )
);
```

- The classifier **must** return a `boolean` — `int`, `String`, or other types cause a compile-time error
- Both `true` and `false` keys are **always present** in the resulting map
- Downstream collectors work exactly as with `groupingBy`

#### Code Example (Working)

```java
import java.util.*;
import java.util.stream.*;

public class PartitioningDemo {
    public static void main(String[] args) {

        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8);

        // Partition into even and odd
        Map<Boolean, List<Integer>> partitioned = numbers.stream()
            .collect(Collectors.partitioningBy(n -> n % 2 == 0));

        System.out.println("Even: " + partitioned.get(true));
        System.out.println("Odd:  " + partitioned.get(false));
    }
}
```

Output:
```
Even: [2, 4, 6, 8]
Odd:  [1, 3, 5, 7]
```

#### Code Example (Broken)

```java
import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Alice", "Bob", "Charlie");

        Map<Boolean, List<String>> result = names.stream()
            .collect(Collectors.partitioningBy(
                name -> name.length()   // ← BROKEN
            ));
    }
}
```

**Error:** `incompatible types: int cannot be converted to boolean`

**Why it breaks:** `partitioningBy` requires a `Predicate<T>` — a function that returns a **boolean**. `name.length()` returns an `int`, not a `boolean`. There is no implicit conversion from `int` to `boolean` in Java. The fix:

```java
Collectors.partitioningBy(name -> name.length() > 3)  // ✅
```

#### Key Takeaways

- `partitioningBy` always produces exactly two buckets: `true` and `false`
- Both keys are always present in the map, even if one bucket is empty — unlike `groupingBy`
- The classifier must be a `Predicate` returning `boolean`; non-boolean expressions cause compile-time errors
- Use `partitioningBy` when you need both halves of a split guaranteed; use `groupingBy` when you need more than two groups

#### MCQ Review

**Q1.** What are the only possible keys in a `Map` returned by `partitioningBy`?

- A) `0` and `1` ❌ — These are integer values, not boolean
- B) `"true"` and `"false"` ❌ — These are String values, not boolean
- C) `true` and `false` ✅ — The map type is `Map<Boolean, List<T>>`; keys are Boolean values
- D) Any keys returned by the classifier function ❌ — That describes `groupingBy`; `partitioningBy` is fixed to two boolean keys

**Q2.** You partition a list where all elements satisfy the condition. What happens to the `false` bucket?

- A) The `false` key is absent from the map ❌ — That behavior belongs to `groupingBy`
- B) Accessing `result.get(false)` throws a `NullPointerException` ❌ — `partitioningBy` guarantees both keys exist
- C) The `false` key is present and maps to an empty `List` ✅ — Both keys always exist; empty buckets are represented as empty lists
- D) The `false` key maps to `null` ❌ — `null` values are a risk with `groupingBy`, not `partitioningBy`

**Q3.** Which of the following correctly uses `partitioningBy`?

- A) `Collectors.partitioningBy(n -> n * 2)` ❌ — Returns `int`, not `boolean`
- B) `Collectors.partitioningBy(n -> n > 10)` ✅ — Returns a `boolean`; valid `Predicate`
- C) `Collectors.partitioningBy(n -> String.valueOf(n))` ❌ — Returns `String`, not `boolean`
- D) `Collectors.partitioningBy(n -> n % 2)` ❌ — Returns `int`, not `boolean`

---

### 3.4 Parallel Streams

#### Concept Explained

By default, streams process elements **sequentially** — one at a time on a single thread. A **parallel stream** splits data into chunks, processes them simultaneously across **multiple threads** using Java's `ForkJoinPool`, then combines the results.

The goal is to leverage **multi-core processors** to speed up processing of large datasets — without manually managing threads.

```
Sequential:  [1, 2, 3, 4, 5, 6, 7, 8]  →  one thread processes all

Parallel:    [1, 2]  →  thread 1  ↘
             [3, 4]  →  thread 2   →  combine  →  final result
             [5, 6]  →  thread 3  ↗
             [7, 8]  →  thread 4  ↗
```

**Parallel streams are not always faster.** They carry overhead from splitting and merging. They help when: the dataset is large, operations are expensive per element, and operations are stateless and order-independent. They hurt when: the dataset is small, operations involve shared mutable state, or the source splits poorly (e.g., `LinkedList`).

#### Syntax Rules

```java
// From a collection — two equivalent ways
collection.parallelStream()
collection.stream().parallel()

// Converting back to sequential
parallelStream.sequential()

// Checking if a stream is parallel
stream.isParallel()  // returns boolean

// forEach — order not guaranteed in parallel
parallelStream.forEach(action)

// forEachOrdered — maintains encounter order even in parallel
parallelStream.forEachOrdered(action)
```

- **Never use shared mutable state** (e.g., `ArrayList`, `HashMap`) inside parallel stream operations
- Always use `collect()` to gather results from a parallel stream — it is thread-safe
- `forEachOrdered` on a parallel stream maintains order but reduces parallelism benefit

#### Code Example (Working)

```java
import java.util.Arrays;
import java.util.List;

public class ParallelStreamDemo {
    public static void main(String[] args) {

        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8);

        // Sequential — predictable order
        System.out.println("Sequential:");
        numbers.stream()
               .forEach(n -> System.out.print(n + " "));
        // 1 2 3 4 5 6 7 8

        System.out.println("\nParallel:");
        // Parallel — order not guaranteed
        numbers.parallelStream()
               .forEach(n -> System.out.print(n + " "));
        // e.g. 5 1 7 3 6 2 8 4  (varies per run)

        System.out.println("\nParallel sum (order-independent):");
        int sum = numbers.parallelStream()
                         .mapToInt(Integer::intValue)
                         .sum();
        System.out.println("Sum: " + sum);  // always 36
    }
}
```

#### Code Example (Broken)

```java
import java.util.*;
import java.util.stream.*;

public class Main {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
        List<Integer> results = new ArrayList<>();

        numbers.parallelStream()
               .filter(n -> n % 2 == 0)
               .forEach(n -> results.add(n));  // ← BROKEN

        System.out.println(results);
    }
}
```

**Error:** `ConcurrentModificationException` or **silent data corruption** at runtime — non-deterministic.

**Why it breaks:** Multiple threads simultaneously call `results.add(n)` on a plain `ArrayList`, which is **not thread-safe**. Depending on timing, this may throw an exception or silently produce an incorrect or incomplete list. Fix:

```java
List<Integer> results = numbers.parallelStream()
                               .filter(n -> n % 2 == 0)
                               .collect(Collectors.toList());  // ✅ thread-safe
```

#### Key Takeaways

- Parallel streams split work across multiple threads using `ForkJoinPool` — useful for large, CPU-intensive, stateless operations
- Never write to shared mutable state (e.g., `ArrayList`) from inside a parallel stream operation
- Use `collect()` instead of `forEach` + mutable container to gather results safely
- `forEachOrdered` preserves encounter order in parallel at the cost of reduced parallelism benefit
- Parallel streams are not always faster — small datasets and stateful operations often run slower in parallel

#### MCQ Review

**Q1.** Which of the following is a safe operation on a parallel stream?

- A) Adding elements to a shared `ArrayList` inside `forEach` ❌ — `ArrayList` is not thread-safe; this causes data corruption or exceptions
- B) Using `collect(Collectors.toList())` to gather results ✅ — The stream framework handles thread-safe combining internally
- C) Modifying a shared counter variable inside `map` ❌ — Shared mutable state causes race conditions
- D) Reading and writing a shared `HashMap` inside `forEach` ❌ — `HashMap` is not thread-safe under concurrent modification

**Q2.** What is the key difference between `forEach` and `forEachOrdered` on a parallel stream?

- A) `forEachOrdered` runs faster because it skips synchronization ❌ — It is actually slower because threads must coordinate
- B) `forEach` always processes in insertion order; `forEachOrdered` does not ❌ — This is the opposite of reality
- C) `forEachOrdered` guarantees encounter order is maintained; `forEach` does not ✅ — `forEachOrdered` forces threads to process in original order
- D) There is no difference — both behave identically on parallel streams ❌ — They differ specifically in order guarantees

**Q3.** In which scenario would a parallel stream most likely provide a real performance benefit?

- A) Summing a list of 10 integers ❌ — Too small; parallelism overhead outweighs any benefit
- B) Printing each element of a small list to the console ❌ — I/O operations do not benefit from parallelism this way
- C) Computing a complex mathematical transformation on a list of 10 million numbers ✅ — Large dataset + expensive per-element operation = ideal use case for parallel streams
- D) Iterating over a `LinkedList` with simple string formatting ❌ — `LinkedList` splits poorly and the operation is cheap

---

## 3. Important APIs & Methods

---

### `java.util.function.Predicate<T>`
**Purpose:** Represents a boolean-valued function of one argument. Used in `filter`, `partitioningBy`, and anywhere a condition is needed.
**Usage Example:**
```java
Predicate<String> isLong = s -> s.length() > 5;
System.out.println(isLong.test("Hello"));     // false
System.out.println(isLong.test("Hello World")); // true
```
**Common Pitfall:** Forgetting that `Predicate` returns `boolean` and trying to assign a lambda that returns another type to it.

---

### `java.util.function.Function<T, R>`
**Purpose:** Represents a function that takes one argument of type `T` and returns a result of type `R`. Used in `map`, `groupingBy`, and transformation pipelines.
**Usage Example:**
```java
Function<String, Integer> length = String::length;
System.out.println(length.apply("Hello")); // 5
```
**Common Pitfall:** Confusing `Function<T, R>` with `UnaryOperator<T>` — use `UnaryOperator<T>` when input and output type are the same.

---

### `java.util.function.Consumer<T>`
**Purpose:** Represents an operation that takes a single input and returns nothing. Used in `forEach` and anywhere a side-effect operation is needed.
**Usage Example:**
```java
Consumer<String> print = s -> System.out.println(">> " + s);
print.accept("Java"); // >> Java
```
**Common Pitfall:** Using `Consumer` where a `Function` is needed — if you need a return value, use `Function`, not `Consumer`.

---

### `java.util.function.Supplier<T>`
**Purpose:** Represents a supplier of results — takes no input, returns a value. Used for lazy initialization, factory methods, and `Optional.orElseGet()`.
**Usage Example:**
```java
Supplier<List<String>> listFactory = ArrayList::new;
List<String> list = listFactory.get();
```
**Common Pitfall:** Calling `get()` multiple times on the same `Supplier` — depending on the implementation, it may or may not produce a new object each time.

---

### `java.util.stream.Stream<T>#filter`
**Purpose:** Intermediate operation. Keeps only elements for which the given `Predicate` returns `true`.
**Usage Example:**
```java
List<Integer> evens = Stream.of(1, 2, 3, 4, 5)
    .filter(n -> n % 2 == 0)
    .collect(Collectors.toList()); // [2, 4]
```
**Common Pitfall:** Expecting `filter` to modify elements — it only keeps or discards them. Use `map` to transform.

---

### `java.util.stream.Stream<T>#map`
**Purpose:** Intermediate operation. Transforms each element using a `Function`, potentially changing the stream's type.
**Usage Example:**
```java
List<Integer> lengths = Stream.of("Alice", "Bob")
    .map(String::length)
    .collect(Collectors.toList()); // [5, 3]
```
**Common Pitfall:** Using `map` when `flatMap` is needed — if your mapping function returns a `Stream`, `map` produces `Stream<Stream<T>>`; use `flatMap` to flatten.

---

### `java.util.stream.Stream<T>#sorted`
**Purpose:** Intermediate operation. Sorts elements in natural order or by a provided `Comparator`.
**Usage Example:**
```java
Stream.of("Charlie", "Alice", "Bob")
    .sorted()
    .forEach(System.out::println); // Alice Bob Charlie
```
**Common Pitfall:** Using `sorted()` on a stream of objects that don't implement `Comparable` — throws `ClassCastException` at runtime. Use `sorted(Comparator)` instead.

---

### `java.util.stream.Stream<T>#forEach`
**Purpose:** Terminal operation. Executes a `Consumer` action for each element. Consumes the stream.
**Usage Example:**
```java
Stream.of(1, 2, 3).forEach(System.out::println);
```
**Common Pitfall:** Attempting to chain operations after `forEach` — it returns `void`. All intermediate operations must come before it.

---

### `java.util.stream.Stream<T>#reduce`
**Purpose:** Terminal operation. Collapses stream elements into a single value using an accumulator function.
**Usage Example:**
```java
int sum = Stream.of(1, 2, 3, 4, 5)
    .reduce(0, (acc, curr) -> acc + curr); // 15
```
**Common Pitfall:** Forgetting that `reduce` without an identity returns `Optional<T>` — assigning directly to `T` causes a compile-time error.

---

### `java.util.stream.Stream<T>#collect`
**Purpose:** Terminal operation. Accumulates stream elements into a container using a `Collector`.
**Usage Example:**
```java
List<String> list = Stream.of("a", "b", "c")
    .collect(Collectors.toList());
```
**Common Pitfall:** Using `forEach` + mutable container instead of `collect` in parallel streams — `collect` is thread-safe; `forEach` + `ArrayList` is not.

---

### `java.util.stream.IntStream#range` and `#rangeClosed`
**Purpose:** Produces a sequential `IntStream` of integers. `range` is exclusive of the end; `rangeClosed` is inclusive.
**Usage Example:**
```java
IntStream.range(1, 5).forEach(System.out::print);       // 1234
IntStream.rangeClosed(1, 5).forEach(System.out::print); // 12345
```
**Common Pitfall:** Confusing `range` (exclusive end) and `rangeClosed` (inclusive end) — a common off-by-one error.

---

### `java.util.stream.Collectors#groupingBy`
**Purpose:** Collector that groups elements by a classifier function into a `Map<K, List<T>>`. Supports downstream collectors.
**Usage Example:**
```java
Map<Integer, List<String>> byLength = Stream.of("Hi", "Hello", "Hey")
    .collect(Collectors.groupingBy(String::length));
// {2=[Hi], 5=[Hello], 3=[Hey]}
```
**Common Pitfall:** Accessing a key that doesn't exist in the map returns `null`, causing `NullPointerException`. Use `getOrDefault()`.

---

### `java.util.stream.Collectors#partitioningBy`
**Purpose:** Collector that splits elements into two groups (`true`/`false`) based on a `Predicate`. Both keys always exist.
**Usage Example:**
```java
Map<Boolean, List<Integer>> result = Stream.of(1, 2, 3, 4)
    .collect(Collectors.partitioningBy(n -> n % 2 == 0));
// {true=[2, 4], false=[1, 3]}
```
**Common Pitfall:** Passing a non-boolean expression as the classifier — causes a compile-time error since `partitioningBy` strictly requires a `Predicate`.

---

### `java.util.stream.Collectors#counting`
**Purpose:** Downstream collector that counts the number of elements in each group. Returns `Long`.
**Usage Example:**
```java
Map<Boolean, Long> counts = Stream.of(1, 2, 3, 4)
    .collect(Collectors.partitioningBy(n -> n > 2, Collectors.counting()));
// {true=2, false=2}
```
**Common Pitfall:** Expecting `Integer` instead of `Long` — `counting()` always returns `Long`.

---

### `java.util.stream.Collectors#joining` ⚠️ Not covered in session — included for completeness
**Purpose:** Downstream collector that concatenates string elements, optionally with a delimiter, prefix, and suffix.
**Usage Example:**
```java
String result = Stream.of("Alice", "Bob", "Charlie")
    .collect(Collectors.joining(", ", "[", "]"));
// [Alice, Bob, Charlie]
```
**Common Pitfall:** Using `joining` on a non-`String` stream — requires `map(Object::toString)` first.

---

### `java.util.stream.Stream<T>#flatMap` ⚠️ Not covered in session — included for completeness
**Purpose:** Intermediate operation. Maps each element to a stream and flattens all streams into one. Used when each element maps to multiple elements.
**Usage Example:**
```java
List<List<Integer>> nested = List.of(List.of(1, 2), List.of(3, 4));
List<Integer> flat = nested.stream()
    .flatMap(List::stream)
    .collect(Collectors.toList()); // [1, 2, 3, 4]
```
**Common Pitfall:** Using `map` instead of `flatMap` when the mapping function returns a `Stream` — produces `Stream<Stream<T>>` instead of a flat `Stream<T>`.

---

### `java.util.stream.Stream<T>#distinct` ⚠️ Not covered in session — included for completeness
**Purpose:** Intermediate operation. Returns a stream with duplicate elements removed.
**Usage Example:**
```java
Stream.of(1, 2, 2, 3, 3, 3).distinct().forEach(System.out::print); // 123
```
**Common Pitfall:** Relying on `distinct` with custom objects without overriding `equals` and `hashCode` — duplicates won't be detected.

---

### `java.util.stream.Stream<T>#limit` and `#skip` ⚠️ Not covered in session — included for completeness
**Purpose:** `limit(n)` truncates the stream to the first `n` elements. `skip(n)` skips the first `n` elements.
**Usage Example:**
```java
Stream.of(1, 2, 3, 4, 5).skip(2).limit(2).forEach(System.out::print); // 34
```
**Common Pitfall:** Using `limit` and `skip` with parallel streams — may degrade performance as ordering must be maintained.

---

### `java.util.stream.Collectors#toUnmodifiableList` ⚠️ Not covered in session — included for completeness
**Purpose:** Collector that gathers elements into an unmodifiable `List` (Java 10+). Preferred over `toList()` when immutability is required.
**Usage Example:**
```java
List<String> immutable = Stream.of("a", "b")
    .collect(Collectors.toUnmodifiableList());
```
**Common Pitfall:** Attempting to add or remove elements from the resulting list — throws `UnsupportedOperationException`.

---

### `java.util.Optional<T>` ⚠️ Not covered in session — included for completeness
**Purpose:** A container that may or may not hold a value. Used as the return type of `reduce` (no identity), `min`, `max`, `findFirst`, etc., to avoid returning `null`.
**Usage Example:**
```java
Optional<String> opt = Stream.of("Alice", "Bob")
    .filter(s -> s.startsWith("Z"))
    .findFirst();
opt.ifPresent(System.out::println); // prints nothing — empty Optional
```
**Common Pitfall:** Calling `opt.get()` without checking `opt.isPresent()` first — throws `NoSuchElementException` if empty. Prefer `ifPresent`, `orElse`, or `orElseGet`.

---

## 4. Common Mistakes & Pitfalls

**1. Reusing a consumed stream**
A stream cannot be used after a terminal operation is called. This throws `IllegalStateException` at runtime — not a compile-time error, so it can be missed.
```java
IntStream s = IntStream.of(1, 2, 3);
s.sum();
s.average(); // ❌ IllegalStateException
```

**2. Chaining after a terminal operation**
`forEach`, `collect`, `reduce`, `sum`, etc., all return either `void` or a final value. Nothing can be chained after them. Intermediate operations (`filter`, `map`, `sorted`) must always come first.
```java
stream.forEach(System.out::println).sorted(); // ❌ cannot chain on void
```

**3. Missing semicolons inside lambda bodies**
When a lambda body uses `{ }`, every statement inside must end with a semicolon — just like in a regular method body.
```java
list.forEach(x -> {
    System.out.println(x * 2)  // ❌ missing semicolon
});
```

**4. Mixing explicit and inferred parameter types in lambdas**
Either all parameter types are explicit, or all are inferred. Mixing is not allowed.
```java
(int a, b) -> a + b  // ❌ mixing explicit int and inferred b
```

**5. Adding a second abstract method to a `@FunctionalInterface`**
The annotation enforces the single-abstract-method rule at compile time. Two abstract methods break lambda compatibility.

**6. Assigning `reduce` (no identity) result to a raw type**
`reduce` without an identity returns `Optional<T>`, not `T`. Assigning to `int` or `T` directly is a compile-time error.
```java
int result = stream.reduce((a, b) -> a + b); // ❌ Optional<Integer> ≠ int
```

**7. Accessing a non-existent key from `groupingBy` result**
`groupingBy` only creates keys for values that appear in the data. Accessing a missing key returns `null`, leading to `NullPointerException`.
```java
grouped.get(99).get(0); // ❌ if key 99 doesn't exist, get() returns null
```

**8. Passing a non-boolean expression to `partitioningBy`**
`partitioningBy` requires a `Predicate` — a function that returns `boolean`. Returning `int` or `String` causes a compile-time error.
```java
Collectors.partitioningBy(n -> n * 2)          // ❌ returns int
Collectors.partitioningBy(n -> String.valueOf(n)) // ❌ returns String
```

**9. Writing to shared mutable state in parallel streams**
`ArrayList`, `HashMap`, and plain counters are not thread-safe. Using them inside `forEach` in a parallel stream causes data corruption or `ConcurrentModificationException`.
```java
List<Integer> results = new ArrayList<>();
stream.parallelStream().forEach(n -> results.add(n)); // ❌ not thread-safe
// Fix: use collect() instead
```

**10. Expecting ordered output from `parallelStream().forEach()`**
Parallel streams do not guarantee element processing order. Use `forEachOrdered` if order must be preserved — though this reduces parallelism benefit.

**11. Assuming parallel streams are always faster**
Parallel streams have overhead from splitting and merging. On small datasets or with cheap operations, sequential streams are often faster. Always profile before committing to parallel.

**12. Confusing `IntStream.range` and `IntStream.rangeClosed`**
`range(1, 5)` produces `1, 2, 3, 4` (end exclusive). `rangeClosed(1, 5)` produces `1, 2, 3, 4, 5` (end inclusive). Confusing the two is a common off-by-one mistake.

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| Lambda Expressions | Pass behavior as a value without anonymous inner class boilerplate | `(params) -> expression` or `(params) -> { statements; }` | Missing `;` inside `{ }` blocks; mixing explicit and inferred types |
| Functional Interfaces | Give lambdas a type via a single-abstract-method contract | `@FunctionalInterface`; `Predicate`, `Function`, `Consumer`, `Supplier` | Adding a second abstract method breaks lambda compatibility |
| Object & Primitive Streams | Declarative, lazy sequence processing without explicit iteration | `collection.stream()`, `IntStream.range()`, `IntStream.rangeClosed()` | Streams are single-use; reuse throws `IllegalStateException` |
| filter / map / forEach / sorted | Transform and consume stream elements through a pipeline | `filter(Predicate)`, `map(Function)`, `sorted()`, `forEach(Consumer)` | `forEach` is terminal — nothing can be chained after it |
| Reduction | Collapse all stream elements into a single result | `reduce(identity, accumulator)`, `sum()`, `count()` | `reduce` without identity returns `Optional<T>`, not `T` |
| Grouping | Split elements into named buckets based on a classifier | `Collectors.groupingBy(classifier)` | Missing keys return `null`; always use `getOrDefault()` |
| Partitioning | Split elements into exactly two buckets (true/false) | `Collectors.partitioningBy(Predicate)` | Classifier must return `boolean`; `int`/`String` cause compile error |
| Parallel Streams | Process stream elements concurrently across multiple threads | `collection.parallelStream()`, `stream.parallel()` | Never use shared mutable state; always use `collect()` not `forEach` + list |

---

## 6. Revision Checklist

### Lambda Expressions
- [ ] I can write a lambda with no parameters, one parameter, and multiple parameters
- [ ] I know when parentheses around a single parameter are optional
- [ ] I know when curly braces and `return` are required inside a lambda body
- [ ] I understand that parameter types are inferred and mixing explicit/inferred is not allowed
- [ ] I can explain how lambdas replace anonymous inner classes

### Functional Interfaces
- [ ] I can define the term "functional interface" and the one-abstract-method rule
- [ ] I know what `@FunctionalInterface` does and when to use it
- [ ] I know the four core built-in functional interfaces: `Predicate`, `Function`, `Consumer`, `Supplier`
- [ ] I know each interface's abstract method name and signature
- [ ] I can create a custom functional interface and assign a lambda to it
- [ ] I understand why adding a second abstract method breaks lambda compatibility

### Object & Primitive Streams
- [ ] I can create an object stream from a collection and from explicit values
- [ ] I can create `IntStream`, `LongStream`, `DoubleStream` directly
- [ ] I know the difference between `IntStream.range` (exclusive) and `IntStream.rangeClosed` (inclusive)
- [ ] I can convert between object and primitive streams using `mapToInt()` and `boxed()`
- [ ] I understand why `IntStream` exists separately from `Stream<Integer>` (boxing overhead)
- [ ] I know that streams are single-use and can explain the `IllegalStateException`

### Stream Operations: filter, map, forEach, sorted
- [ ] I can explain the difference between intermediate and terminal operations
- [ ] I know that intermediate operations are lazy and don't execute without a terminal operation
- [ ] I can use `filter` with a `Predicate` to keep matching elements
- [ ] I can use `map` with a `Function` to transform elements, including changing the stream type
- [ ] I can use `sorted()` for natural order and `sorted(Comparator)` for custom order
- [ ] I can use `forEach` to consume each element
- [ ] I know that `forEach` returns `void` and nothing can be chained after it

### Reduction
- [ ] I can use `reduce` with an identity value (returns `T`)
- [ ] I can use `reduce` without an identity value (returns `Optional<T>`)
- [ ] I can explain what the identity value is and give examples (`0` for sum, `1` for product)
- [ ] I can trace through a `reduce` step-by-step with the accumulator
- [ ] I know the built-in reductions: `sum()`, `count()`, `min()`, `max()`, `average()`
- [ ] I know why `reduce` without an identity returns `Optional` and how to handle it safely

### Grouping
- [ ] I can use `Collectors.groupingBy` with a classifier function
- [ ] I know the default value type of a `groupingBy` map is `List<T>`
- [ ] I can use downstream collectors: `counting()`, `averagingInt()`, `mapping()`, `joining()`
- [ ] I know that `groupingBy` only creates keys for values present in the data
- [ ] I can use `getOrDefault()` to safely access potentially missing keys

### Partitioning
- [ ] I can use `Collectors.partitioningBy` with a `Predicate`
- [ ] I know that `partitioningBy` always produces exactly two keys: `true` and `false`
- [ ] I know that both keys are always present even if one bucket is empty
- [ ] I can compare `partitioningBy` and `groupingBy` and know when to use each
- [ ] I know that passing a non-boolean expression to `partitioningBy` is a compile-time error

### Parallel Streams
- [ ] I can create a parallel stream using `parallelStream()` and `stream().parallel()`
- [ ] I understand that parallel streams split work across threads using `ForkJoinPool`
- [ ] I know why writing to shared mutable state in a parallel stream is unsafe
- [ ] I can use `collect()` safely in parallel streams instead of `forEach` + mutable container
- [ ] I know the difference between `forEach` (unordered) and `forEachOrdered` (ordered) in parallel
- [ ] I can identify scenarios where parallel streams are beneficial vs harmful

---
*Generated from a live learning session covering Functional Programming in Modern Java.*
