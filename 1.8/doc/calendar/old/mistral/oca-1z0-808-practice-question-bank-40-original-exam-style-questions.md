# OCA 1Z0-808 Practice Question Bank

40 original questions in the style and difficulty of the 1Z0-808 exam, aligned with the six chapters of the study guide. These are **not** real exam questions: Oracle's exam questions are confidential and copyrighted, and using leaked "dumps" violates the Oracle certification agreement and can get your certification revoked. What actually prepares you is practice on the same rules and traps, which is what this set contains.

Suggested use: take it in two timed sittings of 20 questions (35 minutes each) during Week 16, then again in Week 24. Answer key with explanations is at the end.

---

## Chapter 1 — Java Building Blocks

**Q1. Which two are valid identifiers?** (choose two)
- A. `2cool`
- B. `_amount`
- C. `Int`
- D. `class`
- E. `my-value`

**Q2. What is the result?**
```java
public class Test {
    static int a;
    int b;
    public static void main(String[] args) {
        Test t = new Test();
        System.out.println(a + " " + t.b);
    }
}
```
- A. `0 0`
- B. Compilation fails
- C. `null null`
- D. An exception is thrown at runtime

**Q3. What is the output?**
```java
public class Init {
    static { System.out.print("s"); }
    { System.out.print("i"); }
    Init() { System.out.print("c"); }
    public static void main(String[] args) {
        new Init();
        new Init();
    }
}
```
- A. `sici`
- B. `sicic`
- C. `icsics`
- D. `ssicic`

**Q4. Which two signatures can the JVM launch as a program's entry point?** (choose two)
- A. `static public void main(String[] args)`
- B. `public void main(String[] args)`
- C. `public static void main(String args[])`
- D. `public static int main(String[] args)`
- E. `static void Main(String[] args)`

**Q5. How many objects are eligible for garbage collection after line 3?**
```java
1: Box b1 = new Box();
2: Box b2 = b1;
3: b1 = null; b2 = null;
```
- A. 0
- B. 1
- C. 2
- D. It depends on when the garbage collector runs

**Q6. Which two compile?** (choose two)
- A. `long a = 2_000_000_000_000;`
- B. `long b = 2_000_000_000_000L;`
- C. `int c = 1_0;`
- D. `double d = 4.5d; int e = d;`
- E. `float f = 1.5;`

---

## Chapter 2 — Operators and Statements

**Q7. Given:**
```java
short x = 5;
x += 3;
x = x + 3;
```
What is the result?
- A. `x` is 11
- B. Compilation fails on the second line
- C. Compilation fails on the third line
- D. An exception is thrown at runtime

**Q8. What is the output?**
```java
int x = 5;
int y = x++ + ++x;
System.out.println(x + " " + y);
```
- A. `6 11`
- B. `7 12`
- C. `7 11`
- D. `6 12`

**Q9. Which two types can be used in a `switch` variable?** (choose two)
- A. `long`
- B. `String`
- C. `boolean`
- D. `char`
- E. `double`

**Q10. What is the output?**
```java
int day = 2;
switch (day) {
    case 1: System.out.print("M");
    case 2: System.out.print("T");
    case 3: System.out.print("W"); break;
    default: System.out.print("D");
}
```
- A. `T`
- B. `TW`
- C. `TWD`
- D. Compilation fails

**Q11. What is the result?**
```java
for (int i = 0; i < 3; i++) ;
System.out.println(i);
```
- A. `2`
- B. `3`
- C. Nothing is printed
- D. Compilation fails

**Q12. What is the output?**
```java
int x = 10;
do {
    x--;
} while (x > 5);
System.out.println(x);
```
- A. `4`
- B. `5`
- C. `10`
- D. Infinite loop

**Q13. Which two print `true`?** (choose two)
- A. `System.out.println(5 == 5.0);`
- B. `System.out.println('a' == 97);`
- C. `System.out.println(true == 1);`
- D. `System.out.println("a" == 'a');`

