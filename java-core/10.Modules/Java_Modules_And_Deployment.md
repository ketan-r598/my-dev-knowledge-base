# Java Modules & Deployment – Java Learning Material

---

## 1. Overview

### What this topic is and why it exists in Java

The **Java Platform Module System (JPMS)**, introduced in **Java 9** via Project Jigsaw, adds a new layer of organisation above packages. A **module** is a named, self-describing unit of code that explicitly declares what it exposes and what it depends on.

Before JPMS, Java's compilation and runtime model relied entirely on the **classpath** — a flat pool of JARs with no enforced boundaries. This caused three well-documented production problems:

- **JAR Hell** — conflicting versions of the same library silently coexist; the JVM picks one arbitrarily, causing `NoSuchMethodError` or `ClassNotFoundException` at runtime.
- **No true encapsulation** — any `public` class was reachable by anyone on the classpath; there was no way to mark packages as internal.
- **Monolithic JDK** — the entire JDK (~200 MB+) shipped with every app, even if the app only used `java.base`.

### Where it fits in the bigger picture

```
Java Code Organisation Hierarchy (Java 9+)
─────────────────────────────────────────
  Module         ← new in Java 9 (JPMS)
    └── Package
          └── Class
                └── Method / Field
```

Modules & Deployment covers: declaring modules, wiring dependencies between them, using the service loader pattern, packaging into JARs, building minimal runtime images with `jlink`, and migrating legacy code incrementally.

---

## 2. Sub-topics

---

### 2.1 Java Module System (JPMS)

#### Concept Explained

A module is declared by placing a file named exactly `module-info.java` at the root of the module's source tree. This file tells the compiler and JVM:

- The module's **name**
- Which packages it **exports** (makes visible to other modules)
- Which other modules it **requires**

Without `module-info.java`, code is not a module — it falls into the unnamed module (see Sub-topic 6).

The `public` modifier alone no longer guarantees external access. A class must be both `public` **and** in an exported package to be accessible outside its module.

#### Syntax Rules

| Element | Rule |
|---|---|
| File name | Must be exactly `module-info.java` — no other name is accepted |
| Keyword | `module` — all lowercase; `Module` is a compile error |
| Directive terminator | Every directive inside `module-info.java` ends with `;` |
| `exports pkg` | Makes `pkg` visible to all other modules |
| `requires mod` | Declares a compile-time and runtime dependency on `mod` |
| Module name | Follows reverse-domain convention (e.g., `com.myapp`); no hyphens |
| Placement | `module-info.java` sits at the root of the module source folder |

#### Code Example (Working)

```
project/
└── src/
    └── com.greet/
        ├── module-info.java
        └── com/
            └── greet/
                └── Hello.java
```

```java
// com.greet/module-info.java
module com.greet {
    exports com.greet;   // makes this package visible to other modules
}
```

```java
// com.greet/com/greet/Hello.java
package com.greet;

public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello from a module!");
    }
}
```

```bash
# Compile
javac -d out src/com.greet/module-info.java src/com.greet/com/greet/Hello.java

# Run
java --module-path out --module com.greet/com.greet.Hello
```

#### Code Example (Broken)

```java
// module-info.java
Module com.greet {      // ❌ ERROR 1: capital 'M'
    exports com.greet   // ❌ ERROR 2: missing semicolon
}
```

**Error produced:**
```
error: expected
```

**Why it fails:**
1. `Module` with a capital `M` — Java keywords are case-sensitive; the correct keyword is `module`.
2. `exports com.greet` has no semicolon — every directive inside `module-info.java` must end with `;`.

#### Key Takeaways

- `module-info.java` is the single mandatory file for declaring a module; any other name is ignored.
- `public` visibility alone does not grant cross-module access — the package must also be exported.
- Both conditions are required for outside access: `public` class **AND** `exports` on its package.
- JPMS enforces encapsulation at both **compile time** and **runtime**.

#### MCQ Review

**Q1. What is the exact filename required to declare a module in Java?**

| Option | Answer | Explanation |
|---|---|---|
| A) `module.java` | ❌ | Not a recognised file by the compiler |
| B) `module-info.java` | ✅ **Correct** | Exact, mandatory filename — no variation is accepted |
| C) `ModuleInfo.java` | ❌ | Wrong casing and missing hyphen |
| D) `module_descriptor.java` | ❌ | Does not exist in the Java specification |

---

**Q2. Which problem does JPMS directly address that the old classpath model did NOT?**

| Option | Answer | Explanation |
|---|---|---|
| A) Slow compilation speed | ❌ | Compilation speed was never a classpath problem |
| B) Lack of generics support | ❌ | Generics were added in Java 5, unrelated to JPMS |
| C) Inability to encapsulate packages from other modules | ✅ **Correct** | The classpath had no mechanism to mark packages as internal; JPMS enforces this |
| D) Absence of lambda expressions | ❌ | Lambdas were added in Java 8, unrelated to JPMS |

---

**Q3. A module `com.app` has a class `com.app.internal.Secret`. The `module-info.java` does not export `com.app.internal`. What happens when another module tries to use `Secret`?**

| Option | Answer | Explanation |
|---|---|---|
| A) It compiles fine but fails at runtime | ❌ | JPMS enforces encapsulation at compile time, not just runtime |
| B) The compiler allows it because the class is `public` | ❌ | `public` alone is insufficient; the package must also be exported |
| C) The compiler rejects it — the package is not exported | ✅ **Correct** | Unexported packages are inaccessible at compile time regardless of `public` |
| D) It works only if `Secret` is in the same JAR | ❌ | JAR co-location is irrelevant; module boundaries are what matter |

---

### 2.2 Module Dependencies

#### Concept Explained

