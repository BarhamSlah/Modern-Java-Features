# Modern Java Features

A simple and practical guide to modern Java.

These notes are written to help you **understand the idea, see a small example, and know when to use it**. You do not need to memorize everything at once.

## Learning Order

Follow this order. The first topics help you understand the next ones.

### 🔴 MUST KNOW — Learn these first

1. [Records](01-Records.md) — A shorter way to create a class that carries data.
2. [Functional Interfaces](02-Functional-Interfaces.md) — Interfaces with one abstract method.
3. [Lambda Expressions](03-Lambda-Expressions.md) — A shorter way to write that method's implementation.
4. [Method References](04-Method-References.md) — A shorter way to call an existing method.
5. [Stream API](05-Stream-API.md) — A way to process data from a collection.
6. [Optional](07-Optional.md) — A clear way to represent a result that may be missing.

### 🟡 SHOULD KNOW — Learn after the first topics

7. [Collectors](06-Collectors.md) — A way to collect Stream results, such as grouping items.
8. [Switch Expressions](08-Switch-Expressions.md) — A switch that gives you a value.
9. [Pattern Matching](09-Pattern-Matching.md) — Check an object's type and use it without a separate cast.
10. [Sealed Classes](10-Sealed-Classes.md) — Control which classes can extend or implement a type.

### 🟢 LEARN LATER — Keep these for when you are ready

11. [CompletableFuture](11-CompletableFuture.md) — Work with results that become ready later.
12. [Virtual Threads](12-Virtual-Threads.md) — Handle many tasks that spend time waiting.

You do not need to master the green topics now. Understand the basic idea and return to them when you study concurrency.

## How to Use These Notes

1. Study **one topic at a time**.
2. Read the simple explanation before looking at the code.
3. Follow the example line by line. Do not rush.
4. If a word is unfamiliar, understand that word before continuing.
5. You do not need to memorize every method. Learn the common ones first.
6. If you already understand a topic, review it briefly and move on.

## How the Examples Work

Some examples show only the important part of a program. They may use an existing variable or class, such as `accounts` or `Account`.

When an example needs an import or a small supporting class, it is shown in the code or mentioned before it.

## Java Versions

Each topic tells you when the feature became a permanent part of Java. A feature being newer does not automatically mean it is better for every project.

For official information, see [Java Language Changes by Release](https://docs.oracle.com/en/java/javase/26/language/java-language-changes-release.html).

## Main Goal

Understand modern Java well enough to read other developers' code, write clean code, and use the right features in real backend projects.
