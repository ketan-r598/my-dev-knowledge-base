# Collections & Data Structures – Java Learning Material

---

## 1. Overview

### What this topic is and why it exists in Java

Java programs constantly need to store, organize, retrieve, and manipulate groups of data. The **Collections & Data Structures** topic covers the built-in tools Java provides to do this efficiently and correctly.

At its core, this topic answers one question: **"What container should I use to hold my data, and how do I work with it?"**

Java provides two layers of tools:

- **Arrays** — the most primitive, lowest-level container. Fixed size, fast, simple.
- **Collections Framework** (`java.util`) — a richer set of interfaces and classes that handle dynamic sizing, uniqueness, key-value pairing, and double-ended access.

### Where it fits in the bigger picture

```
Java Fundamentals
    └── Data Storage & Organization
            ├── Arrays                  ← Fixed-size, primitive container
            └── Collections Framework
                    ├── List            ← Ordered, dynamic, duplicates allowed
                    ├── Set             ← Unique elements only
                    ├── Map             ← Key-value pairs
                    └── Deque           ← Double-ended queue (Stack + Queue)
```

Understanding this topic is a prerequisite for algorithms, data processing, APIs, backend development, and nearly every real Java application.

---

## 2. Sub-topics

---

### 2.1 Arrays — Creation and Manipulation

#### Concept Explained

An **array** in Java is a fixed-size, ordered container that holds multiple values of the **same data type** under a single variable name. Each value is accessed by its **index**, starting from `0`.

Arrays are the most basic data structure in Java. They are stored in **contiguous memory**, making index-based access very fast. However, their size is fixed at creation and cannot change.

#### Syntax Rules

- Declare: `int[] arr;`
- Declare + allocate: `int[] arr = new int[5];`
- Declare + allocate + initialize: `int[] arr = {1, 2, 3};`
- Access element: `arr[i]`
- Update element: `arr[i] = value;`
- Get length: `arr.length` — property, no parentheses
- First element: `arr[0]`
- Last element: `arr[arr.length - 1]`
- Default values on `new int[n]`: `int/long/short → 0`, `double/float → 0.0`, `boolean → false`, `String/objects → null`

#### Code Example (Working)

```java
public class ArrayDemo {
    public static void main(String[] args) {

        int[] grades = {90, 85, 78, 92, 88};

        // READ an element
        System.out.println(grades[0]);     // Output: 90

        // UPDATE an element
        grades[2] = 100;
        System.out.println(grades[2]);     // Output: 100

        // CHECK length
        System.out.println(grades.length); // Output: 5

        // LOOP through the array
        for (int i = 0; i < grades.length; i++) {
            System.out.println("Grade " + i + ": " + grades[i]);
        }
    }
}
```

#### Code Example (Broken)

```java
public class BrokenArray {
    public static void main(String[] args) {
        int[] numbers = {10, 20, 30};
        System.out.println(numbers[3]); // ← BUG: index 3 does not exist
    }
}
```

**Error:**
```
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException:
Index 3 out of bounds for length 3
```

**Why:** The array has 3 elements at indices `0`, `1`, `2`. Index `3` does not exist. This is a **runtime error** — Java compiles it without complaint.

**Fix:** Use `numbers[2]` or `numbers[numbers.length - 1]` for the last element.

#### Key Takeaways

- Arrays are **zero-indexed** — last valid index is always `length - 1`
- Size is **fixed at creation** — cannot grow or shrink
- Use `.length` (no parentheses) — not `.length()`
- Printing an array directly gives a memory address — use `Arrays.toString(arr)`

#### MCQ Review

**Q1.** What is the output of:
```java
int[] arr = new int[4];
System.out.println(arr[2]);
```
- A) `null` — ❌ `null` is for object types, not `int`
- B) `4` — ❌ `4` is the array size, not a value
- C) `0` — ✅ **Correct.** Default value for `int` is `0`
- D) Compile error — ❌ Valid syntax

---

**Q2.** Which correctly creates an array of 3 Strings?
- A) `String arr = new String[3];` — ❌ Missing `[]` in type declaration
- B) `String[] arr = new String[3];` — ✅ **Correct.** Proper syntax
- C) `String[] arr = new String(3);` — ❌ `new String(3)` is not valid
- D) `String arr[] = {3};` — ❌ `{3}` is an int literal, not a String

---

**Q3.** `int[] data = {5, 10, 15, 20};` — what is `data.length`?
- A) `3` — ❌ That is the last index, not the length
- B) `4` — ✅ **Correct.** Four elements in the initializer
- C) `20` — ❌ That is the last value, not the length
- D) `5` — ❌ That is the first value, not the length

---

### 2.2 Collections Framework — List

#### Concept Explained

A **List** is an **ordered, index-based collection** that can hold duplicate values and **grows or shrinks dynamically**. It is part of Java's `java.util` Collections Framework.

`List` is an **interface**. The two most common implementations are:
- `ArrayList` — backed by a dynamic array. Fast for index-based reads.
- `LinkedList` — backed by doubly-linked nodes. Fast for inserts/deletes at ends.

`ArrayList` is the standard default choice for most use cases.

#### Syntax Rules

- Import: `import java.util.ArrayList;` and `import java.util.List;`
- Create: `List<String> list = new ArrayList<>();`
- Always use the **interface type** on the left (`List`), implementation on the right (`ArrayList`)
- Generic type `<T>` enforces type safety at compile time
- Size: `.size()` — method, needs `()`. Not `.length`
- No `set.get(0)` style on Set — only List supports index-based access

#### Code Example (Working)

```java
import java.util.ArrayList;
import java.util.List;

public class ListDemo {
    public static void main(String[] args) {

        List<String> fruits = new ArrayList<>();

        // ADD elements
        fruits.add("Apple");
        fruits.add("Mango");
        fruits.add("Banana");
        fruits.add("Mango");   // duplicates are allowed

        // READ by index
        System.out.println(fruits.get(0));   // Output: Apple

        // UPDATE by index
        fruits.set(1, "Grapes");
        System.out.println(fruits.get(1));   // Output: Grapes

        // REMOVE by index
        fruits.remove(2);

        // SIZE
        System.out.println(fruits.size());   // Output: 3

        // LOOP
        for (String fruit : fruits) {
            System.out.println(fruit);
        }
    }
}
```

#### Code Example (Broken)

```java
import java.util.ArrayList;
import java.util.List;

public class BrokenList {
    public static void main(String[] args) {
        List<String> cities = new ArrayList<>();
        cities.add("Delhi");
        cities.add("Mumbai");

        System.out.println(cities.get(2)); // ← BUG: index 2 does not exist
    }
}
```

**Error:**
```
Exception in thread "main" java.lang.IndexOutOfBoundsException:
Index: 2, Size: 2
```

**Why:** List has 2 elements at indices `0` and `1`. Index `2` does not exist. This is a **runtime error**.

**Fix:** Use `cities.get(1)` or check `cities.size()` before accessing.

#### Key Takeaways

- `List` is an **interface** — cannot be instantiated with `new List<>()`
- `list.remove(1)` removes by **index**, not value — use `list.remove(Integer.valueOf(1))` to remove by value
- Use `.size()` not `.length` on Lists
- Modifying a List while iterating causes `ConcurrentModificationException`

