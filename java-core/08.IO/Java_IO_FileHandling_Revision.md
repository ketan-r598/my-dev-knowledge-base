# Java I/O & File Handling – Java Learning Material

---

## 1. Overview

### What this topic is and why it exists in Java

Java programs frequently need to interact with the outside world — reading from files, writing logs, sending data over a network, or persisting objects between application runs. Java provides a rich, layered I/O system to handle all of these scenarios.

The I/O & File Handling topic covers:
- **Streams** — the core abstraction for reading and writing data sequentially
- **Serialization** — converting live Java objects into byte streams for storage or transmission
- **java.nio.file** — the modern API for representing file paths and performing file system operations

### Where it fits in the bigger picture

```
Java I/O & File Handling
│
├── java.io (classic, stream-based)
│   ├── Byte Streams     → InputStream / OutputStream hierarchy
│   ├── Character Streams → Reader / Writer hierarchy
│   └── Object Streams   → ObjectInputStream / ObjectOutputStream (Serialization)
│
└── java.nio.file (modern, Java 7+)
    ├── Path             → Represents a file/directory location
    └── Files            → Utility class for actual file operations
```

The `java.io` package was Java's original I/O system. `java.nio.file` was introduced in Java 7 to fix its limitations — better exceptions, atomic operations, directory walking, and symbolic link support.

---

## 2. Sub-topics

---

### 2.1 I/O Streams (read/write)

---

#### Concept Explained

A **stream** is a sequential flow of data between a source and a destination — like a pipe. Java abstracts all I/O behind streams so that reading from a file, a network socket, or memory all follow the same pattern.

There are two fundamental categories:

| Category | Base Classes | Handles |
|---|---|---|
| **Byte Streams** | `InputStream` / `OutputStream` | Raw bytes — images, audio, binary files |
| **Character Streams** | `Reader` / `Writer` | Text data with character encoding (e.g., UTF-8) |

Streams are **layered** — lower-level streams (e.g., `FileReader`) are wrapped inside higher-level streams (e.g., `BufferedReader`) to add functionality like buffering and line-by-line reading.

---

#### Syntax Rules

- Always close streams after use — use **try-with-resources** (`try (...)`) to guarantee this.
- `FileInputStream` / `FileOutputStream` → byte-level file access.
- `FileReader` / `FileWriter` → character-level file access.
- `BufferedReader` / `BufferedWriter` → wrap character streams for efficient, line-by-line I/O.
- `readLine()` belongs to `BufferedReader` — **not** `FileReader`.
- `read()` returns an `int`, not a `char` or `byte`. `-1` signals end-of-stream.
- `FileWriter("file.txt")` opens in **overwrite mode** by default. Pass `true` as second argument for append mode.
- Always specify encoding explicitly using `InputStreamReader` with `StandardCharsets.UTF_8` — never rely on platform default encoding.

---

#### Code Example (Working)

```java
import java.io.*;

public class StreamDemo {
    public static void main(String[] args) {

        // --- WRITE ---
        try (BufferedWriter writer = new BufferedWriter(new FileWriter("demo.txt"))) {
            writer.write("Hello, Java I/O!");
            writer.newLine();
            writer.write("Second line.");
        } catch (IOException e) {
            e.printStackTrace();
        }

        // --- READ ---
        try (BufferedReader reader = new BufferedReader(new FileReader("demo.txt"))) {
            String line;
            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

**Output:**
```
Hello, Java I/O!
Second line.
```

---

#### Code Example (Broken)

```java
import java.io.*;

public class BrokenStream {
    public static void main(String[] args) throws IOException {
        FileReader reader = new FileReader("demo.txt");
        String line;
        while ((line = reader.readLine()) != null) { // ❌ ERROR HERE
            System.out.println(line);
        }
        reader.close();
    }
}
```

**Error:**
```
Compile error: cannot find symbol — method readLine()
```

**Why:** `FileReader` extends `Reader`, which does **not** have a `readLine()` method. That method belongs to `BufferedReader`.

**Bonus flaw:** Even if the method existed, if an exception occurs before `reader.close()`, the stream leaks. Try-with-resources prevents this.

**Fix:**
```java
BufferedReader reader = new BufferedReader(new FileReader("demo.txt"));
```

---

#### Key Takeaways

- Byte streams handle raw binary data; character streams handle text with encoding.
- Always use try-with-resources — it guarantees `close()` is called even if an exception is thrown.
- `readLine()` is only available on `BufferedReader`, not `FileReader`.
- Never rely on platform default encoding — always specify `StandardCharsets.UTF_8` explicitly.

---

#### MCQ Review

**Q1. Which of the following is the correct base class for reading raw bytes in Java?**

| Option | Answer | Explanation |
|---|---|---|
| A) `FileReader` | ❌ | Character stream — reads chars, not raw bytes |
| B) `InputStream` | ✅ | Abstract base for all byte-reading streams |
| C) `BufferedReader` | ❌ | Character stream wrapper — not a byte stream |
| D) `Writer` | ❌ | Base class for writing characters, not reading bytes |

---

**Q2. What is the primary advantage of wrapping a `FileReader` inside a `BufferedReader`?**

| Option | Answer | Explanation |
|---|---|---|
| A) Allows reading binary data | ❌ | Both are character streams — neither handles binary |
| B) Adds encryption | ❌ | No encryption involved |
| C) Enables `readLine()` and efficient reading | ✅ | `BufferedReader` adds internal buffer and `readLine()` |
| D) Auto-creates file if missing | ❌ | Neither class creates files |

---

**Q3. What happens when try-with-resources is used and an exception is thrown inside the `try` block?**

| Option | Answer | Explanation |
|---|---|---|
| A) Stream stays open, must close manually in `finally` | ❌ | That's the old manual approach |
| B) Stream is automatically closed before exception propagates | ✅ | Core contract of try-with-resources |
| C) Program crashes without closing anything | ❌ | Try-with-resources prevents this |
| D) Exception is silently ignored | ❌ | Exception still propagates — only close() is guaranteed |

---

### 2.2 Serialization & Deserialization

---

#### Concept Explained

**Serialization** is the process of converting a live Java object into a byte stream so it can be saved to a file, sent over a network, or stored in a database.

**Deserialization** is the reverse — reconstructing a Java object from that byte stream.

```
[ Java Object ]  →  serialize()   →  [ Byte Stream ]  →  file / network
[ Byte Stream ]  →  deserialize() →  [ Java Object ]
```

**Why it exists:** Java objects live in RAM — which is temporary. Serialization gives objects **persistence** beyond the JVM that created them.

**How Java enables it:**
- A class must implement `java.io.Serializable` — a **marker interface** with no methods.
- It simply signals to the JVM that objects of this class are safe to serialize.
- `ObjectOutputStream` is used to serialize; `ObjectInputStream` to deserialize.

**Key field modifiers:**
- `transient` → field is **skipped** during serialization; restored as default value (`null`, `0`, `false`)
- `static` → fields are **not serialized** — they belong to the class, not the object

---

#### Syntax Rules

- The class must implement `java.io.Serializable`.
- Always declare `private static final long serialVersionUID` explicitly.
- Use `ObjectOutputStream.writeObject()` to serialize.
- Use `ObjectInputStream.readObject()` to deserialize — returns `Object`, must cast.
- Catch both `IOException` and `ClassNotFoundException` during deserialization.
- `transient` fields are excluded from serialization and reset to default on deserialization.
- `static` fields are never serialized.
- If `serialVersionUID` in the `.ser` file matches the class, deserialization succeeds — new fields get default values.
- If `serialVersionUID` does not match, `InvalidClassException` is thrown.

---

#### Code Example (Working)

```java
import java.io.*;