When one module needs to use code from another, it explicitly declares that dependency using `requires` in its `module-info.java`. The JVM then verifies that all declared dependencies exist **at startup** — before `main()` runs — making missing-dependency failures immediate and obvious rather than silent runtime surprises.

Three variants of `requires` serve different purposes:

- `requires X` — standard compile-time and runtime dependency.
- `requires transitive X` — dependency flows through to callers. Use this when your **exported API** returns or accepts types from module X; otherwise callers cannot even name those types.
- `requires static X` — compile-time only; the dependency is optional at runtime. Used for annotation processors and optional framework integrations.

A module can only `exports` packages it **owns**. Attempting to re-export another module's package is a compile error.

#### Syntax Rules

| Directive | Meaning |
|---|---|
| `requires X` | Depend on module X at compile time and runtime |
| `requires transitive X` | Depend on X and pass that dependency on to any module that requires me |
| `requires static X` | Depend on X at compile time only; X is optional at runtime |
| `exports X` | Make package X visible to all other modules |
| `exports X to Y` | Make package X visible only to module Y (qualified export) |

- A module can only `exports` packages that physically reside inside it.
- All dependencies are verified when the JVM starts — not lazily on first use.
- `java.base` is implicitly required by every module; you never write `requires java.base`.

#### Code Example (Working)

```
project/
└── src/
    ├── com.utils/
    │   ├── module-info.java
    │   └── com/utils/MathHelper.java
    └── com.app/
        ├── module-info.java
        └── com/app/Main.java
```

```java
// com.utils/module-info.java
module com.utils {
    exports com.utils;
}
```

```java
// com.utils/com/utils/MathHelper.java
package com.utils;

public class MathHelper {
    public static int square(int n) {
        return n * n;
    }
}
```

```java
// com.app/module-info.java
module com.app {
    requires com.utils;   // explicitly declares dependency
}
```

```java
// com.app/com/app/Main.java
package com.app;

import com.utils.MathHelper;

public class Main {
    public static void main(String[] args) {
        System.out.println(MathHelper.square(5));  // prints 25
    }
}
```

```bash
# Compile com.utils first
javac -d out/com.utils src/com.utils/module-info.java src/com.utils/com/utils/MathHelper.java

# Compile com.app, pointing to out/ for its dependency
javac --module-path out -d out/com.app src/com.app/module-info.java src/com.app/com/app/Main.java

# Run
java --module-path out --module com.app/com.app.Main
```

**`requires transitive` example:**

```java
// com.service/module-info.java
module com.service {
    requires transitive com.utils;  // com.app gets com.utils automatically
    exports com.service;
}
```

Now `com.app` can use types from `com.utils` without explicitly requiring it, because `com.service` has transitive dependency.

#### Code Example (Broken)

```java
// com.app/module-info.java
module com.app {
    requires com.utils;
    exports com.utils;    // ❌ ERROR: can't export a package you don't own
}
```

**Error produced:**
```
error: package is empty or does not exist: com.utils
```

**Why it fails:**
`com.app` does not contain the `com.utils` package — it belongs to the `com.utils` module. A module can only `exports` packages that live inside itself.

#### Key Takeaways

- Dependencies are verified at **JVM startup** — not at runtime on first use; missing modules fail fast with a clear error.
- Use `requires transitive` when your exported API surface exposes types from another module.
- Use `requires static` for compile-time-only dependencies (e.g., annotation processors).
- A module cannot `exports` a package it does not own — only packages physically inside the module.

#### MCQ Review

**Q1. Module `com.api` exports a type `Response` from `com.api.model`. `Response` contains a field of type `JsonNode` from module `com.json`. Which directive does `com.api` need?**

| Option | Answer | Explanation |
|---|---|---|
| A) `requires com.json` | ❌ | This alone doesn't make `JsonNode` visible to callers of `com.api` |
| B) `requires transitive com.json` | ✅ **Correct** | Callers need to name `JsonNode`; transitive makes it available to them |
| C) `exports com.api.model to com.json` | ❌ | This is a qualified export and solves nothing here |
| D) No change needed | ❌ | Without transitive, callers cannot resolve `JsonNode` |

---

**Q2. What is the key difference between `requires` and `requires static`?**

| Option | Answer | Explanation |
|---|---|---|
| A) `requires static` is faster at runtime | ❌ | No performance difference |
| B) `requires static` makes the dependency optional at runtime | ✅ **Correct** | Must exist at compile time; JVM won't complain if absent at runtime |
| C) `requires static` exports the module transitively | ❌ | `static` has nothing to do with transitive export |
| D) There is no difference | ❌ | They behave differently at runtime |

---

**Q3. Module `com.app` requires module `com.utils`, but `com.utils` is missing from the module path at runtime. When does the failure occur?**

| Option | Answer | Explanation |
|---|---|---|
| A) When the specific class is first loaded | ❌ | This is old classpath behaviour |
| B) Midway through execution, unpredictably | ❌ | Also old classpath behaviour |
| C) At JVM startup, before `main()` runs | ✅ **Correct** | JPMS resolves the entire module graph at startup |
| D) It never fails — the JVM skips missing optional modules | ❌ | Only `requires static` modules are optional |

---

### 2.3 Services (Producer/Consumer)

#### Concept Explained

Even with `requires`, modules remain tightly coupled — `com.app requires com.payment` hardcodes a specific implementation. JPMS provides a **service mechanism** for dependency injection at the module level:

| Role | Description |
|---|---|
| **Service Interface** | Any module defines a plain Java interface — the contract |
| **Producer (Provider)** | An implementing module registers a concrete class |
| **Consumer** | Uses the implementation via `ServiceLoader` without knowing who wrote it |

The three keywords:

| Keyword | Location | Meaning |
|---|---|---|
| `uses` | Consumer's `module-info` | Declares intent to consume this service type |
| `provides X with Y` | Producer's `module-info` | Registers class Y as the implementation of interface X |
| `ServiceLoader` | Consumer's Java code | Runtime mechanism that discovers and loads all providers |

**Critical design point:** the consumer never `requires` the producer module. They are fully decoupled. You can swap, add, or remove providers without changing the consumer.

#### Syntax Rules

- `uses` is mandatory in the consumer's `module-info.java` — `ServiceLoader` will throw `ServiceConfigurationError` without it.
- `provides X with Y`: X must be the interface/abstract class; Y must implement/extend X — enforced at compile time.
- Y (the implementation class) does **not** need to be exported. `ServiceLoader` gets reflective access automatically.
- Multiple modules can each `provides` the same interface — `ServiceLoader` returns all of them.

#### Code Example (Working)

```
project/
└── src/
    ├── com.payment.api/          ← defines the interface
    │   ├── module-info.java
    │   └── com/payment/api/PaymentService.java
    ├── com.payment.stripe/       ← producer
    │   ├── module-info.java
    │   └── com/payment/stripe/StripePayment.java
    └── com.shop/                 ← consumer
        ├── module-info.java
        └── com/shop/Checkout.java
```

```java
// com.payment.api/module-info.java
module com.payment.api {
    exports com.payment.api;
}
```

```java
// com.payment.api/com/payment/api/PaymentService.java
package com.payment.api;

public interface PaymentService {
    void pay(double amount);
}
```

```java
// com.payment.stripe/module-info.java
module com.payment.stripe {
    requires com.payment.api;
    provides com.payment.api.PaymentService
        with com.payment.stripe.StripePayment;
    // NOTE: com.payment.stripe package is NOT exported — intentionally hidden
}
```

```java
// com.payment.stripe/com/payment/stripe/StripePayment.java
package com.payment.stripe;

import com.payment.api.PaymentService;

public class StripePayment implements PaymentService {
    @Override
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " via Stripe.");
    }
}
```

```java
// com.shop/module-info.java
module com.shop {
    requires com.payment.api;
    uses com.payment.api.PaymentService;
    // NO requires com.payment.stripe — fully decoupled
}
```

```java
// com.shop/com/shop/Checkout.java
package com.shop;

import com.payment.api.PaymentService;
import java.util.ServiceLoader;

public class Checkout {
    public static void main(String[] args) {
        ServiceLoader<PaymentService> loader =
            ServiceLoader.load(PaymentService.class);

        for (PaymentService service : loader) {
            service.pay(99.99);   // prints: Paid $99.99 via Stripe.
        }
    }
}
```

#### Code Example (Broken)

```java
// com.shop/module-info.java
module com.shop {
    requires com.payment.api;
    // ❌ Missing: uses com.payment.api.PaymentService;
}
```

```java
// Checkout.java
ServiceLoader<PaymentService> loader =
    ServiceLoader.load(PaymentService.class);  // ❌ Runtime error
```

**Error produced:**
```
ServiceConfigurationError:
com.payment.api.PaymentService: module com.shop does not declare `uses`
```

**Why it fails:**
Without the `uses` directive, the module system does not permit `ServiceLoader` to load that service type from within `com.shop`. The `uses` keyword is not optional — it is a required declaration enforced by the JVM.

#### Key Takeaways

- The consumer never `requires` the producer — this is intentional decoupling.
- `uses` is mandatory in the consumer's `module-info.java`; omitting it causes a runtime `ServiceConfigurationError`.
- `provides X with Y` is validated at compile time: Y must implement X.
- The provider's implementation package does not need to be exported — `ServiceLoader` accesses it reflectively.
- Multiple providers for the same interface are all returned by `ServiceLoader.load()` — this enables plugin-style architectures.

#### MCQ Review

**Q1. Why does the consumer module NOT use `requires com.payment.stripe`?**

| Option | Answer | Explanation |
|---|---|---|
| A) `requires` only works for interfaces, not implementations | ❌ | `requires` works for any module |
| B) Because the consumer is decoupled — it only knows the interface | ✅ **Correct** | The entire point: consumer is bound to the interface, not the provider |
| C) Because `provides` automatically creates a `requires` link | ❌ | No such automatic link exists |
| D) Because the producer doesn't export its package | ❌ | True, but not the reason — the design intent is decoupling |

---

**Q2. You add a second provider `com.payment.paypal` that also `provides com.payment.api.PaymentService`. What happens when `ServiceLoader.load()` runs?**

| Option | Answer | Explanation |
|---|---|---|
| A) It throws an error — only one provider allowed | ❌ | Multiple providers are fully supported |
| B) It loads only the first provider found | ❌ | ServiceLoader returns all providers |
| C) It loads all available providers and iterates over all of them | ✅ **Correct** | ServiceLoader returns an iterable of all providers found on the module path |
| D) You must specify which provider to load explicitly | ❌ | No explicit selection is required unless you want it |

---

**Q3. Which of the following is true about the `provides X with Y` directive?**

| Option | Answer | Explanation |
|---|---|---|
| A) Y must be an interface | ❌ | Y is the implementation class, not the interface |
| B) Y must be exported by its module | ❌ | Y does NOT need to be exported — ServiceLoader uses reflection |
| C) Y must implement or extend X | ✅ **Correct** | The compiler enforces this; a non-implementing Y is a compile error |
| D) X must be in the same module as Y | ❌ | X is typically in a separate interface module |

---

### 2.4 JAR Creation

#### Concept Explained

A **JAR (Java Archive)** is a ZIP file containing compiled `.class` files and resources, packaged for distribution. The same `jar` command-line tool creates both types. The distinction is entirely based on whether `module-info.class` is present inside.