#### MCQ Review

**Q1.** What is the output of:
```java
List<Integer> nums = new ArrayList<>();
nums.add(10);
nums.add(20);
nums.add(30);
nums.remove(1);
System.out.println(nums.size());
```
- A) `3` — ❌ An element was removed
- B) `1` — ❌ Only one element was removed, not two
- C) `2` — ✅ **Correct.** `remove(1)` removes by index → removes `20`. List is `[10, 30]`, size = `2`
- D) Compile error — ❌ Valid syntax

> **Trap:** `remove(1)` uses `int` → Java treats it as **index**, not value.

---

**Q2.** Which is true about `List`?
- A) A List does not allow duplicates — ❌ Lists allow duplicates
- B) A List is a class, not an interface — ❌ `List` is an interface
- C) A List maintains insertion order and allows duplicates — ✅ **Correct.**
- D) `ArrayList` and `LinkedList` cannot both implement `List` — ❌ Both implement `List`

---

**Q3.** What is wrong with: `ArrayList<String> names = new List<>();`?
- A) `String` is not valid generic type — ❌ `String` is perfectly valid
- B) You cannot instantiate an interface with `new` — ✅ **Correct.** `List` is an interface
- C) `ArrayList` cannot hold `String` values — ❌ It can
- D) Nothing is wrong — ❌ This is a compile error

---

### 2.3 Collections Framework — Set

#### Concept Explained

A **Set** is a collection that stores **unique elements only** — it does not allow duplicates. It is purpose-built for situations where you only care whether something is **present or absent**, not its position or count.

`Set` is an **interface**. Common implementations:
- `HashSet` — no guaranteed order, fastest
- `LinkedHashSet` — maintains insertion order
- `TreeSet` — elements stored in sorted order

`HashSet` is the standard default choice.

#### Syntax Rules

- Import: `import java.util.HashSet;` and `import java.util.Set;`
- Create: `Set<String> set = new HashSet<>();`
- `set.add(e)` returns `boolean` — `true` if added, `false` if duplicate
- No `get(index)` method — Sets are not index-based
- No guaranteed iteration order with `HashSet`
- `TreeSet` does **not** accept `null` — throws `NullPointerException`
- `HashSet` and `LinkedHashSet` accept **one** `null`

#### Code Example (Working)

```java
import java.util.HashSet;
import java.util.Set;

public class SetDemo {
    public static void main(String[] args) {

        Set<String> countries = new HashSet<>();

        // ADD elements
        countries.add("India");
        countries.add("Japan");
        countries.add("Brazil");
        countries.add("India");   // duplicate — silently ignored

        // SIZE — only 3, not 4
        System.out.println(countries.size());          // Output: 3

        // CHECK presence
        System.out.println(countries.contains("Japan")); // Output: true

        // REMOVE
        countries.remove("Brazil");

        // LOOP — order not guaranteed with HashSet
        for (String country : countries) {
            System.out.println(country);
        }
    }
}
```

#### Code Example (Broken)

```java
import java.util.HashSet;
import java.util.Set;

public class BrokenSet {
    public static void main(String[] args) {
        Set<String> tags = new HashSet<>();
        tags.add("Java");
        tags.add("Python");
        tags.add("SQL");

        System.out.println(tags.get(0)); // ← BUG: Set has no get() method
    }
}
```

**Error:**
```
error: cannot find symbol
        System.out.println(tags.get(0));
                               ^
  symbol:   method get(int)
  location: variable tags of type Set<String>
```

**Why:** `Set` is not index-based. There is no `get(index)` method. This is a **compile-time error**.

**Fix:** Use `contains()` to check presence, or a for-each loop to process all elements. If index access is needed, use a `List` instead.

#### Key Takeaways

- Sets **silently ignore** duplicates — no exception is thrown
- `add()` returns `false` for duplicates — check it if duplicate detection matters
- Never call `get(index)` on a Set — compile error
- `HashSet` order is unpredictable — never write code that depends on it

#### MCQ Review

**Q1.** Output of:
```java
Set<Integer> nums = new HashSet<>();
nums.add(5); nums.add(10); nums.add(5); nums.add(15);
System.out.println(nums.size());
```
- A) `4` — ❌ Duplicate `5` is ignored
- B) `2` — ❌ Not that many removed
- C) `3` — ✅ **Correct.** Set holds `{5, 10, 15}` — size = 3
- D) Compile error — ❌ Valid syntax

---

**Q2.** Which is true about `HashSet`?
- A) It allows one `null` value — ✅ **Correct.** `HashSet` accepts exactly one `null`
- B) It maintains insertion order — ❌ That is `LinkedHashSet`
- C) It allows duplicate elements — ❌ No duplicates allowed in any Set
- D) It supports `get(index)` — ❌ No index-based access in Set

---

**Q3.** Set that iterates in **sorted order**?
- A) `HashSet` — ❌ No guaranteed order
- B) `ArrayList` — ❌ Not a Set
- C) `LinkedHashSet` — ❌ Maintains insertion order, not sorted order
- D) `TreeSet` — ✅ **Correct.** Stores elements in natural sorted order

---

### 2.4 Collections Framework — Map

#### Concept Explained

A **Map** stores data as **key-value pairs**. Every value is associated with a unique key, and you use that key to retrieve the value.

`Map` is an **interface**. Common implementations:
- `HashMap` — no guaranteed order, fastest
- `LinkedHashMap` — maintains insertion order
- `TreeMap` — sorted by key

`HashMap` is the standard default choice.

**Rules:**
- Keys must be **unique** — duplicate key overwrites existing value
- Values can be duplicates
- `HashMap` accepts one `null` key; `TreeMap` does not

#### Syntax Rules

- Import: `import java.util.HashMap;` and `import java.util.Map;`
- Create: `Map<String, Integer> map = new HashMap<>();`
- Add/update: `map.put(key, value)` — overwrites silently on duplicate key
- Read: `map.get(key)` — returns `null` if key missing
- Safe read: `map.getOrDefault(key, defaultValue)`
- Loop both: `for (Map.Entry<K,V> entry : map.entrySet())`
- Loop keys: `for (K key : map.keySet())`
- Loop values: `for (V val : map.values())`

#### Code Example (Working)

```java
import java.util.HashMap;
import java.util.Map;

public class MapDemo {
    public static void main(String[] args) {

        Map<String, Integer> scores = new HashMap<>();

        // ADD key-value pairs
        scores.put("Alice", 95);
        scores.put("Bob", 82);
        scores.put("Carol", 90);

        // DUPLICATE KEY — overwrites existing value
        scores.put("Alice", 99);  // Alice's score is now 99, not 95

        // READ by key
        System.out.println(scores.get("Bob"));           // Output: 82

        // CHECK if key exists
        System.out.println(scores.containsKey("Carol")); // Output: true

        // CHECK if value exists
        System.out.println(scores.containsValue(82));    // Output: true

        // SIZE
        System.out.println(scores.size());               // Output: 3

        // REMOVE by key
        scores.remove("Carol");

        // LOOP over all entries
        for (Map.Entry<String, Integer> entry : scores.entrySet()) {
            System.out.println(entry.getKey() + " → " + entry.getValue());
        }
    }
}
```

