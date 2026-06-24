# Concurrency & Multithreading – Java Learning Material

---

## 1. Overview

### What this topic is and why it exists in Java

Concurrency and Multithreading is the area of Java concerned with writing programs that do more than one thing at a time. A **thread** is an independent path of execution inside a program. Java supports running multiple threads simultaneously, allowing programs to perform background work, handle multiple users, run parallel computations, and stay responsive under load.

Without concurrency primitives, a Java developer would have to manually manage thread creation, synchronization, and teardown — which is error-prone and unscalable. Java's `java.util.concurrent` package, introduced in Java 5, provides high-level abstractions for managing threads safely and efficiently.

### Where it fits in the bigger picture

Concurrency sits at the intersection of:
- **Core Java** — threads are part of the JVM and the `java.lang` package
- **System design** — thread pools and executor services are foundational to server architectures
- **Performance engineering** — parallel streams and concurrent collections directly affect throughput
- **Correctness** — race conditions, deadlocks, and visibility issues are caused by improper concurrent programming

Mastering this topic is a prerequisite for backend development, performance tuning, and senior-level Java interviews.

---

## 2. Sub-topics

---

### 2.1 Runnable

#### Concept Explained

In Java, to run a task on a separate thread, you must define *what that task does*. `Runnable` is a functional interface in `java.lang` that represents a task to be executed by a thread. It defines a single method `run()`, which takes no arguments and returns no value.

The key design principle behind `Runnable` is **separation of concerns** — the task (what to do) is separated from the thread (who does it). This is preferred over extending the `Thread` class directly because Java does not support multiple class inheritance. If your class extends `Thread`, it cannot extend anything else. Implementing `Runnable` keeps your class hierarchy flexible.

#### Syntax Rules

1. `Runnable` is in `java.lang` — no import needed.
2. Implement the interface and override `run()`:  `public void run()`
3. `run()` takes **no arguments** and returns **void**.
4. Pass the `Runnable` to a `Thread` constructor: `new Thread(task)`
5. Start the thread with `thread.start()` — **not** `thread.run()`.
6. `thread.run()` executes on the **current thread** — no new thread is created.
7. `Runnable` is a functional interface — lambda syntax is valid.

#### Code Example (Working)

```java
// Approach 1: Named class
public class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task running in: " + Thread.currentThread().getName());
    }
}

public class Main {
    public static void main(String[] args) {
        Runnable task = new MyTask();       // Define the task
        Thread thread = new Thread(task);   // Wrap it in a Thread
        thread.start();                     // Start the thread — calls run() internally
    }
}

// Approach 2: Lambda shorthand
public class Main {
    public static void main(String[] args) {
        Runnable task = () -> System.out.println("Running via lambda!");
        Thread thread = new Thread(task);
        thread.start();
    }
}
```

#### Code Example (Broken)

```java
public class BrokenExample {
    public static void main(String[] args) {
        Runnable task = () -> System.out.println("Hello from thread!");
        Thread thread = new Thread(task);
        thread.run(); // ❌ BUG: should be thread.start()
    }
}
```

**Error produced:** No exception is thrown — but no new thread is created either. `run()` executes as a plain method call on the **main thread**. The output appears correct, but all concurrency is absent. This is a silent logic bug.

**Why:** `thread.start()` tells the JVM to create a new OS-level thread and then invoke `run()` on it. `thread.run()` is just a normal method call — the JVM does not create any new thread.

#### Key Takeaways

- `Runnable` separates the task definition from thread management.
- Always call `thread.start()`, never `thread.run()`, to achieve actual concurrency.
- `Runnable` is a functional interface — lambdas work cleanly.
- Prefer `Runnable` over extending `Thread` to preserve class hierarchy flexibility.

#### MCQ Review

**Q1. What is the correct method signature of the `run()` method in the `Runnable` interface?**

- A) `public int run()` — ❌ Incorrect. `run()` returns `void`, not `int`.
- B) `public void run()` — ✅ **Correct.** No parameters, no return value.
- C) `public void run(String args)` — ❌ Incorrect. `run()` takes no parameters.
- D) `protected void run()` — ❌ Incorrect. The access modifier is `public`.

---

**Q2. You call `t.run()` instead of `t.start()`. What actually happens?**

- A) A new thread is created and prints "Hi" — ❌ Incorrect. No new thread is created.
- B) An exception is thrown — ❌ Incorrect. No exception is thrown; it silently runs on the main thread.
- C) "Hi" is printed, but on the **main thread** — ✅ **Correct.**
- D) Nothing happens — ❌ Incorrect. The method does execute, just not on a new thread.

---

**Q3. Why is implementing `Runnable` generally preferred over extending `Thread`?**

- A) `Runnable` is faster at runtime — ❌ Incorrect. No inherent performance difference.
- B) Extending `Thread` is deprecated — ❌ Incorrect. It is not deprecated.
- C) Implementing `Runnable` allows your class to extend another class — ✅ **Correct.**
- D) `Thread` cannot be used without `Runnable` — ❌ Incorrect. `Thread` can be subclassed directly.

---

### 2.2 Callable

#### Concept Explained

`Runnable` has two limitations: it cannot return a result, and it cannot throw a checked exception. `Callable<V>` is a functional interface in `java.util.concurrent` that solves both problems. It represents a task that produces a value of type `V` and can throw a checked exception.

`Callable` works in conjunction with `Future<V>` — a container that holds the result of an asynchronous computation and lets you retrieve it once the task completes. You submit a `Callable` to an `ExecutorService`, which returns a `Future`. When you call `future.get()`, it blocks until the result is ready.

`Callable` cannot be passed directly to `new Thread()` — it must be submitted to an `ExecutorService`.

#### Syntax Rules

1. `Callable<V>` is in `java.util.concurrent` — import required.
2. Implement the interface and override `call()`: `public V call() throws Exception`
3. `call()` returns a value of type `V` and can throw a checked exception.
4. `Callable` **cannot** be passed to `new Thread()` — compile error.
5. Submit via `ExecutorService`: `Future<V> future = executor.submit(task)`
6. Retrieve the result with `future.get()` — this **blocks** until the task completes.
7. If the task threw an exception, `future.get()` throws `ExecutionException` wrapping it.
8. Always call `executor.shutdown()` when done.

#### Code Example (Working)

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) throws Exception {

        // Callable — returns a value, can throw checked exception
        Callable<Integer> task = () -> {
            int result = 10 + 20;
            return result;              // Returns a value, unlike Runnable
        };

        // Callable must be submitted to an ExecutorService
        ExecutorService executor = Executors.newSingleThreadExecutor();

        Future<Integer> future = executor.submit(task); // Submit the task

        // future.get() BLOCKS until the result is ready
        Integer result = future.get();
        System.out.println("Result: " + result); // Output: Result: 30

        executor.shutdown(); // Always shut down the executor
    }
}
```

#### Code Example (Broken)

```java
import java.util.concurrent.*;