// Step 1: Make the class Serializable
class Student implements Serializable {
    private static final long serialVersionUID = 1L; // version stamp

    String name;
    int age;
    transient String password; // will NOT be serialized

    Student(String name, int age, String password) {
        this.name = name;
        this.age = age;
        this.password = password;
    }
}

public class SerializeDemo {
    public static void main(String[] args) {

        Student s = new Student("Alice", 21, "secret123");

        // --- SERIALIZE ---
        try (ObjectOutputStream oos =
                new ObjectOutputStream(new FileOutputStream("student.ser"))) {
            oos.writeObject(s);
            System.out.println("Serialized successfully.");
        } catch (IOException e) {
            e.printStackTrace();
        }

        // --- DESERIALIZE ---
        try (ObjectInputStream ois =
                new ObjectInputStream(new FileInputStream("student.ser"))) {
            Student restored = (Student) ois.readObject();
            System.out.println("Name: " + restored.name);
            System.out.println("Age: " + restored.age);
            System.out.println("Password: " + restored.password); // null — transient
        } catch (IOException | ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
}
```

**Output:**
```
Serialized successfully.
Name: Alice
Age: 21
Password: null
```

---

#### Code Example (Broken)

```java
import java.io.*;

class Employee {        // ❌ does NOT implement Serializable
    String name;
    int id;

    Employee(String name, int id) {
        this.name = name;
        this.id = id;
    }
}

public class BrokenSerial {
    public static void main(String[] args) {
        Employee e = new Employee("Bob", 101);

        try (ObjectOutputStream oos =
                new ObjectOutputStream(new FileOutputStream("emp.ser"))) {
            oos.writeObject(e); // ❌ throws NotSerializableException at runtime
        } catch (IOException ex) {
            ex.printStackTrace();
        }
    }
}
```

**Error:**
```
java.io.NotSerializableException: Employee
```

**Why:** `Employee` does not implement `Serializable`. The JVM does not know how to convert it to a byte stream.

**Fix:** Add `implements Serializable` to the `Employee` class declaration.

---

#### Key Takeaways

- `Serializable` is a marker interface — no methods to implement, just a signal to the JVM.
- Always declare `serialVersionUID` explicitly to control version compatibility.
- `transient` fields are excluded from serialization and restored as `null`/`0`/`false`.
- Matching `serialVersionUID` allows deserialization to succeed even if the class has new fields — those fields receive default values.

---

#### MCQ Review

**Q1. What is the role of `serialVersionUID` in a Serializable class?**

| Option | Answer | Explanation |
|---|---|---|
| A) Sets the number of fields that can be serialized | ❌ | No such limit exists |
| B) Version stamp to verify compatibility between serialized data and class definition | ✅ | If UIDs match, deserialization proceeds; if not, `InvalidClassException` |
| C) Determines how many objects can be serialized at once | ❌ | No such restriction |
| D) Replaces the constructor during deserialization | ❌ | Constructor is not called during deserialization |

---

**Q2. A `Student` class has a field `transient String token`. After serializing and deserializing, what will `token` contain?**

| Option | Answer | Explanation |
|---|---|---|
| A) Original value before serialization | ❌ | `transient` fields are not written to the stream |
| B) Empty string `""` | ❌ | Default for `String` is `null`, not `""` |
| C) `null` (default value for its type) | ✅ | `transient` fields are skipped; defaults restored on deserialization |
| D) `TransientFieldException` is thrown | ❌ | No such exception exists |

---

**Q3. You serialize an object with `serialVersionUID = 1L`, add a new field, keep `serialVersionUID = 1L`. What happens when you deserialize the old `.ser` file?**

| Option | Answer | Explanation |
|---|---|---|
| A) `InvalidClassException` is thrown | ❌ | UIDs match — this exception only triggers on UID mismatch |
| B) Deserialization succeeds — new field gets default value | ✅ | Same UID = compatible; new field initialized to `null`/`0`/`false` |
| C) JVM ignores new field and throws a warning | ❌ | No warning; field silently gets default value |
| D) Old `.ser` file is automatically updated | ❌ | `.ser` files are never auto-updated |

---

### 2.3 `java.nio.file` — Path

---

#### Concept Explained

`Path` is an **interface** in the `java.nio.file` package (Java 7+) that represents the **location** of a file or directory in the file system.

It is the modern replacement for `java.io.File` and fixes several of its shortcomings:

| `java.io.File` (old) | `java.nio.file.Path` (new) |
|---|---|
| Silent `false` returns on failure | Works with `Files` class that throws meaningful exceptions |
| No symbolic link support | Full symbolic link support |
| Limited path manipulation | Rich path manipulation methods |
| Not suitable for non-default file systems | Works with custom `FileSystem` providers |
| Inconsistent across OS | Handles OS separators cleanly |

> **Critical distinction:** `Path` only **represents** a path — it does NOT verify the file exists and does NOT perform file operations. File operations are done via the `Files` utility class.

---

#### Syntax Rules

- Create using `Path.of()` (Java 11+) or `Paths.get()` (Java 7+) — never use `new`.
- `Path` is an interface — cannot be instantiated directly.
- Paths can be **absolute** (from root: `/home/user/file.txt`) or **relative** (from current directory: `documents/file.txt`).
- `getRoot()` returns `null` for relative paths.
- `getName(int index)` is **zero-based** and the root element (`/`) is **not counted**.
- `subpath(start, end)` is **start inclusive, end exclusive**.
- `resolve()` with an absolute argument **discards** the base path entirely.
- `relativize()` requires both paths to be either both absolute or both relative.
- `normalize()` is purely textual — it does NOT access the file system.
- `startsWith()` and `endsWith()` match **full name elements only**, not substrings.
- `Path.equals()` is case-sensitive on Unix, case-insensitive on Windows.

---

#### Code Example (Working)

```java
import java.nio.file.Path;

public class PathDemo {
    public static void main(String[] args) {

        // --- Creating Paths ---
        Path absolute = Path.of("/home/user/documents/report.txt");
        Path relative = Path.of("documents/report.txt");
        Path multiArg = Path.of("documents", "java", "notes.txt");
        // same as Path.of("documents/java/notes.txt")

        // --- Path Information ---
        Path p = Path.of("projects/java/src/Main.java");

        System.out.println("Full path   : " + p);
        System.out.println("File name   : " + p.getFileName());   // Main.java
        System.out.println("Parent      : " + p.getParent());     // projects/java/src
        System.out.println("Root        : " + p.getRoot());       // null (relative path)
        System.out.println("Name count  : " + p.getNameCount()); // 4
        System.out.println("Name[0]     : " + p.getName(0));     // projects
        System.out.println("Subpath(1,3): " + p.subpath(1, 3));  // java/src
        System.out.println("Is absolute : " + p.isAbsolute());   // false

        // --- Path Manipulation ---
        Path base = Path.of("/home/user");
        Path resolved = base.resolve("documents/file.txt");
        // /home/user/documents/file.txt
        System.out.println("Resolved    : " + resolved);

        Path normalized = Path.of("/home/user/../user/documents").normalize();
        // /home/user/documents  (removes redundant ..)
        System.out.println("Normalized  : " + normalized);

        Path relativized = Path.of("/home/user/docs")
                               .relativize(Path.of("/home/user/images/photo.jpg"));
        // ../images/photo.jpg
        System.out.println("Relativized : " + relativized);

        // --- Converting ---
        Path path = Path.of("report.txt");
        System.out.println("To URI      : " + path.toUri());
        System.out.println("To absolute : " + path.toAbsolutePath());
        // converts to File (for legacy API interop)
        java.io.File file = path.toFile();
    }
}
```

**Output (Unix-like system):**
```
Full path   : projects/java/src/Main.java
File name   : Main.java
Parent      : projects/java/src
Root        : null
Name count  : 4
Name[0]     : projects
Subpath(1,3): java/src
Is absolute : false
Resolved    : /home/user/documents/file.txt
Normalized  : /home/user/documents
Relativized : ../images/photo.jpg
To URI      : file:///your/working/dir/report.txt
To absolute : /your/working/dir/report.txt
```

---

#### Code Example (Broken)

```java
import java.nio.file.Path;

public class BrokenPath {
    public static void main(String[] args) {

        Path p = Path.of("projects/java/src/Main.java");
        // Name count = 4 → valid indices: 0, 1, 2, 3

        System.out.println(p.getName(4)); // ❌ ERROR HERE
    }
}
```

**Error:**
```
java.lang.IllegalArgumentException
```

**Why:** `getName(int index)` uses zero-based indexing. This path has 4 elements (indices `0` to `3`). Index `4` is out of bounds.

**Fix:**
```java
System.out.println(p.getName(3));      // ✅ → Main.java
System.out.println(p.getFileName());   // ✅ → Main.java (cleaner)
```

---

#### Key Takeaways

- `Path` represents a location only — it does not verify existence or perform file operations.
- `getRoot()` returns `null` for relative paths — never assume it returns `"."` or `"/"`.
- `getName(int)` is zero-based and excludes the root; `subpath()` is start-inclusive, end-exclusive.
- `resolve()` with an absolute argument **replaces** the base; `relativize()` computes the route between two paths; `normalize()` removes `.` and `..` textually.

---

#### MCQ Review

**Q1. What does `Path.of("a/b/c").subpath(0, 2)` return?**

| Option | Answer | Explanation |
|---|---|---|
| A) `a/b/c` | ❌ | That would be `subpath(0, 3)` |
| B) `a/b` | ✅ | Indices 0 and 1 (end=2 is exclusive) |
| C) `b/c` | ❌ | That would be `subpath(1, 3)` |
| D) `a` | ❌ | That would be `subpath(0, 1)` |

---

**Q2. You call `Path.of("report.txt").getRoot()`. What does it return?**

| Option | Answer | Explanation |
|---|---|---|
| A) `"."` (current directory) | ❌ | `getRoot()` never returns `"."`; relative paths return `null` |
| B) `"/"` (filesystem root) | ❌ | Only absolute paths have a root |
| C) `null` | ✅ | `"report.txt"` is a relative path — no root component |
| D) `"report.txt"` | ❌ | That's what `getFileName()` returns |

---

**Q3. What is the difference between `resolve()` and `relativize()`?**

| Option | Answer | Explanation |
|---|---|---|
| A) `resolve()` removes `..` segments; `relativize()` appends paths | ❌ | That describes `normalize()`, not `resolve()` |
| B) `resolve()` appends a path to another; `relativize()` computes the relative path between two absolute paths | ✅ | Correct distinction |
| C) Both do the same, `relativize()` works only on Windows | ❌ | They do different things; no OS restriction |
| D) `resolve()` checks if the file exists; `relativize()` does not | ❌ | Neither method checks file existence |

---

### 2.4 `java.nio.file` — File Operations

---

#### Concept Explained

`Files` is a **utility class** in `java.nio.file` containing only **static methods** that perform actual operations on files and directories — creating, deleting, copying, moving, reading, writing, and walking directory trees.

**Relationship between `Path` and `Files`:**
- `Path` = the address
- `Files` = the action performed at that address

`Files` fixes the problems of `java.io.File`:

| `java.io.File` (old) | `java.nio.file.Files` (new) |
|---|---|
| `file.delete()` returns `false` silently | `Files.delete()` throws `IOException` with reason |
| No atomic move | `Files.move()` with `ATOMIC_MOVE` |
| No built-in copy | `Files.copy()` built-in |
| No directory tree walk | `Files.walk()` and `Files.walkFileTree()` |
| No read/write helpers | `Files.readAllLines()`, `Files.writeString()` etc. |

---

#### Syntax Rules

- All `Files` methods are **static** — never instantiate `Files`.
- Most methods take a `Path` as first argument.
- Most methods throw `IOException` — always handle it.
- `createDirectory()` creates **one directory only** — parent must already exist.
- `createDirectories()` creates the **entire path** including all missing parents.
- `Files.delete()` throws `NoSuchFileException` if the file is missing.
- `Files.deleteIfExists()` returns `false` silently if the file is missing.
- `Files.copy()` fails if destination already exists — use `StandardCopyOption.REPLACE_EXISTING`.
- `Files.writeString()` / `Files.write()` **overwrites** by default — use `StandardOpenOption.APPEND` to append.
- `Files.walk()` is **recursive**; `Files.list()` is **one level only**.
- Deleting a non-empty directory throws `DirectoryNotEmptyException`.

---

#### Code Example (Working)

```java
import java.nio.file.*;
import java.io.IOException;
import java.util.List;

public class FilesDemo {
    public static void main(String[] args) throws IOException {

        Path file = Path.of("demo.txt");
        Path copy = Path.of("demo_copy.txt");
        Path dir  = Path.of("myFolder");

        // --- CREATE ---
        Files.createFile(file);                  // creates empty file
        Files.createDirectory(dir);              // creates single directory
        Files.createDirectories(Path.of("a/b/c")); // creates full path

        // --- WRITE ---
        Files.writeString(file, "Hello, NIO!");  // Java 11+
        Files.write(file, List.of("Line 1", "Line 2")); // overwrites by default

        // --- READ ---
        String content = Files.readString(file);         // Java 11+
        List<String> lines = Files.readAllLines(file);   // all lines as List
        byte[] bytes = Files.readAllBytes(file);         // raw bytes

        System.out.println(content);
        System.out.println(lines);

        // --- COPY ---
        Files.copy(file, copy);  // fails if copy already exists
        Files.copy(file, copy, StandardCopyOption.REPLACE_EXISTING); // safe

        // --- MOVE / RENAME ---
        Files.move(copy, Path.of("renamed.txt"), StandardCopyOption.REPLACE_EXISTING);

        // --- DELETE ---
        Files.delete(file);               // throws NoSuchFileException if missing
        Files.deleteIfExists(file);       // safe — no exception if missing

        // --- EXISTENCE & METADATA ---
        System.out.println(Files.exists(file));
        System.out.println(Files.isDirectory(dir));
        System.out.println(Files.isRegularFile(dir));
        System.out.println(Files.size(file));            // in bytes
        System.out.println(Files.isReadable(file));
        System.out.println(Files.isWritable(file));
        System.out.println(Files.isHidden(file));

        // --- WALK DIRECTORY TREE ---
        Files.walk(dir)
             .forEach(System.out::println); // prints all files/dirs recursively

        // --- LIST DIRECTORY (one level only) ---
        Files.list(dir)
             .forEach(System.out::println);

        // --- FIND FILES BY CONDITION ---
        Files.walk(Path.of("."))
             .filter(p -> p.toString().endsWith(".txt"))
             .forEach(System.out::println);
    }
}
```

---

#### Code Example (Broken)

```java
import java.nio.file.*;
import java.io.IOException;

public class BrokenFiles {
    public static void main(String[] args) throws IOException {

        Path dir = Path.of("parentFolder/childFolder");

        Files.createDirectory(dir); // ❌ ERROR HERE
    }
}
```

**Error:**
```
java.nio.file.NoSuchFileException: parentFolder/childFolder
```

**Why:** `createDirectory()` can only create **one directory at a time** and requires its **parent to already exist**. `parentFolder` does not exist, so creation of `childFolder` inside it fails.

**Fix:**
```java
Files.createDirectories(dir); // ✅ creates entire path including missing parents
```

---

#### Key Takeaways

- `Files` is the action class; `Path` is the address — you always need both.
- `createDirectory()` vs `createDirectories()` — one level vs full path creation.
- `delete()` throws on missing file; `deleteIfExists()` does not — choose based on whether absence is an error.
- `walk()` is recursive; `list()` is one level only.

---

#### MCQ Review

**Q1. What is the difference between `Files.delete(path)` and `Files.deleteIfExists(path)`?**

| Option | Answer | Explanation |
|---|---|---|
| A) `delete()` works on directories; `deleteIfExists()` only on files | ❌ | Both work on files and empty directories |
| B) `delete()` throws `NoSuchFileException` if file doesn't exist; `deleteIfExists()` returns `false` silently | ✅ | Correct distinction |
| C) `deleteIfExists()` deletes non-empty directories | ❌ | Neither deletes non-empty directories |
| D) No difference — both behave identically | ❌ | They differ in exception behavior |

---

**Q2. You want to append text to an existing file without overwriting. Which is correct?**

| Option | Answer | Explanation |
|---|---|---|
| A) `Files.writeString(path, "text")` | ❌ | Default mode overwrites the file |
| B) `Files.writeString(path, "text", StandardOpenOption.CREATE_NEW)` | ❌ | Fails if file already exists |
| C) `Files.writeString(path, "text", StandardOpenOption.APPEND)` | ✅ | Appends to existing content |
| D) `Files.copy(path, path, StandardCopyOption.REPLACE_EXISTING)` | ❌ | Copies don't append — and copying to itself is invalid |

---

**Q3. What does `Files.walk(path)` do differently from `Files.list(path)`?**

| Option | Answer | Explanation |
|---|---|---|
| A) `walk()` only lists files; `list()` only lists directories | ❌ | Both list both files and directories |
| B) `walk()` traverses recursively; `list()` returns only immediate contents | ✅ | Correct distinction |
| C) `list()` traverses recursively; `walk()` returns one level | ❌ | This is reversed |
| D) Both are identical — `walk()` is just the newer alias for `list()` | ❌ | They are distinct methods with different behavior |

---

## 3. Important APIs & Methods

---

### 3.1 Byte Stream APIs (`java.io`)

---

**`java.io.InputStream`** — Abstract base for reading bytes
- **Purpose:** Root of the byte input stream hierarchy
- **Usage:**
```java
InputStream is = new FileInputStream("file.txt");
int b;
while ((b = is.read()) != -1) { System.out.print((char) b); }
is.close();
```
- **Pitfall:** `read()` returns `int` not `byte` — always check for `-1` before casting.

---

**`java.io.OutputStream`** — Abstract base for writing bytes
- **Purpose:** Root of the byte output stream hierarchy
- **Usage:**
```java
OutputStream os = new FileOutputStream("file.txt");
os.write("Hello".getBytes());
os.flush();
os.close();
```
- **Pitfall:** Not calling `flush()` may leave data in the internal buffer unwritten.

---

**`java.io.FileInputStream`** — Read bytes from a file
- **Purpose:** Reads raw bytes from a file
- **Usage:**
```java
try (FileInputStream fis = new FileInputStream("image.png")) {
    byte[] buffer = new byte[1024];
    int bytesRead;
    while ((bytesRead = fis.read(buffer)) != -1) { /* process */ }
}
```
- **Pitfall:** `available()` does not reliably return the total file size — use `Files.size(Path)` instead.

---

**`java.io.FileOutputStream`** — Write bytes to a file
- **Purpose:** Writes raw bytes to a file
- **Usage:**
```java
try (FileOutputStream fos = new FileOutputStream("output.bin", true)) { // true = append
    fos.write(new byte[]{72, 101, 108, 108, 111});
}
```
- **Pitfall:** Default mode **overwrites** the file — pass `true` as second argument for append mode.

---

**`java.io.BufferedInputStream`** — Buffered byte reading
- **Purpose:** Wraps an `InputStream` for efficient reading using an internal buffer
- **Usage:**
```java
try (BufferedInputStream bis = new BufferedInputStream(new FileInputStream("file.bin"))) {
    int b;
    while ((b = bis.read()) != -1) { /* process */ }
}
```
- **Pitfall:** Buffering means data may not be available immediately — use `flush()` when writing.

---

**`java.io.BufferedOutputStream`** — Buffered byte writing
- **Purpose:** Wraps an `OutputStream` for efficient writing using an internal buffer
- **Usage:**
```java
try (BufferedOutputStream bos = new BufferedOutputStream(new FileOutputStream("file.bin"))) {
    bos.write("data".getBytes());
    bos.flush();
}
```
- **Pitfall:** Always flush before closing to ensure buffered data is written.

---

**`java.io.DataInputStream`** — Read Java primitives from a byte stream
- **Purpose:** Reads primitives (`int`, `double`, `boolean`, etc.) and UTF strings from a stream
- **Usage:**
```java
try (DataInputStream dis = new DataInputStream(new FileInputStream("data.bin"))) {
    int i = dis.readInt();
    String s = dis.readUTF();
}
```
- **Pitfall:** Must read in the **exact same order** as written with `DataOutputStream` — order mismatch corrupts data.

---

**`java.io.DataOutputStream`** — Write Java primitives to a byte stream
- **Purpose:** Writes primitives and UTF strings to a stream in a portable way
- **Usage:**
```java
try (DataOutputStream dos = new DataOutputStream(new FileOutputStream("data.bin"))) {
    dos.writeInt(42);
    dos.writeUTF("hello");
}
```
- **Pitfall:** Same order-dependency issue as `DataInputStream`.

---

**`java.io.ByteArrayInputStream`** / **`java.io.ByteArrayOutputStream`** — In-memory byte buffers
- **Purpose:** Read/write bytes to/from a byte array in memory (no file involved)
- **Usage:**
```java
ByteArrayOutputStream baos = new ByteArrayOutputStream();
baos.write("Hello".getBytes());
byte[] data = baos.toByteArray();

ByteArrayInputStream bais = new ByteArrayInputStream(data);
int b;
while ((b = bais.read()) != -1) { System.out.print((char) b); }
```
- **Pitfall:** `ByteArrayOutputStream.close()` has no effect — the buffer is still accessible after close.

---

### 3.2 Character Stream APIs (`java.io`)

---

**`java.io.FileReader`** — Read characters from a file
- **Purpose:** Character-level file reading
- **Usage:**
```java
try (FileReader fr = new FileReader("file.txt")) {
    int ch;
    while ((ch = fr.read()) != -1) { System.out.print((char) ch); }
}
```
- **Pitfall:** Uses platform default encoding — use `InputStreamReader` with explicit charset instead.

---

**`java.io.FileWriter`** — Write characters to a file
- **Purpose:** Character-level file writing
- **Usage:**
```java
try (FileWriter fw = new FileWriter("file.txt", true)) { // true = append
    fw.write("Hello");
}
```
- **Pitfall:** Default mode overwrites — use `new FileWriter("file.txt", true)` to append.

---

**`java.io.BufferedReader`** — Buffered character reading
- **Purpose:** Wraps a `Reader` for efficient reading; adds `readLine()`
- **Usage:**
```java
try (BufferedReader br = new BufferedReader(new FileReader("file.txt"))) {
    String line;
    while ((line = br.readLine()) != null) { System.out.println(line); }
}
```
- **Pitfall:** `readLine()` strips line terminators — do not assume a newline at the end.

---

**`java.io.BufferedWriter`** — Buffered character writing
- **Purpose:** Wraps a `Writer` for efficient writing; adds `newLine()`
- **Usage:**
```java
try (BufferedWriter bw = new BufferedWriter(new FileWriter("file.txt"))) {
    bw.write("Hello");
    bw.newLine();
}
```
- **Pitfall:** Unflushed data may be lost if the stream crashes before `close()`.

---

**`java.io.PrintWriter`** — Formatted text output
- **Purpose:** Provides `print()`, `println()`, `printf()` for text output
- **Usage:**
```java
try (PrintWriter pw = new PrintWriter(new FileWriter("file.txt"))) {
    pw.println("Hello");
    pw.printf("Value: %d%n", 42);
}
```
- **Pitfall:** `PrintWriter` **suppresses exceptions** by default — always check `pw.checkError()` or use a constructor that throws.

---

**`java.io.InputStreamReader`** — Bridge: byte stream → character stream
- **Purpose:** Converts bytes from an `InputStream` into characters with explicit encoding
- **Usage:**
```java
try (InputStreamReader isr = new InputStreamReader(
        new FileInputStream("file.txt"), StandardCharsets.UTF_8)) {
    int ch;
    while ((ch = isr.read()) != -1) { System.out.print((char) ch); }
}
```
- **Pitfall:** Omitting the charset argument uses platform default — always specify `StandardCharsets.UTF_8`.

---

**`java.io.OutputStreamWriter`** — Bridge: character stream → byte stream
- **Purpose:** Converts characters to bytes for an `OutputStream` with explicit encoding
- **Usage:**
```java
try (OutputStreamWriter osw = new OutputStreamWriter(
        new FileOutputStream("file.txt"), StandardCharsets.UTF_8)) {
    osw.write("Hello");
}
```
- **Pitfall:** Same charset omission issue as `InputStreamReader`.

---

### 3.3 Serialization APIs (`java.io`)

---

**`java.io.Serializable`** — Marker interface
- **Purpose:** Signals to the JVM that objects of this class can be serialized
- **Usage:**
```java
class Config implements Serializable {
    private static final long serialVersionUID = 1L;
    String host;
    int port;
}
```
- **Pitfall:** Forgetting to implement `Serializable` causes `NotSerializableException` at runtime — not compile time.

---

**`java.io.ObjectOutputStream`** — Serialize objects to a stream
- **Purpose:** Writes Java objects as a byte stream
- **Usage:**
```java
try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("obj.ser"))) {
    oos.writeObject(myObject);
}
```
- **Pitfall:** If you wrap `ObjectOutputStream` around an existing file stream and try to append, the stream header is written again — corrupting the file.

---

**`java.io.ObjectInputStream`** — Deserialize objects from a stream
- **Purpose:** Reads Java objects from a byte stream
- **Usage:**
```java
try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("obj.ser"))) {
    MyClass obj = (MyClass) ois.readObject();
} catch (ClassNotFoundException e) {
    e.printStackTrace();
}
```
- **Pitfall:** Always catch `ClassNotFoundException` in addition to `IOException` — the class definition may not be available at deserialization time.

---

**`transient` keyword** — Exclude fields from serialization
- **Purpose:** Marks fields that should not be serialized (passwords, calculated values, etc.)
- **Usage:**
```java
class User implements Serializable {
    String username;
    transient String password; // excluded from serialization
}
```
- **Pitfall:** `transient` fields are restored to `null`/`0`/`false` after deserialization — not to any default you set in the class.

---

**`serialVersionUID`** — Version control for serialized classes
- **Purpose:** Ensures the serialized form and the class definition are compatible
- **Usage:**
```java
private static final long serialVersionUID = 1L;
```
- **Pitfall:** Omitting `serialVersionUID` causes the JVM to auto-generate one — any class change (even adding a method) regenerates it and breaks deserialization of old files.

---

### 3.4 Path APIs (`java.nio.file`)

---

**`java.nio.file.Path`** — Represents a file/directory location
- **Purpose:** Immutable path reference; the modern replacement for `java.io.File`
- **Usage:**
```java
Path p = Path.of("/home/user/file.txt");
System.out.println(p.getFileName()); // file.txt
```
- **Pitfall:** `Path` does not verify whether the file actually exists.

---

**`Path.of(String...)`** / **`Paths.get(String...)`** — Create a Path
- **Purpose:** `Path.of()` is Java 11+; `Paths.get()` is Java 7+
- **Usage:**
```java
Path p1 = Path.of("docs", "file.txt");   // Java 11+
Path p2 = Paths.get("docs", "file.txt"); // Java 7+
```
- **Pitfall:** Both are valid — avoid mixing them in the same codebase for consistency.

---

**`Path#resolve(Path)`** — Join/append paths
- **Usage:**
```java
Path.of("/home/user").resolve("docs/file.txt"); // → /home/user/docs/file.txt
```
- **Pitfall:** Passing an absolute path as argument **discards** the base entirely.