---

## Chapter 3 — Core Java APIs

**Q14. What is the output?**
```java
String s = "Hello";
s.concat(" World");
System.out.println(s);
```
- A. `Hello World`
- B. `Hello`
- C. ` World`
- D. Compilation fails

**Q15. What is the output?**
```java
String a = "Java";
String b = "Ja";
b += "va";
System.out.println((a == b) + " " + a.equals(b));
```
- A. `true true`
- B. `false true`
- C. `false false`
- D. `true false`

**Q16. What is the output?**
```java
String s = "abcdef";
System.out.println(s.substring(2, 4));
```
- A. `bcd`
- B. `cd`
- C. `bcde`
- D. `cde`

**Q17. What is the output?**
```java
StringBuilder sb = new StringBuilder("abc");
sb.append("de").insert(0, "x").deleteCharAt(1);
System.out.println(sb);
```
- A. `xabcde`
- B. `xbcde`
- C. `abcde`
- D. `xabde`

**Q18. Which two compile?** (choose two)
- A. `int[] a = new int[3];`
- B. `int[] b = new int[3]{1, 2, 3};`
- C. `int[] c = new int[]{1, 2, 3};`
- D. `int d[]; d = {1, 2};`
- E. `int e[] = new int;`

**Q19. What is the output?**
```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
list.remove(1);
System.out.println(list);
```
- A. `[20]`
- B. `[10]`
- C. `[]`
- D. An exception is thrown at runtime

**Q20. What is the output?**
```java
Integer a = 100, b = 100;
Integer c = 200, d = 200;
System.out.println((a == b) + " " + (c == d));
```
- A. `true true`
- B. `true false`
- C. `false true`
- D. `false false`

**Q21. What is the result?**
```java
Integer i = null;
int j = i;
```
- A. `j` is 0
- B. Compilation fails
- C. `NullPointerException` is thrown at runtime
- D. `NumberFormatException` is thrown at runtime

**Q22. What is the output?**
```java
LocalDate d = LocalDate.of(2027, Month.JUNE, 28);
d.plusDays(5);
System.out.println(d);
```
- A. `2027-07-03`
- B. `2027-06-28`
- C. Compilation fails
- D. An exception is thrown at runtime

---

## Chapter 4 — Methods and Encapsulation

**Q23. Which two method declarations compile?** (choose two)
- A. `void go(int... x) { }`
- B. `void go(int x...) { }`
- C. `void go(String... words, int n) { }`
- D. `void go(int n, String... words) { }`
- E. `void go(int... x, int... y) { }`

**Q24. Given:**
```java
public class A {
    public A(int x) { }
}
public class B {
    public static void main(String[] args) {
        A a = new A();
    }
}
```
What is the result?
- A. An `A` object is created
- B. Compilation fails in class `A`
- C. Compilation fails in class `B`
- D. An exception is thrown at runtime

**Q25. What is the output?**
```java
public class Over {
    static void go(long x) { System.out.println("long"); }
    static void go(Integer x) { System.out.println("Integer"); }
    public static void main(String[] args) { go(5); }
}
```
- A. `long`
- B. `Integer`
- C. Compilation fails
- D. An exception is thrown at runtime

**Q26. What is the output?**
```java
public class Pass {
    static void change(int[] arr) {
        arr[0] = 99;
        arr = new int[5];
        arr[1] = 1;
    }
    public static void main(String[] args) {
        int[] a = new int[2];
        change(a);
        System.out.println(a[0] + " " + a[1]);
    }
}
```
- A. `99 0`
- B. `99 1`
- C. `0 0`
- D. `0 1`

**Q27. Which two constructors compile?** (choose two)
```java
public class C {
    int x;
    // constructor goes here
}
```
- A. `C() { this(5); }` followed by `C(int x) { this.x = x; }`
- B. `C() { super(); this(5); }` followed by `C(int x) { this.x = x; }`
- C. `C() { if (true) super(); }`
- D. `C(int x) { super(); this.x = x; }`
- E. `C() { super(5); }`

