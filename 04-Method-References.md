# Method References

## What is a Method Reference?

A **method reference is a shorter way to write a lambda when the lambda only calls an existing method**.

It reuses a method instead of writing another small expression.

## Example — Get account owner names

Using a lambda:

```java
List<String> owners = accounts.stream()
        .map(account -> account.owner())
        .toList();
```

Using a method reference:

```java
List<String> owners = accounts.stream()
        .map(Account::owner)
        .toList();
```

Both do the same thing. For each account, Java calls `owner()`.

## Main syntax

```java
ClassName::methodName
```

You may also see:

```java
System.out::println
Integer::parseInt
```

## When should I use it?

Use a method reference when it makes the code easier to read.

| Lambda | Method reference |
|---|---|
| `account -> account.owner()` | `Account::owner` |
| `text -> Integer.parseInt(text)` | `Integer::parseInt` |
| `value -> System.out.println(value)` | `System.out::println` |

## Important difference

A method reference does not create a new method. It points to an existing method that matches the functional interface expected at that place.

Do not force a method reference when the lambda performs extra work:

```java
account -> account.owner().toUpperCase()
```

This is clearer as a lambda because it does more than one direct method call.

## Remember

- Use `::` for a method reference.
- It is a shorter form of some lambdas, not a replacement for every lambda.
- Choose the version that is easier to understand.

**Priority: 🔴 MUST KNOW** — It makes Stream and collection code cleaner.

**Available since:** Java 8.
