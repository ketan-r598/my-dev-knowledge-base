# Control Flow (Execution Logic) – Java Learning Material

## 1. Overview
Control flow statements determine **which parts of a program execute and how often**. Normally, Java code runs top-to-bottom; control flow constructs **“break up” this linear flow** by making decisions, repeating code, or branching out of loops【22†L74-L78】. They exist so programs can react to conditions (e.g. user input) and handle repetitive tasks efficiently. In Java, control flow includes **conditional statements** (`if/else`, `switch`), **loops** (`for`, `while`, `do-while`), and **branching commands** (`break`, `continue`, `return`)【22†L74-L78】. Together, these let Java code perform tasks like validating data, looping over collections, and exiting loops early — all essential for realistic programs.

These constructs fit into the bigger picture as the **foundation of program logic**: without them, a program could only run one straight path. With control flow, programs can *choose paths* (via `if`/`switch`) and *repeat actions* (via loops), making them dynamic and powerful.

## 2. Sub-topics

### if / else
- **Concept Explained:**  
  The `if/else` statement is the simplest decision-making tool in Java【5†L27-L30】. It checks a **boolean condition** and executes one block if the condition is true, and another block if it is false. This lets your program **react to different situations** (e.g. check if a user is an adult or minor). It’s essential for conditional behavior: for example, “if the user is logged in, show the dashboard; otherwise, show the login page.” The `if` (and optional `else`) keyword pairs break the default top-down flow to conditionally execute code blocks【22†L74-L78】【5†L27-L30】.

- **Syntax Rules:**  
  - Always use **parentheses** around the condition: `if (condition) { ... }`.  
  - The condition must be a boolean expression (e.g. `x > 5`).  
  - Braces `{}` define the block of code to run; if there is only one statement, braces are optional (though recommended)【18†L94-L100】.  
  - An `if` can be followed by an `else` block, which runs if the condition is false.  
  - `else if` chains are allowed for multiple conditions (each checked in order).  
  - Example syntax format:  
    ```java
    if (condition) {
        // executes if condition is true
    } else {
        // executes if condition is false
    }
    ```

- **Code Example (Working):**  
  ```java
  int age = 20;

  if (age >= 18) {
      System.out.println("Adult");
  } else {
      System.out.println("Minor");
  }
  ```
  This checks if `age >= 18`. Since 20 ≥ 18 is true, it prints **"Adult"**.  
  (*Here `System.out.println` prints output to the console【26†L27-L29】.*)

- **Code Example (Broken):**  
  ```java
  int age = 20;

  if (age = 18) {
      System.out.println("Adult");
  }
  ```
  **Error:** Uses `=` instead of `==`. In Java, `=` assigns, it’s not a boolean test. `age = 18` returns an `int` (18), not a `boolean`. The `if` expects a boolean condition, so this causes a compile-time error (incompatible types). The correct comparison is `age == 18`.  

- **Key Takeaways:**  
  - `if` checks a boolean condition; if true, its block runs, else the `else` block runs【5†L27-L30】.  
  - The condition must yield `true` or `false` (e.g. `x == 10`, `flag`, etc.), not an `int` or other type.  
  - Use `==` for equality, **not** `=` (assignment). A common mistake is writing `if (x = 10)` instead of `if (x == 10)`.  
  - Braces around the `if`/`else` blocks prevent errors when adding statements【18†L94-L100】; omitting them can lead to bugs if you later add more lines.  

