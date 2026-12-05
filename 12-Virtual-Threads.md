# Virtual Threads

## What are Virtual Threads?

**Virtual threads are lightweight Java threads designed to make applications handle many waiting tasks more easily.**

A traditional platform thread uses an operating-system thread. A virtual thread is managed by the Java runtime and can be much cheaper to create for tasks that spend time waiting.

## Why are they useful?

A backend often waits for work outside the CPU, such as:

- A database query.
- An HTTP request to another service.
- Reading or writing data.

With many waiting tasks, platform threads can become an expensive resource.

Virtual threads let you keep a straightforward, thread-per-task style while supporting many concurrent tasks.

## Example

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {

    Future<String> profile =
            executor.submit(() -> loadProfile(1001));

    Future<String> balance =
            executor.submit(() -> loadBalance(1001));

    System.out.println(profile.get());
    System.out.println(balance.get());
}
```

The two tasks can run concurrently. Each submitted task gets its own virtual thread.

The methods `loadProfile()` and `loadBalance()` represent operations that may wait for external resources.

## Virtual Threads vs Platform Threads

| Platform threads | Virtual threads |
|---|---|
| Directly backed by OS threads | Managed by the Java runtime |
| More expensive to create in large numbers | Lightweight to create in large numbers |
| Useful for many kinds of work | Especially useful for tasks that spend time waiting |

## Important: What virtual threads do NOT do

- They do not make CPU-heavy calculations faster by themselves.
- They do not make a database accept unlimited connections.
- They do not remove the need to control access to limited resources.

For example, your application may still need a connection pool because the database has a limited number of connections.

## Should I use a thread pool for virtual threads?

Usually, do not pool virtual threads to limit their number. Create a virtual thread per task, and use a separate limit such as a semaphore or connection pool when a resource must be protected.

## Remember

- Virtual threads are lightweight threads for high-concurrency workloads.
- They are most helpful when tasks spend time waiting.
- They do not replace good database and resource limits.
- Keep CPU-heavy work and resource limits in mind.

**Priority: 🟢 LATER** — Important for modern backend development, but learn it after you understand basic concurrency.

**Available as a permanent feature since:** Java 21.
