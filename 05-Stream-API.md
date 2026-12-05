# Stream API

## What is the Stream API?

A **Stream lets you process data from a collection through a sequence of operations**.

You can filter items, transform them, sort them, and collect results without writing a loop for every step.

A Stream does not store the data. It processes data from a source such as a List.

## Example — Find accounts with a minimum balance

Assume:

```java
record Account(String owner, BigDecimal balance) {
}
```

Now find the owners whose balance is at least the minimum:

```java
List<String> owners = accounts.stream()
        .filter(account -> account.balance().compareTo(minimum) >= 0)
        .map(Account::owner)
        .toList();
```

Read it from top to bottom:

1. `stream()` starts processing the list.
2. `filter()` keeps accounts that match the condition.
3. `map()` changes each remaining Account into its owner name.
4. `toList()` creates the result list.

## How does a Stream pipeline work?

```text
Collection
    |
  stream()
    |
  filter()     Intermediate operation
    |
  map()        Intermediate operation
    |
  toList()     Terminal operation
    |
  Result
```

- **Intermediate operations** return another Stream. Examples: `filter()`, `map()`, `sorted()`.
- **Terminal operations** finish the pipeline. Examples: `toList()`, `count()`, `forEach()`, `collect()`.

Intermediate operations are lazy: processing normally starts when a terminal operation runs.

## Stream vs a traditional loop

| Traditional approach | Stream approach |
|---|---|
| You write the loop and conditions | You describe the processing steps |
| Useful for complex step-by-step logic | Useful for clear data-processing pipelines |
| You control each iteration | Stream operations control the iteration |

Neither approach is always better. Use a loop when it makes the logic clearer.

## Common mistakes

- A Stream is not a List. You cannot add elements to a Stream.
- A Stream is normally used once. Do not try to reuse a pipeline after a terminal operation.
- Avoid changing outside variables or other side effects inside `map()` and `filter()`.
- Do not use Streams just to make a simple loop look advanced.

## Remember

- `filter()` keeps matching items.
- `map()` transforms each item.
- A terminal operation produces the final result.
- Streams do not automatically modify the original collection.

**Priority: 🔴 MUST KNOW** — Stream pipelines are common in modern Java applications.

**Available since:** Java 8.
