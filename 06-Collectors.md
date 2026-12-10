# Collectors

<small>🟡 SHOULD KNOW</small>

## 1. What Are Collectors?

**Collectors help us put Stream results into a useful form.**

For example, after processing accounts, we may want to:

- Group accounts by status.
- Count accounts.
- Join names into one String.
- Create a Map.

Collectors are usually used with the Stream method `collect()`.

## 2. Example — Group Accounts by Status

Imagine each account has a status:

```java
enum AccountStatus {
    ACTIVE, BLOCKED, CLOSED
}

record Account(String owner, AccountStatus status) {
}
```

We can group accounts by their status:

```java
Map<AccountStatus, List<Account>> accountsByStatus =
        accounts.stream()
                .collect(Collectors.groupingBy(Account::status));
```

Understand the result:

- The `ACTIVE` key has a list of active accounts.
- The `BLOCKED` key has a list of blocked accounts.
- The `CLOSED` key has a list of closed accounts.

So, `groupingBy()` puts items into groups based on a value.

## 3. Do I Always Need Collectors?

No.

If you only want a List, you can often use `toList()`:

```java
List<String> owners = accounts.stream()
        .map(Account::owner)
        .toList();
```

Use Collectors when you need a result such as grouping, counting, or building a Map.

## 4. Useful Collectors to Recognize

- `groupingBy()` — groups items by a value.
- `counting()` — counts items.
- `joining()` — joins text values into one String.
- `toSet()` — collects items into a Set.
- `toMap()` — builds a Map.
- `partitioningBy()` — splits items into two groups based on true or false.

You do not need to memorize all of them now. Start with `groupingBy()`.

## Remember

- Collectors help create useful results from Streams.
- `collect()` is used with a Collector.
- Use `toList()` for a simple List result.
- Use `groupingBy()` when you need groups.

**Available since:** Java 8.

## Learn Later — Duplicate Map Keys

When using `toMap()`, two items may produce the same key. The simple version cannot decide which value to keep, so it can throw an exception.

When you reach this situation, learn the version of `toMap()` that accepts a rule for duplicate keys.
