# Records

<small>🔴 MUST KNOW</small>

## 1. What is a Record?

A **record is a shorter way to create a class when the main job of that class is to hold data**.

For example, imagine you need an object to store a student's name and mark.

A normal class needs you to write several things yourself. A record lets Java create common parts for you.

## 2. Simple Example

```java
public record Student(String name, int mark) {
}
```

This one line defines a record with two pieces of data:

- `name`
- `mark`

Create an object:

```java
Student student = new Student("Barham", 95);
```

Get its values:

```java
System.out.println(student.name()); // Barham
System.out.println(student.mark()); // 95
```

**Notice:** Records use `name()`, not `getName()`.

## 3. What Does Java Create for Me?

Java automatically provides:

- A constructor to create the object.
- Accessor methods to read the values.
- `toString()` to display the object.
- `equals()` and `hashCode()` to compare objects.

You do not need to write these common parts yourself.

## 4. Why Is It Useful?

Imagine your backend needs to send a student's name and mark to another part of the application.

You need a small object to carry that information. A record keeps it short and clear.

Records are often useful for data objects, including many API request and response objects.

## 5. Record vs Class

- A **class** can be designed so its data can change, or so it cannot change.
- A **record** does not let you replace its component values after the object is created.

For example, this is not allowed:

```java
Student student = new Student("Barham", 95);
// student.mark = 100; // Not allowed
```

The record's components are final.

**Small detail for later:** A record is not deeply immutable in every situation. If it holds a list, the list itself may still be changeable. You do not need to worry about this detail when learning the basic idea.

## 6. A Practical Example — A List of Students

A record works normally with collections such as `ArrayList`.

```java
import java.util.ArrayList;

public class Main {

    record Student(String name, int stage, int mark) {
    }

    public static void main(String[] args) {
        ArrayList<Student> students = new ArrayList<>();

        students.add(new Student("Barham", 2, 95));
        students.add(new Student("Balen", 1, 88));
        students.add(new Student("Ahmed", 2, 92));

        for (Student student : students) {
            System.out.println(student.name() + " - " + student.mark());
        }
    }
}
```

Each list item is a `Student` record. We use methods such as `student.name()` and `student.mark()` to read its data.

## 7. When Should I Use a Record?

Use a record when:

- The main purpose of the object is to carry data.
- You do not need to change its component values after creation.
- You want a small, clear data type.

Use a normal class when the object needs changing data or more complex behaviour and design.

## Remember

- A record is still a class.
- Use it mainly to carry data.
- Java creates common methods for you.
- Read values with methods such as `student.name()`.
- You cannot replace a record's component values after construction.

**Available since:** Java 16.