#### Code Example (Broken)

```java
import java.util.HashMap;
import java.util.Map;

public class BrokenMap {
    public static void main(String[] args) {
        Map<String, Integer> ages = new HashMap<>();
        ages.put("Alice", 25);
        ages.put("Bob", 30);

        int age = ages.get("Carol"); // ← BUG: "Carol" doesn't exist → null → unboxing fails
    }
}
```

**Error:**
```
Exception in thread "main" java.lang.NullPointerException
```

**Why:** `ages.get("Carol")` returns `null`. Java then tries to unbox `null` into primitive `int` — which is impossible. This is a **runtime error**. The code compiles fine.

**Fix:**
```java
// Option 1
if (ages.containsKey("Carol")) { int age = ages.get("Carol"); }

// Option 2 — preferred
int age = ages.getOrDefault("Carol", 0);
```

#### Key Takeaways

- `put()` on an existing key **silently overwrites** — use `putIfAbsent()` to protect existing values
- `get()` returns `null` for missing keys — always use `getOrDefault()` or null-check
- Loop with `entrySet()` — more efficient than `keySet()` + `get()`
- `containsValue()` scans the entire Map — slow at scale

#### MCQ Review

**Q1.** Output of:
```java
Map<String, Integer> map = new HashMap<>();
map.put("X", 10); map.put("Y", 20); map.put("X", 30);
System.out.println(map.size());
```
- A) `3` — ❌ Second `put("X", 30)` overwrites, does not add a new entry
- B) `2` — ✅ **Correct.** Map holds `{X=30, Y=20}` — size = 2
- C) `1` — ❌ Too few
- D) Compile error — ❌ Valid syntax

---

**Q2.** What does `map.get("missingKey")` return?
- A) `0` — ❌ `0` is a value, not returned for missing keys
- B) Throws `KeyNotFoundException` — ❌ No such exception in Java
- C) `null` — ✅ **Correct.** Returns `null` for missing keys — no exception
- D) Throws `NullPointerException` — ❌ The exception only occurs if you assign to a primitive

---

**Q3.** Which loop correctly iterates keys and values?
- A) `for (Map entry : map.getEntries())` — ❌ No `getEntries()` method
- B) `for (Map.Entry<String, Integer> entry : map.entrySet())` — ✅ **Correct.**
- C) `for (String key : map.values())` — ❌ `values()` returns values, not keys
- D) `for (Map.Entry entry : map.keySet())` — ❌ `keySet()` returns keys, not entries

---

### 2.5 Collections Framework — Deque

#### Concept Explained

A **Deque** (pronounced "deck") stands for **Double-Ended Queue**. It allows adding, removing, and inspecting elements from **both ends** — the front (head) and the back (tail).

A Deque can model two classic data structures:
- **Stack** (LIFO — Last In First Out): browser back button, undo history
- **Queue** (FIFO — First In First Out): printer queue, ticket line

`Deque` is an **interface**. Common implementations:
- `ArrayDeque` — backed by resizable array, faster, recommended
- `LinkedList` — backed by doubly linked nodes

Java's own documentation recommends `ArrayDeque` over the legacy `Stack` class.

> **Important:** `ArrayDeque` does **not** allow `null` elements.

#### Syntax Rules

- Import: `import java.util.ArrayDeque;` and `import java.util.Deque;`
- Create: `Deque<String> deque = new ArrayDeque<>();`
- Two API sets: **exception-throwing** (`addFirst`, `removeFirst`) vs **null/false-returning** (`offerFirst`, `pollFirst`)
- Stack API: `push(e)` = `addFirst(e)`, `pop()` = `removeFirst()`, `peek()` = `peekFirst()`
- Queue API: `offer(e)` = `offerLast(e)`, `poll()` = `pollFirst()`, `peek()` = `peekFirst()`
- `peekFirst()` / `peekLast()` — read without removing, return `null` if empty

#### Code Example (Working)

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class DequeDemo {
    public static void main(String[] args) {

        Deque<String> deque = new ArrayDeque<>();

        deque.addLast("B");
        deque.addLast("C");
        deque.addFirst("A");
        // deque: [A, B, C]

        System.out.println(deque.peekFirst());   // Output: A
        System.out.println(deque.peekLast());    // Output: C
        System.out.println(deque.removeFirst()); // Output: A
        System.out.println(deque.removeLast());  // Output: C
        System.out.println(deque.size());        // Output: 1
    }
}

// AS STACK (LIFO)
Deque<String> stack = new ArrayDeque<>();
stack.push("Page1"); stack.push("Page2"); stack.push("Page3");
System.out.println(stack.pop());   // Output: Page3
System.out.println(stack.peek());  // Output: Page2

// AS QUEUE (FIFO)
Deque<String> queue = new ArrayDeque<>();
queue.offer("Ticket1"); queue.offer("Ticket2"); queue.offer("Ticket3");
System.out.println(queue.poll());  // Output: Ticket1
System.out.println(queue.peek());  // Output: Ticket2
```

#### Code Example (Broken)

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class BrokenDeque {
    public static void main(String[] args) {
        Deque<String> deque = new ArrayDeque<>();
        System.out.println(deque.removeFirst()); // ← BUG: deque is empty
    }
}
```

**Error:**
```
Exception in thread "main" java.util.NoSuchElementException
```

**Why:** `removeFirst()` throws `NoSuchElementException` on an empty deque. This is a **runtime error**.

**Fix:**
```java
// Option 1
if (!deque.isEmpty()) { deque.removeFirst(); }

// Option 2 — safer
String result = deque.pollFirst(); // returns null if empty
```

#### Key Takeaways

- `removeFirst()` / `pop()` throw on empty — use `pollFirst()` for safe removal
- `push()` adds to **front**, `offer()` adds to **back** — do not mix both on the same instance
- `ArrayDeque` does **not** allow `null` elements
- Prefer `ArrayDeque` over the legacy `Stack` class

#### MCQ Review

**Q1.** Output of:
```java
Deque<Integer> deque = new ArrayDeque<>();
deque.addLast(1); deque.addLast(2); deque.addFirst(0);
System.out.println(deque.peekFirst() + " " + deque.peekLast());
```
- A) `1 2` — ❌ `addFirst(0)` inserts 0 at the front
- B) `0 2` — ✅ **Correct.** Deque is `[0, 1, 2]`. Front = 0, back = 2
- C) `0 1` — ❌ Back is `2`, not `1`
- D) `2 0` — ❌ Reversed

---

**Q2.** Undo feature — last action must be undone first. Which behavior?
- A) FIFO — use `offer()` and `poll()` — ❌ FIFO is first-in-first-out, wrong for undo
- B) LIFO — use `push()` and `pop()` — ✅ **Correct.** Undo = last in first out
- C) LIFO — use `addLast()` and `removeFirst()` — ❌ That is FIFO, not LIFO
- D) FIFO — use `addFirst()` and `removeLast()` — ❌ Not standard FIFO either

---

**Q3.** Difference between `removeFirst()` and `pollFirst()`?
- A) They operate on different ends — ❌ Both operate on the front
- B) `removeFirst()` throws on empty, `pollFirst()` returns `null` — ✅ **Correct.**
- C) They are identical — ❌ Different failure behavior
- D) `pollFirst()` throws, `removeFirst()` returns `null` — ❌ Reversed

