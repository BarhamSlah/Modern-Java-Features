# Pattern Matching

<small>🟡 SHOULD KNOW</small>

## 1. What Is Pattern Matching?

**Pattern matching lets Java check an object's type and create a variable of that type in the same step.**

It can save us from writing a separate type check and cast.

## 2. Simple Example

Imagine we have a variable called `value`. We want to check whether it contains a String.

**Traditional way:**

```java
if (value instanceof String) {
    String text = (String) value;
    System.out.println(text.length());
}
```

First, we check the type. Then, we convert the value to a String.

**Modern way:**

```java
if (value instanceof String text) {
    System.out.println(text.length());
}
```

Now Java checks whether `value` is a String and gives us the variable `text` to use inside the block.

## 3. Why Is It Useful?

It removes the separate cast and makes this kind of code shorter and easier to read.

## 4. Another Form — Pattern Matching in switch

Java can also check different types inside a switch:

```java
static String describe(Object value) {
    return switch (value) {
        case String text -> "Text: " + text;
        case Integer number -> "Number: " + number;
        case null -> "No value";
        default -> "Other type";
    };
}
```

This example chooses a result based on the value's type.

You can learn this form after you understand the simpler `instanceof` example.

## Remember

- Pattern matching can check a type and give you a variable in one step.
- It can remove manual casting.
- Start with `instanceof` pattern matching.

**Available versions:**
- `instanceof` pattern matching: Java 16.
- Pattern matching in switch: Java 21.

## Important Design Tip

Do not use type checks everywhere. If different classes can do the same job through a shared interface or overridden method, normal polymorphism may be a better solution.