- **MCQ Review:**  
  **Q1:** What will this print?  
  ```java
  int x = 5;

  if (x > 10) {
      System.out.println("A");
  } else {
      System.out.println("B");
  }
  ```  
  - **A:** "A"  
  - **B:** "B"  *(Correct)*  
  - **C:** Nothing  
  - **D:** Compile error  
  **Answer:** B. Explanation: `x > 10` is false (5 > 10 is false), so the `else` branch runs and prints **"B"**. Options A and C are wrong because the condition is false, so "A" is not printed. D is wrong because the code is syntactically correct.  

  **Q2:** Which condition is valid in a Java `if` statement?  
  A. `if (5)`  
  B. `if (x = 10)`  
  C. `if (x == 10)`  *(Correct)*  
  D. `if ("true")`  
  **Answer:** C. Explanation: Only a boolean expression is allowed. `x == 10` is a boolean comparison. Option A (`5`) is not a boolean. Option B (`x = 10`) is assignment (not allowed in `if`). Option D (`"true"`) is a String, not a boolean.  

  **Q3:** What happens here?  
  ```java
  boolean flag = true;

  if (flag)
      System.out.println("Yes");
  else
      System.out.println("No");
  ```  
  A. Compile error  
  B. Always prints "Yes"  *(Correct)*  
  C. Always prints "No"  
  D. Depends on runtime input  
  **Answer:** B. Explanation: `flag` is `true`, so `if(flag)` is true and prints **"Yes"**. Since `flag` never changes, "Yes" is always printed. Options C and D are incorrect. There's no compile error here—using an `if` without braces is valid for a single statement【18†L94-L100】.

### switch (statements + expressions)
- **Concept Explained:**  
  The `switch` construct is a way to **branch execution based on one value**. It’s useful when you have one variable and many possible fixed values to check (e.g. handling menu options or enum values). A **switch statement** checks the value and jumps to the matching `case`. It’s more readable than many `if-else if` when comparing one variable against constants【12†L73-L81】. Java’s modern **switch expressions** (Java 14+) also let you assign a value from the switch in an expression form. Switch (statement or expression) only compares against specific values (not ranges) and supports types like `int`, `char`, `String`, and enums【12†L75-L80】.

- **Syntax Rules:**  
  - **Switch Statement:** 
    ```java
    switch (variable) {
        case constant1:
            // code
            break;
        case constant2:
            // code
            break;
        // ...
        default:
            // code if no case matches
    }
    ```
    - The variable in `switch(var)` must be an `int`, `char`, `String`, enum, or wrapper of these【12†L75-L80】.  
    - Each `case` label must be a constant value (literal or `final` constant); you cannot use a variable or expression that isn’t a compile-time constant.  
    - `break` after each `case` prevents **fall-through** (without `break`, execution continues to the next case)【12†L146-L154】.  
    - `default` (optional) is executed if no other case matches.  
  - **Switch Expression:** (Java 14+)  
    ```java
    String result = switch (variable) {
        case constant1 -> "Value1";
        case constant2 -> "Value2";
        default -> "Other";
    };
    ```
    - Uses `->` after `case`. No `break` needed (arrow cases do not fall through)【15†L8-L11】【14†L63-L66】.  
    - Can `yield` a value from a block.  
    - Always produces a value (often requires covering all cases or having a `default`【15†L165-L174】).  

- **Code Example (Working):**  
  **Switch statement** example:  
  ```java
  int day = 2;

  switch (day) {
      case 1:
          System.out.println("Monday");
          break;
      case 2:
          System.out.println("Tuesday");
          break;
      default:
          System.out.println("Invalid day");
  }
  ```
  This prints **"Tuesday"** because `day` is 2. Each `case` is a constant, and `break` prevents falling into the next case【12†L146-L154】.  
  **Switch expression** example: (Java 14+)  
  ```java
  int day = 2;

  String result = switch (day) {
      case 1 -> "Monday";
      case 2 -> "Tuesday";
      default -> "Invalid";
  };
  System.out.println(result);
  ```
  This assigns `"Tuesday"` to `result` and prints it. The `->` syntax yields the value for the matching case, with no fall-through【15†L73-L77】【14†L63-L66】.

- **Code Example (Broken):**  
  **Switch statement (broken):**  
  ```java
  int x = 2;

  switch (x) {
      case x + 1:
          System.out.println("Hello");
          break;
  }
  ```
  **Error:** `case x + 1` is not a compile-time constant. Java requires each `case` label to be a constant expression【12†L75-L80】. You must write something like `case 3:` instead if you intend to match when `x` is 2.  
  **Switch expression (broken):**  
  ```java
  int day = 1;

  String result = switch (day) {
      case 1 -> "Monday"
      case 2 -> "Tuesday";
  };
  ```
  **Error:** Missing semicolon after `"Monday"`. In a switch expression, each arrow case is like a statement; forgetting a `;` is a syntax error. It should be `case 1 -> "Monday";`【15†L73-L77】.

