# OCA 1Z0-808 - Practice Question Bank

64 original, exam-style questions covering every 1Z0-808 objective. These are NOT real exam dumps: real dumps are copyrighted and using them violates Oracle's certification agreement. These questions are written in the same style, difficulty and trap patterns as the real exam so you can train safely.

**How to use it:**
- Do one section at a time after finishing the matching chapter in the Study Guide.
- Answer every question on paper first, then check the Answer Key at the end.
- For every wrong answer, re-read the referenced Study Guide section before moving on.

**Legend:** SG = OCA Java SE 8 Programmer I Study Guide (Boyarsky & Selikoff), PT = OCA/OCP Java SE 8 Programmer Practice Tests (chapters are by number; page numbers approximate).

---

## Section A - Java Building Blocks (Q1-Q10)

**Q1.** Which method signature allows a class to be run with `java MyClass`?

- A) `public static int main(String[] args)`
- B) `static public void main(String... args)`
- C) `public void main(String[] args)`
- D) `static void Main(String[] args)`

**Q2.** Which declaration compiles?

- A) `int 2num;`
- B) `int _value;`
- C) `int class;`
- D) `int my-var;`

**Q3.** What is the output?

```java
public class Test {
    static int counter;
    public static void main(String[] args) {
        System.out.println(counter);
    }
}
```

- A) `0`
- B) `null`
- C) The code does not compile.
- D) The output is undefined.

**Q4.** What is the result?

```java
public class Test {
    public static void main(String[] args) {
        int count;
        System.out.println(count);
    }
}
```

- A) `0`
- B) `null`
- C) The code does not compile.
- D) A `NullPointerException` is thrown at runtime.

**Q5.** How many objects are eligible for garbage collection immediately after the line `a = null;`?

```java
String a = new String("x");
String b = a;
a = null;
```

- A) 0
- B) 1
- C) 2
- D) The answer depends on the JVM implementation.

**Q6.** Which assignment compiles?

- A) `byte b = 128;`
- B) `short s = 32768;`
- C) `long l = 2147483648;`
- D) `float f = 3.14;`

**Q7.** What is the output?

```java
public class Init {
    static { System.out.print("s"); }
    { System.out.print("i"); }
    public Init() { System.out.print("c"); }
    public static void main(String[] args) {
        new Init();
        new Init();
    }
}
```

- A) `sicic`
- B) `siciicc`
- C) `iciicc`
- D) `siicc`

**Q8.** Which expression returns a primitive `int`?

- A) `Integer.valueOf("42")`
- B) `Integer.parseInt("42")`
- C) `new Integer(42).toString()`
- D) `Integer.parseInteger("42")`

**Q9.** What is the output?

```java
String s1 = "Java";
String s2 = "Ja" + "va";
String s3 = new String("Java");
System.out.println(s1 == s2);
System.out.println(s1 == s3);
```

- A) `true` then `false`
- B) `true` then `true`
- C) `false` then `false`
- D) `false` then `true`

**Q10.** What is the output?

```java
public class Scope {
    static int value = 10;
    public static void main(String[] args) {
        int value = 20;
        System.out.println(value);
    }
}
```

- A) `10`
- B) `20`
- C) The code does not compile (duplicate variable).
- D) `0`

---

## Section B - Operators, Data Types and Decision Constructs (Q11-Q20)

**Q11.** What is the result?

```java
byte b1 = 5, b2 = 10;
byte b3 = b1 + b2;
System.out.println(b3);
```

- A) `15`
- B) `0`
- C) The code does not compile.
- D) A runtime exception is thrown.

**Q12.** Which statement compiles and runs without error?

- A) `int a = 1; a += 2.0;`
- B) `int a = 1; a = a + 2.0;`
- C) `byte b = 5; b = b + 1;`
- D) `long x = 5; int y = x;`

**Q13.** What are the values of `y` and `z`?

```java
int x = 3;
int y = x++ + 10;
int z = ++x + 10;
```

- A) `y = 13`, `z = 15`
- B) `y = 14`, `z = 14`
- C) `y = 13`, `z = 14`
- D) `y = 12`, `z = 16`

