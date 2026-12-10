# Method References

<small>🔴 MUST KNOW</small>

## 1. What Is a Method Reference?

A **method reference is a shorter way to write a lambda when the lambda only calls an existing method**.

It uses a method that already exists instead of writing the method call again inside a lambda.

## 2. Simple Example

Imagine we have a list of accounts, and each account has an `owner()` method.

Using a lambda:

```java
accounts.stream()
        .map(account -> account.owner())
        .toList();
```

Using a method reference:

```java
accounts.stream()
        .map(Account::owner)
        .toList();
```

Both versions do the same thing: get the owner name from each account.

## 3. What Does :: Mean?

The double colon `::` is the method reference symbol.

A common form is:

```java
ClassName::methodName
```

Examples:

```java
Integer::parseInt
System.out::println
Account::owner
```

## 4. When Should I Use It?

Use a method reference when it makes the code shorter and still easy to understand.

For example:

```java
// Lambda
name -> System.out.println(name)

// Method reference
System.out::println
```

But do not force a method reference when the lambda does extra work:

```java
account -> account.owner().toUpperCase()
```

The lambda is clearer here because it calls a method and then changes the result.

## Remember

- `::` is the method reference symbol.
- A method reference uses an existing method.
- It is a shorter form of some lambdas, not a replacement for every lambda.
- Choose the version that is easier to read.

**Available since:** Java 8.