public class BrokenCallable {
    public static void main(String[] args) {

        Callable<String> task = () -> "Hello!";

        Thread thread = new Thread(task); // ❌ BUG: Thread does not accept Callable
        thread.start();
    }
}
```

**Error produced:** **Compile error.** `Thread` has no constructor that accepts `Callable`. The compiler rejects this outright.

**Why:** `Thread` only accepts `Runnable`. To run a `Callable`, you must submit it to an `ExecutorService` using `executor.submit(task)`, which returns a `Future` to hold the result.

#### Key Takeaways

- `Callable<V>` is the version of `Runnable` that returns a value and can throw checked exceptions.
- Always use `ExecutorService.submit()` — never `new Thread(callable)`.
- `future.get()` blocks — be careful about stalling the main thread.
- Exceptions thrown inside `call()` surface as `ExecutionException` when you call `future.get()`.

#### Runnable vs Callable — Reference Table

| Feature | `Runnable` | `Callable<V>` |
|---|---|---|
| Method | `run()` | `call()` |
| Return type | `void` | `V` (any type) |
| Checked exceptions | ❌ Cannot throw | ✅ Can throw |
| Works with `Thread` | ✅ Yes | ❌ No |
| Works with `Future` | ❌ No | ✅ Yes |

#### MCQ Review

**Q1. What is the correct method signature of `call()` in `Callable<V>`?**

- A) `public void call()` — ❌ Incorrect. `call()` returns `V`, not `void`.
- B) `public V call()` — ❌ Incorrect. Missing `throws Exception`.
- C) `public V call() throws Exception` — ✅ **Correct.**
- D) `public V call(String input) throws Exception` — ❌ Incorrect. `call()` takes no parameters.

---

**Q2. What does `future.get()` do if the task hasn't finished yet?**

- A) Returns `null` immediately — ❌ Incorrect.
- B) Throws `IllegalStateException` — ❌ Incorrect.
- C) Skips the result and moves on — ❌ Incorrect.
- D) **Blocks** the current thread until the task completes — ✅ **Correct.**

---

**Q3. Which is a valid reason to use `Callable` over `Runnable`?**

- A) `Callable` can be passed directly to `new Thread()` — ❌ Incorrect. Compile error.
- B) `Callable` allows return of a computed result and propagation of checked exceptions — ✅ **Correct.**
- C) `Callable` runs faster — ❌ Incorrect. No inherent speed difference.
- D) `Runnable` was removed in Java 11 — ❌ Incorrect. `Runnable` is still in active use.

---

### 2.3 Thread Lifecycle

#### Concept Explained

Every Java thread passes through a defined sequence of states from creation to termination. Understanding these states is essential for diagnosing why a thread is not running when expected, understanding blocking behavior, and debugging concurrency issues.

Java defines thread states in the `Thread.State` enum. There are 6 states:

| State | Meaning |
|---|---|
| `NEW` | Thread object created, `start()` not yet called |
| `RUNNABLE` | Thread is running or ready to run, waiting for CPU time |
| `BLOCKED` | Thread waiting to acquire a **monitor lock** (e.g. entering a `synchronized` block) |
| `WAITING` | Thread waiting **indefinitely** for another thread to act (`wait()`, `join()`) |
| `TIMED_WAITING` | Thread waiting for a **specific duration** (`sleep(ms)`, `join(ms)`) |
| `TERMINATED` | Thread has finished execution |

The transition path is:
```
NEW → RUNNABLE → (BLOCKED / WAITING / TIMED_WAITING) → TERMINATED
```

#### Syntax Rules

1. Get the state of a thread with `thread.getState()` — returns `Thread.State`.
2. `Thread.sleep(ms)` moves the current thread to `TIMED_WAITING`.
3. `object.wait()` moves the current thread to `WAITING` — must be inside a `synchronized` block.
4. `thread.join()` causes the **calling** thread to enter `WAITING` until the target thread terminates.
5. A thread in `BLOCKED` is waiting to acquire a monitor lock held by another thread.
6. A `Thread` object is **single-use** — calling `start()` on a `TERMINATED` thread throws `IllegalThreadStateException`.

#### Code Example (Working)

```java
public class LifecycleDemo {
    public static void main(String[] args) throws InterruptedException {

        Thread thread = new Thread(() -> {
            try {
                Thread.sleep(500); // Puts thread into TIMED_WAITING
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        });

        // State 1: NEW — created, not started
        System.out.println("After new:      " + thread.getState()); // NEW

        thread.start();

        // State 2: RUNNABLE — started
        System.out.println("After start:    " + thread.getState()); // RUNNABLE

        // State 3: TIMED_WAITING — sleeping inside the thread
        Thread.sleep(100); // Give it time to enter sleep
        System.out.println("While sleeping: " + thread.getState()); // TIMED_WAITING

        // Wait for thread to finish
        thread.join(); // Main thread enters WAITING until 'thread' finishes

        // State 4: TERMINATED — run() has completed
        System.out.println("After join:     " + thread.getState()); // TERMINATED
    }
}
```

#### Code Example (Broken)

```java
public class BrokenLifecycle {
    public static void main(String[] args) throws InterruptedException {

        Thread thread = new Thread(() -> {
            System.out.println("Running!");
        });

        thread.start();
        thread.start(); // ❌ BUG: starting a thread twice
    }
}
```

**Error produced:** `IllegalThreadStateException` at runtime on the second `start()` call.

**Why:** A `Thread` object is single-use. Once started, it cannot be started again — not even after it has terminated. To run the same task again, create a new `Thread` instance.

#### Key Takeaways

- `BLOCKED` = waiting for a lock. `WAITING` = waiting for a signal. These are different states with different causes.
- `Thread.sleep()` → `TIMED_WAITING`. `object.wait()` → `WAITING`. Stuck on a lock → `BLOCKED`.
- `thread.join()` puts the **calling** thread into `WAITING`, not the target thread.
- A `Thread` object is single-use — `start()` on a terminated thread throws at runtime.

#### MCQ Review

**Q1. A thread is waiting to enter a `synchronized` block. What state is it in?**

- A) `WAITING` — ❌ Incorrect. `WAITING` is for explicit signals via `wait()` or `join()`.
- B) `TIMED_WAITING` — ❌ Incorrect. No time limit involved.
- C) `BLOCKED` — ✅ **Correct.** Waiting for a monitor lock = `BLOCKED`.
- D) `RUNNABLE` — ❌ Incorrect. The thread is not executing.

---

**Q2. What does `thread.join()` do to the calling thread?**

- A) Terminates it — ❌ Incorrect.
- B) Puts it into `WAITING` until the target thread finishes — ✅ **Correct.**
- C) Restarts the target thread — ❌ Incorrect.
- D) Puts the target thread into `TIMED_WAITING` — ❌ Incorrect. The target is unaffected.

---

**Q3. Which will throw an exception at runtime?**

- A) Calling `thread.getState()` before `start()` — ❌ Incorrect. Returns `NEW`, no exception.
- B) Calling `Thread.sleep(1000)` inside `run()` — ❌ Incorrect. Valid usage.
- C) Calling `thread.start()` on a `TERMINATED` thread — ✅ **Correct.** Throws `IllegalThreadStateException`.
- D) Calling `thread.join()` from the main thread — ❌ Incorrect. Valid and common usage.

---

### 2.4 Executor Services

#### Concept Explained

Manually managing threads with `new Thread(...)` does not scale. There is no control over how many threads run simultaneously, no thread reuse, and no clean lifecycle management. `ExecutorService` is an interface in `java.util.concurrent` that provides a managed environment for submitting and executing tasks.

It decouples task *submission* from task *execution* — you hand a task to the executor and it decides when and how to run it. You obtain an `ExecutorService` via the `Executors` factory class.

#### Syntax Rules

1. Create via factory: `Executors.newSingleThreadExecutor()`, `Executors.newFixedThreadPool(n)`, etc.
2. `execute(Runnable)` — submits a task with no return value.
3. `submit(Callable<V>)` — submits a task and returns `Future<V>`.
4. `submit(Runnable)` — submits a task and returns `Future<?>` (result is always `null`).
5. `future.get()` — blocks until the result is ready; throws `ExecutionException` if task failed.
6. Always shut down the executor: `executor.shutdown()`.
7. After `shutdown()`, no new tasks are accepted — submitting one throws `RejectedExecutionException`.
8. `shutdownNow()` attempts to cancel all running tasks immediately.
9. `awaitTermination(time, unit)` blocks until all tasks finish or the timeout expires.

#### Code Example (Working)

```java
import java.util.concurrent.*;

public class ExecutorDemo {
    public static void main(String[] args) throws Exception {

        // Create an ExecutorService via the Executors factory
        ExecutorService executor = Executors.newSingleThreadExecutor();

        // execute() for Runnable — no return value
        executor.execute(() -> System.out.println("Runnable task ran"));

        // submit() for Callable — returns a Future
        Future<Integer> future = executor.submit(() -> 42);

        // future.get() retrieves the result (blocks until ready)
        System.out.println("Result: " + future.get()); // Output: Result: 42

        // Recommended shutdown pattern
        executor.shutdown();
        try {
            if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
                executor.shutdownNow();
            }
        } catch (InterruptedException e) {
            executor.shutdownNow();
        }
    }
}
```

#### Code Example (Broken)

```java
import java.util.concurrent.*;

