# Final Mock Exam - 1Z0-808 Simulation

**Conditions:** 70 questions, 150 minutes, passing score 65% (46 correct). Take it in one sitting, on paper, with a timer (Wed 12 May 2027 and again Wed 9 Jun 2027). Some questions require ONE answer, some require TWO - the stem tells you. Assume a `main` method wraps any snippet shown, and that needed imports (`java.util.*`, `java.time.*`) are present. The answer key with explanations follows the questions.

## Questions

**1.** Which is a valid JVM entry point?
A. `public static int main(String[] args)`
B. `public void main(String[] args)`
C. `public static void main(String... args)`
D. `public static void Main(String[] args)`

**2.** Which TWO are valid identifiers?
A. `$money`
B. `2fast`
C. `_$x`
D. `class`

**3.** What is the result?
```java
int x = 1;
System.out.println(x++ + " " + x);
```
A. `1 2`
B. `2 2`
C. `1 1`
D. Does not compile

**4.** What is the default value of an instance field of type `double`?
A. `null`
B. `0`
C. `0.0`
D. Undefined

**5.** How many objects are eligible for garbage collection after line 4?
```java
StringBuilder sb1 = new StringBuilder("x");  // 1
StringBuilder sb2 = new StringBuilder("y");  // 2
sb1 = sb2;                                   // 3
sb1 = null;                                  // 4
```
A. 0
B. 1
C. 2
D. Cannot be determined

**6.** What is the result?
```java
public class I {
    static { System.out.print("A"); }
    { System.out.print("B"); }
    public I() { System.out.print("C"); }
    public static void main(String[] x) { new I(); new I(); }
}
```
A. `ABCABC`
B. `ABABC`
C. `ACABC`
D. `AABCBC`

**7.** Which line does NOT compile?
A. `int a = 1_0;`
B. `int b = 10_;`
C. `int c = 0x1F;`
D. `int d = 0b101;`

**8.** What is the result?
```java
byte b = 3;
b = b + 4;
```
A. `b` becomes 7
B. Does not compile
C. `b` becomes 7 with a warning
D. Overflow at runtime

**9.** What is the result?
```java
byte b = 3;
b += 4;
System.out.println(b);
```
A. Does not compile
B. `7`
C. `7.0`
D. An exception

**10.** What is the result?
```java
Object o = false ? 2 : 3.0;
System.out.println(o);
```
A. `2`
B. `2.0`
C. `3.0`
D. Does not compile

**11.** Which type is NOT valid in a `switch` statement?
A. `char`
B. `String`
C. `long`
D. `byte`

**12.** What is the result?
```java
int n = 3;
switch (n) {
    case 1: System.out.print("1");
    case 3: System.out.print("3");
    case 5: System.out.print("5");
    default: System.out.print("D");
}
```
A. `3`
B. `35D`
C. `3D`
D. `35`

**13.** What is the result?
```java
while (false) { }
System.out.println("done");
```
A. Prints `done`
B. Infinite loop
C. Does not compile: unreachable statement
D. Compiles, prints nothing

**14.** What is the result?
```java
int n = 5;
do { n--; } while (n > 3);
System.out.println(n);
```
A. `2`
B. `3`
C. `4`
D. `5`

**15.** What is the result?
```java
for (int i = 0; i < 2; i++) { }
System.out.println(i);
```
A. `2`
B. `1`
C. Does not compile
D. `0`

**16.** What is the result?
```java
int total = 0;
outer:
for (int i = 0; i < 2; i++) {
    for (int j = 0; j < 3; j++) {
        if (j == 1) continue outer;
        total += 10;
    }
}
System.out.println(total);
```
A. `20`
B. `60`
C. `0`
D. Does not compile

**17.** What is the result?
```java
String s = "hi";
s.concat("!");
s.toUpperCase();
System.out.println(s);
```
A. `HI!`
B. `hi`
C. `HI`
D. `hi!`

**18.** What is the result?
```java
String a = "go";
String b = new String("go");
System.out.println((a == b) + " " + a.equals(b));
```
A. `false true`
B. `true true`
C. `false false`
D. Does not compile

**19.** What is the result of `"certificate".substring(3, 6)`?
A. `tif`
B. `rti`
C. `rtif`
D. `tifi`