| | Non-Modular JAR | Modular JAR |
|---|---|---|
| Contains `module-info.class`? | ❌ No | ✅ Yes |
| Has a module name? | ❌ No | ✅ Yes |
| Enforces encapsulation? | ❌ No | ✅ Yes |
| Works on classpath? | ✅ Yes | ✅ Yes |
| Works on module path? | ⚠️ As automatic module | ✅ Fully |

#### Syntax Rules

**Non-Modular JAR — compile and package:**
```
javac -d out src/com/utils/MathHelper.java
jar --create --file mylib.jar -C out .
```

**Modular JAR — compile and package:**
```
javac -d out/com.utils src/com.utils/module-info.java src/com.utils/com/utils/MathHelper.java
jar --create --file com.utils.jar --main-class com.utils.MathHelper -C out/com.utils .
```

**`-C dir .` rule:** Always required to include directory *contents*. Without it, the `jar` tool tries to add the directory itself as a single entry, producing broken internal paths.

#### Key `jar` Flag Reference

| Flag | Short | Meaning |
|---|---|---|
| `--create` | `-c` | Create a new JAR |
| `--file` | `-f` | Name of the output JAR file |
| `--main-class` | `-e` | Set the entry point class |
| `--list` | `-t` | List contents of a JAR |
| `--describe-module` | `-d` | Show module descriptor info |
| `-C dir .` | | Include compiled files from `dir` |

#### Code Example (Working)

**Non-Modular JAR:**

```
project/
├── src/
│   └── com/utils/MathHelper.java     ← no module-info.java
└── out/
    └── com/utils/MathHelper.class
```

```bash
# Compile
javac -d out src/com/utils/MathHelper.java

# Create the JAR
jar --create --file mylib.jar -C out .

# Inspect contents — no module-info.class
jar --list --file mylib.jar
# META-INF/
# META-INF/MANIFEST.MF
# com/utils/MathHelper.class
```

**Modular JAR:**

```
project/
├── src/
│   └── com.utils/
│       ├── module-info.java        ← present
│       └── com/utils/MathHelper.java
└── out/
    └── com.utils/
        ├── module-info.class
        └── com/utils/MathHelper.class
```

```bash
# Compile
javac -d out/com.utils \
    src/com.utils/module-info.java \
    src/com.utils/com/utils/MathHelper.java

# Create the modular JAR
jar --create \
    --file com.utils.jar \
    --main-class com.utils.MathHelper \
    -C out/com.utils .

# Inspect contents — module-info.class is present
jar --list --file com.utils.jar
# META-INF/
# META-INF/MANIFEST.MF
# module-info.class              ← makes it modular
# com/utils/MathHelper.class

# Describe the module
jar --describe-module --file com.utils.jar
# com.utils
#   exports com.utils
#   requires java.base mandated
```

**Running each type:**

```bash
# Non-modular (classpath)
java -cp mylib.jar com.utils.MathHelper

# Modular (module path)
java --module-path com.utils.jar --module com.utils/com.utils.MathHelper

# Modular with --main-class set
java -jar com.utils.jar
```

#### Code Example (Broken)

```bash
jar --create \
    --file com.utils.jar \
    --main-class com.utils.MathHelper \
    out/com.utils          # ❌ Missing -C flag
```

**Error produced:**
```
Error: Could not find or load main class com.utils.MathHelper
```

**Why it fails:**
Without `-C out/com.utils .`, the `jar` tool adds the directory itself as a single entry rather than its contents. The `.class` files end up at the wrong paths inside the archive. The correct form is always:

```bash
-C out/com.utils .
#    ↑ directory    ↑ "include everything inside"
```

#### Key Takeaways

- The presence of `module-info.class` is the only distinction between a modular and non-modular JAR — same file extension, same ZIP format.
- `-C dir .` is mandatory to include directory contents correctly; without it, internal paths break.
- `--describe-module` is the command to inspect a modular JAR's declared exports and dependencies.
- A non-modular JAR placed on the module path becomes an **automatic module** (covered in Sub-topic 6).

#### MCQ Review

**Q1. What is the single thing that distinguishes a modular JAR from a non-modular JAR?**

| Option | Answer | Explanation |
|---|---|---|
| A) The file extension `.mjar` | ❌ | Both use `.jar` — there is no `.mjar` extension |
| B) The presence of `module-info.class` inside the JAR | ✅ **Correct** | Same format, same extension; the descriptor inside is the differentiator |
| C) The use of `--module-path` instead of `-cp` when running | ❌ | How you run it doesn't define what it is |
| D) A `Module-Name` entry in `MANIFEST.MF` | ❌ | `module-info.class` is what the JVM reads, not `MANIFEST.MF` |

---

**Q2. You place a non-modular JAR on the module path. What does JPMS do with it?**

| Option | Answer | Explanation |
|---|---|---|
| A) Rejects it with a compile-time error | ❌ | JPMS accepts it |
| B) Ignores it silently | ❌ | JPMS promotes it |
| C) Treats it as an automatic module, deriving its name from the filename | ✅ **Correct** | This is the automatic module mechanism — covered in Sub-topic 6 |
| D) Treats it identically to a modular JAR | ❌ | Automatic modules have different rules (exports all, reads all) |

---

**Q3. Which command verifies that a JAR is modular and shows its exported packages?**

| Option | Answer | Explanation |
|---|---|---|
| A) `jar --list --file mylib.jar` | ❌ | Lists file contents only — not module metadata |
| B) `jar --describe-module --file mylib.jar` | ✅ **Correct** | Reads and displays the module descriptor: name, exports, requires |
| C) `java --module-path mylib.jar --list-modules` | ❌ | This lists modules in a runtime context, not a JAR inspection tool |
| D) `javac --describe mylib.jar` | ❌ | `--describe` is not a valid `javac` flag |

