# Lambda Expressions in Java

## 1. What Is a Lambda Expression?

A **lambda expression is a short way to provide the implementation of a functional interface's single abstract method**.

In simple words, it lets you pass behaviour (what to do) without writing a separate class or anonymous class.

A **functional interface** is an interface with exactly one abstract method.

\`\`\`java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}
\`\`\`

## 2. Lambda Syntax

\`\`\`java
(parameters) -> expression
\`\`\`

- **Parameters:** the input values.
- **Arrow (->):** separates the parameters from the implementation.
- **Expression:** what the lambda does or returns.

Example:

\`\`\`java
Calculator addition = (a, b) -> a + b;

int result = addition.calculate(10, 5); // 15
\`\`\`

Java understands that a and b are integers and that the lambda must return an integer because of the Calculator method.

## 3. Lambda vs. Anonymous Class

Before lambdas, you could use an anonymous class to provide the method implementation:

\`\`\`java
Calculator addition = new Calculator() {
    @Override
    public int calculate(int a, int b) {
        return a + b;
    }
};
\`\`\`

The same implementation with a lambda is shorter:

\`\`\`java
Calculator addition = (a, b) -> a + b;
\`\`\`

**Why use a lambda?** It removes extra code when you only need to implement one method.

## 4. Expression Body — One Expression

When the lambda has one expression, you do not need curly braces or an explicit return.

\`\`\`java
(a, b) -> a + b
number -> number % 2 == 0
\`\`\`

- The result is returned automatically when the target method has a return type.
- Parentheses around one parameter are optional: number -> ...
- Parentheses are used for zero or multiple parameters: () -> ... and (a, b) -> ....

## 5. Block Body — Multiple Statements

When the lambda contains multiple statements, use curly braces.

If the target method returns a value, write return explicitly.

\`\`\`java
number -> {
    System.out.println("Checking number...");
    return number % 2 == 0;
}
\`\`\`

Every possible path in a block body must return a value when the method requires one.

## 6. Lambda with a void Method

If the functional interface method returns void, the lambda does not need to return a value.

\`\`\`java
@FunctionalInterface
interface Greeter {
    void greet(String name);
}

Greeter greeter = name -> {
    System.out.println("Hello, " + name);
    System.out.println("Welcome!");
};

greeter.greet("Barham");
\`\`\`

## 7. A Real Java Example

The removeIf() method removes items from a collection when the given condition returns true.

\`\`\`java
record Account(String owner, boolean blocked) {
}

accounts.removeIf(account -> account.blocked());
\`\`\`

For each account:
- Java checks account.blocked().
- If it returns true, the account is removed.
- If it returns false, the account stays.

This is a common pattern: a method expects a functional interface, and you pass a lambda to tell it what to do.

## 8. Important Rules

- **One abstract method:** A lambda can target a functional interface, not an ordinary interface with multiple abstract methods.
- **Type is usually inferred:** Java can understand parameter types from the functional interface, so you usually do not need to write them.
- **Correct return type:** The lambda must return a value compatible with the abstract method's return type.
- **Effectively final variables:** A local variable used inside a lambda must not be reassigned after it is initialized.
- **Keep it readable:** Use a lambda for a small, clear piece of behaviour. Do not make it unnecessarily complex.

## Remember

- Lambda = a concise implementation of a functional interface's single abstract method.
- The arrow separates parameters from the implementation.
- One expression: no braces or explicit return.
- Multiple statements: use braces; use return when a value is required.
- A void method does not return a value.

**Priority: MUST KNOW** — Lambdas are used throughout modern Java, especially with Collections and the Stream API.

**Available since:** Java 8.