---

**`Path#relativize(Path)`** — Compute relative path between two paths
- **Usage:**
```java
Path.of("/home/user/docs").relativize(Path.of("/home/user/images/photo.jpg"));
// → ../images/photo.jpg
```
- **Pitfall:** Both paths must be the same type (both absolute or both relative) — mixing throws `IllegalArgumentException`.

---

**`Path#normalize()`** — Remove `.` and `..` redundancies
- **Usage:**
```java
Path.of("/home/user/../user/docs").normalize(); // → /home/user/docs
```
- **Pitfall:** Purely textual — does NOT resolve symlinks or check file system.

---

**`Path#toRealPath()`** — Normalize + resolve symlinks + verify existence ⚠️ Not covered in session — included for completeness
- **Purpose:** Returns the real, canonical path after resolving all symlinks
- **Usage:**
```java
Path real = Path.of("/home/user/link").toRealPath(); // throws IOException if not found
```
- **Pitfall:** Throws `IOException` if the file does not actually exist — unlike `toAbsolutePath()`.

---

### 3.5 Files Utility APIs (`java.nio.file`)

---

**`Files.createFile(Path)`** — Create a new empty file
- **Usage:**
```java
Files.createFile(Path.of("newfile.txt")); // throws if file already exists
```
- **Pitfall:** Throws `FileAlreadyExistsException` if the file exists.