---

### 2.6 Operations — Add / Remove / Update / Retrieve

#### Concept Explained

The same conceptual operation behaves **differently** depending on which data structure you use. This sub-topic consolidates how Add, Remove, Update, and Retrieve work across all structures, with emphasis on the differences and traps.

#### Syntax Rules

**Add:**
- Array: `arr[i] = value` — no add method, slot must pre-exist
- List: `list.add(e)` — appends; `list.add(index, e)` — inserts, shifts right
- Set: `set.add(e)` — returns `false` on duplicate, no exception
- Map: `map.put(k, v)` — overwrites on duplicate key
- Deque: `deque.addFirst(e)` / `deque.addLast(e)`

**Remove:**
- Array: `arr[i] = 0` or `null` — slot still exists, array does not shrink
- List: `list.remove(int index)` or `list.remove(Object o)` — critical distinction
- Set: `set.remove(value)` — by value only
- Map: `map.remove(key)` or `map.remove(key, value)` — conditional form
- Deque: `deque.removeFirst()` / `deque.pollFirst()` (null-safe)

**Update:**
- Array: `arr[i] = newValue`
- List: `list.set(index, newValue)`
- Set: `set.remove(old)` then `set.add(new)` — no direct update
- Map: `map.put(key, newValue)` or `map.replace(key, newValue)`
- Deque: remove then re-insert — no direct update

**Retrieve:**
- Array: `arr[i]`
- List: `list.get(index)`
- Set: `set.contains(e)` — presence check only, no index access
- Map: `map.get(key)` or `map.getOrDefault(key, default)`
- Deque: `deque.peekFirst()` / `deque.peekLast()`

#### Code Example (Working)

```java
import java.util.ArrayList;
import java.util.List;

public class OpsDemo {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>();

        // ADD
        list.add(10); list.add(20); list.add(30);  // [10, 20, 30]

        // UPDATE
        list.set(1, 99);                            // [10, 99, 30]

        // RETRIEVE
        System.out.println(list.get(0));            // Output: 10

        // REMOVE by value (correct way)
        list.remove(Integer.valueOf(10));            // [99, 30]

        System.out.println(list.size());            // Output: 2
    }
}
```

#### Code Example (Broken)

```java
import java.util.ArrayList;
import java.util.List;

public class BrokenOps {
    public static void main(String[] args) {
        List<Integer> list = new ArrayList<>();
        list.add(10);
        list.add(20);
        list.add(30);

        list.remove(20); // ← BUG: intended to remove value 20, but removes by index
    }
}
```

**Error:**
```
Exception in thread "main" java.lang.IndexOutOfBoundsException:
Index: 20, Size: 3
```

**Why:** `20` is a plain `int` literal — Java treats it as **index 20**, which doesn't exist in a 3-element list. This is a **runtime error**. If the list had 21+ elements, it would silently remove the wrong element.

**Fix:** `list.remove(Integer.valueOf(20));`

#### Key Takeaways

- `list.remove(int)` = remove by **index**; `list.remove(Object)` = remove by **value**
- `Set` has no update method — always remove old + add new
- `Map.replace()` is safer than `Map.put()` for updates — `put()` also inserts if key is absent
- Always use `getOrDefault()` on Map — never assume a key exists

#### MCQ Review

**Q1.** Output of:
```java
List<String> list = new ArrayList<>(List.of("A", "B", "C"));
list.set(1, "Z");
list.remove(0);
System.out.println(list.get(0));
```
- A) `"A"` — ❌ `"A"` was removed by `remove(0)`
- B) `"Z"` — ✅ **Correct.** `set(1,"Z")` → `["A","Z","C"]`, `remove(0)` → `["Z","C"]`, `get(0)` = `"Z"`
- C) `"C"` — ❌ `"C"` is at index 1 after removal
- D) Compile error — ❌ Valid syntax

---

**Q2.** How to update a value in a `Set`?
- A) `set.set(index, newValue)` — ❌ Set has no `set()` method
- B) `set.update(oldValue, newValue)` — ❌ No such method
- C) `set.remove(oldValue)` then `set.add(newValue)` — ✅ **Correct.** Only valid approach
- D) `set.replace(oldValue, newValue)` — ❌ No such method on Set

---

**Q3.** Safest way to retrieve from a Map when key may not exist?
- A) `map.get(key)` and check if result is `0` — ❌ Missing key returns `null`, not `0`
- B) `map.get(key)` and check if result is `null` — ❌ Works but verbose and error-prone
- C) `map.getOrDefault(key, defaultValue)` — ✅ **Correct.** Handles missing key in one call
- D) `map.containsValue(key)` — ❌ Searches by value, not key

---

### 2.7 Sorting

#### Concept Explained

**Sorting** arranges elements in a defined order — typically ascending or descending. Java provides `Arrays.sort()` for arrays and `Collections.sort()` / `list.sort()` for Lists.

Java provides two interfaces to define sort order:
- `Comparable` — implemented **inside** the class; defines the object's natural order
- `Comparator` — defined **outside** the class; defines custom or alternative order

#### Syntax Rules

- Sort primitive array ascending: `Arrays.sort(arr)`
- Sort List ascending: `Collections.sort(list)` or `list.sort(Comparator.naturalOrder())`
- Sort List descending: `list.sort(Comparator.reverseOrder())`
- Sort by field: `list.sort(Comparator.comparing(e -> e.field))`
- Sort by multiple fields: chain with `.thenComparing(...)`
- Reverse order on primitives: sort ascending then reverse manually
- Descending on object array: use `Integer[]` not `int[]`
- Map by key: use `TreeMap`
- Map by value: convert `entrySet()` to List, then sort
- `compareTo()` return: negative = this first, zero = equal, positive = other first
- Avoid subtraction in `compareTo()` — use `Integer.compare(a, b)` instead

#### Code Example (Working)

```java
import java.util.Arrays;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;

public class SortDemo {
    public static void main(String[] args) {

        // Sort primitive array
        int[] nums = {5, 2, 8, 1, 9};
        Arrays.sort(nums);
        System.out.println(Arrays.toString(nums)); // [1, 2, 5, 8, 9]

        // Sort List ascending
        List<Integer> list = new ArrayList<>(List.of(5, 2, 8, 1, 9));
        Collections.sort(list);
        System.out.println(list); // [1, 2, 5, 8, 9]

        // Sort List descending
        list.sort(Comparator.reverseOrder());
        System.out.println(list); // [9, 8, 5, 2, 1]

        // Sort object array descending — must use Integer[], not int[]
        Integer[] objNums = {5, 2, 8, 1, 9};
        Arrays.sort(objNums, Comparator.reverseOrder());
        System.out.println(Arrays.toString(objNums)); // [9, 8, 5, 2, 1]
    }
}
```

