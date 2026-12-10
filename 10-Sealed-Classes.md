# Sealed Classes and Interfaces

<small>🟡 SHOULD KNOW</small>

## 1. What Is a Sealed Type?

A **sealed class or interface controls which classes are allowed to extend or implement it**.

Normally, many classes can implement an interface. A sealed interface lets us list the types that are allowed.

## 2. Simple Example — Payment Result

Imagine a payment can have only two possible results:

- Payment succeeded.
- Payment failed.

We can represent those possibilities with a sealed interface:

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

The `permits` part lists the types that are allowed to implement `PaymentResult`.

## 3. Why Is It Useful?

It makes the allowed types clear in the code.

For example, if a payment can only succeed or fail, a sealed interface helps keep those possibilities controlled.

## 4. Three Keywords You May See

A permitted class normally chooses one of these:

- `final` — nobody can extend this class.
- `sealed` — this class also controls which classes can extend it.
- `non-sealed` — allows normal extension again.

Records are already final, so they cannot be extended.

You do not need to memorize all the rules immediately. First understand that sealed types limit which types are allowed.

## 5. When Should I Use It?

Use a sealed type when your application has a small, known set of possible types, such as payment results.

Do not use it for every interface. A normal interface is better when you want other developers to add new implementations freely.

## Remember

- Sealed types control inheritance.
- `permits` lists the allowed direct subtypes.
- Use them when the list of possible types should be limited.

**Available as a permanent feature since:** Java 17.