**Q14.** What is the output?

```java
int day = 2;
switch (day) {
    default: System.out.print("d");
    case 1:  System.out.print("1"); break;
    case 2:  System.out.print("2");
    case 3:  System.out.print("3");
}
```

- A) `2`
- B) `23`
- C) `23d`
- D) `d123`

**Q15.** What is the output?

```java
int x = 0;
if (false && x++ > 0) { }
System.out.print(x);
if (false | x++ > 0) { }
System.out.print(x);
```

- A) `01`
- B) `00`
- C) `10`
- D) `11`

**Q16.** What is the output?

```java
String a = new String("hi");
String b = "hi";
System.out.println(a == b);
System.out.println(a.equals(b));
```

- A) `true` then `true`
- B) `false` then `true`
- C) `false` then `false`
- D) `true` then `false`

**Q17.** What is the output?

```java
char c = 'a';
c += 1;
System.out.println(c);
```

- A) `b`
- B) `98`
- C) The code does not compile.
- D) `a1`

**Q18.** What is the value of `y`?

```java
int x = 5;
int y = -x++ + x;
```

- A) `1`
- B) `0`
- C) `-1`
- D) The code does not compile.

**Q19.** What is the output?

```java
int num = 9;
if (num > 5)
    if (num > 10)
        System.out.print("X");
    else
        System.out.print("Y");
```

- A) `X`
- B) `Y`
- C) `XY`
- D) Nothing is printed.

**Q20.** What is the output?

```java
long big = 300;
byte b = (byte) big;
System.out.println(b);
```

- A) `44`
- B) `0`
- C) `-56`
- D) The code does not compile.

---

## Section C - Arrays and Loop Constructs (Q21-Q30)

**Q21.** What is the output?

```java
int[] nums = new int[3];
System.out.println(nums[0] + ", " + nums[2]);
```

- A) `0, 0`
- B) `null, null`
- C) The code does not compile.
- D) `0,` followed by an undefined value

**Q22.** Which declaration compiles?

- A) `int[][] grid = new int[3][];`
- B) `int[][] grid = new int[][3];`
- C) `int[][] grid = new int[3][2][];`
- D) `int[] grid = new int[3][2];`

**Q23.** What is the result?

```java
int[] arr = {1, 2, 3};
for (int i = 0; i <= arr.length; i++)
    System.out.print(arr[i]);
```

- A) `123`
- B) `123` is printed, then an `ArrayIndexOutOfBoundsException` is thrown.
- C) An `ArrayIndexOutOfBoundsException` is thrown immediately.
- D) The code does not compile.

**Q24.** What is the result?

```java
for (int i = 0; i < 2; i++) { }
System.out.println(i);
```

- A) `2`
- B) `1`
- C) `0`
- D) The code does not compile.

**Q25.** What is the output?

```java
int count = 10;
do {
    count++;
} while (count < 10);
System.out.println(count);
```

- A) `10`
- B) `11`
- C) `9`
- D) The loop never terminates.

**Q26.** What is the output?

```java
outer:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (j == 1) continue outer;
        System.out.print(i + "" + j + " ");
    }
}
```

- A) `00 10 20`
- B) `00 01 02 10 11 12 20 21 22`
- C) `00 10 20 21 22`
- D) The code does not compile.

**Q27.** What is the result?

```java
String[] names = new String[2];
System.out.println(names[0].length());
```

- A) `0`
- B) `null`
- C) A `NullPointerException` is thrown.
- D) The code does not compile.

**Q28.** What is the output?

```java
int[] values = {1, 2, 3};
for (int v : values) {
    v = v * 2;
}
System.out.println(values[0]);
```

- A) `2`
- B) `1`
- C) `6`
- D) The code does not compile.

**Q29.** Does the following class compile?

```java
public class Calc {
    public void calc(int... nums) { }
    public void calc(int[] nums) { }
}
```