---

**`Files.createDirectory(Path)`** / **`Files.createDirectories(Path)`**
- **Usage:**
```java
Files.createDirectory(Path.of("myDir"));          // parent must exist
Files.createDirectories(Path.of("a/b/c/d"));      // creates full path
```
- **Pitfall:** `createDirectory()` fails if parent doesn't exist — use `createDirectories()` for nested paths.

---

**`Files.writeString(Path, String, OpenOption...)`** — Write text to a file (Java 11+)
- **Usage:**
```java
Files.writeString(Path.of("file.txt"), "Hello");
Files.writeString(Path.of("file.txt"), "More", StandardOpenOption.APPEND);
```
- **Pitfall:** Default mode overwrites — always specify `StandardOpenOption.APPEND` when needed.

---

**`Files.readString(Path)`** — Read entire file as a String (Java 11+)
- **Usage:**
```java
String content = Files.readString(Path.of("file.txt"));
```
- **Pitfall:** Reads entire file into memory — not suitable for very large files.

---

**`Files.readAllLines(Path)`** — Read all lines as a List
- **Usage:**
```java
List<String> lines = Files.readAllLines(Path.of("file.txt"));
```
- **Pitfall:** Loads entire file into memory — for large files, use `Files.lines()` (returns a lazy `Stream`).