public class BrokenExecutor {
    public static void main(String[] args) throws Exception {

        ExecutorService executor = Executors.newSingleThreadExecutor();

        Future<String> future = executor.submit(() -> "Done!");

        executor.shutdown(); // Shutdown called here

        Future<String> future2 = executor.submit(() -> "Second task"); // ❌ BUG

        System.out.println(future.get());
        System.out.println(future2.get());
    }
}
```

**Error produced:** `RejectedExecutionException` at runtime when `future2` is submitted.

**Why:** `shutdown()` closes the executor to new submissions. Tasks already submitted (like `future`) will still complete. But any new `submit()` after `shutdown()` is rejected immediately.

#### Key Takeaways

- `execute()` is fire-and-forget; `submit()` gives you a `Future` to track results and exceptions.
- `future.get()` blocks — careless use can stall the main thread.
- Exceptions inside `Callable` surface as `ExecutionException` from `future.get()` — unwrap with `e.getCause()`.
- Always shut down executors; otherwise non-daemon threads keep the JVM alive.

#### ExecutorService Methods — Reference

| Method | Purpose |
|---|---|
| `execute(Runnable)` | Fire-and-forget |
| `submit(Callable)` | Returns `Future<V>` |
| `submit(Runnable)` | Returns `Future<?>` (result is `null`) |
| `shutdown()` | Graceful stop — finishes existing tasks |
| `shutdownNow()` | Forceful stop — attempts cancellation |
| `awaitTermination(time, unit)` | Blocks until tasks finish or timeout |
| `invokeAll(collection)` | Submits all tasks, returns list of `Future`s |
| `invokeAny(collection)` | Returns result of first completed task |

#### MCQ Review

**Q1. What is the difference between `execute()` and `submit()`?**

- A) `execute()` is for `Callable`, `submit()` is for `Runnable` — ❌ Incorrect. Reversed.
- B) `execute()` accepts `Runnable` and returns nothing; `submit()` accepts `Callable` or `Runnable` and returns a `Future` — ✅ **Correct.**
- C) `execute()` blocks until the task finishes — ❌ Incorrect.
- D) They are interchangeable — ❌ Incorrect.

---

**Q2. What happens if the `Callable` threw an exception and you call `future.get()`?**

- A) `get()` returns `null` — ❌ Incorrect.
- B) The exception is silently ignored — ❌ Incorrect.
- C) `get()` throws `ExecutionException` wrapping the original — ✅ **Correct.**
- D) The program terminates — ❌ Incorrect.

---

**Q3. You submit 3 tasks then call `shutdown()`. What happens to those tasks?**

- A) All 3 are cancelled — ❌ Incorrect. That is `shutdownNow()`.
- B) Only the first runs — ❌ Incorrect.
- C) All 3 complete; `shutdown()` only stops new submissions — ✅ **Correct.**
- D) `shutdown()` blocks until all 3 finish before returning — ❌ Incorrect. Use `awaitTermination()` for that.

---

### 2.5 Thread Pools

#### Concept Explained

Creating a new thread for every task is expensive — each thread typically consumes 512KB–1MB of stack space and takes measurable time to set up and tear down. A **thread pool** maintains a set of reusable worker threads. Tasks are placed in a queue and picked up by whichever thread becomes free, eliminating the overhead of repeated creation and destruction.

The `Executors` factory provides four main thread pool types, each suited to a different workload pattern.

#### Syntax Rules

1. `Executors.newFixedThreadPool(n)` — fixed `n` threads; extras queue.
2. `Executors.newCachedThreadPool()` — grows on demand; idle threads removed after 60s.
3. `Executors.newSingleThreadExecutor()` — one thread; tasks run in submission order.
4. `Executors.newScheduledThreadPool(n)` — supports delayed and periodic tasks.
5. Use `Thread.currentThread().interrupt()` in `catch (InterruptedException e)` to restore the interrupt flag.
6. Never swallow `InterruptedException` silently — the interrupt flag is cleared when the exception is caught.

#### Code Example (Working)

```java
import java.util.concurrent.*;