- **Key Takeaways:**  
  - A `switch` compares one value against many **constant cases**【12†L75-L80】. It works with integers, chars, enums, Strings, etc.  
  - **`break` is needed** to stop execution after a case (otherwise you get fall-through)【12†L146-L154】.  
  - `switch` **cases must be constants** (no variables or runtime expressions)【12†L75-L80】.  
  - Modern `switch` expressions (`->`) return values and don’t fall through【15†L73-L77】. They require all possibilities to be covered (default is needed)【15†L165-L174】.  

- **MCQ Review:**  
  **Q1:** What will this print?  
  ```java
  int x = 2;

  switch (x) {
      case 1:
          System.out.println("A");
      case 2:
          System.out.println("B");
      default:
          System.out.println("C");
  }
  ```  
  - **A:** B  
  - **B:** B C  *(Correct)*  
  - **C:** A B C  
  - **D:** Compile error  
  **Answer:** B. Explanation: There are no `break` statements. When `x` is 2, execution jumps to `case 2` and prints **"B"**, then continues into `default` printing **"C"**. So output is “B C”. Option A is incomplete (missing C). C is wrong because "A" isn’t printed since `case 1` is skipped. D is wrong because the code compiles fine.  

  **Q2:** Which is true about `switch`?  
  A. It works with `boolean` values.  
  B. Case values can be non-final variables.  
  C. Case values must be compile-time constants.  *(Correct)*  
  D. `break` is mandatory in every case.  
  **Answer:** C. Explanation: In Java, `case` labels must be constant (final). Option A is false: `switch` cannot use a boolean (only int-like or String/enum)【12†L75-L80】. Option B is false: you cannot use a non-final variable. Option D is false: `break` is optional syntactically (you can intentionally fall through).  

  **Q3:** What does this return?  
  ```java
  int num = 3;

  String result = switch (num) {
      case 1 -> "One";
      case 3 -> "Three";
      default -> "Other";
  };
  ```  
  A. One  
  B. Three  *(Correct)*  
  C. Other  
  D. Compile error  
  **Answer:** B. Explanation: `num` is 3, matching `case 3`. The switch expression yields **"Three"**, so `result` is "Three". It prints nothing by itself, but the value is "Three". Options A and C are wrong values. The code is valid syntax (Java 14+), so D is wrong.

### loops (for, while, do-while)
- **Concept Explained:**  
  Loops allow repeating a block of code multiple times. They prevent code duplication for tasks like processing arrays or reading inputs. Java has three main loops:
  - **`for` loop:** best when you know how many times to iterate (e.g. iterating by index)【10†L75-L83】.
  - **`while` loop:** runs as long as a condition is true, checking the condition before each iteration【11†L75-L83】.
  - **`do-while` loop:** similar to `while`, but checks the condition after the loop body, guaranteeing the body runs **at least once**【11†L112-L114】.  
  These loops control repetition in Java, which is critical for processing lists, timers, reading until end-of-file, etc.

- **Syntax Rules:**  
  - **`for` loop:** `for (initialization; condition; update) { ... }`  
    - *Initialization:* usually sets a loop counter (runs once at start)【10†L85-L94】.  
    - *Condition:* boolean checked before each iteration (if false initially, loop body never runs)【10†L87-L94】.  
    - *Update:* runs after each iteration (often increments the counter).  
    - Example: `for (int i = 0; i < 3; i++) { ... }`.  
    - All three parts are optional (e.g. `for (;;)` is an infinite loop)【10†L127-L134】.
  - **`while` loop:** `while (condition) { ... }`  
    - Checks the condition first. If true, runs body, then repeats. If false initially, body may never run【11†L75-L83】.  
    - Commonly used when the number of iterations isn’t known in advance.
  - **`do-while` loop:**  
    ```java
    do {
        // body
    } while (condition);
    ```  
    - Executes body first, then checks condition【11†L112-L114】. Body always runs at least once, even if condition is false initially.  
    - Note: there must be a semicolon after the `while(condition)`.