- A) Yes, and `calc(1, 2)` calls the first version.
- B) No, the two methods have the same signature and cause a compile error.
- C) Yes, but it throws an exception at runtime.
- D) It depends on the Java compiler version.

**Q30.** What is the output?

```java
int total = 0;
for (int i = 1; i <= 5; i++) {
    if (i == 3) continue;
    if (i == 5) break;
    total += i;
}
System.out.println(total);
```

- A) `7`
- B) `10`
- C) `12`
- D) `15`

---

## Section D - Methods and Encapsulation (Q31-Q40)

**Q31.** Which access level makes a member visible only to classes in the same package?

- A) `private`
- B) `protected`
- C) `public`
- D) Package-private (no modifier)

**Q32.** Which class is immutable?

- A)
```java
public class P {
    private int x;
    public int getX() { return x; }
    public void setX(int x) { this.x = x; }
}
```
- B) `public class P { private final int x = 5; }`
- C) `public class P { int x; }`
- D) `public class P { public int x; }`

**Q33.** What is the output?

```java
public class Test {
    public static void change(int[] arr) {
        arr[0] = 99;
        arr = new int[1];
        arr[0] = 1;
    }
    public static void main(String[] args) {
        int[] data = {1, 2, 3};
        change(data);
        System.out.println(data[0]);
    }
}
```

- A) `99`
- B) `1`
- C) `0`
- D) The code does not compile.

**Q34.** What is the output?

```java
public static void modify(String s) {
    s = s + " world";
}

public static void main(String[] args) {
    String msg = "hello";
    modify(msg);
    System.out.println(msg);
}
```

- A) `hello`
- B) `hello world`
- C) `world`
- D) The code does not compile.

**Q35.** What is the output?

```java
public static void print(int x)    { System.out.println("int"); }
public static void print(long x)   { System.out.println("long"); }
public static void print(Integer x){ System.out.println("Integer"); }

public static void main(String[] args) {
    print(5);
    print(5L);
}
```

- A) `int` then `long`
- B) `int` then `int`
- C) `Integer` then `long`
- D) The code does not compile.

**Q36.** Which method is chosen by the call `call(5);`?

```java
public void call(int x)     { System.out.println("primitive"); }
public void call(Integer x) { System.out.println("wrapper"); }
```

- A) The `int` version
- B) The `Integer` version
- C) The code does not compile because the call is ambiguous.
- D) It throws an exception at runtime.

**Q37.** Which statement about static methods is true?

- A) They can access instance variables of the class directly.
- B) They can be overridden by instance methods in a subclass.
- C) They can be called without creating an instance of the class.
- D) They cannot be overloaded.

**Q38.** Which is a valid method declaration?

- A) `public static final void go() { }`
- B) `public void static go() { }`
- C) `static public int go() { }`
- D) `final void go(int... nums, int x) { }`

**Q39.** What is the main benefit of encapsulation?

- A) It makes the code run faster.
- B) It allows the class internals to change without breaking code that calls the class.
- C) It reduces the number of classes in the application.
- D) It prevents garbage collection from ever removing the object.

**Q40.** Which method compiles?

- A) `public void go() { return; }`
- B) `public int go() { return; }`
- C) `public int go() { return 1; System.out.println(); }`
- D) `public String go() { return 'x'; }`

---

## Section E - Class Design and Inheritance (Q41-Q50)

**Q41.** Which statement about constructors is true?

- A) Java always inserts a no-argument constructor, even when you define one with parameters.
- B) A constructor may be declared `private`.
- C) Constructors can be overridden in subclasses.
- D) A constructor can declare a return type.

**Q42.** What is the output?

```java
class A { A() { System.out.print("A"); } }
class B extends A { B() { System.out.print("B"); } }

public class Test {
    public static void main(String[] args) {
        new B();
    }
}
```

- A) `AB`
- B) `BA`
- C) `B`
- D) The code does not compile.

**Q43.** Which is allowed for a method that overrides another?

- A) Reducing visibility from `public` to `private`.
- B) Throwing a broader checked exception than the parent method.
- C) Declaring a covariant (more specific) return type.
- D) Using a different parameter list than the parent method.

