# Optional

## What is Optional?

**Optional is a container that may contain a value or may be empty.**

It makes the possibility of a missing result clear in the method's return type.

## Why is it useful?

Imagine searching for an account by its number. The account may exist, or it may not.

A method that returns `Account` can return `null`, but the caller must remember to check it.

A method that returns `Optional<Account>` makes the possibility of no result visible.

## Example — Find an account

```java
Optional<Account> findAccount(String accountNumber) {
    return accounts.stream()
            .filter(account -> account.number().equals(accountNumber))
            .findFirst();
}
```

Use the result:

```java
Account account = findAccount("1001")
        .orElseThrow(() ->
                new IllegalArgumentException("Account not found"));
```

If an account is found, you get it. Otherwise, an exception is thrown.

## Useful methods

| Method | Meaning |
|---|---|
| `isPresent()` | Checks whether a value exists |
| `ifPresent(...)` | Runs an action when a value exists |
| `orElse(value)` | Uses a fallback value when empty |
| `orElseGet(...)` | Creates the fallback only when empty |
| `orElseThrow(...)` | Throws an exception when empty |
| `map(...)` | Transforms the value if present |

## orElse vs orElseGet

- `orElse(value)` evaluates the fallback value before the call.
- `orElseGet(supplier)` calls the supplier only when the Optional is empty.

Use `orElseGet()` when creating the fallback is expensive or has side effects.

## Common mistakes

- Do not call `get()` without checking. It can throw when the Optional is empty.
- Optional is mainly intended for return values.
- Do not replace every nullable field or method parameter with Optional.
- If a method returns a collection, an empty List is usually clearer than `Optional<List<...>>`.

## Remember

- Optional represents a result that may be missing.
- Prefer clear methods such as `orElseThrow()` or `ifPresent()`.
- It helps callers handle missing values deliberately.

**Priority: 🔴 MUST KNOW** — Useful for safe method results and repository lookups.

**Available since:** Java 8.