public class ThreadPoolDemo {
    public static void main(String[] args) throws InterruptedException {

        // Fixed pool with 3 threads handling 6 tasks
        ExecutorService pool = Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 6; i++) {
            final int taskId = i;
            pool.execute(() -> {
                System.out.println("Task " + taskId
                    + " running on " + Thread.currentThread().getName());
                try {
                    Thread.sleep(500); // Simulate work
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt(); // ✅ Correct interrupt handling
                }
            });
        }

        pool.shutdown();
        pool.awaitTermination(10, TimeUnit.SECONDS);
        System.out.println("All tasks complete.");
    }
}
```

**Sample output — threads are reused:**
```
Task 1 running on pool-1-thread-1
Task 2 running on pool-1-thread-2
Task 3 running on pool-1-thread-3
Task 4 running on pool-1-thread-1   ← thread-1 reused
Task 5 running on pool-1-thread-2   ← thread-2 reused
Task 6 running on pool-1-thread-3   ← thread-3 reused
```

#### Code Example (Broken)

```java
import java.util.concurrent.*;

public class BrokenThreadPool {
    public static void main(String[] args) {

        ExecutorService pool = Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 5; i++) {
            final int taskId = i;
            pool.execute(() -> {
                try {
                    Thread.sleep(1000);
                    System.out.println("Task " + taskId + " done.");
                } catch (InterruptedException e) {
                    // ❌ BUG: interrupt silently swallowed
                }
            });
        }

        pool.shutdown();
    }
}
```

**Error produced:** No compile or runtime error — but the interrupt flag is silently cleared. Any code up the call stack that checks for interruption will not detect it.

**Why:** Catching `InterruptedException` clears the interrupt flag on the thread. By not calling `Thread.currentThread().interrupt()`, the thread pool and surrounding code lose the ability to respond to interruption. The correct fix is:
```java
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // Restore the interrupt flag
}
```

#### Choosing the Right Pool

| Pool Type | Threads | Best For |
|---|---|---|
| `newFixedThreadPool(n)` | Fixed `n` | Predictable, CPU-bound tasks |
| `newCachedThreadPool()` | Unbounded* | Many short-lived, IO-bound tasks |
| `newSingleThreadExecutor()` | 1 | Sequential task execution |
| `newScheduledThreadPool(n)` | Fixed `n` | Delayed or periodic tasks |

*[Inference — based on observed behavior patterns] `newCachedThreadPool()` can create up to `Integer.MAX_VALUE` threads, potentially exhausting system resources under heavy load with long-running tasks.

#### Key Takeaways

- Thread pools reuse threads — dramatically cheaper than creating a new thread per task.
- `newCachedThreadPool()` can grow without bound — dangerous for long-running tasks under heavy load.
- Always restore the interrupt flag with `Thread.currentThread().interrupt()` in catch blocks.
- `awaitTermination()` is needed if you want to wait for all tasks to fully complete after `shutdown()`.

#### MCQ Review

**Q1. 10 tasks submitted to `newFixedThreadPool(3)`. How many run concurrently?**

- A) 10 — ❌ Incorrect.
- B) 1 — ❌ Incorrect.
- C) 3 — ✅ **Correct.** The other 7 queue and run as threads become free.
- D) Depends on OS — ❌ Incorrect. The pool enforces the cap.

---

**Q2. Which pool is most likely to cause resource exhaustion under heavy load?**

- A) `newFixedThreadPool(10)` — ❌ Incorrect. Capped at 10.
- B) `newSingleThreadExecutor()` — ❌ Incorrect. Capped at 1.
- C) `newScheduledThreadPool(4)` — ❌ Incorrect. Capped at 4.
- D) `newCachedThreadPool()` — ✅ **Correct.** Creates new threads without a cap.

---

**Q3. Why call `Thread.currentThread().interrupt()` in a catch block?**

- A) Restarts the interrupted thread — ❌ Incorrect.
- B) Re-throws the exception — ❌ Incorrect.
- C) Restores the interrupt flag so calling code can detect and respond to it — ✅ **Correct.**
- D) Required syntax — ❌ Incorrect. It will compile without it.

---

### 2.6 Locks

#### Concept Explained

When multiple threads access **shared mutable data** simultaneously without coordination, results become unpredictable. This is a **race condition**. For example, `counter++` is not atomic — it is three operations (read, increment, write-back). If two threads execute it simultaneously, one increment can be silently lost.

**Locks** ensure that only one thread at a time can execute a **critical section** — a block of code that accesses shared state. Java provides two locking mechanisms:

- `synchronized` — built-in keyword, implicit lock, automatically released
- `ReentrantLock` — explicit lock from `java.util.concurrent.locks`, more flexible

#### Syntax Rules

**`synchronized`:**
1. `synchronized` on a method locks on `this` (the instance).
2. `synchronized` block takes an explicit lock object: `synchronized (object) { ... }`
3. The lock is automatically released when the block exits — even if an exception is thrown.

**`ReentrantLock`:**
1. Import from `java.util.concurrent.locks`.
2. Acquire with `lock.lock()`.
3. Always release with `lock.unlock()` in a `finally` block — without this, exceptions cause permanent lock hold.
4. `lock.tryLock()` — returns `true` if acquired, `false` otherwise. Non-blocking.
5. `new ReentrantLock(true)` — fair lock, threads acquire in request order.
6. The same thread can call `lock.lock()` multiple times (reentrant) but must call `unlock()` the same number of times.

#### Code Example (Working)

```java
import java.util.concurrent.locks.*;

// Using synchronized
public class SynchronizedCounter {
    private int count = 0;

    public synchronized void increment() {  // Only one thread at a time
        count++;
    }

    public void decrement() {
        synchronized (this) {               // Block-level lock
            count--;
        }
    }

    public synchronized int getCount() {
        return count;
    }
}

// Using ReentrantLock
public class LockCounter {
    private int count = 0;
    private final Lock lock = new ReentrantLock();

    public void increment() {
        lock.lock();            // Acquire the lock manually
        try {
            count++;            // Critical section
        } finally {
            lock.unlock();      // ALWAYS in finally — guarantees release
        }
    }

    public int getCount() {
        lock.lock();
        try {
            return count;
        } finally {
            lock.unlock();
        }
    }
}
```

#### Code Example (Broken)

```java
import java.util.concurrent.locks.*;

public class BrokenLock {
    private int count = 0;
    private final Lock lock = new ReentrantLock();