**20.** What is the result of `"banana".indexOf("na")`?
A. `2`
B. `4`
C. `-1`
D. `3`

**21.** What is the result?
```java
StringBuilder sb = new StringBuilder("abc");
System.out.println(sb.append("d").insert(0, "z").length());
```
A. `4`
B. `5`
C. `19`
D. Does not compile

**22.** What is the result?
```java
StringBuilder sb = new StringBuilder("abcd");
sb.delete(1, 3).append("XY");
System.out.println(sb);
```
A. `adXY`
B. `abXY`
C. `ad`
D. `abcXY`

**23.** Which method returns a `char` when called on a `String`?
A. `substring(0)`
B. `charAt(0)`
C. `indexOf('a')`
D. `toUpperCase()`

**24.** What is printed by `System.out.println(new boolean[2][0])`? (array of arrays)
A. `[[false, false]]`
B. Something like `[[Z@1b6d3586]`: the inner arrays are objects
C. `[[false]]`
D. Does not compile

**25.** What is the result?
```java
int[] a = {1};
System.out.println(a[1]);
```
A. `0`
B. Does not compile
C. `ArrayIndexOutOfBoundsException` at runtime
D. `1`

**26.** What is the result?
```java
int[][] a = new int[2][];
a[0] = new int[2];
System.out.println(a[0][1] + " " + a[1]);
```
A. `0 null`
B. `0 0`
C. Does not compile
D. NullPointerException

**27.** What is the result?
```java
String[] s = {"b", "A", "a"};
Arrays.sort(s);
System.out.println(s[0] + s[1] + s[2]);
```
A. `Aab`
B. `aAb`
C. `Aba`
D. `abA`

**28.** What is known about `Arrays.binarySearch(arr, key)` when `arr` is NOT sorted?
A. It always returns a negative number
B. It throws an exception
C. The result is unpredictable/undefined
D. It sorts first, then searches

**29.** What is the result?
```java
List<Integer> list = new ArrayList<>();
list.add(5); list.add(6); list.add(7);
list.remove(1);
System.out.println(list);
```
A. `[5, 7]`
B. `[6, 7]`
C. `[5, 6]`
D. Does not compile

**30.** What is the result?
```java
List<String> list = new ArrayList<>();
list.add("a"); list.add("b");
System.out.println(list.set(1, "c") + " " + list);
```
A. `b [a, c]`
B. `c [a, c]`
C. `b [a, b]`
D. Does not compile

**31.** Given `List<String> list = List.of("a", "b");` (Java 9+), what is the result of `list.add("c")`?
A. `list` becomes `[a, b, c]`
B. Does not compile
C. An `UnsupportedOperationException` is thrown at runtime
D. Nothing happens

**32.** What is the result?
```java
Integer i1 = 100, i2 = 100, i3 = 300, i4 = 300;
System.out.println((i1 == i2) + " " + (i3 == i4));
```
A. `true true`
B. `true false`
C. `false false`
D. `false true`

**33.** What is the result of `Integer.parseInt("12.5")`?
A. `12`
B. `13`
C. `NumberFormatException` at runtime
D. Does not compile

**34.** What is the result?
```java
Integer n = null;
System.out.println(n + 1);
```
A. `1`
B. Does not compile
C. `NullPointerException` at runtime
D. `null1`

**35.** What is the result?
```java
LocalDate d = LocalDate.of(2027, 6, 15);
d.plusWeeks(2);
System.out.println(d);
```
A. `2027-06-29`
B. `2027-06-15`
C. `2027-07-01`
D. Does not compile

**36.** What is the result?
```java
Period p = Period.ofYears(1).plusMonths(2);
System.out.println(p.getMonths() + " " + p.getYears());
```
A. `14 0`
B. `2 1`
C. `14 1`
D. Does not compile

**37.** What is the result?
```java
System.out.println(LocalDate.of(2027, 2, 3)
    .format(DateTimeFormatter.ofPattern("MM dd, yy")));
```
A. `02 03, 27`
B. `2 3, 27`
C. `February 03, 27`
D. Does not compile

**38.** Which signature compiles?
A. `static void go() public { }`
B. `public static void go() { }`
C. `void public static go() { }`
D. `static public void() go { }`

