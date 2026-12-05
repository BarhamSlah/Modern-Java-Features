# Functional Interfaces

## What is a Functional Interface?

A **functional interface is an interface with exactly one abstract method**.

That one method gives Java a clear target for a lambda expression.

```java
@FunctionalInterface
interface AccountRule {
    boolean isAllowed(Account account);
}
```

The interface says: "Give me an Account, and I must get a boolean answer."

## Why is it useful?

Without functional interfaces, you often need to create a separate class or an anonymous class just to pass one small piece of behaviour.

A functional interface lets you pass that behaviour as a value using a lambda.

## Example — Check an account

```java
record Account(String owner, boolean blocked) {
}

AccountRule rule = account -> !account.blocked();

Account account = new Account("Barham", false);

System.out.println(rule.isAllowed(account)); // true
```

The lambda provides the implementation of `isAllowed()`.

## Built-in functional interfaces you should know

Java already provides common ones in `java.util.function`.

| Interface | What it does | Example |
|---|---|---|
| `Predicate<T>` | Takes a value and returns true/false | Is this account blocked? |
| `Function<T, R>` | Takes a value and returns another value | Convert Account to account name |
| `Consumer<T>` | Takes a value and returns nothing | Print an account |
| `Supplier<T>` | Takes no value and supplies a result | Create or provide a value |

Example:

```java
Predicate<Account> isBlocked = account -> account.blocked();
```

## What does @FunctionalInterface do?

It tells the compiler that the interface is intended to have one abstract method. If you accidentally add another abstract method, the compiler reports an error.

Default and static methods are allowed because they are not additional abstract methods.

## Remember

- One abstract method is the key rule.
- A lambda can provide the implementation.
- Learn `Predicate`, `Function`, `Consumer`, and `Supplier` first.
- Do not create a custom interface when a standard Java interface already fits.

**Priority: 🔴 MUST KNOW** — This is the foundation for understanding lambdas, streams, and many Java APIs.

**Available since:** Java 8.
