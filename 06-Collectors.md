# Collectors

## What are Collectors?

**Collectors are ready-made tools for gathering Stream results into useful forms.**

For example, you can group accounts, count items, join names, or build a Map.

You usually meet Collectors with the Stream method `collect()`.

## Example — Group accounts by status

Assume:

```java
enum AccountStatus {
    ACTIVE, BLOCKED, CLOSED
}

record Account(String owner, AccountStatus status) {
}
```

Group the accounts by their status:

```java
Map<AccountStatus, List<Account>> accountsByStatus =
        accounts.stream()
                .collect(Collectors.groupingBy(Account::status));
```

The result is a Map:

- `ACTIVE` points to a list of active accounts.
- `BLOCKED` points to a list of blocked accounts.
- `CLOSED` points to a list of closed accounts.

## Useful Collectors

| Collector | Purpose |
|---|---|
| `groupingBy()` | Groups items by a value |
| `counting()` | Counts items |
| `joining()` | Joins text values into one String |
| `toSet()` | Collects items into a Set |
| `toMap()` | Builds a Map |
| `partitioningBy()` | Splits items into true and false groups |

## Do I always need Collectors?

No.

For a simple result list, this is often enough:

```java
List<String> owners = accounts.stream()
        .map(Account::owner)
        .toList();
```

Use `collect(Collectors...)` when you need a specific result such as grouping or counting.

## Common mistake

`Collectors.toMap()` needs a unique key unless you provide a rule for handling duplicate keys. If two accounts produce the same key, the simple version can throw an exception.

## Remember

- `collect()` is a terminal Stream operation.
- Collectors help create Lists, Sets, Maps, groups, and summaries.
- Use `toList()` for a simple list; use Collectors for more specific results.

**Priority: 🟡 SHOULD KNOW** — Very useful for reporting and data transformation, but learn the common collectors first.

**Available since:** Java 8.