---

### 2.5 Runtime Images

#### Concept Explained

A **Runtime Image** is a custom, self-contained mini-JRE built using **`jlink`**. It bundles:

- Only the JDK modules your application actually uses
- Your application's own modules
- The JVM itself

The result is a directory that can be copied to any machine and run — **no Java installation required on the target machine**.

Before `jlink`, deploying a Java app meant either asking users to install the full JDK/JRE (~200 MB+) or bundling the entire JRE. `jlink` makes this precise:

| App type | Approximate image size |
|---|---|
| "Hello World" | ~30 MB |
| Small microservice | ~40–60 MB |
| Full JRE (old way) | ~200 MB+ |

**Prerequisites:**
- Your application **must be modular** (has `module-info.java`)
- You need `$JAVA_HOME/jmods` — this ships with the JDK (not the JRE)

#### Syntax Rules

| Flag | Meaning |
|---|---|
| `--module-path` | Where to find modules; must include `$JAVA_HOME/jmods` AND your modules |
| `--add-modules` | Root module(s) — `jlink` pulls all dependencies automatically |
| `--output` | Directory where the runtime image is written |
| `--launcher name=module/class` | Creates a named launch script in `bin/` |
| `--strip-debug` | Removes debug symbols — reduces image size |
| `--compress=2` | Compresses resources (0=none, 1=strings, 2=all) |
| `--list-modules` | Shows which modules would be included without building |

**Critical rule:** `--module-path` must always include `$JAVA_HOME/jmods`. Without it, `jlink` cannot find `java.base` and fails immediately.

#### Code Example (Working)

```
project/
├── src/
│   └── com.greet/
│       ├── module-info.java
│       └── com/greet/Hello.java
├── out/
│   └── com.greet/
└── mods/
    └── com.greet.jar
```

```java
// module-info.java
module com.greet {
    // requires nothing beyond java.base (implicit)
}
```

```java
// Hello.java
package com.greet;

public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello from a runtime image!");
    }
}
```

```bash
# Step 1 — Compile
javac -d out/com.greet \
    src/com.greet/module-info.java \
    src/com.greet/com/greet/Hello.java

# Step 2 — Package as modular JAR
jar --create \
    --file mods/com.greet.jar \
    --main-class com.greet.Hello \
    -C out/com.greet .

# Step 3 — Build the runtime image
jlink \
    --module-path $JAVA_HOME/jmods:mods \
    --add-modules com.greet \
    --output my-runtime \
    --launcher run=com.greet/com.greet.Hello \
    --strip-debug \
    --compress=2

# Step 4 — Run (no java installation needed on target machine)
my-runtime/bin/java --module com.greet/com.greet.Hello
# OR via launcher script:
my-runtime/bin/run
```

**Check what modules are included:**
```bash
jlink \
    --module-path $JAVA_HOME/jmods:mods \
    --add-modules com.greet \
    --list-modules
# Output:
# com.greet
# java.base
```

**Runtime image structure:**
```
my-runtime/
├── bin/
│   ├── java          ← the JVM executable
│   └── run           ← launcher script (if --launcher was set)
├── lib/
├── conf/
└── release
```

#### Code Example (Broken)

```bash
jlink \
    --module-path mods \               # ❌ Missing $JAVA_HOME/jmods
    --add-modules com.greet \
    --output my-runtime
```

**Error produced:**
```
Error: Module java.base not found
```

**Why it fails:**
`jlink` needs to include JDK modules (starting with `java.base`) in the image. Those live in `$JAVA_HOME/jmods`. Pointing only at your own `mods/` folder means `java.base` cannot be found. The fix:

```bash
--module-path $JAVA_HOME/jmods:mods    # ✅ correct
```

#### Key Takeaways

- `jlink` requires a **modular application** — no `module-info.java` means no module graph to trace.
- `--add-modules` only needs your **root module(s)** — `jlink` resolves all transitive dependencies automatically.
- `$JAVA_HOME/jmods` must **always** be included in `--module-path` — it contains the JDK modules.
- The output runtime image is self-contained — the target machine needs no Java installation.

#### MCQ Review

**Q1. What is the primary requirement for your application to be eligible for `jlink`?**

| Option | Answer | Explanation |
|---|---|---|
| A) It must use at least 3 modules | ❌ | No minimum module count requirement |
| B) It must be a modular application (has `module-info.java`) | ✅ **Correct** | jlink traces the module graph starting from a root module |
| C) It must not use any third-party libraries | ❌ | Third-party modular JARs can be included |
| D) It must target Java 11 or later specifically | ❌ | jlink was introduced in Java 9 |

---

**Q2. You run `jlink --add-modules com.shop` and `com.shop` requires `com.payment.api`. Do you need to add `com.payment.api` manually?**

| Option | Answer | Explanation |
|---|---|---|
| A) Yes — every module must be listed explicitly | ❌ | Only root modules need listing |
| B) No — jlink resolves and includes dependencies automatically | ✅ **Correct** | jlink traces the full dependency graph from the root module |
| C) Yes — but only if `com.payment.api` exports any packages | ❌ | Exports control visibility, not inclusion |
| D) No — but only if `com.payment.api` is a JDK module | ❌ | Applies to any module, not just JDK modules |

---

**Q3. A teammate ships `my-runtime/` to a server with no Java installed. Can they run the app?**

| Option | Answer | Explanation |
|---|---|---|
| A) No — a JRE must always be installed separately | ❌ | This was the pre-jlink situation |
| B) No — runtime images only work on the same OS and still need a JRE | ❌ | Images are self-contained; OS portability is a separate concern |
| C) Yes — the runtime image is self-contained and includes the JVM | ✅ **Correct** | The image bundles `bin/java`, all required modules, and your app |
| D) Yes — but only if the server has `java.base` installed | ❌ | `java.base` is bundled inside the image itself |