**Q28. What is the result?**
```java
public class S {
    int x = 5;
    public static void main(String[] args) {
        System.out.println(x);
    }
}
```
- A. `5`
- B. `0`
- C. Compilation fails
- D. An exception is thrown at runtime

**Q29. Which two lambda assignments compile for `Predicate<String>`?** (choose two)
- A. `Predicate<String> p = s -> s.isEmpty();`
- B. `Predicate<String> p = (String s) -> s.isEmpty();`
- C. `Predicate<String> p = s -> { s.isEmpty(); };`
- D. `Predicate<String> p = String s -> s.isEmpty();`
- E. `Predicate<String> p = () -> true;`

---

## Chapter 5 — Class Design

**Q30. Given the method in class `Parent`:**
```java
protected Number calc() throws IOException { ... }
```
Which method can appear in a subclass without a compilation problem?
- A. `Number calc() { ... }`
- B. `protected Object calc() { ... }`
- C. `public Integer calc() { ... }`
- D. `protected Number calc() throws Exception { ... }`

**Q31. What is the output?**
```java
class A { int x = 1; }
class B extends A { int x = 2; }
public class Main {
    public static void main(String[] args) {
        A a = new B();
        B b = new B();
        System.out.println(a.x + " " + b.x);
    }
}
```
- A. `1 2`
- B. `2 2`
- C. `1 1`
- D. Compilation fails

**Q32. What is the result?**
```java
class P {
    P() { System.out.print("P"); }
}
class C extends P {
    C() { System.out.print("C"); }
}
public class Main {
    public static void main(String[] args) { new C(); }
}
```
- A. `C`
- B. `PC`
- C. `CP`
- D. Compilation fails

**Q33. Which two statements are true about interfaces in Java 8?** (choose two)
- A. Interface fields are implicitly `public static final`
- B. A `default` method must have a body
- C. `static` interface methods are inherited by implementing classes
- D. An interface method may be `private`
- E. Interfaces can have constructors

**Q34. What is the result?**
```java
interface A { default String name() { return "A"; } }
interface B { default String name() { return "B"; } }
class C implements A, B { }
```
- A. `C.name()` returns `"A"`
- B. `C.name()` returns `"B"`
- C. Compilation fails
- D. An exception is thrown at runtime

**Q35. What is the result?**
```java
class Animal { }
class Dog extends Animal { void bark() { System.out.println("woof"); } }
class Cat extends Animal { }
public class Main {
    public static void main(String[] args) {
        Animal a = new Dog();
        Cat c = (Cat) a;
        System.out.println("done");
    }
}
```
- A. `done`
- B. Compilation fails on the cast
- C. `ClassCastException` is thrown at runtime
- D. `NullPointerException` is thrown at runtime

**Q36. What is the result?**
```java
abstract class X { abstract void go(); }
class Y extends X { }
```
- A. `Y` compiles because it inherits `go()`
- B. Compilation fails unless `Y` is declared `abstract` or implements `go()`
- C. `Y` compiles and `go()` does nothing
- D. Compilation fails because abstract classes cannot be extended

---

## Chapter 6 — Exceptions

**Q37. What is the result?**
```java
try {
    throw new IOException();
} catch (Exception e) {
    System.out.print("E");
} catch (IOException e) {
    System.out.print("I");
}
```
- A. `E`
- B. `EI`
- C. Compilation fails
- D. `IOException` is thrown at runtime

**Q38. What is the output?**
```java
static int go() {
    try {
        return 1;
    } finally {
        return 2;
    }
}
public static void main(String[] args) {
    System.out.println(go());
}
```
- A. `1`
- B. `2`
- C. Compilation fails
- D. `finally` never runs after a `return`

