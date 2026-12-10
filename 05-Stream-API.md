# Stream API

<small>🔴 MUST KNOW</small>

## 1. What Is the Stream API?

A **Stream helps us process data from a collection**, such as an `ArrayList`.

For example, imagine you have a list of students. You may want to:

- Keep only students who passed.
- Get only their names.
- Count how many students passed.

Streams let us describe these steps clearly.

**Important:** A Stream does not store the data. It processes data from a source, such as a List.

## 2. A Simple Example

Assume we have this record and a list of students:

```java
record Student(String name, int mark) {
}
```

Now get the names of students whose mark is at least 50:

```java
List<String> passedStudents = students.stream()
        .filter(student -> student.mark() >= 50)
        .map(Student::name)
        .toList();
```

## 3. Understand It Step by Step

Read the code from top to bottom:

1. `stream()` — starts processing the students list.
2. `filter()` — keeps only students whose mark is 50 or more.
3. `map()` — gets the name from each remaining student.
4. `toList()` — puts those names into a new List.

The final result is a `List<String>` containing the names of students who passed.

## 4. The Three Methods to Know First

- `filter()` — keeps items that match a condition.
- `map()` — changes each item into another value.
- `toList()` — creates a List from the results.

These are a good starting point. You will meet more Stream methods later.

## 5. Stream vs Loop

A normal loop is still useful. Streams are not always better.

- Use a **loop** when you need several steps or detailed control.
- Use a **Stream** when you want to describe a clear sequence of data-processing steps.

Choose the version that is easier to understand.

## Remember

- A Stream processes data from a collection.
- `filter()` keeps matching items.
- `map()` changes each item.
- `toList()` creates the result list.
- Streams do not automatically change the original collection.

**Available since:** Java 8.

## Learn Later — Stream Details

When you are comfortable with the basic example, learn:

- **Intermediate operations:** methods such as `filter()` and `map()` that prepare the next step.
- **Terminal operations:** methods such as `toList()` and `count()` that finish the Stream.
- **Lazy processing:** Stream work usually starts when a terminal operation is called.
- Other useful methods, such as `sorted()`, `count()`, and `forEach()`.

Do not try to memorize every Stream method.