- **Code Example (Working):**  
  **`for` loop:**  
  ```java
  for (int i = 0; i < 3; i++) {
      System.out.println(i);
  }
  ```
  This prints:
  ```
  0
  1
  2
  ```
  It initializes `i=0`, checks `i<3` (true) and prints `i` each iteration, incrementing `i` afterwards【10†L87-L94】.  
  **`while` loop:**  
  ```java
  int i = 0;

  while (i < 3) {
      System.out.println(i);
      i++;
  }
  ```
  Also prints `0 1 2`. It checks `i<3` before each iteration, printing and incrementing until `i` is 3.  
  **`do-while` loop:**  
  ```java
  int i = 0;

  do {
      System.out.println(i);
      i++;
  } while (i < 3);
  ```
  Likewise prints `0 1 2`. Here the body runs first (printing 0) and then checks `i<3`; it stops when `i` reaches 3.

- **Code Example (Broken):**  
  **`for` loop (broken):**  
  ```java
  for (int i = 0; i < 3; i++) 
      System.out.println(i)
  ```
  **Error:** Missing semicolon after `println(i)`. In Java, each statement must end with `;`. This will not compile.  
  **`while` loop (broken):**  
  ```java
  int i = 0;

  while (i < 3) {
      System.out.println(i);
  }
  ```
  **Error/Pitfall:** Infinite loop. Inside the loop, `i` is never updated, so `i < 3` remains true forever. The loop never ends, causing non-terminating behavior.  
  **`do-while` loop (broken):**  
  ```java
  int i = 0;

  do {
      System.out.println(i);
      i++;
  } while (i < 3)
  ```
  **Error:** Missing semicolon (`;`) after the `while (i < 3)`. The syntax requires a semicolon at the end of a do-while statement.

- **Key Takeaways:**  
  - **`for` loops** are for counted iterations: they have init, condition, update parts【10†L75-L83】. Forgetting semicolons or braces leads to compile errors.  
  - **`while` loops** check the condition **before** running the body【11†L75-L83】. If the condition is false initially, the loop body never runs. Always update loop variables to avoid infinite loops.  
  - **`do-while` loops** run the body **at least once**, then check the condition【11†L112-L114】. They always need a semicolon after `)`.  
  - Infinite loops can occur if the loop condition never becomes false (e.g. forgetting `i++`).  
  - A `for`/`while`/`do-while` loop must have a boolean condition; omitting parts of a `for` can create an infinite loop (e.g. `for(;;)`).

- **MCQ Review:**  
  **Q1:** What will this print?  
  ```java
  for (int i = 1; i <= 3; i++) {
      System.out.print(i + " ");
  }
  ```  
  A. `1 2 3`  *(Correct)*  
  B. `1 2`  
  C. `0 1 2`  
  D. Compile error  
  **Answer:** A. Explanation: The loop starts with `i=1` and runs while `i <= 3`. It prints `1`, `2`, `3`, each followed by a space. It stops when `i` becomes 4. Option B is missing 3. Option C is wrong starting value. D is wrong – code compiles.  

  **Q2:** What happens here?  
  ```java
  int i = 5;

  while (i < 3) {
      System.out.println(i);
  }
  ```  
  A. Prints 5 once  
  B. Infinite loop  
  C. Does not execute  *(Correct)*  
  D. Compile error  
  **Answer:** C. Explanation: Initially `i=5`. The condition `i < 3` is false from the start, so the `while` body never executes at all. It prints nothing. It is not infinite, and it doesn’t print once because the condition fails immediately.  

  **Q3:** What will this print?  
  ```java
  int i = 5;

  do {
      System.out.println(i);
  } while (i < 3);
  ```  
  A. Does not execute  
  B. Prints 5 once  *(Correct)*  
  C. Infinite loop  
  D. Compile error  
  **Answer:** B. Explanation: A `do-while` loop runs the body **once before** checking. Here, it prints `5` once. After that, it checks `i < 3`, which is false, so the loop stops. It does **not** enter an infinite loop. Option A is wrong because the body did execute once. D is wrong because syntax is correct (semicolon present).

