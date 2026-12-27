

# Java SE 8 OCA — Common Mistakes, Pitfalls & Exam Checklist

A practical companion guide for preparing for the **Oracle Certified Associate Java SE 8 Programmer I (1Z0-808)** exam.

## 1. Java syntax and fundamentals

- Java is case-sensitive: `String` and `string` are different identifiers.
- Every statement generally ends with a semicolon (`;`).
- A `public` class must be declared in a file with the same name as the class.
- The entry point is:

  ```java
  public static void main(String[] args)
  ```

- Pay attention to braces: a missing or misplaced brace can change which statements belong to a block.
- A local variable must be initialized before it is read. Instance and static fields receive default values.

## 2. Primitive types, casting and numeric promotion

Know the eight primitive types:

| Type | Important detail |
|---|---|
| `byte` | 8-bit signed integer |
| `short` | 16-bit signed integer |
| `int` | 32-bit signed integer |
| `long` | 64-bit signed integer |
| `float` | 32-bit floating-point |
| `double` | 64-bit floating-point |
| `char` | 16-bit unsigned character |
| `boolean` | `true` or `false` |

Common pitfalls:

- Assigning a larger numeric type to a smaller one may require an explicit cast.
- Floating-point values assigned to integer types require explicit casting and lose the fractional part.
- Arithmetic involving `byte`, `short`, or `char` generally promotes operands to `int`.
- An integer literal is normally an `int`; use `L` for a `long` literal when needed.
- A decimal literal is normally a `double`; use `F` for a `float` literal.
- Do not confuse numeric conversion with string conversion.

Example:

```java
byte a = 10;
byte b = 20;

// Does not compile: the result of a + b is an int.
byte c = (byte) (a + b);
```

## 3. Operators and evaluation order

Be especially careful with:

- `++` and `--`
- `&&` and `||`
- `&` and `|`
- `==` and `!=`
- `=`, `+=`, `-=`, `*=`, `/=`
- The conditional operator `?:`

Remember:

- `x++` returns the old value, then increments.
- `++x` increments first, then returns the new value.
- `&&` and `||` use short-circuit evaluation.
- `&` and `|` can evaluate both operands when used with boolean expressions.
- Parentheses can change the result of an expression.
- Integer division discards the fractional portion.

Example:

```java
int x = 5;
int y = x++;
System.out.println(x); // 6
System.out.println(y); // 5
```

**Exam tip:** Do not calculate complicated expressions mentally in one step. Trace each operation in order.

## 4. Strings and StringBuilder

Common mistakes:

- `String` objects are immutable.
- Methods such as `toUpperCase()` and `replace()` return a new string; they do not modify the original.
- `==` compares object references, not string contents.
- Use `equals()` to compare string contents.
- `StringBuilder` is mutable.
- Pay attention to the difference between `length()` and array `length`.

Example:

```java
String s = "Java";
s.toUpperCase();

System.out.println(s); // Java
```

The result of `toUpperCase()` was not assigned back to `s`.

## 5. Arrays and ArrayList

Arrays:

- Array indexes start at zero.
- The last valid index is `length - 1`.
- Accessing an invalid index causes `ArrayIndexOutOfBoundsException`.
- Array size is fixed after creation.
- Arrays can contain primitives or object references.

ArrayList:

- `size()` returns the number of elements.
- `get(index)` retrieves an element.
- `add()` inserts an element.
- `remove()` removes an element.
- ArrayList uses object types rather than primitive types directly.

Example:

```java
int[] numbers = new int[3];

System.out.println(numbers.length); // 3
System.out.println(numbers[0]);     // 0
```

**Watch out:** Arrays have a `length` field; strings and ArrayList use `length()` and `size()` respectively.

## 6. Loops and decision statements

Pay attention to:

- `if` / `else`
- `switch`
- `while`
- `do-while`
- `for`
- Enhanced `for`
- `break`
- `continue`

