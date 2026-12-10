# Switch Expressions

<small>🟡 SHOULD KNOW</small>

## 1. What Is a Switch Expression?

A **switch expression is a switch that gives us a value**.

A traditional switch usually runs statements. A switch expression lets us get a result directly and store it in a variable.

## 2. Simple Example — Account Status

Imagine we have this enum:

```java
enum AccountStatus {
    ACTIVE, BLOCKED, CLOSED
}
```

We want a message based on the account status:

```java
String message = switch (status) {
    case ACTIVE -> "Account is active";
    case BLOCKED -> "Account is blocked";
    case CLOSED -> "Account is closed";
};
```

The selected case gives its text to the `message` variable.

## 3. Switch Statement vs Switch Expression

**Traditional switch statement:**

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

**Switch expression:**

```java
String message = switch (status) {
    case ACTIVE -> "Account is active";
    case BLOCKED -> "Account is blocked";
    case CLOSED -> "Account is closed";
};
```

The modern version is shorter. With arrow cases, you do not need `break`.

## 4. Why Is It Useful?

It makes code shorter when we want to choose and return a value.

When switching over an enum, Java can also check that all enum values are covered.

## Remember

- A switch expression gives you a value.
- Use `->` for the modern case style.
- You do not need `break` with arrow cases.

**Available as a permanent feature since:** Java 14.

## Learn Later — yield

If one case needs several statements before returning a value, use a block and `yield`.

You do not need this for the simple examples above. Learn it when you meet a switch case that needs multiple steps.
