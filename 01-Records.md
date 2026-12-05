# Records

## What is a Record?

A **record is a shorter way to create a class whose main job is to carry data**.

A normal class often needs fields, a constructor, getters, `equals()`, `hashCode()`, and `toString()`. A record gives you these automatically.

## Example — Account summary

### Traditional class

You would normally write several lines to create a simple data class.

### Modern Java — Record

```java
import java.math.BigDecimal;

public record AccountSummary(
        String accountHolder,
        BigDecimal balance
) {
}
```

Create and use it:

```java
AccountSummary summary =
        new AccountSummary("Barham", new BigDecimal("250.00"));

System.out.println(summary.accountHolder());
System.out.println(summary.balance());
```

Notice the accessor is `accountHolder()`, not `getAccountHolder()`.

## What does Java create for me?

For the components in the record, Java provides:

- A constructor.
- Accessor methods.
- `equals()` and `hashCode()`.
- `toString()`.

You do not need to write them yourself.

## Why is it useful?

Imagine an API returns an account holder's name and balance. You need an object to carry that information, but you do not need a large class with many setters.

A record keeps that type small and clear.

## When should I use it?

- **Use it:** for data carriers, value objects, and many API request/response models.
- **Do not choose it automatically:** for objects that need a changing state, many setters, or a complex lifecycle.
- Records are not a replacement for every class. For example, database entities often have their own requirements.

## Important details

- Record components are final: you cannot replace them after construction.
- Records are **shallowly immutable**. If a component refers to a mutable object, that object's contents may still change.
- A record can have methods and constructors, and it can implement an interface.
- A record cannot extend another class.

## Remember

- A record is still a class.
- Use it when the main purpose is to carry data.
- Java creates common methods for you.
- Access values with methods such as `summary.balance()`.

**Priority: 🔴 MUST KNOW** — Records are useful for clean data models and backend DTOs.


- Record: After creating an object, its components (fields) cannot be changed. In other words, a Record is immutable.
- Class: It can be either Mutable (its data can be changed) or Immutable (its data cannot be changed).

 ```

public record Student(

        String name ,
        String email ,
        String subject ,
        int stage ,
        int mark ,
        int age

) {
}


import java.util.ArrayList;

void main(){

ArrayList<Student> students = new ArrayList<>();

    students.add(new Student("Barham", "barham@gmail.com", "Java", 2, 95, 19));
    students.add(new Student("Balen", "balen@gmail.com", "PostgreSQL", 1, 88, 18));
    students.add(new Student("Ahmed", "ahmed@gmail.com", "Java", 2, 92, 20));
    students.add(new Student("Dilan", "dilan@gmail.com", "Python", 2, 85, 19));
    students.add(new Student("Soran", "soran@gmail.com", "Software Engineering", 3, 90, 21));
    students.add(new Student("Karwan", "karwan@gmail.com", "Java", 4, 78, 22));
    students.add(new Student("Aram", "aram@gmail.com", "Database", 3, 96, 20));
    students.add(new Student("Haval", "haval@gmail.com", "Networking", 2, 82, 19));

    students.sort(Comparator.comparingInt(Student::stage));


    System.out.println("\n====================== STUDENT MANAGEMENT SYSTEM ======================\n");


    System.out.printf("| %-10s | %-22s | %-24s | %5s | %5s | %5s |%n",
            "NAME", "EMAIL", "SUBJECT", "STAGE", "MARK", "AGE");
    System.out.println("+------------+------------------------+--------------------------+-------+-------+-------+");

    for (Student student : students) {
        System.out.printf("| %-10s | %-22s | %-24s | %5d | %5d | %5d |%n",
                student.name(),
                student.email(),
                student.subject(),
                student.stage(),
                student.mark(),
                student.age());
    }

    System.out.println("+------------+------------------------+--------------------------+-------+-------+-------+");



}
  
 ```
