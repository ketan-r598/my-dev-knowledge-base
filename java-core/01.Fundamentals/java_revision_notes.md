# Java Core Fundamentals – Java Learning Material

## 1. Overview
- What this topic is: Core Java fundamentals covering data types, expressions, APIs, and text handling.
- Why it exists: To build the base required for writing any Java program.
- Where it fits: Foundation for all higher-level Java concepts.

---

## 2. Sub-topics

### Data Types
- Concept Explained: Defines what kind of data a variable can hold.
- Syntax Rules:
  - int, double, boolean, char, String
- Code Example (Working):
```java
int a = 10;
double b = 5.5;
boolean flag = true;
char c = 'A';
String s = "Hello";
```
- Code Example (Broken):
```java
int x = "10";
```
Error: incompatible types (String → int)
- Key Takeaways:
  - Strong typing
- MCQ Review: Not asked

---

### Primitives vs Wrapper Classes
- Concept Explained: Primitive = value, Wrapper = object
- Code Example (Working):
```java
Integer x = 10;
```
- Code Example (Broken):
```java
Integer x = null;
int y = x;
```
Error: NullPointerException
- Key Takeaways:
  - Wrappers can be null

---

### Type Promotion & Casting
- Concept Explained: Conversion between types
- Code Example (Working):
```java
double d = 10;
int x = (int)10.5;
```
- Code Example (Broken):
```java
int x = 10.5;
```
Error: lossy conversion

---

### Arithmetic & Boolean Expressions
- Concept Explained: Combine values using operators
- Code Example (Working):
```java
int result = 10 + 5 * 2;
boolean check = result > 10 && result < 30;
```
- Code Example (Broken):
```java
boolean x = 10 + 5;
```
Error: type mismatch

---

### Math API
- Concept Explained: Static math utility methods
- Code Example (Working):
```java
Math.sqrt(16);
Math.max(10, 20);
```
- Code Example (Broken):
```java
Math m = new Math();
```
Error: constructor is private
- MCQ Review:
Q1: B, Q2: B, Q3: C

---

### Parentheses Precedence
- Concept Explained: Order of execution
- Code Example (Working):
```java
int x = 10 + 5 * 2;
int y = (10 + 5) * 2;
```
- Code Example (Broken):
```java
int x = 10 + 5 * 2 > 20 && 3;
```
Error: boolean vs int mismatch
- MCQ Review:
Q1: B, Q2: B, Q3: B

---

### String Class
- Concept Explained: Immutable text representation
- Code Example (Working):
```java
String a = "Java";
String b = "Java";
System.out.println(a.equals(b));
```
- Code Example (Broken):
```java
"Hello".charAt(5);
```
Error: StringIndexOutOfBoundsException
- MCQ Review:
Q1: B, Q2: B, Q3: A

---

### StringBuilder
- Concept Explained: Mutable string alternative
- Code Example (Working):
```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" World");
```
- Code Example (Broken):
```java
StringBuilder sb = "Hello";
```
Error: incompatible types
- MCQ Review:
Q1: C, Q2: B, Q3: B

---

### Text Blocks
- Concept Explained: Multi-line strings
- Code Example (Working):
```java
String json = """
{
  "name": "Ketan"
}
""";
```
- Code Example (Broken):
```java
String s = """
Hello
World;
```
Error: not closed
- MCQ Review:
Q1: B, Q2: C, Q3: C

---

## 3. Important APIs & Methods

### java.lang.Math
- Purpose: math operations
- Example:
```java
Math.sqrt(16);
```
- Pitfall: instantiation

### java.lang.String
- Purpose: text handling
- Example:
```java
"hello".toUpperCase();
```
- Pitfall: ==

### java.lang.StringBuilder
- Purpose: mutable string
- Example:
```java
new StringBuilder().append("a");
```
- Pitfall: immutability assumption

---

## 4. Common Mistakes
- == vs equals
- assuming String mutation
- Math instantiation
- index errors

---

## 5. Quick Table

| Topic | Purpose | Syntax | Watch |
|------|--------|--------|------|
| Data Types | store data | int | mismatch |
| Math | calc | sqrt | no new |
| String | text | equals | == |
| Builder | perf | append | mutable |

---

## 6. Checklist

- [ ] Data Types
- [ ] Wrapper
- [ ] Casting
- [ ] Expressions
- [ ] Math
- [ ] Precedence
- [ ] String
- [ ] Builder
- [ ] Text Blocks