    public void increment() {
        lock.lock();
        count++;
        lock.unlock(); // ❌ BUG: not inside finally block
    }
}
```

**Error produced:** No compile error. At runtime, if `count++` throws any exception, `lock.unlock()` is never reached. The lock is held forever, and every thread waiting on it is permanently blocked — a **deadlock**.

**Fix:**
```java
lock.lock();
try {
    count++;
} finally {
    lock.unlock(); // ✅ Guaranteed to execute regardless of exceptions
}
```

#### `synchronized` vs `ReentrantLock` — Reference Table

| Feature | `synchronized` | `ReentrantLock` |
|---|---|---|
| Syntax | Keyword — implicit | Explicit `lock()`/`unlock()` |
| Try without blocking | ❌ No | ✅ `tryLock()` |
| Interruptible acquisition | ❌ No | ✅ `lockInterruptibly()` |
| Fairness policy | ❌ No | ✅ `new ReentrantLock(true)` |
| Auto-release | ✅ Yes | ❌ Manual |
| Condition variables | Limited | ✅ `newCondition()` |

#### Key Takeaways

- Race conditions occur when multiple threads read-modify-write shared state without coordination.
- `synchronized` is simpler and sufficient for most use cases; `ReentrantLock` gives additional control.
- Always place `lock.unlock()` in a `finally` block — without it, any exception causes a permanent deadlock.
- A thread waiting for a `synchronized` lock is in `BLOCKED` state — not `WAITING`.

#### MCQ Review

**Q1. Two threads call a `synchronized` method simultaneously. What happens?**

- A) Both execute simultaneously — ❌ Incorrect. That defeats synchronization.
- B) One executes while the other waits in `BLOCKED` state — ✅ **Correct.**
- C) One executes while the other is `WAITING` — ❌ Incorrect. `WAITING` is for `wait()`/`join()`.
- D) `ConcurrentModificationException` is thrown — ❌ Incorrect. No such exception here.

---

**Q2. Primary advantage of `ReentrantLock` over `synchronized`?**

- A) Always faster — ❌ Incorrect. No guaranteed speed advantage.
- B) Does not require `finally` — ❌ Incorrect. It absolutely requires `finally`.
- C) Provides `tryLock()`, fairness, and interruptible acquisition — ✅ **Correct.**
- D) `synchronized` was deprecated in Java 8 — ❌ Incorrect.

---

**Q3. You call `lock.lock()` twice from the same thread without unlocking. What happens?**

- A) Exception thrown — ❌ Incorrect.
- B) Thread deadlocks with itself — ❌ Incorrect. `ReentrantLock` is specifically reentrant.
- C) Lock acquired twice — same thread can re-enter, but must `unlock()` the same number of times — ✅ **Correct.**
- D) Second call is ignored — ❌ Incorrect.

---

### 2.7 Concurrent Collections

#### Concept Explained

Standard Java collections (`ArrayList`, `HashMap`, `HashSet`) are not thread-safe. Concurrent access without synchronization leads to data corruption, lost updates, and `ConcurrentModificationException`. Wrapping with `Collections.synchronizedList()` helps but is coarse — it locks the entire collection on every operation, hurting performance.

The `java.util.concurrent` package provides collections designed from the ground up for safe, high-performance concurrent access. They use fine-grained locking, copy-on-write strategies, or lock-free algorithms rather than a single global lock.

#### Syntax Rules

1. `ConcurrentHashMap` — use `merge()`, `compute()`, `computeIfAbsent()` for atomic read-modify-write. Plain `put()`/`get()` are thread-safe but not atomic composites.
2. `CopyOnWriteArrayList` — every write creates a copy of the internal array. Iteration is always safe — it works on a snapshot. Never reflects writes made after iteration began.
3. `BlockingQueue.put(item)` — blocks if the queue is full.
4. `BlockingQueue.take()` — blocks if the queue is empty.
5. Always handle `InterruptedException` from `put()` and `take()`.

#### Code Example (Working)

```java
import java.util.concurrent.*;
import java.util.concurrent.CopyOnWriteArrayList;

// ConcurrentHashMap
public class ConcurrentMapDemo {
    public static void main(String[] args) throws InterruptedException {

        ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
        map.put("score", 0);

        Runnable task = () -> {
            map.merge("score", 1, Integer::sum); // Atomically adds 1 to "score"
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);
        t1.start(); t2.start();
        t1.join();  t2.join();

        System.out.println("Score: " + map.get("score")); // Score: 2
    }
}

// CopyOnWriteArrayList
public class CopyOnWriteDemo {
    public static void main(String[] args) {

        CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();
        list.add("A");
        list.add("B");
        list.add("C");

        for (String item : list) {
            list.add("X"); // ✅ No ConcurrentModificationException
            System.out.println(item); // Prints A, B, C — not the added X's
        }

        System.out.println("Final size: " + list.size()); // 6
    }
}