**39.** Which varargs declaration is legal?
A. `void m(int... x, int y)`
B. `void m(int... x, int... y)`
C. `void m(int y, int... x)`
D. `void m(int... x) { } void m(int... x) { }` (duplicate in one class)

**40.** Given `void m(int x)`, `void m(long x)`, `void m(Integer x)`: what does `m(5)` call?
A. `m(int)`
B. `m(long)`
C. `m(Integer)`
D. Ambiguous

**41.** Given `void m(Object o)` and `void m(String s)`: what does `m(null)` call?
A. `m(Object)`
B. `m(String)`: the most specific type wins
C. Ambiguous: compile error
D. Runtime exception

**42.** Which line in a `static` method does NOT compile (instance variable `int v` exists in the class)?
A. `System.out.println(v);`
B. `System.out.println(new ThisClass().v);`
C. `System.out.println("static");`
D. Both A and a local variable use are fine

**43.** Which static import compiles?
A. `import static java.lang.Math.max;`
B. `static import java.lang.Math.max;`
C. `import java.lang.Math.static max;`
D. `import static java.lang.Math.*;` only

**44.** Given `class A { public A(int x) { } }`, what is the result of `new A()` in the same class?
A. Compiles: x defaults to 0
B. Does not compile: the default constructor is gone
C. Runtime exception
D. Compiles with a warning

**45.** Which constructor body compiles?
A. `A() { int x = 1; this(); }`
B. `A() { this(1); System.out.println(); }`
C. `A() { super(); this(1); }`
D. `A() { this(1); super(); }`

**46.** What is the result?
```java
public static void change(StringBuilder sb) { sb.append("!"); }
public static void main(String[] a) {
    StringBuilder sb = new StringBuilder("go");
    change(sb);
    System.out.println(sb);
}
```
A. `go`
B. `go!`
C. `!`
D. Does not compile

**47.** For a `boolean` property `empty`, the JavaBeans getter is:
A. `getEmpty()`
B. `isEmpty()`
C. `boolean empty()`
D. `empty()`

**48.** Which set of requirements makes a class immutable?
A. Private fields + getters
B. Private final fields, no setters, defensive copies
C. Final class only
D. All methods final

**49.** Which lambda compiles for `Runnable r = ...`?
A. `() -> System.out.println("x")`
B. `x -> System.out.println("x")`
C. `() -> return`
D. `System.out::println("x")`

**50.** What is the result?
```java
Predicate<String> p = s -> s.isEmpty();
System.out.println(p.test(""));
```
A. `true`
B. `false`
C. Does not compile
D. An exception

**51.** What is the result?
```java
int n = 10;
Runnable r = () -> System.out.println(n);
n = 20;
r.run();
```
A. `10`
B. `20`
C. Does not compile: `n` is not effectively final
D. An exception

**52.** What is the result?
```java
class P { P() { System.out.print("P"); } }
class C extends P { C() { System.out.print("C"); } }
new C();
```
A. `PC`
B. `CP`
C. `C`
D. Does not compile

**53.** What is the result?
```java
class P { P(String s) { System.out.print("P" + s); } }
class C extends P {
    C() { super("x"); System.out.print("C"); }
}
new C();
```
A. `PxC`
B. `CPx`
C. Does not compile
D. `Cx`

**54.** Given:
```java
class A { public void go() { } }
class B extends A { private void go() { } }
```
A. Compiles
B. Does not compile: cannot reduce visibility
C. Compiles with a warning
D. Runtime exception

**55.** Given `class A { A make() { return new A(); } }` and subclass `B` declaring `B make() { return new B(); }`:
A. Compiles: covariant return type
B. Does not compile
C. Compiles with a warning
D. Runtime exception

**56.** What is the result?
```java
class A { static void go() { System.out.print("A"); } }
class B extends A { static void go() { System.out.print("B"); } }
A ref = new B();
ref.go();
```
A. `A`
B. `B`
C. Does not compile
D. Runtime exception

**57.** What is the result?
```java
class A { int v = 1; }
class B extends A { int v = 2; }
A ref = new B();
System.out.println(ref.v);
```
A. `1`
B. `2`
C. `12`
D. Does not compile

**58.** What is the result?
```java
class A { void go() { System.out.print("A"); } }
class B extends A { void go() { System.out.print("B"); } }
A ref = new B();
ref.go();
```
A. `A`
B. `B`
C. Does not compile
D. Runtime exception

