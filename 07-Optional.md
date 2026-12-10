# Optional

<small>🔴 MUST KNOW</small>

## 1. What Is Optional?

**Optional is an object that may contain a value, or it may be empty.**

It is useful when a method may not find what you are looking for.

## 2. Why Do We Need It?

Imagine searching for an account by its number.

- The account may exist.
- The account may not exist.

Without Optional, a method may return `null` when nothing is found. The caller must remember to check for `null`.

Optional makes it clear that the result may be empty.

## 3. Simple Example — Find an Account

Imagine we have a list called `accounts`. We can search it like this:

```java
Optional<Account> result = accounts.stream()
        .filter(account -> account.number().equals("1001"))
        .findFirst();
```

The result is an `Optional<Account>` because the account may or may not be found.

## 4. What If the Account Is Not Found?

If we need an account and want an error when it is missing, we can use `orElseThrow()`:

```java
Account account = result.orElseThrow(
        () -> new IllegalArgumentException("Account not found")
);
```

- If the account exists, we get it.
- If the Optional is empty, Java throws the exception.

## 5. Useful Methods to Know

- `isPresent()` — checks whether a value exists.
- `ifPresent(...)` — runs code when a value exists.
- `orElse(value)` — gives a fallback value when empty.
- `orElseThrow(...)` — throws an exception when empty.
- `map(...)` — changes the value when it exists.

Start with `orElseThrow()` and `ifPresent()`. Learn the others when you need them.

## Remember

- Optional may contain a value or be empty.
- It is useful when a search may find nothing.
- Use methods such as `orElseThrow()` to handle an empty result.
- Do not call `get()` without first checking that a value exists.

**Available since:** Java 8.

## Learn Later — orElse vs orElseGet

Both can provide a fallback value.

- `orElse(value)` evaluates the fallback before the call.
- `orElseGet(supplier)` creates the fallback only if the Optional is empty.

This difference matters when creating the fallback takes extra work. You can learn it after the basic Optional methods.