### break & continue
- **What they are and why they exist:**  
  Inside loops (and in `switch`), the `break` and `continue` statements give more control over the loop’s flow.  
  - **`break`** immediately exits the innermost loop (or switch) it’s in. It’s used when you want to stop a loop early (e.g. when a search finds a result, or a condition is met)【3†L116-L118】.  
  - **`continue`** skips the rest of the current loop iteration and moves directly to the next iteration. It’s useful to skip specific cases within the loop without exiting the whole loop【3†L165-L173】.  

  These statements let you refine how loops run: `break` stops the loop completely, while `continue` goes to the next iteration.

- **break**  
  - **Syntax and Example:**  
    ```java
    for (int i = 1; i <= 5; i++) {
        if (i == 3) {
            break;
        }
        System.out.println(i);
    }
    // Output:
    // 1
    // 2
    ```  
    When `i` reaches 3, `break;` causes the loop to terminate immediately【3†L116-L118】. It jumps out of the loop entirely, so only 1 and 2 are printed.  
  - **Broken Code Example:**  
    ```java
    break;
    ```  
    **Error:** `break` outside of any loop or switch. In Java, a standalone `break` must be inside a loop or `switch`. Using `break` in plain code causes a compile-time error.

- **continue**  
  - **Syntax and Example:**  
    ```java
    for (int i = 1; i <= 5; i++) {
        if (i == 3) {
            continue;
        }
        System.out.println(i);
    }
    // Output:
    // 1
    // 2
    // 4
    // 5
    ```  
    Here, when `i` is 3, `continue;` skips to the next iteration (so it does not print 3). The loop then continues normally with `i=4`【3†L165-L173】.  
  - **Broken Code Example:**  
    ```java
    for (int i = 1; i <= 5; i++) {
        continue;
        System.out.println(i);
    }
    ```  
    **Error:** Unreachable code. After `continue;`, the loop immediately goes to the next iteration, so `System.out.println(i)` can never be reached. This causes a compile-time error ("unreachable statement").

- **Key Takeaways:**  
  - Use `break` to **exit** a loop immediately (or leave a switch). It stops the loop and continues after it【3†L116-L118】.  
  - Use `continue` to **skip** the rest of the current loop iteration and continue with the next. It does not exit the loop, only skips that iteration【3†L165-L173】.  
  - Neither `break` nor `continue` can be used outside of loops (or `break` in a `switch`). Doing so is a compile error.  
  - In a `switch`, `break` is what prevents fall-through, so it is required to avoid executing later cases【12†L146-L154】.

- **MCQ Review:**  
  **Q1:** What will this print?  
  ```java
  for (int i = 1; i <= 5; i++) {
      if (i == 4) break;
      System.out.print(i + " ");
  }
  ```  
  A. `1 2 3`  *(Correct)*  
  B. `1 2 3 4`  
  C. `1 2 3 5`  
  D. Compile error  
  **Answer:** A. Explanation: The loop runs with `i=1,2,3`. When `i` becomes 4, `break` is executed, stopping the loop. So it prints “1 2 3”. It does **not** print 4 or 5.  

  **Q2:** What will this print?  
  ```java
  for (int i = 1; i <= 5; i++) {
      if (i % 2 == 0) continue;
      System.out.print(i + " ");
  }
  ```  
  A. `1 2 3 4 5`  
  B. `2 4`  
  C. `1 3 5`  *(Correct)*  
  D. `1 2 3`  
  **Answer:** C. Explanation: The loop prints only odd numbers. When `i` is even, `continue` skips the `println`. So 2 and 4 are skipped, and it prints **1 3 5**.  

  **Q3:** Where can `break` be used?  
  A. Anywhere in a method.  
  B. Only inside loops or switch.  *(Correct)*  
  C. Only inside `if`.  
  D. Only inside methods (not loops).  
  **Answer:** B. Explanation: In Java, `break` is valid only inside loops (`for`, `while`, `do-while`) or inside a `switch` statement【3†L116-L118】. It cannot stand alone in a method or inside an `if` by itself.

## 3. Important APIs & Methods