---

### 2.6 Migration (Unnamed & Automatic Modules)

#### Concept Explained

Real-world migration to JPMS cannot happen overnight. Most codebases have legacy code and third-party libraries with no `module-info.java`. JPMS provides two compatibility bridges:

**Unnamed Module:**
- All code on the **classpath** is grouped into a single virtual module with no name.
- It can read every named module automatically.
- Named modules **cannot** `requires` it — there is no name to reference.
- All its packages are accessible to other classpath code.

**Automatic Module:**
- A **non-modular JAR placed on the module path** is automatically promoted to a named module.
- Its name is derived in priority order:
  1. `Automatic-Module-Name` entry in `MANIFEST.MF` (preferred — stable, library-author-set)
  2. Derived from the filename: strip version suffix, replace hyphens with dots, strip `.jar`
- It exports **all** its packages to everyone.
- It reads **all** other modules (named + unnamed).
- Named modules **can** `requires` it — it has a derived name.

**Migration strategy — Bottom-up:**
1. Convert **leaf dependencies** (no dependents) to modular JARs first.
2. Work upward through the dependency tree.
3. Convert your own application module last.

Why bottom-up? Named modules cannot `requires` the unnamed module. Each layer must be modular before the layer above can depend on it.

#### Syntax Rules

| Mechanism | Lives on | Has a name? | Can be `requires`'d? | Exports |
|---|---|---|---|---|
| Unnamed Module | Classpath | ❌ | ❌ | All packages (to classpath only) |
| Automatic Module | Module path | ✅ (derived) | ✅ | All packages (to everyone) |

**Filename-to-module-name derivation:**
```
jackson-databind-2.14.1.jar
  → strip version:    jackson-databind
  → replace hyphens:  jackson.databind
  → strip .jar:       jackson.databind    ← final automatic module name
```

**Common mistake — hyphens in `requires`:**
```java
requires jackson-databind;    // ❌ hyphens not allowed in module names
requires jackson.databind;    // ✅ correct — dots, not hyphens
```

#### Code Example (Working)

```
project/
├── libs/
│   └── jackson-databind-2.14.jar    ← non-modular JAR
├── src/
│   └── com.shop/
│       ├── module-info.java
│       └── com/shop/Main.java
└── out/
    └── com.shop/
```

```java
// com.shop/module-info.java
module com.shop {
    requires jackson.databind;   // derived name from filename (hyphens → dots)
}
```

```bash
# Compile — put non-modular JAR on module path (makes it automatic module)
javac --module-path libs \
      -d out/com.shop \
      src/com.shop/module-info.java \
      src/com.shop/com/shop/Main.java

# Run
java --module-path out:libs \
     --module com.shop/com.shop.Main
```

#### Code Example (Broken)

```java
// com.shop/module-info.java
module com.shop {
    requires jackson-databind;    // ❌ ERROR: hyphen in module name
}
```

**Error produced:**
```
error: expected
```

**Why it fails:**
Module names follow Java identifier rules — hyphens are illegal characters. The filename `jackson-databind-2.14.jar` gets its hyphens converted to dots during automatic module name derivation. The correct directive is `requires jackson.databind;`.

#### Key Takeaways

- The unnamed module has no name — named modules are forbidden from depending on it.
- A non-modular JAR on the **module path** becomes an automatic module with a derived name.
- `MANIFEST.MF`'s `Automatic-Module-Name` always takes priority over filename derivation.
- Hyphens in filenames become dots in module names — never use hyphens in `requires`.
- Migrate **bottom-up**: leaf dependencies first, application module last.

#### MCQ Review

**Q1. A named module `com.app` tries `requires unnamed` to access legacy classpath code. What happens?**

| Option | Answer | Explanation |
|---|---|---|
| A) It works — the unnamed module is accessible to all | ❌ | Named modules cannot access unnamed module code |
| B) It compiles but fails at runtime | ❌ | It fails at compile time |
| C) It fails — named modules cannot require the unnamed module | ✅ **Correct** | The unnamed module has no name; there is nothing to write after `requires` |
| D) It works only if the classpath code has no dependencies | ❌ | The unnamed module is inaccessible to named modules regardless |

---

**Q2. You place `my-library-1.5.jar` on the module path. Its `MANIFEST.MF` contains `Automatic-Module-Name: com.mylib`. What is the module name?**

| Option | Answer | Explanation |
|---|---|---|
| A) `my.library` | ❌ | This would be the filename-derived name — but MANIFEST takes priority |
| B) `my.library.1.5` | ❌ | Version numbers are stripped, and MANIFEST takes priority anyway |
| C) `com.mylib` | ✅ **Correct** | `Automatic-Module-Name` in MANIFEST.MF always overrides filename derivation |
| D) `my-library` | ❌ | Hyphens are never used in module names |

---

**Q3. Which migration order is recommended when converting a multi-module project to JPMS?**

| Option | Answer | Explanation |
|---|---|---|
| A) Top-down — convert the main app module first | ❌ | The app module would have no modular dependencies to point to |
| B) Bottom-up — convert leaf dependencies first, then work upward | ✅ **Correct** | Named modules cannot `requires` unnamed module code; dependencies must be modular first |
| C) All at once — partial migration is not supported | ❌ | Unnamed and automatic modules exist specifically to support partial migration |
| D) Middle-out — convert the most-used shared module first | ❌ | Not a defined or recommended strategy; can leave both above and below unresolved |

---

## 3. Important APIs & Methods

---