**Comparable — inside the class:**
```java
public class Student implements Comparable<Student> {
    String name;
    int marks;

    Student(String name, int marks) {
        this.name = name;
        this.marks = marks;
    }

    @Override
    public int compareTo(Student other) {
        return this.marks - other.marks; // ascending by marks
    }

    @Override
    public String toString() {
        return name + "(" + marks + ")";
    }
}

List<Student> students = new ArrayList<>();
students.add(new Student("Alice", 85));
students.add(new Student("Bob", 92));
students.add(new Student("Carol", 78));
Collections.sort(students);
System.out.println(students); // [Carol(78), Alice(85), Bob(92)]
```

**Comparator — outside the class:**
```java
// Sort by name alphabetically
students.sort(Comparator.comparing(s -> s.name));

// Sort by marks descending
students.sort(Comparator.comparingInt((Student s) -> s.marks).reversed());

// Sort by marks, then name if equal
students.sort(Comparator.comparingInt((Student s) -> s.marks)
                        .thenComparing(s -> s.name));
```

#### Code Example (Broken)

```java
import java.util.Arrays;

public class BrokenSort {
    public static void main(String[] args) {
        int[] nums = {5, 2, 8, 1, 9};
        Arrays.sort(nums, Comparator.reverseOrder()); // ← BUG: Comparator on primitive array
    }
}
```

**Error:**
```
error: no suitable method found for sort(int[], Comparator<Object>)
```

**Why:** `Comparator` requires object types. `int[]` is a primitive array — primitives cannot be used as generic type arguments. This is a **compile-time error**.

**Fix:**
```java
Integer[] nums = {5, 2, 8, 1, 9};
Arrays.sort(nums, Comparator.reverseOrder());
System.out.println(Arrays.toString(nums)); // [9, 8, 5, 2, 1]
```

#### Key Takeaways

- `Comparator` cannot be used with primitive arrays — use wrapper types (`Integer[]`)
- `Comparable` = object sorts **itself**; `Comparator` = external custom sort
- Always use `Integer.compare(a, b)` in `compareTo()` — avoid subtraction (overflow risk)
- Map sort by key → `TreeMap`; by value → `entrySet()` to List then sort

#### MCQ Review

**Q1.** Output of:
```java
List<String> names = new ArrayList<>(List.of("Charlie", "Alice", "Bob"));
Collections.sort(names);
System.out.println(names.get(0));
```
- A) `"Charlie"` — ❌ Not alphabetically first
- B) `"Bob"` — ❌ Not alphabetically first
- C) `"Alice"` — ✅ **Correct.** Alphabetical sort: Alice < Bob < Charlie
- D) Compile error — ❌ Valid syntax

---

**Q2.** Sort `List<Product>` by price descending, without modifying `Product` class?
- A) Implement `Comparable<Product>` inside `Product` — ❌ Requires modifying the class
- B) Use a `Comparator` defined externally — ✅ **Correct.** Comparator lives outside the class
- C) Use `Collections.sort(list)` directly — ❌ Needs `Comparable` or `Comparator`
- D) Not possible — ❌ Always possible with `Comparator`

---

**Q3.** What is wrong with:
```java
int[] data = {3, 1, 4, 1, 5};
Arrays.sort(data, Comparator.naturalOrder());
```
- A) `Arrays.sort()` cannot sort `int[]` at all — ❌ It can, just without Comparator
- B) `Comparator.naturalOrder()` does not exist — ❌ It exists, but not for primitives
- C) `Comparator` cannot be used with primitive arrays — ✅ **Correct.** Compile error
- D) Nothing is wrong — ❌ This will not compile

---

## 3. Important APIs & Methods

---

### Arrays (`java.util.Arrays`)

---

**`Arrays.sort(arr)`**
- **Purpose:** Sorts a primitive or object array in ascending order
- **Usage:**
```java
int[] nums = {5, 2, 8};
Arrays.sort(nums);
// nums is now [2, 5, 8]
```
- **Common Pitfall:** Using `Comparator` with `int[]` — compile error. Use `Integer[]` for custom sort order.

---

**`Arrays.sort(arr, fromIndex, toIndex)`**
- **Purpose:** Sorts only a portion of the array. `toIndex` is **exclusive**.
- **Usage:**
```java
int[] data = {9, 5, 3, 7, 1};
Arrays.sort(data, 1, 4); // sorts indices 1, 2, 3 only
// data is now [9, 3, 5, 7, 1]
```
- **Common Pitfall:** Off-by-one on `toIndex` — `sort(arr, 1, 4)` sorts indices 1, 2, 3 — not 4.

---

**`Arrays.toString(arr)`**
- **Purpose:** Returns a human-readable string of array contents
- **Usage:**
```java
int[] arr = {1, 2, 3};
System.out.println(Arrays.toString(arr)); // [1, 2, 3]
```
- **Common Pitfall:** Printing array directly — gives memory address like `[I@6d06d69c`.

---

**`Arrays.copyOf(arr, newLength)`**
- **Purpose:** Copies array into a new array of specified length. Pads with defaults or truncates.
- **Usage:**
```java
int[] original = {1, 2, 3};
int[] copy = Arrays.copyOf(original, 5);
// copy is [1, 2, 3, 0, 0]
```
- **Common Pitfall:** Confusing this with `Arrays.copyOfRange()` — `copyOf` starts from index 0 always.

---

**`Arrays.copyOfRange(arr, from, to)`**
- **Purpose:** Copies a specific range of an array into a new array
- **Usage:**
```java
int[] arr = {10, 20, 30, 40, 50};
int[] range = Arrays.copyOfRange(arr, 1, 4);
// range is [20, 30, 40]
```
- **Common Pitfall:** `to` index is exclusive — same rule as `sort`.

---

**`Arrays.fill(arr, value)`**
- **Purpose:** Fills all elements of an array with a specified value
- **Usage:**
```java
int[] arr = new int[5];
Arrays.fill(arr, 7);
// arr is [7, 7, 7, 7, 7]
```
- **Common Pitfall:** This replaces all elements — use carefully after initialization.

---

**`Arrays.equals(arr1, arr2)`**
- **Purpose:** Returns `true` if two arrays have same length and elements
- **Usage:**
```java
int[] a = {1, 2, 3};
int[] b = {1, 2, 3};
System.out.println(Arrays.equals(a, b)); // true
```
- **Common Pitfall:** Using `==` instead — compares references, not contents.

---

### List (`java.util.List`, `java.util.ArrayList`)

---

**`list.add(e)`**
- **Purpose:** Appends element to end of List
- **Usage:** `list.add("Apple");`
- **Common Pitfall:** Confusing with `list.add(index, e)` — the indexed form shifts elements and is O(n).

---

**`list.add(index, e)`**
- **Purpose:** Inserts element at specified index, shifting existing elements right
- **Usage:** `list.add(0, "First");`
- **Common Pitfall:** Index out of range — valid range is `0` to `list.size()` inclusive.

---

**`list.get(index)`**
- **Purpose:** Retrieves element at specified index
- **Usage:** `String s = list.get(1);`
- **Common Pitfall:** `IndexOutOfBoundsException` if index >= `list.size()`.

---

**`list.set(index, e)`**
- **Purpose:** Replaces element at specified index. Returns old value.
- **Usage:** `list.set(0, "New");`
- **Common Pitfall:** Confusing with `add()` — `set()` replaces, does not insert.

---

