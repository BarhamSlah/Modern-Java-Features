# CompletableFuture

## What is CompletableFuture?

A **CompletableFuture represents a result that may become available later**.

It lets you start work without waiting for the result immediately, then describe what should happen when the result is ready.

## Example — Process an account name

```java
CompletableFuture<String> result =
        CompletableFuture.supplyAsync(() -> loadAccountName(1001))
                .thenApply(String::toUpperCase)
                .exceptionally(error -> "Account unavailable");
```

Read the steps:

1. `supplyAsync()` starts a task that will provide a value.
2. `thenApply()` transforms the value when it is ready.
3. `exceptionally()` provides a fallback when the earlier work fails.

Here, `loadAccountName()` represents a method that loads an account name.

## Useful methods

| Method | Purpose |
|---|---|
| `supplyAsync()` | Starts a task that returns a value |
| `runAsync()` | Starts a task that returns no value |
| `thenApply()` | Transforms a completed result |
| `thenCompose()` | Starts another asynchronous operation using the result |
| `thenCombine()` | Combines results from two independent futures |
| `exceptionally()` | Handles a failure with a fallback result |

## Why is it useful?

A backend may need to perform independent operations, such as loading information from different services. CompletableFuture provides a way to coordinate those results.

## CompletableFuture is not the same as a thread

CompletableFuture represents the future result and provides methods to coordinate work. The work itself runs using an executor.

By default, some async methods use Java's common ForkJoinPool. For blocking tasks, think carefully about which executor should run the work.

## Common mistakes

- Do not call `get()` or `join()` immediately after starting work if your goal is to avoid waiting.
- Do not assume every async method automatically makes an application faster.
- Handle failures instead of silently losing them.
- Do not use asynchronous code when a simple direct call is clearer.

## Remember

- It represents a result that will be available later.
- Chain dependent actions with methods such as `thenApply()` and `thenCompose()`.
- Choose the executor carefully, especially for blocking operations.

**Priority: 🟢 LATER** — Learn the basic idea now; deeper use becomes more useful when building backend services.

**Available since:** Java 8.