### `java.lang.module.ModuleDescriptor`
- **Purpose:** Represents the module descriptor parsed from `module-info.class`. Allows programmatic inspection of a module's name, exported packages, and dependencies.
- **Usage Example:**
```java
Module mod = MyClass.class.getModule();
ModuleDescriptor desc = mod.getDescriptor();
System.out.println(desc.name());           // prints module name
System.out.println(desc.exports());        // prints exported packages
```
- **Common Pitfall:** Calling `.getDescriptor()` on an unnamed module returns `null`. Always check `module.isNamed()` first.
- ⚠️ Not covered in session — included for completeness.

---

### `java.util.ServiceLoader<S>`
- **Purpose:** Runtime discovery mechanism for service providers. Finds all implementations of a service interface registered via `provides X with Y` in `module-info.java`.
- **Usage Example:**
```java
ServiceLoader<PaymentService> loader =
    ServiceLoader.load(PaymentService.class);

for (PaymentService service : loader) {
    service.pay(99.99);
}
```
- **Common Pitfall:** Forgetting `uses com.payment.api.PaymentService` in the consuming module's `module-info.java`. Without `uses`, `ServiceLoader.load()` throws `ServiceConfigurationError` at runtime.

---

### `java.util.ServiceLoader#stream()`
- **Purpose:** Returns a lazy stream of providers, allowing filtering and selection before instantiation — more efficient than iterating all providers.
- **Usage Example:**
```java
ServiceLoader.load(PaymentService.class)
    .stream()
    .map(ServiceLoader.Provider::get)
    .forEach(s -> s.pay(50.0));
```
- **Common Pitfall:** Calling `.get()` on the `Provider` triggers instantiation; calling it multiple times on the same provider creates multiple instances.
- ⚠️ Not covered in session — included for completeness.

---

### `java.lang.Module`
- **Purpose:** Runtime representation of a module. Allows you to inspect module membership, check if a package is exported, and perform dynamic export/open operations.
- **Usage Example:**
```java
Module mod = String.class.getModule();
System.out.println(mod.getName());                        // java.base
System.out.println(mod.isExported("java.lang"));          // true
```
- **Common Pitfall:** `Module.addExports()` and `Module.addOpens()` require caller to already have the right access — not a general-purpose bypass for encapsulation.
- ⚠️ Not covered in session — included for completeness.

---

### `jdeps` (command-line tool)
- **Purpose:** Analyses a JAR or set of JARs and reports which JDK modules they depend on. Essential companion tool to `jlink` — used to determine which modules to include.
- **Usage Example:**
```bash
# Analyse dependencies of a JAR
jdeps --list-deps myapp.jar

# Analyse with classpath for all transitive dependencies
jdeps --class-path lib/* --multi-release 17 myapp.jar
```
- **Common Pitfall:** Running `jdeps` only on your own JAR without including dependency JARs (`--class-path lib/*`) produces incomplete results — transitive dependencies go undetected.
- ⚠️ Not covered in session — included for completeness.

---

### `jlink` (command-line tool)
- **Purpose:** Assembles a minimal, self-contained runtime image containing only the JDK modules and application modules needed. Output can run without any JDK installed on the target machine.
- **Usage Example:**
```bash
jlink \
    --module-path $JAVA_HOME/jmods:mods \
    --add-modules com.myapp \
    --output my-runtime \
    --strip-debug \
    --compress=2
```
- **Common Pitfall:** Not including `$JAVA_HOME/jmods` in `--module-path`. This causes immediate failure: `Error: Module java.base not found`.

---

### `jar` (command-line tool)
- **Purpose:** Creates, inspects, and manages JAR files. Produces both modular and non-modular JARs depending on whether `module-info.class` is included.
- **Usage Example:**
```bash
# Create modular JAR
jar --create --file mymod.jar --main-class com.app.Main -C out/com.app .

# Inspect
jar --list --file mymod.jar
jar --describe-module --file mymod.jar
```
- **Common Pitfall:** Using `out/com.app` without `-C` prefix — this packages the directory reference, not its contents. Always use `-C out/com.app .`.

---

### `java.lang.module.Configuration`
- **Purpose:** Represents the resolved module graph — the result of resolving a set of root modules against their dependencies. Used in layered module scenarios.
- **Usage Example:**
```java
ModuleFinder finder = ModuleFinder.of(Path.of("mods"));
ModuleLayer parent = ModuleLayer.boot();
Configuration config = parent.configuration()
    .resolve(finder, ModuleFinder.of(), Set.of("com.myapp"));
```
- **Common Pitfall:** Attempting to resolve modules without providing all transitive dependencies in the `ModuleFinder` path — results in `FindException`.
- ⚠️ Not covered in session — included for completeness.

---

## 4. Common Mistakes & Pitfalls