**59.** What is the result of `new AbstractType()` where `AbstractType` is an abstract class?
A. Runtime exception
B. Compiles if it has a constructor
C. Does not compile
D. Creates an object with default implementations

**60.** Given:
```java
abstract class A { abstract void go(); }
class B extends A { }
```
A. Compiles
B. Does not compile: `B` must implement `go()` or be abstract
C. Compiles with a warning
D. Runtime exception

**61.** Given `interface I { int N = 5; }`, what is the result of `N = 6;` inside an implementing class?
A. `N` becomes 6
B. Does not compile: `N` is implicitly final
C. Compiles with a warning
D. Runtime exception

**62.** Given two interfaces each declaring `default String name()`, what must a class implementing BOTH do?
A. Nothing: the first interface wins
B. Override `name()` or the code does not compile
C. Mark the class abstract
D. Nothing: it is a runtime choice

**63.** Given `interface U { static void u() { } }` and `class V implements U`, which call compiles?
A. `new V().u()`
B. `V.u()`
C. `U.u()`
D. All of them

**64.** What is the result?
```java
String s = "x";
StringBuilder sb = (StringBuilder) s;
```
A. Compiles; exception at runtime
B. Does not compile: unrelated types
C. Compiles and runs
D. Compiles with a warning

**65.** What is the result?
```java
Object o = "text";
Integer i = (Integer) o;
```
A. Does not compile
B. `ClassCastException` at runtime
C. Prints `text`
D. Compiles with a warning and runs

**66.** What is the result?
```java
Object o = new StringBuilder("x");
System.out.println(o instanceof String);
```
A. `true`
B. `false`
C. Does not compile
D. An exception

**67.** What is the result?
```java
try {
    throw new RuntimeException();
} catch (Exception e) {
    System.out.println("1");
} catch (RuntimeException e) {
    System.out.println("2");
}
```
A. Prints `1`
B. Prints `2`
C. Does not compile: unreachable catch
D. Prints `12`

**68.** What is the result?
```java
static int go() {
    try { return 5; }
    finally { System.out.print("F"); }
}
main: System.out.println(go());
```
A. `F5`
B. `5F`
C. `5`
D. Does not compile

**69.** What is the result?
```java
static int go() {
    try { return 1; }
    finally { return 9; }
}
```
A. `1`
B. `9`
C. Compile error
D. Runtime exception

**70.** Which multi-catch compiles?
A. `catch (Exception | RuntimeException e)`
B. `catch (java.io.IOException | java.sql.SQLException e)`
C. `catch (Throwable | Exception e)`
D. `catch (Exception | Error e)` where both are related types

## Answer key and explanations