// BlockingQueue — Producer/Consumer
public class BlockingQueueDemo {
    public static void main(String[] args) {

        BlockingQueue<Integer> queue = new LinkedBlockingQueue<>(3);

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    queue.put(i);  // Blocks if queue is FULL
                    System.out.println("Produced: " + i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    int val = queue.take(); // Blocks if queue is EMPTY
                    System.out.println("Consumed: " + val);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
    }
}
```

#### Code Example (Broken)

```java
import java.util.*;

public class BrokenCollection {
    public static void main(String[] args) throws InterruptedException {

        List<Integer> list = new ArrayList<>(); // ❌ Not thread-safe

        Runnable addTask = () -> {
            for (int i = 0; i < 1000; i++) {
                list.add(i);
            }
        };

        Thread t1 = new Thread(addTask);
        Thread t2 = new Thread(addTask);
        t1.start(); t2.start();
        t1.join();  t2.join();

        System.out.println("Size: " + list.size()); // ❌ Unpredictable — not 2000
    }
}
```

**Error produced:** Unpredictable at runtime. Possible outcomes: wrong size, `null` entries, or `ArrayIndexOutOfBoundsException`. Non-deterministic — may vary across runs.

**Why:** `ArrayList` is not thread-safe. Two threads calling `add()` simultaneously can corrupt the internal array. Fix: use `CopyOnWriteArrayList` or `Collections.synchronizedList(new ArrayList<>())`.

#### Concurrent Collections — Reference Table

| Collection | Write Behavior | Iteration Behavior | Best For |
|---|---|---|---|
| `ConcurrentHashMap` | Fine-grained segment locks | Weakly consistent | High-frequency reads and writes |
| `CopyOnWriteArrayList` | Copies entire array | Snapshot — always safe | Frequent reads, rare writes |
| `LinkedBlockingQueue` | Separate head/tail locks | Weakly consistent | Producer-consumer pipelines |

#### Key Takeaways

- Never use `ArrayList` or `HashMap` across threads without synchronization.
- `CopyOnWriteArrayList` iterators are always safe but reflect only the state at iteration start.
- `BlockingQueue` provides natural back-pressure — `put()` and `take()` block rather than fail.
- `ConcurrentHashMap.merge()` and `compute()` are atomic — use them instead of manual get-then-put.

#### MCQ Review

**Q1. Why doesn't `CopyOnWriteArrayList` throw `ConcurrentModificationException` during iteration?**

- A) Uses `synchronized` internally during iteration — ❌ Incorrect.
- B) The iterator works on a snapshot taken at iteration start — ✅ **Correct.**
- C) Locks the entire list for the duration of iteration — ❌ Incorrect.
- D) Ignores all writes during iteration — ❌ Incorrect. Writes succeed; the iterator just doesn't see them.

---

**Q2. `LinkedBlockingQueue` capacity is 5, currently full. Producer calls `put(item)`. What happens?**

- A) Item is silently dropped — ❌ Incorrect.
- B) `IllegalStateException` thrown — ❌ Incorrect. That is `add()`, not `put()`.
- C) Producer blocks until a consumer removes an item — ✅ **Correct.**
- D) Queue auto-expands — ❌ Incorrect. It is bounded.

---

**Q3. 50 threads, frequent reads and writes to a map. Best choice?**

- A) `Collections.synchronizedMap()` — ❌ Incorrect. Single lock on every operation = bottleneck.
- B) `CopyOnWriteArrayList` — ❌ Incorrect. Not a map.
- C) `Hashtable` — ❌ Incorrect. Same single-lock problem as `synchronizedMap`.
- D) `ConcurrentHashMap` — ✅ **Correct.** Fine-grained locking scales well under concurrent access.

---

### 2.8 Parallel Stream Handling

#### Concept Explained

Java Streams (introduced in Java 8) process collections in a declarative, pipeline style. By default they are sequential — one element at a time on a single thread. A **parallel stream** splits the data into chunks and processes them simultaneously across multiple threads using the **Fork/Join framework** under the hood.

Parallel streams are not a free performance boost. They introduce overhead for splitting, thread coordination, and merging results. They are best suited for large datasets with CPU-bound, stateless operations. Used incorrectly — especially with shared mutable state — they produce race conditions, corrupted results, or perform worse than sequential streams.

#### Syntax Rules

1. `collection.parallelStream()` — creates a parallel stream directly.
2. `stream.parallel()` — converts an existing sequential stream to parallel.
3. **Safe operations:** stateless `map()`, `filter()`, `reduce()`, `count()`, `sum()`, `collect()`.
4. **Unsafe:** mutating external shared state (e.g. adding to an `ArrayList`) inside `forEach()`.
5. Always use `collect(Collectors.toList())` to gather results — never mutate an external list.
6. Parallel streams use `ForkJoinPool.commonPool()` by default — shared across the entire application.

#### Code Example (Working)

```java
import java.util.*;
import java.util.stream.*;

public class ParallelStreamDemo {
    public static void main(String[] args) {

        List<Integer> numbers = List.of(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // Using parallelStream()
        int sum = numbers.parallelStream()
                         .filter(n -> n % 2 == 0)
                         .mapToInt(Integer::intValue)
                         .sum();

        System.out.println("Sum of evens: " + sum); // 30

        // Safe collect — thread-safe result gathering
        List<Integer> evens = numbers.parallelStream()
                                     .filter(n -> n % 2 == 0)
                                     .collect(Collectors.toList()); // ✅ Safe

        System.out.println("Evens: " + evens);
    }
}
```

#### Code Example (Broken)

```java
import java.util.*;
import java.util.stream.*;

public class BrokenParallelStream {
    public static void main(String[] args) {

        List<Integer> numbers = new ArrayList<>();
        for (int i = 1; i <= 1000; i++) numbers.add(i);

        List<Integer> results = new ArrayList<>(); // ❌ Not thread-safe

        numbers.parallelStream()
               .filter(n -> n % 2 == 0)
               .forEach(n -> results.add(n)); // ❌ BUG: race condition

        System.out.println("Size: " + results.size()); // Unpredictable — not 500
    }
}
```

**Error produced:** Non-deterministic. Possible outcomes: wrong size, `null` entries, `ArrayIndexOutOfBoundsException`. Results vary across runs.

**Why:** `ArrayList` is not thread-safe. Multiple threads calling `add()` simultaneously inside `forEach()` causes corruption. Fix: use `collect()`.

```java
List<Integer> results = numbers.parallelStream()
                               .filter(n -> n % 2 == 0)
                               .collect(Collectors.toList()); // ✅ Thread-safe
```

#### When to Use vs Avoid Parallel Streams

| Situation | Use Parallel? |
|---|---|
| Large dataset (100k+ elements) | ✅ Yes |
| Small dataset (< 1000 elements) | ❌ No — overhead exceeds benefit |
| Stateless operations (`map`, `filter`) | ✅ Safe |
| Stateful operations (`sorted`, `distinct`) | ⚠️ Use with caution |
| Writing to shared mutable state | ❌ Never |
| IO-bound tasks | ❌ No — use `ExecutorService` instead |
| CPU-bound computation | ✅ Good fit |

#### Key Takeaways

- Parallel streams split work using the Fork/Join framework and `ForkJoinPool.commonPool()`.
- Never mutate external state inside a parallel stream — use `collect()` instead.
- Small datasets or IO-bound work are often slower with parallel streams than sequential.
- The common pool is shared — heavy parallel stream use in one part of an app can starve another.

#### MCQ Review

**Q1. Which operation is safe in a parallel stream?**

- A) Adding to an external `ArrayList` inside `forEach()` — ❌ Incorrect. Race condition.
- B) Using `collect(Collectors.toList())` — ✅ **Correct.** Collector handles thread-safe merging.
- C) Incrementing a shared `int` counter inside `forEach()` — ❌ Incorrect. Not atomic.
- D) Writing to a shared `HashMap` inside `forEach()` — ❌ Incorrect. Not thread-safe.

---

**Q2. List of 500 integers, want their sum. Which is appropriate?**

- A) Always use `parallelStream()` — ❌ Incorrect. Not always faster.
- B) `parallelStream()` — 500 elements justifies overhead — ❌ Incorrect. Too small.
- C) `stream()` — dataset too small for parallel overhead — ✅ **Correct.**
- D) `parallelStream()` only if sorted first — ❌ Incorrect. Sorting is irrelevant here.

---

**Q3. What underlying framework do parallel streams use?**

- A) `ExecutorService` with fixed thread pool — ❌ Incorrect.
- B) `Thread` and `Runnable` directly — ❌ Incorrect.
- C) Fork/Join framework with `ForkJoinPool.commonPool()` — ✅ **Correct.**
- D) `ScheduledExecutorService` — ❌ Incorrect.

---

## 3. Important APIs & Methods

---

### `java.lang.Runnable`
- **Purpose:** Represents a task with no return value and no checked exception. Used with `Thread` or `ExecutorService`.
- **Usage Example:**
  ```java
  Runnable r = () -> System.out.println("Running");
  new Thread(r).start();
  ```
- **Common Pitfall:** Calling `thread.run()` instead of `thread.start()` — no new thread is created.

---

### `java.util.concurrent.Callable<V>`
- **Purpose:** Represents a task that returns a value and can throw a checked exception. Used with `ExecutorService`.
- **Usage Example:**
  ```java
  Callable<Integer> c = () -> 42;
  Future<Integer> f = executor.submit(c);
  ```
- **Common Pitfall:** Passing `Callable` to `new Thread()` — compile error. Must use `ExecutorService`.

---

### `java.lang.Thread`
- **Purpose:** Represents a thread of execution. Core class for concurrency in Java.
- **Usage Example:**
  ```java
  Thread t = new Thread(() -> System.out.println("Hi"));
  t.start();
  System.out.println(t.getState());
  ```
- **Common Pitfall:** Calling `start()` on a terminated thread — throws `IllegalThreadStateException`.

---

### `java.util.concurrent.Future<V>`
- **Purpose:** Holds the result of an async computation. Allows blocking retrieval and cancellation.
- **Usage Example:**
  ```java
  Future<String> f = executor.submit(() -> "result");
  String val = f.get(); // Blocks until done
  ```
- **Common Pitfall:** Calling `f.get()` on the main thread without a timeout — can block indefinitely.

---

### `java.util.concurrent.ExecutorService`
- **Purpose:** Managed thread environment for submitting tasks. Abstracts thread lifecycle.
- **Usage Example:**
  ```java
  ExecutorService es = Executors.newFixedThreadPool(4);
  es.submit(() -> "task");
  es.shutdown();
  ```
- **Common Pitfall:** Forgetting to call `shutdown()` — non-daemon threads keep the JVM alive.

---

### `java.util.concurrent.Executors`
- **Purpose:** Factory class for creating `ExecutorService` instances.
- **Usage Example:**
  ```java
  ExecutorService fixed   = Executors.newFixedThreadPool(4);
  ExecutorService cached  = Executors.newCachedThreadPool();
  ExecutorService single  = Executors.newSingleThreadExecutor();
  ScheduledExecutorService sched = Executors.newScheduledThreadPool(2);
  ```
- **Common Pitfall:** Using `newCachedThreadPool()` for long-running tasks — can exhaust system threads.

---

### `java.util.concurrent.locks.ReentrantLock`
- **Purpose:** Explicit lock with features beyond `synchronized`: `tryLock()`, fairness, `lockInterruptibly()`.
- **Usage Example:**
  ```java
  Lock lock = new ReentrantLock();
  lock.lock();
  try { /* critical section */ } finally { lock.unlock(); }
  ```
- **Common Pitfall:** Not placing `unlock()` in `finally` — exceptions cause permanent lock hold and deadlock.

---

### `java.util.concurrent.ConcurrentHashMap<K,V>`
- **Purpose:** Thread-safe map with fine-grained locking. High-performance for concurrent read/write.
- **Usage Example:**
  ```java
  ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();
  map.merge("key", 1, Integer::sum);
  ```
- **Common Pitfall:** Using `get()` then `put()` as a composite — not atomic. Use `merge()` or `compute()`.

---

### `java.util.concurrent.CopyOnWriteArrayList<E>`
- **Purpose:** Thread-safe list. Writes copy the array. Iterators work on a snapshot — never throw `ConcurrentModificationException`.
- **Usage Example:**
  ```java
  CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();
  list.add("A");
  for (String s : list) { list.add("B"); } // Safe
  ```
- **Common Pitfall:** Using for write-heavy workloads — every write copies the entire array, making it expensive.

---

### `java.util.concurrent.BlockingQueue<E>`
- **Purpose:** Queue that blocks on `put()` when full and on `take()` when empty. Ideal for producer-consumer patterns.
- **Usage Example:**
  ```java
  BlockingQueue<Integer> q = new LinkedBlockingQueue<>(10);
  q.put(1);        // Blocks if full
  int val = q.take(); // Blocks if empty
  ```
- **Common Pitfall:** Swallowing `InterruptedException` from `put()`/`take()` without restoring the interrupt flag.

---

### `java.util.stream.Stream#parallel()` / `Collection#parallelStream()`
- **Purpose:** Converts a stream to use the Fork/Join framework for parallel processing.
- **Usage Example:**
  ```java
  List<Integer> result = list.parallelStream()
                             .filter(n -> n > 10)
                             .collect(Collectors.toList());
  ```
- **Common Pitfall:** Mutating shared state inside `forEach()` — causes race conditions. Always use `collect()`.

---

### ⚠️ `java.util.concurrent.CountDownLatch` — Not covered in session — included for completeness
- **Purpose:** Allows one or more threads to wait until a set of operations in other threads completes. Initialized with a count; threads call `await()` to block; other threads call `countDown()` to decrement.
- **Usage Example:**
  ```java
  CountDownLatch latch = new CountDownLatch(3);
  executor.submit(() -> { doWork(); latch.countDown(); });
  latch.await(); // Blocks until count reaches 0
  ```
- **Common Pitfall:** `CountDownLatch` cannot be reset — single use only.

---

### ⚠️ `java.util.concurrent.CyclicBarrier` — Not covered in session — included for completeness
- **Purpose:** Makes a set of threads wait at a barrier point until all have arrived, then releases all simultaneously. Unlike `CountDownLatch`, it is reusable.
- **Usage Example:**
  ```java
  CyclicBarrier barrier = new CyclicBarrier(3, () -> System.out.println("All arrived"));
  barrier.await(); // Each thread calls this; all proceed together once 3 have arrived
  ```
- **Common Pitfall:** Forgetting to handle `BrokenBarrierException` — thrown if a thread is interrupted while waiting.

---

### ⚠️ `java.util.concurrent.Semaphore` — Not covered in session — included for completeness
- **Purpose:** Controls access to a shared resource by maintaining a set of permits. Useful for rate-limiting or limiting concurrent access to a resource pool.
- **Usage Example:**
  ```java
  Semaphore semaphore = new Semaphore(3); // 3 threads allowed simultaneously
  semaphore.acquire();
  try { /* use resource */ } finally { semaphore.release(); }
  ```
- **Common Pitfall:** Not calling `release()` in a `finally` block — permits are never returned, eventually blocking all threads.

---

### ⚠️ `java.util.concurrent.atomic.AtomicInteger` — Not covered in session — included for completeness
- **Purpose:** Provides atomic integer operations without locks. Cheaper than `synchronized` for simple counters.
- **Usage Example:**
  ```java
  AtomicInteger counter = new AtomicInteger(0);
  counter.incrementAndGet(); // Atomic — no lock needed
  ```
- **Common Pitfall:** Using `AtomicInteger` for compound actions (check-then-act) without `compareAndSet()` — still a race condition.

---

### ⚠️ `java.util.concurrent.locks.ReadWriteLock` — Not covered in session — included for completeness
- **Purpose:** Allows multiple concurrent readers or one exclusive writer. Improves performance in read-heavy workloads.
- **Usage Example:**
  ```java
  ReadWriteLock rwLock = new ReentrantReadWriteLock();
  rwLock.readLock().lock();
  try { /* read */ } finally { rwLock.readLock().unlock(); }
  ```
- **Common Pitfall:** Upgrading a read lock to a write lock directly — not supported, causes deadlock.

---

## 4. Common Mistakes & Pitfalls

1. **Calling `thread.run()` instead of `thread.start()`** — No new thread is created. The task runs on the calling thread. No error is thrown — it is a silent logic bug.

2. **Passing `Callable` to `new Thread()`** — Compile error. `Thread` only accepts `Runnable`. Use `ExecutorService.submit()` for `Callable`.

3. **`BLOCKED` vs `WAITING` confusion** — A thread waiting for a monitor lock is `BLOCKED`. A thread waiting for an explicit signal via `wait()` or `join()` is `WAITING`. These are different states with different causes. This distinction appeared in both Thread Lifecycle and Locks questions.

4. **Calling `thread.start()` twice** — Throws `IllegalThreadStateException` at runtime. A `Thread` object is single-use. Create a new instance to rerun the task.

5. **Submitting tasks after `executor.shutdown()`** — Throws `RejectedExecutionException`. All `submit()` calls must precede `shutdown()`.

6. **Not placing `lock.unlock()` in a `finally` block** — If the critical section throws an exception, the lock is held permanently. Every other thread waiting on it blocks forever (deadlock).

7. **`newCachedThreadPool()` with long-running tasks** — Can create an unbounded number of threads under load, exhausting system memory. Use `newFixedThreadPool()` for predictable workloads.

8. **Swallowing `InterruptedException`** — Catching it and doing nothing clears the interrupt flag silently. Always call `Thread.currentThread().interrupt()` in the catch block to restore it.

9. **Mutating external `ArrayList` inside `parallelStream().forEach()`** — `ArrayList` is not thread-safe. Multiple threads writing simultaneously cause data corruption. Always use `collect(Collectors.toList())` to gather results.

10. **Using `CopyOnWriteArrayList` for write-heavy workloads** — Every write creates a full copy of the internal array. Suitable only when reads vastly outnumber writes.

11. **Composite operations on `ConcurrentHashMap` with `get()` then `put()`** — Not atomic. Another thread can modify the value between your read and write. Use `merge()`, `compute()`, or `computeIfAbsent()` for atomic composites.

12. **Using parallel streams for small datasets or IO-bound tasks** — Fork/Join overhead makes parallel streams slower than sequential for small data. IO-bound tasks are better handled by `ExecutorService`.

---

## 5. Quick-Reference Summary Table

| Sub-topic | Core Purpose | Key Syntax / Method | Watch Out For |
|---|---|---|---|
| Runnable | Define a task with no return value | `new Thread(runnable).start()` | Calling `.run()` instead of `.start()` |
| Callable | Define a task that returns a value and can throw | `executor.submit(callable)` → `Future` | Passing to `new Thread()` — compile error |
| Thread Lifecycle | Understand thread states from creation to termination | `thread.getState()`, `Thread.State` enum | `BLOCKED` (lock) vs `WAITING` (signal) |
| Executor Services | Managed task submission and execution | `execute()`, `submit()`, `shutdown()` | Submitting after `shutdown()` — `RejectedExecutionException` |
| Thread Pools | Reusable worker threads for scalable concurrency | `Executors.newFixedThreadPool(n)` | `newCachedThreadPool()` with long-running tasks |
| Locks | Protect shared state from concurrent modification | `synchronized`, `lock.lock()`/`unlock()` | `unlock()` not in `finally` → deadlock |
| Concurrent Collections | Thread-safe data structures | `ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue` | `get()`+`put()` on `ConcurrentHashMap` not atomic |
| Parallel Streams | Process large datasets concurrently | `.parallelStream()`, `collect()` | Mutating external state inside `forEach()` |

---

## 6. Revision Checklist

Use this before an exam or interview to self-assess.

### Runnable
- [ ] I can explain what `Runnable` is and why it exists
- [ ] I know the exact method signature of `run()`
- [ ] I understand the difference between `thread.start()` and `thread.run()`
- [ ] I can write a `Runnable` using both a named class and a lambda

### Callable
- [ ] I can explain how `Callable` differs from `Runnable`
- [ ] I know the exact method signature of `call()`
- [ ] I know that `Callable` must be submitted to `ExecutorService`, not `new Thread()`
- [ ] I understand what `Future` is and how `future.get()` behaves
- [ ] I know that `future.get()` throws `ExecutionException` if the task failed

### Thread Lifecycle
- [ ] I can name all 6 thread states and what causes each
- [ ] I can distinguish `BLOCKED` (waiting for a lock) from `WAITING` (waiting for a signal)
- [ ] I know which methods cause which state transitions (`sleep`, `wait`, `join`)
- [ ] I know that calling `start()` on a terminated thread throws `IllegalThreadStateException`

### Executor Services
- [ ] I know the difference between `execute()` and `submit()`
- [ ] I understand the recommended shutdown pattern (`shutdown()` + `awaitTermination()`)
- [ ] I know what happens when you submit a task after `shutdown()`
- [ ] I can explain why `ExecutorService` is preferred over manual `new Thread()`

### Thread Pools
- [ ] I know the 4 main pool types and when to use each
- [ ] I understand why `newCachedThreadPool()` can be dangerous
- [ ] I know how to handle `InterruptedException` correctly with `Thread.currentThread().interrupt()`
- [ ] I understand that thread pools reuse threads rather than creating new ones

### Locks
- [ ] I know when to use `synchronized` vs `ReentrantLock`
- [ ] I can write a correct `ReentrantLock` pattern with `try`/`finally`
- [ ] I understand what a deadlock is and how failing to unlock causes one
- [ ] I know what `tryLock()` does and when it is useful
- [ ] I understand what fairness means in `new ReentrantLock(true)`
- [ ] I know that `ReentrantLock` is reentrant — same thread can lock multiple times

### Concurrent Collections
- [ ] I can explain why `ArrayList` and `HashMap` are not thread-safe
- [ ] I know when to use `ConcurrentHashMap` vs `Collections.synchronizedMap()`
- [ ] I know why `CopyOnWriteArrayList` is safe to iterate concurrently
- [ ] I understand the blocking behavior of `BlockingQueue.put()` and `take()`
- [ ] I know to use `merge()` or `compute()` for atomic operations on `ConcurrentHashMap`

### Parallel Streams
- [ ] I can convert a stream to parallel with `parallelStream()` or `.parallel()`
- [ ] I know that parallel streams use the Fork/Join framework
- [ ] I know that mutating external state in `forEach()` is unsafe
- [ ] I always use `collect()` to safely gather results from a parallel stream
- [ ] I understand when parallel streams hurt rather than help performance

---

*End of document — Java Concurrency & Multithreading*