- **`java.lang.System`** (class, in `java.lang`) – *Standard I/O and system utilities*【26†L27-L29】.  
  - **Purpose:** Provides access to system resources. Notably, `System.out` is the standard output stream (a `PrintStream`). We use `System.out.println(...)` to print text to the console【26†L27-L29】.  
  - **Usage Example:**  
    ```java
    System.out.println("Hello, world!");
    ```  
    This prints text followed by a newline【26†L27-L29】. (There are also `System.in` for input, `System.err` for error output.)  
  - **Common Pitfall:** Forgetting to include `System.` or the semicolon `;` can cause errors. Also, using `print(...)` vs `println(...)` affects line breaks (println adds a newline automatically【26†L27-L29】).  
  - **⚠️ Not covered in session:** (We used `System.out.println` in examples but did not focus on its API details.)

- **`java.util.Scanner`** (class, in `java.util`) – *Reading input, especially from console*.  
  - **Purpose:** Reads data (tokens, lines, numbers) from various sources (console, files, streams). Commonly used for console input.  
  - **Usage Example:**  
    ```java
    Scanner scanner = new Scanner(System.in);
    System.out.print("Enter a number: ");
    int num = scanner.nextInt();
    ```  
    (From [24] which shows using `Scanner(System.in)` and `next()`.) Here `scanner.nextInt()` reads the next integer.  
  - **Common Pitfall:** Not closing the `Scanner` can cause a resource leak. More importantly, after using `nextInt()`, a leftover newline can cause a subsequent `nextLine()` to read an empty string. Always be careful to consume leftover line breaks or use `nextLine()` appropriately.  
  - **⚠️ Not covered in session:** We did not cover input reading in this session, but `Scanner` is crucial for reading user input in Java. (Example usage is given here for completeness.)

- **`java.lang.String`** (class) – *String values and comparison*.  
  - **Purpose:** Represents text. Provides methods for string manipulation and comparison (e.g. `equals`, `compareTo`).  
  - **Usage Example:**  
    ```java
    String s = "hello";
    if (s.equals("hello")) {
        System.out.println("Match!");
    }
    ```  
    Here `equals()` checks content equality of strings.  
  - **Common Pitfall:** Using `==` instead of `equals()` to compare strings. In Java, `==` checks if two references point to the same object, not if the text is the same【17†L28-L31】. Always use `equals()` (or `equalsIgnoreCase()`) to compare string contents.  
  - **⚠️ Not covered in session:** Switch supports `String` cases, but we did not explicitly cover string methods. This is included for completeness.

- **`java.lang.Boolean`** (class) – *Wrapper for boolean values*.  
  - **Purpose:** Represents a boolean (`true`/`false`) as an object. Has useful methods like `parseBoolean(String)`. Often used in conditional logic if you need an object (for example, in collections).  
  - **Usage Example:**  
    ```java
    boolean flag = Boolean.parseBoolean("true");
    if (flag) {
        System.out.println("It's true!");
    }
    ```  
  - **Common Pitfall:** Unboxing `Boolean` to `boolean` can cause a `NullPointerException` if the `Boolean` object is `null`. Also, parsing strings incorrectly can lead to unexpected false values.  
  - **⚠️ Not covered in session:** Mentioned here because `if` conditions use boolean logic; understanding `Boolean` can help with advanced cases.

*(No other special APIs were explicitly used in this session’s examples. The control flow constructs themselves are language features, not external libraries.)*

## 4. Common Mistakes & Pitfalls

- **`if/else` Mistakes:** Using `=` instead of `==` in a condition (see broken example). Trying to use a non-boolean in `if` (e.g. `if (5)`) causes an error. Forgetting braces `{}` can cause only one statement to be conditional. For example, writing:  
  ```java
  if (x > 0)
      System.out.println("Positive");
      System.out.println("Done");
  ```  
  will **always** print "Done" because braces were omitted, leading to logic bugs【18†L94-L100】.

- **`switch` Mistakes:**  
  - **Fall-through:** Omitting `break` unintentionally causes multiple cases to run in sequence【12†L146-L154】. Always check if a fall-through is intended.  
  - **Non-constant case:** Using a variable or expression (like `case x+1:`) instead of a constant causes a compile error【12†L75-L80】.  
  - **Missing `default`:** Especially for switch expressions, forgetting a `default` (or covering all enum values) makes it non-exhaustive, which can be illegal in expressions【15†L165-L174】.  
  - **Switch on wrong type:** Attempting to `switch` on a `boolean` or other unsupported type is illegal.