**`list.remove(int index)`**
- **Purpose:** Removes element at specified index
- **Usage:** `list.remove(0);`
- **Common Pitfall:** When list holds `Integer`, `remove(1)` removes by index — use `remove(Integer.valueOf(1))` for value removal.

---

**`list.remove(Object o)`**
- **Purpose:** Removes first occurrence of specified value
- **Usage:** `list.remove(Integer.valueOf(20));`
- **Common Pitfall:** For `List<Integer>`, must explicitly box to `Integer` to avoid index removal.

---

**`list.size()`**
- **Purpose:** Returns number of elements in List
- **Usage:** `int n = list.size();`
- **Common Pitfall:** Using `.length` — compile error. Lists use `.size()`.

---

**`list.contains(e)`**
- **Purpose:** Returns `true` if element is present
- **Usage:** `list.contains("Apple");`
- **Common Pitfall:** Works by `equals()` — custom objects need `equals()` overridden.

---

**`list.indexOf(e)`**
- **Purpose:** Returns index of first occurrence, or `-1` if not found
- **Usage:** `int idx = list.indexOf("Bob");`
- **Common Pitfall:** Forgetting to check for `-1` before using the returned index.

---

**`list.isEmpty()`**
- **Purpose:** Returns `true` if List has no elements
- **Usage:** `if (list.isEmpty()) { ... }`
- **Common Pitfall:** Using `list.size() == 0` — works but `isEmpty()` is more readable.

---

**`list.clear()`**
- **Purpose:** Removes all elements from List
- **Usage:** `list.clear();`
- **Common Pitfall:** Confusing with setting list to `null` — `clear()` keeps the object, just empties it.

---

**`list.sort(Comparator)`**
- **Purpose:** Sorts List in-place using provided Comparator
- **Usage:** `list.sort(Comparator.naturalOrder());`
- **Common Pitfall:** Forgetting to specify type when chaining — `Comparator.comparingInt((Student s) -> s.marks).reversed()` requires explicit type.

---

**`list.removeIf(Predicate)`**
- **Purpose:** Removes all elements matching a condition — safe during iteration
- **Usage:** `list.removeIf(s -> s.isEmpty());`
- **Common Pitfall:** Using regular `remove()` inside a for-each loop — causes `ConcurrentModificationException`.

---

**`Collections.sort(list)`**
- **Purpose:** Sorts List in natural ascending order
- **Usage:** `Collections.sort(names);`
- **Common Pitfall:** Elements must implement `Comparable` — `ClassCastException` otherwise.

---

**`Collections.reverse(list)`**
- **Purpose:** Reverses the current order of the List
- **Usage:** `Collections.reverse(list);`
- **Common Pitfall:** This is not a sort — it just flips the current order.

---

**`Collections.min(list)` / `Collections.max(list)`**
- **Purpose:** Returns minimum / maximum element
- **Usage:** `int min = Collections.min(list);`
- **Common Pitfall:** Elements must implement `Comparable`.

---

### Set (`java.util.Set`, `java.util.HashSet`)

---

**`set.add(e)`**
- **Purpose:** Adds element if not already present. Returns `boolean`.
- **Usage:** `boolean added = set.add("Java");`
- **Common Pitfall:** Ignoring the return value — `false` means duplicate was silently ignored.

---

**`set.remove(e)`**
- **Purpose:** Removes element by value
- **Usage:** `set.remove("Java");`
- **Common Pitfall:** Unlike List, Set always removes by value — no index ambiguity.

---

**`set.contains(e)`**
- **Purpose:** Checks if element is present
- **Usage:** `set.contains("Python");`
- **Common Pitfall:** Custom objects need `equals()` and `hashCode()` properly overridden.

---

**`set.addAll(collection)`**
- **Purpose:** Union — adds all elements from another collection
- **Usage:** `set1.addAll(set2);`
- **Common Pitfall:** Modifies `set1` in place — does not create a new Set.

---

**`set.retainAll(collection)`**
- **Purpose:** Intersection — keeps only elements present in both
- **Usage:** `set1.retainAll(set2);`
- **Common Pitfall:** Destructively modifies `set1` — make a copy first if needed.

---

**`set.removeAll(collection)`**
- **Purpose:** Difference — removes from set all elements present in another collection
- **Usage:** `set1.removeAll(set2);`
- **Common Pitfall:** Modifies `set1` in place.

---

### Map (`java.util.Map`, `java.util.HashMap`)

---

**`map.put(key, value)`**
- **Purpose:** Adds or overwrites a key-value pair
- **Usage:** `map.put("Alice", 90);`
- **Common Pitfall:** Silently overwrites existing value — use `putIfAbsent()` to protect.

---

**`map.get(key)`**
- **Purpose:** Retrieves value for key, or `null` if not found
- **Usage:** `Integer score = map.get("Alice");`
- **Common Pitfall:** Assigning result to `int` when key may be absent — `NullPointerException` on unboxing.

---

**`map.getOrDefault(key, defaultValue)`**
- **Purpose:** Retrieves value or returns default if key absent
- **Usage:** `int score = map.getOrDefault("Alice", 0);`
- **Common Pitfall:** None — this is the recommended safe retrieval pattern.

---

**`map.putIfAbsent(key, value)`**
- **Purpose:** Inserts only if key is not already present
- **Usage:** `map.putIfAbsent("Alice", 0);`
- **Common Pitfall:** Confusing with `put()` — `putIfAbsent()` will NOT overwrite existing values.

---

**`map.replace(key, value)`**
- **Purpose:** Updates value only if key already exists
- **Usage:** `map.replace("Alice", 100);`
- **Common Pitfall:** Unlike `put()`, does nothing if key is absent — use `put()` if you want insert-or-update.

---

**`map.replace(key, oldValue, newValue)`**
- **Purpose:** Conditional update — replaces only if current value matches `oldValue`
- **Usage:** `map.replace("Alice", 90, 100);`
- **Common Pitfall:** Returns `boolean` — check it to know if update succeeded.

---

**`map.remove(key)`**
- **Purpose:** Removes entire entry by key
- **Usage:** `map.remove("Alice");`
- **Common Pitfall:** Returns the removed value — can be used to check if key existed.

---

**`map.remove(key, value)`**
- **Purpose:** Removes entry only if both key and value match
- **Usage:** `map.remove("Alice", 90);`
- **Common Pitfall:** Returns `boolean` — returns `false` if value didn't match.

---

**`map.containsKey(key)`**
- **Purpose:** Checks if key is present
- **Usage:** `map.containsKey("Bob");`
- **Common Pitfall:** Using `containsValue()` for key lookups — `containsValue()` is O(n), much slower.

---

**`map.entrySet()`**
- **Purpose:** Returns all key-value pairs as `Set<Map.Entry<K,V>>`
- **Usage:** `for (Map.Entry<String, Integer> e : map.entrySet()) { }`
- **Common Pitfall:** Using `keySet()` + `get()` inside loop — less efficient than `entrySet()`.

---

**`map.merge(key, value, BiFunction)`**
- **Purpose:** Merges value — useful for frequency counting
- **Usage:**
```java
map.merge("apple", 1, Integer::sum); // adds 1, or creates with 1 if absent
```
- **Common Pitfall:** ⚠️ Not covered in session — included for completeness.

---