**Q44.** What is the output?

```java
class Animal {
    public void speak() { System.out.println("generic"); }
}
class Dog extends Animal {
    public void speak() { System.out.println("woof"); }
    public void fetch() { }
}

public class Test {
    public static void main(String[] args) {
        Animal a = new Dog();
        a.speak();
    }
}
```

- A) `generic`
- B) `woof`
- C) The code does not compile.
- D) A `ClassCastException` is thrown.

**Q45.** Based on the same classes as Q44, what is the result of this code?

```java
Animal a = new Dog();
a.fetch();
```

- A) It compiles and runs `fetch()`.
- B) The code does not compile.
- C) It compiles but throws an exception at runtime.
- D) It prints `woof`.

**Q46.** What is the output?

```java
class P { public static void hello() { System.out.println("P"); } }
class C extends P { public static void hello() { System.out.println("C"); } }

public class Test {
    public static void main(String[] args) {
        P p = new C();
        p.hello();
    }
}
```

- A) `P`
- B) `C`
- C) `PC`
- D) The code does not compile.

**Q47.** Which statement about abstract classes is true?

- A) An abstract class cannot have constructors.
- B) An abstract class can be instantiated directly with `new`.
- C) An abstract class can extend a concrete class.
- D) Abstract methods may be declared `private`.

**Q48.** What is the result?

```java
public interface Walk { default int steps() { return 10; } }
public interface Run  { default int steps() { return 20; } }

public class Athlete implements Walk, Run { }
```

- A) The code compiles.
- B) The code does not compile: `Athlete` must override `steps()`.
- C) The code compiles and `steps()` returns `10`.
- D) The code compiles and `steps()` returns `20`.

**Q49.** What is the result? (Use the classes from Q44.)

```java
Animal a2 = new Animal();
Dog d2 = (Dog) a2;
```

- A) The cast succeeds.
- B) The code does not compile.
- C) A `ClassCastException` is thrown at runtime.
- D) The cast is ignored and `d2` stays `null`.

**Q50.** What is the output?

```java
Object o = "hello";
System.out.println(o instanceof String);
```

- A) `true`
- B) `false`
- C) The code does not compile.
- D) A `ClassCastException` is thrown.

---

## Section F - Exceptions and Core API Classes (Q51-Q60)

**Q51.** Which is a checked exception?

- A) `NullPointerException`
- B) `ArrayIndexOutOfBoundsException`
- C) `IOException`
- D) `ClassCastException`

**Q52.** What is the result?

```java
try {
    // some code
} catch (Exception e) {
    System.out.println("E");
} catch (RuntimeException e) {
    System.out.println("R");
}
```

- A) It compiles; `E` is printed when a `RuntimeException` occurs.
- B) It compiles; `R` is printed when a `RuntimeException` occurs.
- C) The code does not compile: the `RuntimeException` catch block is unreachable.
- D) It compiles only if no exception can occur in the `try` block.

**Q53.** What is the result?

```java
public static int get() {
    try {
        return 1;
    } finally {
        System.out.print("f");
    }
}

public static void main(String[] args) {
    System.out.println(get());
}
```

- A) `f` is printed, then `1` is printed.
- B) `1` is printed; `f` is never printed.
- C) `f` is printed, then `0` is printed.
- D) The code does not compile.

**Q54.** What is the output?

```java
public static int get() {
    int x = 1;
    try {
        return x;
    } finally {
        x = 2;
    }
}

public static void main(String[] args) {
    System.out.println(get());
}
```

- A) `1`
- B) `2`
- C) The code does not compile.
- D) Nothing is printed; the method never returns.

**Q55.** Which multi-catch clause is valid?

- A) `catch (IOException | SQLException e)`
- B) `catch (IOException e | SQLException f)`
- C) `catch (IOException | Exception e)`
- D) `catch (Exception | RuntimeException e)`

**Q56.** What is the output?

```java
public static void main(String[] args) {
    try {
        int[] a = new int[2];
        a[5] = 1;
    } catch (RuntimeException e) {
        System.out.print("R");
    } catch (Exception e) {
        System.out.print("E");
    }
}
```