- **Loops Mistakes:**  
  - **Infinite loops:** Often caused by forgetting to update the loop variable (`i++`) or writing a wrong condition. The broken `while` example shows this.  
  - **Syntax errors:** Missing `;` in loop statements or forgetting parentheses. The broken `for` example misses a `;` after the print. The broken `do-while` example misses the `;` after `while(condition)`.  
  - **Empty loops:** A `while` loop whose condition is false initially won’t run at all. A `do-while` will run once even if the condition is false.
  - **Loop variable scope:** Declaring the loop variable inside `for(...)` limits its scope (good practice)【10†L118-L127】. Removing the semicolon can change loop meaning.

- **break/continue Mistakes:**  
  - **`break` outside loop/switch:** Causes compile error.  
  - **Unreachable code:** Placing statements immediately after `break` or `continue` in the same block is unreachable (causes error).  
  - **Using `break` instead of `continue` (or vice versa):** These have different effects – mixing them up changes the program logic.  

- **General:** Always pay attention to syntax (missing semicolons/parentheses) and logic (conditions, loop updates). Read compiler error messages carefully – they often point exactly to a missing symbol or type mismatch.

## 5. Quick-Reference Summary Table

| Sub-topic              | Core Purpose                 | Key Syntax / Method              | Watch Out For                             |
|------------------------|------------------------------|----------------------------------|-------------------------------------------|
| **if / else**          | Conditional branching        | `if (condition) { ... } else { ... }` | **`=` vs `==`** in condition; missing braces |
| **switch (statement)** | Multi-way branch on one value| `switch(var) { case X: ...; break; ... }` | Fall-through if no `break`; `case` must be constant |
| **switch (expression)**| Return value from cases      | `String res = switch(var) { case X -> "text"; ... };` | Must cover all cases (use `default`); syntax requires arrows and semicolon |
| **for loop**           | Counting loop                | `for(init; cond; update) { ... }` | Missing semicolons; off-by-one conditions; infinite loop if no update |
| **while loop**         | Pre-check loop               | `while (cond) { ... }`           | No update leads to infinite loop; may not execute at all if `false` initially |
| **do-while loop**      | Post-check loop              | `do { ... } while (cond);`       | Must have `;` after `)`; always runs once even if `cond` is false |
| **break (loop/switch)**| Exit loop or switch early    | `break;` inside loop or switch   | Cannot use outside loop/switch; causes compile error |
| **continue (loop)**    | Skip to next loop iteration  | `continue;` inside loop          | Statements after `continue` in the block are unreachable |

## 6. Revision Checklist

- [ ] Understand `if` vs `if-else` and when each branch runs.  
- [ ] Know that `if` condition must be boolean (e.g., `x > 0`, `flag == true`).  
- [ ] Remember to use `==` (not `=`) for comparisons.  
- [ ] Be able to write a `switch` statement and know the allowed types (int, char, String, enum).  
- [ ] Recall that each `case` must be a constant, and `break` prevents fall-through.  
- [ ] Understand the new `switch` expression (`->` syntax) and that it produces a value.  
- [ ] Know the syntax of `for (init; condition; update)` loops and how they iterate.  
- [ ] Understand `while (condition)` loops and that they check before each iteration.  
- [ ] Understand `do { ... } while (condition)` loops and that they always execute the body once.  
- [ ] Remember to update loop counters (or risk infinite loops).  
- [ ] Know when to use `break` (exit loop) vs `continue` (skip iteration).  
- [ ] Recognize common pitfalls: missing `;`, braces, or using `=` in conditions.  

**Sources:** Authoritative Java tutorials and guides were used, including Oracle’s official Java tutorial【22†L74-L78】【10†L75-L83】【11†L75-L83】【12†L73-L81】 and language references (e.g., switch expressions【15†L8-L11】【26†L27-L29】). The examples and broken snippets are drawn from our session.