---

**`Files.readAllBytes(Path)`** — Read entire file as byte array
- **Usage:**
```java
byte[] data = Files.readAllBytes(Path.of("file.bin"));
```
- **Pitfall:** Entire file loaded into memory — not suitable for large files.

---

**`Files.write(Path, Iterable<String>, OpenOption...)`** — Write lines to a file
- **Usage:**
```java
Files.write(Path.of("file.txt"), List.of("Line 1", "Line 2"));
```
- **Pitfall:** Overwrites by default — pass `StandardOpenOption.APPEND` to append.

---

**`Files.copy(Path, Path, CopyOption...)`** — Copy a file
- **Usage:**
```java
Files.copy(src, dest, StandardCopyOption.REPLACE_EXISTING);
```
- **Pitfall:** Fails with `FileAlreadyExistsException` if destination exists and `REPLACE_EXISTING` is not specified.

---

**`Files.move(Path, Path, CopyOption...)`** — Move or rename a file
- **Usage:**
```java
Files.move(src, dest, StandardCopyOption.REPLACE_EXISTING);
Files.move(src, dest, StandardCopyOption.ATOMIC_MOVE); // all-or-nothing
```
- **Pitfall:** `ATOMIC_MOVE` may throw `AtomicMoveNotSupportedException` if the filesystem doesn't support it.