- A) `R`
- B) `E`
- C) `RE`
- D) Nothing is printed.

**Q57.** What is the output?

```java
StringBuilder sb = new StringBuilder("abc");
sb.append("de").insert(0, "x");
System.out.println(sb);
```

- A) `xabcde`
- B) `abcdex`
- C) `abcde`
- D) The code does not compile.

**Q58.** What is the result?

```java
LocalDate d = LocalDate.of(2027, 2, 30);
```

- A) The date rolls over to March 2, 2027.
- B) A runtime exception is thrown.
- C) The code does not compile.
- D) `d` is set to `null`.

**Q59.** What is the output?

```java
LocalDate d = LocalDate.of(2026, Month.DECEMBER, 31);
d = d.plusDays(1);
System.out.println(d);
```

- A) `2027-01-01`
- B) `2026-12-32`
- C) `2026-12-31`
- D) The code does not compile.

**Q60.** What is the output?

```java
String s = "Java";
s.toUpperCase();
s.concat("!");
s.replace('a', 'o');
System.out.println(s);
```

- A) `Java`
- B) `JAVA!`
- C) `Jovo!`
- D) The code does not compile.

---

## Section G - Lambdas and Functional Interfaces (Q61-Q64)

**Q61.** Which lambda declaration compiles?

- A) `Predicate<String> p = s -> s.isEmpty();`
- B) `Predicate<String> p = () -> true;`
- C) `Predicate<String> p = (s) -> return s.isEmpty();`
- D) `Predicate<String> p = String s -> s.isEmpty();`

**Q62.** What is the output?

```java
Supplier<String> s = () -> "hello";
System.out.println(s.get());
```

- A) `hello`
- B) Nothing; `get()` must be called with an argument.
- C) The code does not compile.
- D) The memory address of the lambda object.

**Q63.** What is the output?

```java
Predicate<Integer> even = n -> n % 2 == 0;
Predicate<Integer> big  = n -> n > 10;
System.out.println(even.and(big).test(12) + " " + even.test(11));
```

- A) `true false`
- B) `true true`
- C) `false false`
- D) The code does not compile.

**Q64.** What is the output?

```java
Function<Integer, Integer> f = x -> {
    x = x * 2;
    return x;
};
System.out.println(f.apply(5));
```

- A) `10`
- B) `5`
- C) The code does not compile because `x` is reassigned.
- D) `0`

---

## Answer Key and Explanations

### Section A

| Q | Answer | Explanation |
|---|--------|-------------|
| 1 | B | `main` must be `public static void` and accept a `String[]` or `String...`. Modifier order is free, so B is valid. A returns `int`, C lacks `static`, D uses wrong case and no array. |
| 2 | B | Identifiers may start with a letter, `_` or `$`. A starts with a digit, C is a reserved word, D contains a hyphen. |
| 3 | A | Static fields get a default value; numeric primitives default to `0`. (SG Ch1) |
| 4 | C | Local variables are not initialized by default; using one before assignment is a compile error. |
| 5 | A | `b` still references the object, so 0 objects become eligible. Only objects with no live references are collected. |
| 6 | C | A and B overflow their types; D assigns a `double` literal to `float` without an `f` suffix. `2147483648` exceeds `int` but fits `long`, so C compiles. |
| 7 | A | The static initializer runs once (`s`); for each object, instance initializers run before the constructor body (`i` then `c`, twice). |
| 8 | B | `Integer.parseInt` returns a primitive `int`. `valueOf` returns an `Integer` object, C returns a `String`, D is not a real method. |
| 9 | A | Compile-time constant concatenation puts `"Java"` in the string pool, so `s1 == s2` is `true`. `new String` creates a separate object, so `s1 == s3` is `false`. |
| 10 | B | The local variable shadows the static field; the local value `20` is printed. |

### Section B

