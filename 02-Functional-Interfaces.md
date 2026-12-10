# Functional Interfaces

<small>🔴 MUST KNOW</small>

## 1. What Is a Functional Interface?

A **functional interface is an interface that has exactly one abstract method**.

That is the main rule. Remember it first.

```java
@FunctionalInterface
interface Greeting {
    void sayHello();
}
```

This interface has one abstract method:

`sayHello()`

An abstract method is a method that has no body.

## 2. Why Do We Need It?

Sometimes we want to give a method a small instruction: what should it do?

A functional interface gives Java a method that can receive that instruction.

For example, the `Greeting` interface says that the instruction must provide the `sayHello()` method.

## 3. A Simple Example Without a Lambda

We can implement the interface with a class:

```java
class FriendlyGreeting implements Greeting {
    @Override
    public void sayHello() {
        System.out.println("Hello!");
    }
}
```

Use it:

```java
Greeting greeting = new FriendlyGreeting();
greeting.sayHello();
```

The class provides the body of `sayHello()`.

## 4. What Does @FunctionalInterface Mean?

`@FunctionalInterface` tells Java that we intend this interface to have one abstract method.

If we accidentally add a second abstract method, Java shows a compile-time error.

It is not what makes the interface functional. The one-abstract-method rule does that. The annotation helps us protect the rule.

## 5. How Is It Connected to Lambdas?

Because the interface has only one abstract method, Java knows which method a lambda should implement.

You will learn how to write that shorter form in the next topic: [Lambda Expressions](03-Lambda-Expressions.md).

For now, remember this connection:

- Functional interface = the interface with one abstract method.
- Lambda = a short way to provide the method's implementation.

## Remember

- A functional interface has exactly one abstract method.
- `@FunctionalInterface` asks Java to check that rule.
- A lambda can provide the implementation of that one method.
- You do not need to create a custom functional interface every time; Java already provides common ones.

**Available since:** Java 8.

## Learn Later — Built-in Functional Interfaces

Java provides common functional interfaces in `java.util.function`, including:

- `Predicate<T>` — takes a value and answers true or false.
- `Function<T, R>` — takes a value and returns another value.
- `Consumer<T>` — takes a value and returns nothing.
- `Supplier<T>` — provides a value without taking an input.

You will meet these naturally when learning Lambdas and Streams. You do not need to memorize them all right now.
