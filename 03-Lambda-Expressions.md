# Lambda Expressions

## What is a Lambda Expression?

A **lambda is a short way to provide the implementation of a functional interface**.

Think of it as passing a small piece of behaviour instead of creating a separate class for it.

## Example — Remove blocked accounts

Assume you have a list of accounts:

```java
record Account(String owner, boolean blocked) {
}
```

With a lambda:

```java
accounts.removeIf(account -> account.blocked());
```

For each account, Java checks the condition. If it returns `true`, that account is removed.

The method `removeIf()` expects a rule that receives an account and returns a boolean. That is why a lambda fits here.

## Basic syntax

```java
(parameters) -> expression
```

For example:

```java
account -> account.blocked()
```

- `account` is the input.
- `->` separates the input from the action.
- `account.blocked()` is the result.

For more than one statement, use braces:

```java
account -> {
    System.out.println(account.owner());
    return account.blocked();
}
```

## Why is it useful?

Before lambdas, you often had to write an anonymous class for a small action. A lambda removes that extra structure and keeps the important logic visible.

## When should I use it?

Use lambdas when an API expects a functional interface, for example:

- Sorting with a custom rule.
- Filtering or removing list items.
- Handling an event or task.
- Processing data with Streams.

## Common mistakes

- A lambda does not work with just any interface. The target must be a functional interface.
- Do not make a one-line expression unnecessarily complicated.
- A local variable used inside a lambda must be final or effectively final.

## Remember

- Lambda = a short implementation of one functional method.
- The arrow separates parameters from the behaviour.
- Read the method that receives the lambda to understand what the lambda must return.

**Priority: 🔴 MUST KNOW** — Lambdas appear throughout modern Java and backend code.

**Available since:** Java 8.