**`map.computeIfAbsent(key, Function)`**
- **Purpose:** Computes and inserts value if key is absent
- **Usage:**
```java
map.computeIfAbsent("key", k -> new ArrayList<>());
```
- **Common Pitfall:** ⚠️ Not covered in session — included for completeness.

---

### Deque (`java.util.Deque`, `java.util.ArrayDeque`)

---

**`deque.addFirst(e)` / `deque.addLast(e)`**
- **Purpose:** Adds element to front / back. Throws if fails.
- **Usage:** `deque.addFirst("A"); deque.addLast("B");`
- **Common Pitfall:** `ArrayDeque` does not allow `null` — `NullPointerException`.

---

**`deque.offerFirst(e)` / `deque.offerLast(e)`**
- **Purpose:** Adds element to front / back. Returns `false` if fails.
- **Usage:** `deque.offerFirst("A");`
- **Common Pitfall:** Return value is often ignored — check it in bounded-capacity contexts.

---

**`deque.removeFirst()` / `deque.removeLast()`**
- **Purpose:** Removes and returns front / back element. Throws if empty.
- **Usage:** `String s = deque.removeFirst();`
- **Common Pitfall:** `NoSuchElementException` on empty deque — use `pollFirst()` for safety.

---

**`deque.pollFirst()` / `deque.pollLast()`**
- **Purpose:** Removes and returns front / back. Returns `null` if empty.
- **Usage:** `String s = deque.pollFirst();`
- **Common Pitfall:** If assigned to `int`, `null` return causes `NullPointerException`.

---

**`deque.peekFirst()` / `deque.peekLast()`**
- **Purpose:** Reads front / back without removing. Returns `null` if empty.
- **Usage:** `String s = deque.peekFirst();`
- **Common Pitfall:** Confusing `peek()` with `poll()` — `peek` does not remove.

---

**`deque.push(e)` / `deque.pop()` / `deque.peek()`**
- **Purpose:** Stack API — LIFO. `push` = `addFirst`, `pop` = `removeFirst`, `peek` = `peekFirst`
- **Usage:** `stack.push("A"); stack.pop();`
- **Common Pitfall:** `pop()` throws on empty — check `isEmpty()` first.

---

**`deque.offer(e)` / `deque.poll()` / `deque.peek()`**
- **Purpose:** Queue API — FIFO. `offer` = `offerLast`, `poll` = `pollFirst`
- **Usage:** `queue.offer("A"); queue.poll();`
- **Common Pitfall:** Mixing `push/pop` (Stack API) and `offer/poll` (Queue API) on the same instance causes logical bugs.

---

### Sorting (`java.util.Arrays`, `java.util.Collections`, `java.util.Comparator`)

---

**`Comparator.comparing(keyExtractor)`**
- **Purpose:** Creates Comparator based on a field
- **Usage:** `list.sort(Comparator.comparing(s -> s.name));`
- **Common Pitfall:** Type inference failure when chaining — specify type explicitly.

---

**`Comparator.comparingInt(keyExtractor)`**
- **Purpose:** Efficient Comparator for `int` fields
- **Usage:** `list.sort(Comparator.comparingInt((Student s) -> s.marks));`
- **Common Pitfall:** Forgetting explicit type when using `.reversed()` — inference fails.

---

**`comparator.reversed()`**
- **Purpose:** Flips any Comparator to reverse order
- **Usage:** `list.sort(Comparator.comparingInt((Student s) -> s.marks).reversed());`
- **Common Pitfall:** Must specify type explicitly before `.reversed()`.

---

**`comparator.thenComparing(...)`**
- **Purpose:** Secondary sort when primary sort results in tie
- **Usage:** `list.sort(Comparator.comparingInt((Student s) -> s.marks).thenComparing(s -> s.name));`
- **Common Pitfall:** ⚠️ Type inference issues in long chains — specify types explicitly.

---

**`Map.Entry.comparingByValue()`**
- **Purpose:** Comparator for sorting Map entries by value
- **Usage:**
```java
List<Map.Entry<String, Integer>> entries = new ArrayList<>(map.entrySet());
entries.sort(Map.Entry.comparingByValue());
```
- **Common Pitfall:** You must convert `entrySet()` to a `List` first — cannot sort a Set directly.

---

## 4. Common Mistakes & Pitfalls

### Arrays

| Pitfall | Consequence | Fix |
|---|---|---|
| Accessing out-of-bounds index | `ArrayIndexOutOfBoundsException` at runtime | Use `arr.length - 1` for last index |
| Confusing last index with length | Off-by-one errors | Size = 5 → last index = 4 |
| Using `.length()` instead of `.length` | Compile error | Arrays use `.length` (no parentheses) |
| Printing array directly | Memory address printed | Use `Arrays.toString(arr)` |
| Treating array as dynamic | Cannot add beyond declared size | Use `List` if dynamic sizing needed |

### List

| Pitfall | Consequence | Fix |
|---|---|---|
| `list.remove(1)` on `List<Integer>` | Removes by index, not value | Use `list.remove(Integer.valueOf(1))` |
| Using `.length` instead of `.size()` | Compile error | Lists use `.size()` |
| `new List<>()` instantiation | Compile error — interface cannot be instantiated | Use `new ArrayList<>()` |
| Modifying List during iteration | `ConcurrentModificationException` | Use `removeIf()` or `Iterator` |
| Using raw type `List` without generics | No type safety, compiler warnings | Always specify `<T>` |

### Set

| Pitfall | Consequence | Fix |
|---|---|---|
| Calling `set.get(index)` | Compile error — method doesn't exist | Use `contains()` or for-each |
| Depending on `HashSet` order | Non-deterministic behavior | Use `LinkedHashSet` or `TreeSet` |
| Adding `null` to `TreeSet` | `NullPointerException` at runtime | Only `HashSet`/`LinkedHashSet` accept one `null` |
| Ignoring `add()` return value | Silent duplicate goes undetected | Check `boolean` return if detection needed |
| Using mutable objects in Set | Internal structure breaks on mutation | Use immutable objects |

### Map

| Pitfall | Consequence | Fix |
|---|---|---|
| `get()` on missing key into `int` | `NullPointerException` on unboxing | Use `getOrDefault()` |
| `put()` on existing key | Silent overwrite | Use `putIfAbsent()` to protect |
| `HashMap` order dependency | Unpredictable iteration | Use `LinkedHashMap` or `TreeMap` |
| `containsValue()` for frequent lookups | O(n) scan — very slow | Use `containsKey()` or redesign |
| `null` key in `TreeMap` | `NullPointerException` | Only `HashMap`/`LinkedHashMap` accept `null` key |
| `keySet()` loop + `get()` inside | Less efficient | Use `entrySet()` loop instead |
| Mutable keys in Map | Key becomes unfindable after mutation | Use immutable keys |

### Deque

| Pitfall | Consequence | Fix |
|---|---|---|
| `removeFirst()` on empty Deque | `NoSuchElementException` at runtime | Use `pollFirst()` or check `isEmpty()` |
| `null` in `ArrayDeque` | `NullPointerException` | Use `LinkedList` if `null` elements needed |
| Mixing Stack + Queue APIs | Logical bugs — push adds to front, offer to back | Commit to one API style per use case |
| Using legacy `Stack` class | Slower, synchronized unnecessarily | Use `ArrayDeque` as Stack replacement |
| `poll()` return into `int` | `NullPointerException` on empty | Use `Integer` or check `isEmpty()` |

