# Sealed Classes

## What is a Sealed Class or Interface?

A **sealed class or interface controls which types are allowed to extend or implement it**.

Normally, an interface can be implemented by any class. A sealed interface lets you list the permitted implementations.

## Example — Payment result

```java
sealed interface PaymentResult
        permits PaymentSuccess, PaymentFailure {
}

record PaymentSuccess(String reference)
        implements PaymentResult {
}

record PaymentFailure(String reason)
        implements PaymentResult {
}
```

Only the permitted types can directly implement `PaymentResult`.

Records are final, so they cannot be extended by another class.

## Why is it useful?

Imagine a payment operation can produce only two result types:

- Payment succeeded.
- Payment failed.

A sealed type documents and enforces those known possibilities. It can also help Java check whether a switch handles every permitted type.

## The three choices for permitted subclasses

A permitted class must choose one of these:

| Keyword | Meaning |
|---|---|
| `final` | Cannot be extended further |
| `sealed` | Allows only its own permitted types |
| `non-sealed` | Opens the type for normal extension |

Records are implicitly final.

## When should I use it?

Use sealed types when a domain has a small, known set of possibilities, such as payment results or a fixed group of commands.

Do not use them for every interface. A normal interface is better when you want other parts of the application to add new implementations freely.

## Remember

- Sealed types restrict inheritance.
- `permits` lists the allowed direct subtypes.
- The subtype must be `final`, `sealed`, or `non-sealed`.
- Use it only when the restriction represents a real rule in your application.

**Priority: 🟡 SHOULD KNOW** — Useful for clear domain models, but not needed in every backend project.

**Available as a permanent feature since:** Java 17.