---

**`Files.delete(Path)`** / **`Files.deleteIfExists(Path)`** — Delete a file or directory
- **Usage:**
```java
Files.delete(path);          // throws NoSuchFileException if missing
Files.deleteIfExists(path);  // returns false silently if missing
```
- **Pitfall:** Neither method deletes **non-empty directories** — use `Files.walk()` with reverse order for that.

---

**`Files.exists(Path)`** / **`Files.notExists(Path)`** — Check existence
- **Usage:**
```java
boolean exists = Files.exists(Path.of("file.txt"));
```
- **Pitfall:** `!Files.exists(path)` is NOT the same as `Files.notExists(path)` — the path may be inaccessible (third state).

---

**`Files.walk(Path)`** — Recursively traverse directory tree
- **Usage:**
```java
Files.walk(Path.of("myDir"))
     .filter(p -> p.toString().endsWith(".java"))
     .forEach(System.out::println);
```
- **Pitfall:** Returns a `Stream<Path>` — must be closed (use try-with-resources) to release file system resources.

---

**`Files.list(Path)`** — List immediate contents of a directory
- **Usage:**
```java
Files.list(Path.of("myDir")).forEach(System.out::println);
```
- **Pitfall:** Not recursive — only returns direct children. Use `Files.walk()` for recursive traversal.

