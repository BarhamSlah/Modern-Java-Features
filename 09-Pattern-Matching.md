# Pattern Matching

## What is Pattern Matching?

**Pattern matching lets Java check an object's type and give you a variable of that type in the same step.**

It removes a common pattern: checking with `instanceof`, then casting manually.

## Example — Check a value's type

Traditional style:

```java
if (value instanceof String) {
    String text = (String) value;
    System.out.println(text.length());
}
```

Modern style:

```java
if (value instanceof String text) {
    System.out.println(text.length());
}
```

Java checks whether `value` is a String. When it is, you can use the new variable `text` inside the matching block.

## Pattern matching in switch

Java can also match types inside a switch:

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

Each case checks a type and gives you a variable of that type.

## Why is it useful?

It reduces repeated casting and makes type-based code easier to read.

## When should I use it?

- Use `instanceof` pattern matching when you check a type and then need to use that value.
- Use pattern matching in switch when several types need different handling.
- You do not need it when ordinary polymorphism gives a simpler design.

## Important versions

- Pattern matching for `instanceof` became permanent in Java 16.
- Pattern matching for `switch` became permanent in Java 21.

## Common mistake

A type pattern does not mean that every object should be checked with `instanceof`. If you control the class design, an interface or polymorphic method may be cleaner than many type checks.

## Remember

- It combines checking a type and declaring a usable variable.
- It avoids manual casts in common cases.
- Use it when type-based branching is genuinely needed.

**Priority: 🟡 SHOULD KNOW** — Learn the `instanceof` form first, then the switch form.

