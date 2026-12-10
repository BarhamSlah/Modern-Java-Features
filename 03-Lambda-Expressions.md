# Lambda Expressions

<small>🔴 MUST KNOW</small>

## 1. What Is a Lambda Expression?

A **lambda is a shorter way to provide the implementation of a functional interface's one abstract method**.

In simple words, it lets us write what a method should do without creating a separate class.

Before learning lambdas, remember: a functional interface has one abstract method.

## 2. A Simple Example

Here is a functional interface:

```java
@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}
```

It says: give me two numbers, and I must return one integer.

We can provide its implementation with a lambda:

```java
Calculator calculator = (a, b) -> a + b;

int result = calculator.add(10, 5);

System.out.println(result); // 15
```

Read this part:

```java
(a, b) -> a + b
```

- `a, b` are the input values.
- `->` separates the inputs from the work.
- `a + b` is what the lambda does.

Java knows that `a` and `b` are integers because of the `Calculator` method.

## 3. Why Use a Lambda?

Without a lambda, we could create a separate class or an anonymous class to write the method.

A lambda is shorter when we only need a small implementation.

Both versions below do the same job.

**With an anonymous class:**

```java
Calculator calculator = new Calculator() {
    @Override
    public int add(int a, int b) {
        return a + b;
    }
};
```

**With a lambda:**

```java
Calculator calculator = (a, b) -> a + b;
```

The lambda removes the extra code.

## 4. One More Example — Check a Number

```java
number -> number > 0
```

This takes a number and checks whether it is greater than zero.

The result is either `true` or `false`.

## 5. When Do We Use Lambdas?

You will often see lambdas when a Java method expects a functional interface.

For example, `removeIf()` removes items from a collection when the condition is true:

```java
accounts.removeIf(account -> account.isBlocked());
```

Read it like this:

1. Java checks each account.
2. If `isBlocked()` returns `true`, that account is removed.
3. Otherwise, it stays.

## Remember

- A lambda provides the implementation of a functional interface's one abstract method.
- `->` separates the input from the work.
- Java can often understand the input types automatically.
- Use lambdas for small, clear pieces of behaviour.

**Available since:** Java 8.

## Learn Later — More Lambda Syntax

When you are comfortable with the basic form, learn these:

- One expression: `number -> number > 0`
- Two inputs: `(a, b) -> a + b`
- No input: `() -> "Hello"`
- Multiple statements: use `{ }` and write `return` when a value is required.

There are also rules about local variables used inside lambdas. You can learn those when you meet them in real code.