Common pitfalls:

- A `while` loop may execute zero times.
- A `do-while` loop executes at least once.
- A `for` loop can have omitted initialization, condition, or update sections.
- `break` exits the nearest loop or switch.
- `continue` skips to the next iteration.
- A missing `break` in a traditional switch statement can cause fall-through.
- Watch for off-by-one errors in loop conditions.

Example:

```java
int i = 0;

while (i < 3) {
    System.out.println(i);
    i++;
}
```

The loop prints `0`, `1`, and `2`, not `3`.

## 7. Methods, parameters and return values

Know the difference between:

- Method declaration
- Method invocation
- Parameters
- Arguments
- Return type
- Method overloading

Important points:

- Java passes arguments by value.
- For object references, the value passed is the reference.
- Changing an object's state through a reference can affect the original object.
- Reassigning a method parameter does not reassign the caller's variable.
- A `void` method does not return a value.
- A method's return type is not sufficient to distinguish overloaded methods.
- Overloaded methods must have different parameter lists.

## 8. Constructors and initialization

Common exam traps:

- A constructor has the same name as its class.
- A constructor has no return type, not even `void`.
- If no constructor is declared, Java provides a default no-argument constructor.
- Once you declare a constructor, Java does not automatically provide that default constructor.
- Constructors can be overloaded.
- `this()` calls another constructor in the same class.
- `super()` calls a constructor in the parent class.
- A constructor call using `this()` or `super()` must be the first statement in the constructor.
- Constructors are not inherited.

Understand the initialization order:

1. Static fields and static initialization blocks, in textual order.
2. Instance fields and instance initialization blocks, in textual order.
3. Constructor execution.

For inheritance, the superclass initialization and constructor execution must also be considered.

## 9. Inheritance and polymorphism

This is one of the most important exam areas.

Understand:

- `extends`
- `super`
- Method overriding
- Method overloading
- Polymorphism
- Reference type versus object type
- `final` classes and methods

Important rules:

- A class can extend only one class.
- A class can implement multiple interfaces.
- A `final` class cannot be extended.
- A `final` method cannot be overridden.
- Static methods are hidden, not overridden.
- Private methods are not overridden.
- Constructors are not inherited.
- An overridden instance method is selected according to the actual object type at runtime.
- The compiler checks accessible members using the reference type.

Example:

```java
class Animal {
    void sound() {
        System.out.println("Animal");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Dog");
    }
}

Animal a = new Dog();
a.sound(); // Dog
```

The reference type is `Animal`, but the actual object is `Dog`.

## 10. Abstract classes and interfaces

Abstract classes:

- Cannot be instantiated directly.
- Can contain constructors.
- Can contain instance variables and concrete methods.
- Can contain abstract methods.
- A concrete subclass must implement inherited abstract methods unless it is also abstract.

Interfaces:

- Cannot be instantiated.
- A class can implement multiple interfaces.
- Interface fields are implicitly `public static final`.
- Traditional interface methods are implicitly `public abstract`.
- Java 8 interfaces can also contain `default` and `static` methods.

Watch access modifiers carefully. An implementation method cannot reduce the visibility of the method it implements.

## 11. Exceptions

Know the distinction between:

- Checked exceptions
- Unchecked exceptions
- Errors

Important points:

- Checked exceptions must be caught or declared.
- Runtime exceptions are unchecked.
- `throw` actually throws an exception.
- `throws` declares exceptions that a method may throw.
- A `finally` block normally executes whether or not an exception is thrown.
- A `finally` block may not execute if the JVM exits abruptly.
- Catch blocks must be ordered from more specific to more general exception types.
- Catching a superclass exception before one of its subclasses can cause a compilation error.

Example:

```java
try {
    System.out.println("Try");
} catch (RuntimeException e) {
    System.out.println("Runtime");
} finally {
    System.out.println("Finally");
}
```