| # | Ans | Explanation |
| --- | --- | --- |
| 1 | C | `String...` is a valid main parameter; wrong return type, missing `static`, or wrong capitalization fails the JVM launcher. |
| 2 | A, C | `$money` and `_$x` are valid; B starts with a digit; D is a reserved word. |
| 3 | A | `x++` yields 1 (then x=2); the second `x` reads 2: `1 2`. |
| 4 | C | Instance numeric fields default to `0.0` for double. |
| 5 | B | After line 3 the "x" object has no references; `sb1 = null` only drops the shared reference to "y", still held by `sb2`: 1 eligible. |
| 6 | B | Static block once (`A`); each object: instance block then constructor: `A B C B C`. |
| 7 | B | An underscore cannot be at the start or end of a numeric literal; the others are valid literals. |
| 8 | B | `b + 4` promotes to int; assigning int to byte needs a cast. |
| 9 | B | Compound assignment implicitly casts back to byte: 7. |
| 10 | C | Ternary promotes int to double: prints `3.0`. |
| 11 | C | `long` is never allowed in switch. |
| 12 | B | Case 3 matches, falls through case 5 and default: `35D`. |
| 13 | C | `while(false)` makes the next statement unreachable: compile error. |
| 14 | B | Body runs while n > 3: n ends at 3. |
| 15 | C | Loop variable is out of scope after the loop. |
| 16 | A | j=0 adds 10, j=1 continues to outer, each outer iteration: i=0 and i=1, so 2 additions: 20. |
| 17 | B | Strings are immutable; results discarded. |
| 18 | A | `new String("go")` creates a distinct object, so `==` is false; `equals` compares content: true. |
| 19 | A | substring(3,6): indexes 3,4,5: `tif`. |
| 20 | A | First occurrence of "na" at index 2. |
| 21 | B | `abc` + `d` = `abcd`; inserting `z` at index 0 gives `zabcd`, length 5. |
| 22 | A | delete(1,3) removes indexes 1,2: `ad`; append XY: `adXY`. |
| 23 | B | `charAt` returns char; substring/toUpperCase return String; indexOf returns int. |
| 24 | B | Printing an array shows its object representation, not its contents. |
| 25 | C | Valid index is 0 only; compiles, throws at runtime. |
| 26 | A | Inner array defaults to 0; `a[1]` was never assigned: null. |
| 27 | A | Case-sensitive sort: uppercase first, then lowercase alphabetical: `Aab`. |
| 28 | C | binarySearch requires a sorted array; otherwise undefined. |
| 29 | A | `remove(1)` is by index: removes 6. |
| 30 | A | `set` returns the old element (`b`); list becomes `[a, c]`. |
| 31 | C | `List.of` is immutable: UnsupportedOperationException at runtime. |
| 32 | B | Integer cache -128..127: 100s same object; 300s distinct. |
| 33 | C | parseInt accepts only integer literals. |
| 34 | C | Unboxing null throws NPE. |
| 35 | B | LocalDate is immutable; the return value is discarded. |
| 36 | B | 1 year + 2 months: getMonths 2, getYears 1. |
| 37 | A | `MM` zero-padded month, `dd` zero-padded day, `yy` two-digit year. |
| 38 | B | Modifiers first, then return type, then name. |
| 39 | C | Varargs must be last and unique per method; D duplicates the same signature. |
| 40 | A | Exact primitive match wins. |
| 41 | B | With overloads, the most specific applicable type is chosen: String. |
| 42 | A | A static method cannot access an instance variable directly. |
| 43 | A | `import static package.Class.member;` (wildcard form D is also legal, but "only" makes it false). |
| 44 | B | Declaring A(int) removes the default constructor. |
| 45 | B | `this(...)` may be first; it cannot follow other statements (A) or combine with `super()` (C, D). |
| 46 | B | The copied reference still points to the caller's object: append is visible. |
| 47 | B | Boolean getters use the `is` prefix. |
| 48 | B | Private final fields, no setters, defensive copies. |
| 49 | A | Zero-parameter lambda with an expression body. |
| 50 | A | `"".isEmpty()` is true. |
| 51 | C | `n` is reassigned after capture: not effectively final. |
| 52 | A | Parent constructor runs first: `P` then `C`. |
| 53 | A | `super("x")` prints `Px`, then `C`. |
| 54 | B | Override cannot reduce visibility from public to private. |
| 55 | A | Covariant return types are allowed. |
| 56 | A | Static methods are hidden; the reference type decides. |
| 57 | A | Fields are hidden; the reference type decides. |
| 58 | B | Instance methods are virtual: the runtime type's override runs. |
| 59 | C | Abstract classes cannot be instantiated. |
| 60 | B | A concrete subclass must implement all abstract methods. |
| 61 | B | Interface fields are implicitly public static final. |
| 62 | B | Conflicting default methods force an override. |
| 63 | C | Static interface methods are called only on the interface itself. |
| 64 | B | String and StringBuilder have no inheritance relationship: compile-time inconvertible types. |
| 65 | B | Casting Object compiles; runtime fails because the object is a String. |
| 66 | B | The object is a StringBuilder, not a String: false (no exception). |
| 67 | C | RuntimeException is a subclass of Exception: the second catch is unreachable. |
| 68 | A | finally runs before the return completes: `F` then `5`. |
| 69 | B | The finally return overrides the try return. |
| 70 | B | The two exceptions are unrelated types; A and C use parent-child pairs (illegal). |

## Scoring guide

- **46-52 (65-74%):** On track but fragile; review every wrong answer's topic before the retake.
- **53-59 (75-84%):** Good; polish the two weakest objectives.
- **60+ (85%+):** You are ready. Keep the last-week light schedule.
- **Under 46:** Do not book the exam yet; repeat Phase 8 (simulation weeks) for 1-2 weeks.