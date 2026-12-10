# CompletableFuture

<small>🟢 LEARN LATER — Concurrency</small>

## 1. What Is CompletableFuture?

A **CompletableFuture represents a result that may become available in the future**.

In simple words, the work may still be running now, and its result will be ready later.

This is useful when an application starts work and does not want to wait at that exact moment.

## 2. A Simple Example

Imagine a method called `loadAccountName()` that loads an account name.

```java
CompletableFuture<String> result =
        CompletableFuture.supplyAsync(() -> loadAccountName(1001));
```

This starts a task that will provide a String result later.

The example assumes that `loadAccountName(1001)` is a method in your application.

## 3. What Can We Do When the Result Is Ready?

We can add another step:

```java
CompletableFuture<String> result =
        CompletableFuture.supplyAsync(() -> loadAccountName(1001))
                .thenApply(String::toUpperCase);
```

Read it like this:

1. `supplyAsync()` starts work that will return a value.
2. `thenApply()` changes the result when it becomes available.
3. `String::toUpperCase` changes the account name to uppercase.

## 4. Why Is It Useful?

A backend may need information from different services. Some operations can happen independently.

CompletableFuture helps us coordinate work and handle results when they become ready.

## 5. Important to Understand

CompletableFuture is **not itself a thread**. It represents the result and gives us methods to work with that result.

Also, asynchronous code does not automatically make every application faster. It adds complexity, so use it when there is a real reason.

## Remember

- CompletableFuture represents a result that may be ready later.
- `supplyAsync()` starts work that returns a value.
- `thenApply()` changes the result when it is ready.
- Learn this topic after you understand basic threads and concurrency.

**Available since:** Java 8.

## Learn Later — More Methods

When you are ready, learn:

- `runAsync()` — starts work that does not return a value.
- `thenCompose()` — connects another asynchronous operation.
- `thenCombine()` — combines two independent results.
- `exceptionally()` — provides a way to handle a failure.
- Executors — control where asynchronous tasks run.

Do not try to learn all these methods at once.
