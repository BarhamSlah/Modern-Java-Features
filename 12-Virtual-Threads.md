# Virtual Threads

<small>🟢 LEARN LATER — Concurrency</small>

## 1. What Are Virtual Threads?

**Virtual threads are lightweight threads that help Java handle many tasks that spend time waiting.**

A backend often waits for things outside the CPU, such as:

- A database response.
- An HTTP response from another service.
- Reading or writing a file.

Virtual threads make it cheaper to have many tasks waiting at the same time.

## 2. Why Are They Useful?

Imagine your application is handling many user requests.

Many requests may be waiting for a database or another service. Virtual threads can help handle this kind of workload without needing one expensive operating-system thread for every task.

## 3. Simple Example

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    executor.submit(() -> loadAccount(1001));
    executor.submit(() -> loadAccount(1002));
}
```

This creates a virtual thread for each submitted task.

The example assumes that `loadAccount()` is a method in your application.

## 4. Virtual Threads vs Platform Threads

- **Platform thread:** uses an operating-system thread.
- **Virtual thread:** is managed by the Java runtime and is much cheaper to create in large numbers.

The important point: virtual threads are especially useful for tasks that spend time waiting.

## 5. What Virtual Threads Do NOT Do

- They do not automatically make CPU-heavy calculations faster.
- They do not give a database unlimited connections.
- They do not remove the need to limit access to resources.

For example, your application may still need a database connection pool because the database has a limited number of connections.

## Remember

- Virtual threads are lightweight Java threads.
- They are useful when many tasks spend time waiting.
- They do not make every kind of work faster.
- Learn them after you understand basic concurrency.

**Available as a permanent feature since:** Java 21.

## Learn Later

When you study concurrency, learn how virtual threads work with executors, database connections, and other limited resources. You do not need those details now.