---

**`Files.lines(Path)`** ⚠️ Not covered in session — included for completeness
- **Purpose:** Returns a lazy `Stream<String>` of lines — memory-efficient for large files
- **Usage:**
```java
try (Stream<String> lines = Files.lines(Path.of("big.txt"))) {
    lines.filter(l -> l.contains("error")).forEach(System.out::println);
}
```
- **Pitfall:** Stream must be closed — always use try-with-resources.

---

**`Files.size(Path)`** — Get file size in bytes
- **Usage:**
```java
long size = Files.size(Path.of("file.txt"));
```
- **Pitfall:** Use this instead of `InputStream.available()` — `available()` is unreliable for file sizing.

---

**`Files.isDirectory(Path)`** / **`Files.isRegularFile(Path)`** / **`Files.isReadable(Path)`** / **`Files.isWritable(Path)`** / **`Files.isHidden(Path)`**
- **Usage:**
```java
Files.isDirectory(path);
Files.isRegularFile(path);
Files.isReadable(path);
Files.isWritable(path);
Files.isHidden(path);
```
- **Pitfall:** These return `false` for non-existent paths — not an exception.

---

**`StandardOpenOption` enum** — Control write/read behavior
- `CREATE` — Create file if it doesn't exist
- `CREATE_NEW` — Create file; fail if it already exists
- `APPEND` — Append to existing content
- `TRUNCATE_EXISTING` — Clear file before writing
- `READ` / `WRITE` — Explicit mode flags

---

**`StandardCopyOption` enum** — Control copy/move behavior
- `REPLACE_EXISTING` — Overwrite destination if it exists
- `COPY_ATTRIBUTES` — Copy file attributes (timestamps, permissions)
- `ATOMIC_MOVE` — Move is all-or-nothing (only for `Files.move()`)

---

## 4. Common Mistakes & Pitfalls

### I/O Streams

| # | Mistake | Consequence | Fix |
|---|---|---|---|
| 1 | Not closing streams | Resource/memory leak | Use try-with-resources |
| 2 | Not flushing before crash | Buffered data lost | Call `flush()` at key points |
| 3 | Calling `readLine()` on `FileReader` | Compile error | Wrap in `BufferedReader` |
| 4 | Using `FileReader` without explicit charset | Platform-dependent encoding bugs | Use `InputStreamReader` with `StandardCharsets.UTF_8` |
| 5 | Default `FileWriter` overwriting existing file | Silent data loss | Pass `true` for append mode |
| 6 | Treating `read()` return value as `char`/`byte` | Missing EOF check | Always capture as `int`, check for `-1` |
| 7 | Closing stream twice | Implementation-dependent behavior | Use try-with-resources — handles this safely |
| 8 | Using `available()` for file size | Unreliable result | Use `Files.size(Path)` |

---

### Serialization

| # | Mistake | Consequence | Fix |
|---|---|---|---|
| 1 | Not implementing `Serializable` | `NotSerializableException` at runtime | Add `implements Serializable` |
| 2 | Omitting `serialVersionUID` | Auto-generated UID breaks on class change | Always declare `private static final long serialVersionUID` |
| 3 | Expecting `transient` fields to retain values | They are restored as `null`/`0`/`false` | Re-initialize after deserialization if needed |
| 4 | Not catching `ClassNotFoundException` | Compilation or runtime failure | Always catch alongside `IOException` |
| 5 | Confusing UID mismatch vs UID match behavior | Wrong exception expectation | Match = success with defaults; Mismatch = `InvalidClassException` |
| 6 | Appending to existing `ObjectOutputStream` file | Stream header written twice, corrupts file | Write all objects in a single stream session |

---

### Path