### Sorting

| Pitfall | Consequence | Fix |
|---|---|---|
| `Comparator` on `int[]` | Compile error | Use `Integer[]` instead |
| Subtraction in `compareTo()` | Integer overflow for large/negative values | Use `Integer.compare(a, b)` |
| Forgetting `Comparable` on object | `ClassCastException` at runtime | Implement `Comparable<T>` in the class |
| `Collections.reverse()` vs descending sort | `reverse()` just flips current order — not a sort | Use `Comparator.reverseOrder()` |
| Type inference failure in Comparator chains | Compile error | Specify type explicitly: `(Student s) -> s.marks` |
| Sorting a Set directly | No `sort()` method on Set | Convert to List → sort → use `LinkedHashSet` if needed |
| `Arrays.sort` range — off-by-one on `toIndex` | Wrong elements sorted | Remember `toIndex` is exclusive |

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| **Arrays** | Fixed-size ordered container for same-type elements | `arr[i]`, `arr.length`, `Arrays.sort()`, `Arrays.toString()` | Index starts at 0; last index = `length - 1`; `.length` not `.length()` |
| **List** | Ordered, dynamic, duplicates allowed | `add()`, `get(i)`, `set(i,v)`, `remove(i/obj)`, `size()` | `remove(int)` vs `remove(Object)` trap; use `size()` not `length` |
| **Set** | Unique elements only | `add()`, `remove()`, `contains()`, `size()` | No `get(index)`; `add()` returns false on duplicate; `HashSet` order unpredictable |
| **Map** | Key-value pair storage | `put()`, `get()`, `getOrDefault()`, `containsKey()`, `entrySet()` | `get()` returns `null` for missing key; `put()` silently overwrites |
| **Deque** | Double-ended queue — models Stack and Queue | `addFirst/Last()`, `removeFirst/Last()`, `pollFirst/Last()`, `push/pop/offer/poll` | `removeFirst()` throws on empty; no `null` in `ArrayDeque`; don't mix Stack + Queue APIs |
| **Add/Remove/Update/Retrieve** | Cross-structure operation patterns | See per-structure syntax above | `list.remove(int)` vs `list.remove(Object)`; Set has no update; always use `getOrDefault()` on Map |
| **Sorting** | Ordering elements in arrays, Lists, Maps | `Arrays.sort()`, `Collections.sort()`, `list.sort()`, `Comparable`, `Comparator` | `Comparator` needs object types not primitives; avoid subtraction in `compareTo()`; `reverse()` ≠ sort descending |

---

## 6. Revision Checklist

### Arrays
- [ ] I can declare, allocate, and initialize an array in all three ways
- [ ] I know the default values for each primitive type in a new array
- [ ] I can access, update, and loop through array elements correctly
- [ ] I know that `arr.length` is a property (no parentheses)
- [ ] I know the last valid index is `arr.length - 1`
- [ ] I understand why printing an array directly gives a memory address
- [ ] I can use `Arrays.toString()`, `Arrays.sort()`, `Arrays.copyOf()`
- [ ] I know that `ArrayIndexOutOfBoundsException` is a runtime error

### List
- [ ] I know `List` is an interface and cannot be instantiated directly
- [ ] I can create a `List` using `ArrayList` correctly
- [ ] I understand why `List<String>` is written on the left (coding to interface)
- [ ] I can add, get, set, remove, and check size on a List
- [ ] I understand the `remove(int index)` vs `remove(Object o)` trap
- [ ] I know Lists use `.size()`, not `.length`
- [ ] I know that modifying a List during iteration causes `ConcurrentModificationException`
- [ ] I know `IndexOutOfBoundsException` is a runtime error

### Set
- [ ] I know `Set` is an interface — `HashSet` is the default implementation
- [ ] I understand that duplicates are silently ignored — no exception
- [ ] I know `set.add()` returns a `boolean`
- [ ] I know Sets have no `get(index)` method
- [ ] I can distinguish `HashSet` (no order) vs `LinkedHashSet` (insertion order) vs `TreeSet` (sorted)
- [ ] I know `TreeSet` does not allow `null`
- [ ] I know `HashSet` accepts one `null`
- [ ] I can perform Set union (`addAll`), intersection (`retainAll`), difference (`removeAll`)

### Map
- [ ] I know `Map` is an interface — `HashMap` is the default implementation
- [ ] I know duplicate keys overwrite existing values silently
- [ ] I can use `put()`, `get()`, `remove()`, `containsKey()`, `size()`
- [ ] I know `get()` returns `null` for missing keys — not an exception
- [ ] I can use `getOrDefault()` safely
- [ ] I can use `putIfAbsent()` to protect existing values
- [ ] I can use `replace()` for safe updates
- [ ] I can loop a Map using `entrySet()`, `keySet()`, and `values()`
- [ ] I know `entrySet()` loop is more efficient than `keySet()` + `get()`
- [ ] I can sort a Map by key using `TreeMap` and by value using `entrySet()` → List

### Deque
- [ ] I know `Deque` is an interface — `ArrayDeque` is the default implementation
- [ ] I know `ArrayDeque` is preferred over the legacy `Stack` class
- [ ] I understand the exception-throwing vs null-returning API pairs
- [ ] I can use `push/pop/peek` for Stack (LIFO) behavior
- [ ] I can use `offer/poll/peek` for Queue (FIFO) behavior
- [ ] I know `removeFirst()` throws `NoSuchElementException` on empty Deque
- [ ] I know `pollFirst()` returns `null` safely on empty Deque
- [ ] I know `ArrayDeque` does not allow `null` elements
- [ ] I know not to mix Stack and Queue APIs on the same instance

### Add / Remove / Update / Retrieve
- [ ] I know arrays have no `add()` — assignment only
- [ ] I know arrays do not shrink — cannot truly "remove" from an array
- [ ] I know `list.set()` replaces, `list.add()` inserts — they are different
- [ ] I know Set has no direct update — remove + add only
- [ ] I know `map.replace()` is safer than `map.put()` for updates
- [ ] I know `map.remove(key, value)` is the conditional removal form
- [ ] I know Set and Deque have no index-based retrieval

### Sorting
- [ ] I can sort a primitive array using `Arrays.sort(arr)`
- [ ] I can sort a List using `Collections.sort()` and `list.sort()`
- [ ] I can sort in descending order using `Comparator.reverseOrder()`
- [ ] I know `Comparator` cannot be used with primitive arrays — needs `Integer[]`
- [ ] I know `Comparable` is implemented inside the class for natural order
- [ ] I know `Comparator` is defined outside the class for custom order
- [ ] I can chain comparators with `.thenComparing()`
- [ ] I know to use `Integer.compare(a, b)` in `compareTo()` — not subtraction
- [ ] I can sort a Map by key using `TreeMap`
- [ ] I can sort a Map by value using `entrySet()` → List → sort
- [ ] I know `Collections.reverse()` is not the same as sorting in descending order

---

*End of Java Collections & Data Structures — Revision Material*