| Q | Answer | Explanation |
|---|--------|-------------|
| 11 | C | `byte + byte` is promoted to `int`; assigning an `int` to `byte` without a cast is a compile error. |
| 12 | A | Compound assignment (`+=`) includes an implicit cast, so A compiles. B loses precision without a cast; C has the same promotion problem; D narrows `long` to `int` without a cast. |
| 13 | A | `x++` returns 3, then `x` becomes 4: `y = 3 + 10 = 13`. `++x` makes `x` 5 first: `z = 5 + 10 = 15`. |
| 14 | B | `case 2` matches, prints `2`, there is no break so `case 3` also runs, printing `3`. `default` runs only when no case matches (or on fall-through into it, which does not happen here). |
| 15 | A | `&&` short-circuits, so the right side is skipped (`x` stays 0). `\|` is not short-circuit, so `x++` runs and `x` becomes 1. |
| 16 | B | `new String` creates a fresh object, so `==` is `false`; `equals` compares content, so it is `true`. |
| 17 | A | `char` supports `+=` with numeric promotion back to `char`, giving the next Unicode character `b`. |
| 18 | A | `x++` yields 5 and sets `x` to 6. The expression is `-5 + 6 = 1`. |
| 19 | B | The `else` binds to the innermost `if`. `num > 10` is false, so `Y` prints. The outer condition was true, so nothing else runs. |
| 20 | A | Casting truncates `long` to the lowest 8 bits: 300 is `100101100`, so the `byte` holds `00101100` = 44. |

### Section C

| Q | Answer | Explanation |
|---|--------|-------------|
| 21 | A | Array elements of a numeric type are initialized to `0`. |
| 22 | A | The first (leftmost) size must always be provided; later sizes may be omitted. Only A follows that rule. |
| 23 | B | The condition is `<=`, so the loop also accesses index 3 after printing `123`, throwing the exception. |
| 24 | D | The loop variable's scope is the loop itself; using `i` after the loop is a compile error. |
| 25 | B | A `do-while` body always runs at least once, so `count` becomes 11 before the condition is tested. |
| 26 | A | For each `i`, `j = 0` prints, then `j = 1` triggers `continue outer`, restarting the outer loop. |
| 27 | C | The array is created but its elements are `null` references; calling a method on `null` throws `NullPointerException`. |
| 28 | B | The enhanced for loop variable is a copy; changing `v` does not affect the array. |
| 29 | B | `int...` and `int[]` have the same erased signature, so declaring both is a duplicate-method compile error. |
| 30 | A | Contributions: `i=1` (+1), `i=2` (+2), `i=3` skipped by `continue`, `i=4` (+4), `i=5` stops via `break`. Total 7. |

### Section D

| Q | Answer | Explanation |
|---|--------|-------------|
| 31 | D | No modifier means package-private (default) access: visible only within the same package. |
| 32 | B | All fields are `private final` and there are no mutators, so B is immutable. A has a setter; C and D expose mutable fields. |
| 33 | A | Java is pass-by-value, but the value is a reference to the array. `arr[0] = 99` changes the shared object; reassigning `arr` inside the method affects only the local copy. |
| 34 | A | Strings are immutable. `s + " world"` builds a new object; the caller's reference still points to `"hello"`. |
| 35 | A | `print(5)` matches `int` exactly; `print(5L)` matches `long` exactly. Exact matches win over widening or boxing. |
| 36 | A | With both overloads available, the compiler prefers the exact primitive match over autoboxing. |
| 37 | C | Static methods belong to the class and can be called without an instance. They cannot directly access instance members (A) and are hidden, not overridden (B); they can be overloaded (D). |
| 38 | A | B has invalid modifier order; C lacks a `return` statement for an `int` method; D puts a normal parameter after the varargs parameter. |
| 39 | B | Encapsulation hides internals behind methods so implementation details can change without breaking callers. |
| 40 | A | A bare `return;` is valid in a `void` method. B must return an `int`; C has unreachable code; D returns a `char` where a `String` is required. |

### Section E