| # | Mistake | Consequence | Fix |
|---|---|---|---|
| 1 | Assuming `Path` verifies file existence | No exception on invalid path | Use `Files.exists(path)` explicitly |
| 2 | Assuming `getRoot()` returns `"."` for relative paths | Returns `null` | Check for null before using |
| 3 | Off-by-one in `getName(int)` | `IllegalArgumentException` | Remember: zero-based, max index is `getNameCount() - 1` |
| 4 | Passing absolute path to `resolve()` | Base path discarded | Only use relative paths as argument to `resolve()` |
| 5 | Mixing absolute and relative in `relativize()` | `IllegalArgumentException` | Both must be same type |
| 6 | Assuming `normalize()` checks file system | It doesn't — purely textual | Use `toRealPath()` to resolve symlinks with file system check |
| 7 | Partial name match with `startsWith()`/`endsWith()` | Returns `false` unexpectedly | Must match full path name elements |
| 8 | Assuming `Path.equals()` is always case-sensitive | Case-insensitive on Windows | Use `isSameFile()` via `Files` for reliable comparison |

---

### File Operations

| # | Mistake | Consequence | Fix |
|---|---|---|---|
| 1 | Using `createDirectory()` for nested paths | `NoSuchFileException` if parent missing | Use `createDirectories()` |
| 2 | `Files.copy()` without `REPLACE_EXISTING` | `FileAlreadyExistsException` | Add `StandardCopyOption.REPLACE_EXISTING` |
| 3 | Default `writeString()`/`write()` overwriting file | Silent data loss | Use `StandardOpenOption.APPEND` |
| 4 | `Files.delete()` on missing file | `NoSuchFileException` | Use `Files.deleteIfExists()` |
| 5 | `Files.delete()` on non-empty directory | `DirectoryNotEmptyException` | Walk and delete contents first |
| 6 | `Files.walk()` stream not closed | File system resource leak | Use try-with-resources |
| 7 | Using `Files.list()` expecting recursive results | Only immediate children returned | Use `Files.walk()` for recursion |
| 8 | `!Files.exists()` assumed equal to `Files.notExists()` | Misses inaccessible path case | Use `Files.notExists()` directly |

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| **I/O Streams** | Read/write data as bytes or characters | `BufferedReader.readLine()`, `BufferedWriter.write()`, try-with-resources | `readLine()` only on `BufferedReader`; always use try-with-resources; specify charset explicitly |
| **Serialization** | Persist Java objects to byte streams | `ObjectOutputStream.writeObject()`, `ObjectInputStream.readObject()`, `implements Serializable` | `transient` fields reset to defaults; always declare `serialVersionUID`; catch `ClassNotFoundException` |
| **Path** | Represent file/directory locations | `Path.of()`, `getFileName()`, `getParent()`, `resolve()`, `relativize()`, `normalize()` | `Path` does not verify existence; `getRoot()` is `null` for relative paths; `getName()` is zero-based |
| **File Operations** | Perform actual file system actions | `Files.createDirectories()`, `Files.writeString()`, `Files.readAllLines()`, `Files.copy()`, `Files.walk()` | `createDirectory()` vs `createDirectories()`; default write mode overwrites; `walk()` must be closed |

---

## 6. Revision Checklist

### I/O Streams
- [ ] I can explain the difference between byte streams and character streams
- [ ] I know when to use `FileInputStream`/`FileOutputStream` vs `FileReader`/`FileWriter`
- [ ] I can write a complete read/write example using `BufferedReader` and `BufferedWriter`
- [ ] I understand why try-with-resources is preferred over manual `close()`
- [ ] I know that `readLine()` belongs to `BufferedReader`, not `FileReader`
- [ ] I know that `read()` returns `int` and `-1` signals EOF
- [ ] I know how to open a file in append mode vs overwrite mode
- [ ] I understand why platform default encoding is dangerous and how to avoid it
- [ ] I know the purpose of `InputStreamReader` and `OutputStreamWriter` as bridge classes
- [ ] I know when to use `DataInputStream`/`DataOutputStream` and their order dependency
- [ ] I understand `flush()` and when data loss can occur without it

### Serialization & Deserialization
- [ ] I can explain what serialization is and why it exists
- [ ] I know that `Serializable` is a marker interface with no methods
- [ ] I can write a working serialization and deserialization example from scratch
- [ ] I know what `transient` does and what value a transient field has after deserialization
- [ ] I know that `static` fields are not serialized
- [ ] I understand the role of `serialVersionUID` and what happens when UIDs match vs mismatch
- [ ] I know that matching UIDs allow new fields to receive default values during deserialization
- [ ] I always catch both `IOException` and `ClassNotFoundException` during deserialization
- [ ] I know that `NotSerializableException` is thrown at runtime, not compile time

### `java.nio.file` — Path
- [ ] I can explain why `Path` was introduced over `java.io.File`
- [ ] I know that `Path` is an interface — never instantiated with `new`
- [ ] I can create paths using `Path.of()` and `Paths.get()`
- [ ] I know the difference between absolute and relative paths
- [ ] I know that `getRoot()` returns `null` for relative paths
- [ ] I know that `getName(int)` is zero-based and excludes the root element
- [ ] I know that `subpath(start, end)` is start-inclusive and end-exclusive
- [ ] I can correctly use `resolve()`, `relativize()`, and `normalize()` and explain the difference
- [ ] I know that passing an absolute path to `resolve()` discards the base
- [ ] I know that `relativize()` requires both paths to be the same type (both absolute or both relative)
- [ ] I know that `normalize()` is purely textual and does not access the file system
- [ ] I know that `startsWith()`/`endsWith()` match full name elements only
- [ ] I understand the difference between `toAbsolutePath()` and `toRealPath()`

### `java.nio.file` — File Operations
- [ ] I know that `Files` is a utility class with only static methods
- [ ] I know the difference between `Files.createDirectory()` and `Files.createDirectories()`
- [ ] I can read a file using `Files.readString()`, `Files.readAllLines()`, and `Files.readAllBytes()`
- [ ] I can write to a file using `Files.writeString()` and `Files.write()`
- [ ] I know how to append using `StandardOpenOption.APPEND`
- [ ] I can copy a file with `Files.copy()` and use `StandardCopyOption.REPLACE_EXISTING`
- [ ] I can move/rename a file with `Files.move()` including atomic move
- [ ] I know the difference between `Files.delete()` and `Files.deleteIfExists()`
- [ ] I know that neither delete method handles non-empty directories
- [ ] I know the difference between `Files.walk()` (recursive) and `Files.list()` (one level)
- [ ] I know that `Files.walk()` returns a `Stream` that must be closed
- [ ] I know that `!Files.exists()` is NOT equivalent to `Files.notExists()`
- [ ] I can use `Files.size()`, `Files.isDirectory()`, `Files.isRegularFile()`, etc. for metadata