Do not confuse an exception occurring at runtime with a compilation error caused by incorrect exception handling.

## 12. Wrapper classes and autoboxing

Know the relationship between primitives and wrapper classes:

| Primitive | Wrapper |
|---|---|
| `byte` | `Byte` |
| `short` | `Short` |
| `int` | `Integer` |
| `long` | `Long` |
| `float` | `Float` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |

Common pitfalls:

- Autoboxing converts a primitive to its wrapper object.
- Unboxing converts a wrapper object to its primitive value.
- Unboxing a `null` wrapper reference causes `NullPointerException`.
- Do not rely on `==` for comparing wrapper objects.
- Use `equals()` when comparing wrapper values.

## 13. Date and time API

Java 8 introduced the `java.time` API.

Know the purpose of:

- `LocalDate`
- `LocalTime`
- `LocalDateTime`
- `Period`
- `Duration`
- `DateTimeFormatter`

Remember:

- `LocalDate` represents a date without a time or time zone.
- `LocalTime` represents a time without a date or time zone.
- `LocalDateTime` combines date and time without a time zone.
- These date/time objects are immutable.
- Methods that adjust dates or times return new objects.

## 14. Common exam-question traps

Read every question carefully.

Look for words such as:

- **Compiles**
- **Does not compile**
- **Output**
- **Runtime exception**
- **All that apply**
- **Exactly**
- **Valid**
- **Invalid**

Common mistakes:

1. Selecting an answer that describes runtime behavior when the code does not compile.
2. Ignoring the exact wording of the question.
3. Assuming a method call changes an immutable object.
4. Confusing the declared reference type with the actual object type.
5. Forgetting that local variables need initialization.
6. Missing a loop boundary condition.
7. Ignoring a missing `break` in a switch.
8. Overlooking implicit numeric promotion.
9. Assuming a constructor is inherited.
10. Confusing method overloading with overriding.

## 15. A systematic method for tracing code

For each code question:

1. Check whether the code compiles.
2. Identify variable declarations and their types.
3. Identify the actual object types.
4. Trace assignments and increments in order.
5. Track loop conditions and iteration counts.
6. Check method overloading and overriding rules.
7. Follow exception handling.
8. Write down the exact output, including spaces and line breaks.

Do not skip the compilation check. If the code does not compile, it has no runtime output.

## 16. Best practices during preparation

- Write small Java programs for every important concept.
- Compile and run examples instead of only reading them.
- Predict the output before executing a program.
- Keep a personal error log.
- Revisit incorrect practice questions after a few days.
- Practise tracing code manually.
- Do not memorize answers to practice questions; understand the underlying rule.
- Spend extra time on topics where you repeatedly make mistakes.
- Practise under timed conditions before the exam.

## 17. Exam-day checklist

Before submitting an answer, ask:

- Does the code compile?
- Are all variables initialized?
- Are the data types compatible?
- Is numeric promotion occurring?
- Is the expression using pre-increment or post-increment?
- Is `==` comparing references or primitive values?
- Is the method overloaded or overridden?
- What is the actual object type?
- Is there a missing `break`?
- Can the loop execute zero times?
- Is an exception checked or unchecked?
- Does the question ask for compilation behavior or runtime output?

## 18. Personal error log

Use this template for every practice question you answer incorrectly.

| Field | Notes |
|---|---|
| Date | When you attempted the question |
| Topic | For example: inheritance, arrays, exceptions |
| Question reference | Book, chapter and question number |
| My answer | What you selected |
| Correct answer | The correct result |
| Why I was wrong | The misconception or missed rule |
| Rule to remember | A short explanation of the Java rule |
| Re-test date | When you will try a similar question again |

**Most important rule:** Every mistake should teach you a specific Java rule. Do not simply record the correct answer—record why your original reasoning was wrong.

---

*This guide is a study aid, not a substitute for the official Java SE 8 exam objectives. Verify exam availability and requirements with Oracle before booking.*