| Q | Answer | Explanation |
|---|--------|-------------|
| 41 | B | A `private` constructor is valid (often used for utility or singleton classes). A no-arg constructor is only added when no other constructor exists (A), constructors are never overridden (C) and cannot declare a return type (D). |
| 42 | A | `B()` implicitly calls `super()` first, so `A` prints before `B`. |
| 43 | C | An override may return a subclass of the original return type (covariant). It may not reduce visibility (A), may not throw broader checked exceptions (B) and a different parameter list makes it an overload, not an override (D). |
| 44 | B | The object is a `Dog`, so the overridden `speak()` runs at runtime: `woof`. |
| 45 | B | The reference type is `Animal`, which has no `fetch()` method, so the compiler rejects the call regardless of the actual object type. |
| 46 | A | Static methods are hidden, not overridden; the call is resolved by the reference type `P` at compile time. |
| 47 | C | An abstract class can extend a concrete class. It may have constructors (A is false), cannot be instantiated directly (B), and abstract methods cannot be `private` (D). |
| 48 | B | When two interfaces provide the same default method, the class must override it or the code does not compile. |
| 49 | C | The code compiles (a downcast is allowed) but fails at runtime because the object is really an `Animal`, not a `Dog`. |
| 50 | A | `instanceof` tests the actual object type; a `String` object held in an `Object` reference is still a `String`. |

### Section F

| Q | Answer | Explanation |
|---|--------|-------------|
| 51 | C | `IOException` extends `Exception` directly and must be declared or caught. The others extend `RuntimeException` and are unchecked. |
| 52 | C | A superclass catch block before a subclass one makes the subclass block unreachable, which is a compile error. |
| 53 | A | The `finally` block runs before the method returns, so `f` prints, then `get()` returns 1. |
| 54 | A | The return value is copied before `finally` runs; changing `x` afterwards has no effect on the returned value. |
| 55 | A | Multi-catch types must not be related by subclassing and each type gets one variable declared once. B uses two variables, C and D include a supertype of the other type. |
| 56 | A | `a[5]` throws `ArrayIndexOutOfBoundsException`, which is a `RuntimeException`, so the first matching catch prints `R`. |
| 57 | A | `append` gives `abcde`; `insert(0, "x")` puts `x` at position 0: `xabcde`. |
| 58 | B | February 30, 2027 does not exist; `LocalDate.of` throws a `DateTimeException` (a `RuntimeException`). Dates never roll over. |
| 59 | A | December 31, 2026 plus one day is January 1, 2027, printed in ISO format. |
| 60 | A | `String` is immutable; all three method calls return new strings that are discarded, so `s` is still `Java`. |

### Section G

| Q | Answer | Explanation |
|---|--------|-------------|
| 61 | A | A `Predicate<String>` takes one `String` parameter. B has the wrong arity, C wrongly uses `return` in an expression lambda, D needs parentheses around the parameter with its type. |
| 62 | A | `Supplier.get()` takes no arguments and returns the supplied value `hello`. |
| 63 | A | 12 is even and greater than 10, so `and(...).test(12)` is `true`; 11 is odd, so `even.test(11)` is `false`. |
| 64 | A | The block-body lambda doubles `x` and returns 10. Reassigning the parameter is allowed; it is only forbidden for local variables used inside the lambda body. |

---

## Cross-reference to Books

| Section | Study Guide (SG) | Practice Tests (PT) |
|---------|------------------|---------------------|
| A | Ch1-2 (pp. 1-99) | PT Ch1-2 |
| B | Ch3, Ch4 first half (pp. 101-175) | PT Ch3-4 |
| C | Ch3 arrays, Ch4 loops (pp. 101-231) | PT Ch5-6 |
| D | Ch4 (pp. 165-231) | PT Ch7 |
| E | Ch5 (pp. 233-297) | PT Ch8 |
| F | Ch6, Ch3 core APIs (pp. 299-331, 101-163) | PT Ch9-10 |
| G | Ch3 lambdas, Ch4 API (pp. 101-231) | PT Ch10 |

Use this bank together with the phase mocks in the Mock Tests canvas and the two full final simulations. Score yourself per section: any section below 70% is a signal to revisit that chapter before the next phase.