| # | Mistake | What actually happens | Fix |
|---|---|---|---|
| 1 | Writing `Module` (capital M) in `module-info.java` | Compile error: `expected` | Use lowercase `module` |
| 2 | Missing semicolons on directives in `module-info.java` | Compile error: `expected` | End every directive with `;` |
| 3 | Assuming `public` means globally accessible | Class is inaccessible outside the module | Package must also be `exports`'ed |
| 4 | Trying to `exports` a package from another module | Compile error: `package is empty or does not exist` | Only export packages your module owns |
| 5 | Omitting `uses` in the consumer's `module-info.java` | `ServiceConfigurationError` at runtime | Add `uses com.service.Interface;` |
| 6 | Expecting `ServiceLoader` to return only one provider | All providers are returned | Loop through results or use `.stream().findFirst()` |
| 7 | Using hyphens in module names in `requires` | Compile error | Convert hyphens to dots: `jackson.databind` not `jackson-databind` |
| 8 | Omitting `-C dir .` when creating a JAR | Broken internal paths; class not found at runtime | Always use `-C out/mymodule .` |
| 9 | Omitting `$JAVA_HOME/jmods` from `jlink --module-path` | `Error: Module java.base not found` | Include `$JAVA_HOME/jmods` in `--module-path` |
| 10 | Listing all transitive dependencies in `--add-modules` for `jlink` | Not an error, but unnecessary | Only list root modules; `jlink` resolves the rest |
| 11 | Writing `requires` for an unnamed module | Compile error — the unnamed module has no name | Migrate the classpath code to a module or use automatic module |
| 12 | Trusting filename-derived automatic module names as stable | Names change if the JAR filename changes | Prefer `Automatic-Module-Name` in `MANIFEST.MF` for stability |
| 13 | Migrating top-down (app first) | Named module cannot `requires` unnamed module | Migrate bottom-up — leaf dependencies first |
| 14 | Placing a non-modular JAR on the classpath and expecting module isolation | Classpath code goes into the unnamed module — no encapsulation | Move the JAR to the module path to get automatic module behaviour |
| 15 | Not exporting the implementation package from a service provider | Does not matter — but assuming it is needed is a misconception | The provider implementation does not need to be exported; `ServiceLoader` uses reflection |

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| 1. JPMS | Named, encapsulated units above packages | `module-info.java`, `module`, `exports`, `requires` | `public` ≠ accessible without `exports` |
| 2. Module Dependencies | Explicit, startup-verified dependency wiring | `requires`, `requires transitive`, `requires static` | Cannot `exports` packages you don't own; `requires transitive` needed when exported API exposes external types |
| 3. Services | Decouple producer from consumer at module level | `uses`, `provides X with Y`, `ServiceLoader.load()` | `uses` is mandatory in consumer; provider package does not need to be exported |
| 4. JAR Creation | Package compiled code for distribution | `jar --create --file -C dir .`, `--describe-module` | `-C dir .` required; `--describe-module` not `--list` for module info |
| 5. Runtime Images | Self-contained deployable mini-JRE | `jlink --module-path --add-modules --output` | Must include `$JAVA_HOME/jmods`; app must be modular |
| 6. Migration | Bridge between old classpath code and JPMS | Unnamed module (classpath), Automatic module (module path) | Named modules cannot `requires` unnamed; hyphens → dots in module names; migrate bottom-up |

---

## 6. Revision Checklist

Use this before an exam or interview to self-assess your coverage of this topic.

### Java Module System (JPMS)
- [ ] I can explain what a module is and the three problems it solves (JAR Hell, encapsulation, monolithic JDK)
- [ ] I know the exact filename `module-info.java` and where it must be placed
- [ ] I understand the difference between `public` and `public + exported`
- [ ] I can draw the folder structure for a modular project
- [ ] I can compile and run a single modular application from the command line
- [ ] I understand what the unnamed module is and when code ends up in it

### Module Dependencies
- [ ] I can write `requires`, `requires transitive`, and `requires static` and explain when to use each
- [ ] I know that dependencies are verified at JVM startup, not lazily
- [ ] I know that `java.base` is implicitly required by every module
- [ ] I understand why `requires transitive` is needed when an exported API exposes external types
- [ ] I know that a module cannot `exports` a package it doesn't own

### Services (Producer/Consumer)
- [ ] I can explain the three roles: service interface, producer, consumer
- [ ] I can write a complete `provides X with Y` directive correctly
- [ ] I can write a `uses` directive in the consumer module
- [ ] I know that `uses` is mandatory and its absence causes `ServiceConfigurationError`
- [ ] I know that the provider implementation class does NOT need to be exported
- [ ] I can write a `ServiceLoader.load()` call and iterate over all providers
- [ ] I understand that multiple providers for the same interface are all returned

### JAR Creation
- [ ] I know the difference between a modular and non-modular JAR (`module-info.class`)
- [ ] I can create a non-modular JAR using `jar --create --file -C dir .`
- [ ] I can create a modular JAR including `module-info.class`
- [ ] I know all major `jar` flags: `--create`, `--file`, `--main-class`, `--list`, `--describe-module`
- [ ] I understand why `-C dir .` is required and what happens without it
- [ ] I know that `--describe-module` shows module metadata, not just file contents

### Runtime Images
- [ ] I can explain what `jlink` produces and why it matters
- [ ] I know that `jlink` requires a modular application
- [ ] I can write a complete `jlink` command with all required flags
- [ ] I know that `$JAVA_HOME/jmods` must always be in `--module-path`
- [ ] I understand that `--add-modules` only needs root modules — transitive dependencies are resolved automatically
- [ ] I know that the resulting runtime image is self-contained and needs no JDK on the target machine
- [ ] I know the approximate size benefit (~30 MB vs 200 MB+)

### Migration (Unnamed/Automatic Modules)
- [ ] I can explain the unnamed module: no name, reads all named modules, cannot be required
- [ ] I can explain the automatic module: named, derived from JAR filename, on module path
- [ ] I know the two-step name derivation: `MANIFEST.MF` takes priority, then filename
- [ ] I know the filename-to-name rules: strip version, replace hyphens with dots, strip `.jar`
- [ ] I know that hyphens are illegal in `requires` directives and must be written as dots
- [ ] I can explain why bottom-up migration is the recommended strategy
- [ ] I understand that partial migration is supported — unnamed and automatic modules exist for this purpose

### Practical / Real-World Awareness
- [ ] I understand why `jlink` is rarely used with Spring Boot + Maven out of the box
- [ ] I know that Spring Boot's fat JAR (`BOOT-INF` structure) is incompatible with `jlink` without extra tooling
- [ ] I know that `jdeps` is used to determine which JDK modules a JAR depends on
- [ ] I know that most enterprise teams use GraalVM Native Image or slim JRE base images as alternatives to `jlink` for Docker optimisation