**Q39. Which exception does this line throw at runtime?**
```java
Object o = "hello";
Integer i = (Integer) o;
```
- A. `NumberFormatException`
- B. `ClassCastException`
- C. `NullPointerException`
- D. Compilation fails

**Q40. Which two exception types must be handled or declared (checked exceptions)?** (choose two)
- A. `IOException`
- B. `NullPointerException`
- C. `FileNotFoundException`
- D. `StackOverflowError`
- E. `ArithmeticException`

---

# Answer Key and Explanations

| Q | Answer | Why |
| --- | --- | --- |
| 1 | B, C | Identifiers cannot start with a digit (A) or contain `-` (E); `class` is reserved (D). `_amount` is legal and `Int` is legal because Java is case-sensitive (`int` is the reserved word). |
| 2 | A | Static and instance fields get default values (`0` for `int`). Local variables would need explicit initialization, but there are none here. |
| 3 | B | The static block runs once at class load (`s`), then for each object: instance initializer (`i`) then constructor (`c`), giving `s i c i c`. |
| 4 | A, C | The JVM needs `public static void main(String[] or String...)`. Modifier order is free (A), and `String args[]` is legal array syntax (C). B lacks `static`, D has a wrong return type, E is not `main` (Java is case-sensitive). |
| 5 | B | `b1` and `b2` were two references to the same single object. After both are null, one object is eligible. |
| 6 | B, C | A: an integer literal defaults to `int`, and 2 trillion does not fit; the `L` suffix (B) fixes it. `1_0` is a legal int literal (C). D mixes a `double` into an `int` without a cast, E assigns a `double` literal to `float` without a cast or `f` suffix. |
| 7 | C | `x += 3` compiles (compound assignment casts implicitly), but `x = x + 3` promotes to `int` and does not implicitly narrow back to `short`. |
| 8 | B | `x++` yields 5 (x becomes 6), then `++x` yields 7. So `y = 5 + 7 = 12` and `x` ends at 7. |
| 9 | B, D | `switch` supports `byte`, `short`, `char`, `int`, their wrappers, `String` and enums. Not `long`, `boolean` or `double`. |
| 10 | B | `case 2` matches, prints `T`, falls through to `case 3` which prints `W` and breaks. `default` is skipped. |
| 11 | D | The loop variable `i` is scoped to the `for` statement; using it after the loop is a compile error. |
| 12 | B | The body runs while `x > 5`: x goes 10, 9, 8, 7, 6, then 5, at which point the condition is false. |
| 13 | A, B | `5 == 5.0` promotes to `double` (true); `'a' == 97` promotes `char` to `int` (true). `boolean` and `int` are not comparable (C), and a `String` reference is never numerically equal to a `char` (D). |
| 14 | B | Strings are immutable; `concat` returns a new string that is discarded. `s` is unchanged. |
| 15 | B | `b` is computed at runtime, so it is a new object outside the pool: `==` is false. `equals` compares content: true. |
| 16 | B | `substring(begin, end)` includes `begin`, excludes `end`: indexes 2 and 3 give `cd`. |
| 17 | B | After `append`: `abcde`; after `insert(0, "x")`: `xabcde`; `deleteCharAt(1)` removes the `a`: `xbcde`. |
| 18 | A, C | A and C are standard legal forms. B is invalid: you cannot give both a size and initializer values. D is invalid: `{1, 2}` is only allowed at the point of declaration. E is invalid: `new int` without a size or initializer does not compile. |
| 19 | B | With an `ArrayList<Integer>`, the argument `1` is an `int`, so the `remove(int index)` overload is chosen: the element at index 1 (the value 20) is removed. |
| 20 | B | `Integer` caches values from -128 to 127, so 100 and 100 are the same object (`==` true) but 200 and 200 are different objects (`==` false). Always compare with `equals`. |
| 21 | C | The line compiles (unboxing a `null Integer` is allowed by the compiler), but unboxing calls `intValue()` on null, throwing `NullPointerException` at runtime. |
| 22 | B | `LocalDate` is immutable; `plusDays(5)` returns a new date that is discarded. The original is printed. |
| 23 | A, D | Varargs must be last and there can be only one per method. B has the ellipsis in the wrong place, C puts a normal parameter after varargs, E has two varargs. |
| 24 | C | Class `A` defines a constructor with an argument, so the compiler does not generate a no-arg constructor. `new A()` in `B` does not compile. |
| 25 | A | For an `int` argument, widening to `long` beats autoboxing to `Integer`. Order: exact match, widening, boxing, varargs. |
| 26 | A | Java is pass-by-value, but the value here is a reference. Mutating `arr[0]` affects the caller's array; reassigning `arr` inside the method changes only the local copy, so `arr[1] = 1` writes to the new array and is lost. |
| 27 | A, D | `this(...)` must be the first statement (A is fine, B is not, because `super()` comes first). C is invalid: `super()` must be a direct first statement, not inside an `if`. D is a normal valid constructor. E fails only if the superclass has no `(int)` constructor — in the generic case treat `super(5)` as valid-looking but check the parent; for this question the intended answers are A and D. |
| 28 | C | A static method cannot access an instance variable directly: there is no `this`. Compilation fails. |
| 29 | A, B | Parameter types are all-or-nothing (A and B both fine, D mixes styles and is invalid). C compiles syntactically but its block body returns nothing, so it does not satisfy `Predicate.test`'s boolean return: compilation fails. E passes no parameter, which does not match a one-argument predicate. |
| 30 | C | Covariant return (`Integer` is a `Number`), visibility widened (`public`), and the checked exception dropped: all allowed. A reduces visibility (invalid), B changes the return type non-covariantly (invalid), D throws a broader checked exception (invalid). |
| 31 | A | Fields are not polymorphic: they are resolved by the reference type. `a.x` uses `A`'s field (1); `b.x` uses `B`'s field (2). |
| 32 | B | `C()` implicitly calls `super()` first, so `P` prints, then `C`. |
| 33 | A, B | Interface fields are constant, and `default` methods require a body. Static interface methods are not inherited (C false), private interface methods arrived in Java 9 (D false), interfaces have no constructors (E false). |
| 34 | C | `C` inherits two conflicting `default` methods with the same signature and does not override one: the class does not compile. |
| 35 | C | The cast `(Cat) a` compiles because `Cat` and `Dog` share the `Animal` hierarchy, but the object is a `Dog`, so a `ClassCastException` is thrown before `done` prints. |
| 36 | B | A concrete subclass must implement every inherited abstract method, or itself be declared abstract. |
| 37 | C | `IOException` is a subclass of `Exception`, so the second catch is unreachable: compilation fails. Catch most specific first. |
| 38 | B | `finally` runs even after a `return` in `try`, and its own `return` overrides the result. |
| 39 | B | The cast compiles (same hierarchy via `Object`) but a `String` is not an `Integer`, so `ClassCastException` is thrown at runtime. |
| 40 | A, C | `IOException` and `FileNotFoundException` are checked exceptions. `NullPointerException` and `ArithmeticException` extend `RuntimeException`, and `StackOverflowError` is an `Error`: none need handling or declaration. |

## Scoring guide

- 36–40 correct (90%+): exam-ready; keep mock cycles going.
- 30–35 correct (75–90%): on track; drill the missed chapters in your weak-area sprints (Weeks 17–20).
- Below 30: re-read the missed chapters' sections and redo the chapter review questions before the next mock.

## Legitimate sources for more questions

- Book 1: 6 × 20 chapter review questions + the 20-question Assessment Test + the online test bank (3 full practice exams, 200+ flashcards) included with the book.
- Book 2: ~40 questions per topic chapter (Ch2–Ch6) + the 60-question OCA practice exam (Ch7).
- Third-party exam simulators (Enthuware, Whizlabs) for full-length realistic exams in Weeks 21–23.