# Switch Expressions

## What is a Switch Expression?

A **switch expression returns a value**.

A traditional switch is commonly used to run statements. A switch expression lets you assign the selected result directly to a variable.

## Example — Get a label for an account status

```java
enum AccountStatus {
    ACTIVE, BLOCKED, CLOSED
}
```

Modern switch expression:

```java
String message = switch (status) {
    case ACTIVE -> "Account is active";
    case BLOCKED -> "Account is blocked";
    case CLOSED -> "Account is closed";
};
```

The selected branch gives a value to `message`.

## Traditional switch vs switch expression

Traditional style:

```java
String message;

switch (status) {
    case ACTIVE:
        message = "Account is active";
        break;
    case BLOCKED:
        message = "Account is blocked";
        break;
    case CLOSED:
        message = "Account is closed";
        break;
    default:
        message = "Unknown";
}
```

Modern style:

```java
String message = switch (status) {
    case ACTIVE -> "Account is active";
    case BLOCKED -> "Account is blocked";
    case CLOSED -> "Account is closed";
};
```

The modern version is shorter and does not need `break`.

## What if a case needs multiple statements?

Use a block and `yield` to return the value:

```java
String message = switch (status) {
    case ACTIVE -> {
        System.out.println("Checking account");
        yield "Account is active";
    }
    case BLOCKED -> "Account is blocked";
    case CLOSED -> "Account is closed";
};
```

## Why is it useful?

It reduces repeated assignments and prevents accidental fall-through between arrow cases.

When switching over an enum, Java can check that all enum values are handled. This helps you notice when a new status is added.

## Remember

- A switch expression returns a value.
- Use `->` for the modern case style.
- Use `yield` when a case block must return a value.
- You do not need `break` with arrow cases.

**Priority: 🟡 SHOULD KNOW** — It makes everyday Java code cleaner.

**Available as a permanent feature since:** Java 14.
