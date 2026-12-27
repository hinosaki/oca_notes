# OCA 1Z0-808: Hints and Assignments

Companion to the study plan. Each phase has **hints** (the traps the exam loves) and **assignments** (concrete homework with the code you should actually write and run). Dates refer to the study plan.

## Phase 0 - Diagnostic (28 Dec - 1 Jan)

**Assignments**
- Wed 30 Dec: take the Assessment Test timed. Write your score in the error log.
- Fri 1 Jan: install JDK 8, create `Hello.java`, compile with `javac Hello.java`, run with `java Hello`. Then try single-file execution: `java Hello.java` (JDK 11+ only). Note which JDK you installed and how that changes commands.

**Hints**
- The exam does NOT let you use an IDE. Force yourself to hand-trace code on paper from day one.
- Know your JDK: on JDK 8, `java Hello.java` does not compile on the fly; on newer JDKs it does. Exam questions assume classic `javac` then `java`.

## Phase 1 - Java Building Blocks (4 - 15 Jan)

**Hints**
- A `public` class must be in a file with the same name: `public class A {}` only compiles in `A.java`.
- Elements in a class can appear in almost any order (package first, imports after package, class last), but a single-file class cannot repeat a package statement.
- `import java.util.*;` then `import java.sql.*;` compiles, but using `Date` without qualification does not: ambiguity error.
- Local variables have NO default value: using one before assignment is a compile error. Instance/static fields DO get defaults (`0`, `0.0`, `false`, `null`, `'\u0000'`).
- Order of initialization: field declarations and instance initializer blocks in text order, then the constructor. Static equivalents run once, when the class is first used.
- GC eligibility: an object is eligible when no live reference reaches it (set to `null`, reassigned, or a "island of isolation"). You can never force GC; `finalize()` runs at most once and is deprecated.
- Valid identifiers: letters, digits, `_`, `$`, cannot start with a digit, no reserved words. `_` alone is a keyword from Java 9.
- `main()` valid forms: `public static void main(String[] args)`, `String args[]`, `var args` (newer JDKs). A missing `static` compiles but fails at runtime.

**Assignments**
- Mon 4 Jan: write a class with all three comment types; make one version where the filename is wrong and read the compiler error.
- Tue 5 Jan: create two packages; from package `b` import a class of package `a` three ways (fully qualified, single-type import, wildcard).
- Wed 6 Jan: write a class with a static field, an instance field, two initializer blocks and a constructor; print messages in each and predict the order before running.
- Thu 7 Jan: declare every primitive; write which literal types each accepts; test `byte b = 1; byte b2 = b + 1;` and note the error.
- Fri 8 Jan: declare `String one, int two;` and see why it fails; then list 5 legal and 5 illegal identifiers (try `$ok`, `2bad`, `_fine`, `class`).
- Mon 11 Jan: write a method that tries to print an unassigned local variable; fix it; make a static and instance version with defaults and print all defaults.
- Tue 12 Jan: write scope errors on purpose: use a variable declared inside a `for` loop outside it.
- Wed 13 Jan: create 3 objects in a loop, null them, then try to force GC (`System.gc()`); add a `finalize()` print to see if/when it runs.
- Thu-Fri 14-15 Jan: review questions + Mock 1.

## Phase 2 - Operators and Statements (18 - 29 Jan)

**Hints**
- `++` before or after: value used in the expression vs. value afterwards. `int x = 3; int y = x++ + ++x;` gives `y = 8` (3 + 5), `x = 5`. And `y = x++ + x++;` gives `y = 7` (3 + 4), `x = 5`.
- Numeric promotion: `byte`, `short`, `char` promote to `int` in arithmetic. `byte b = 1; byte c = b * 2;` does NOT compile; `byte c = 1 + 2;` DOES (compile-time constant fits).
- Compound assignment has an implicit cast: `byte b = 5; b += 3;` compiles; `b = b + 3;` does not.
- Ternary numeric promotion trap: `Object o = true ? 1 : 2.0;` gives a `Double` 1.0, not an `Integer`.
- `&&`/`||` short-circuit (right side may not run, watch `++` side effects); `&`/`|` always evaluate both sides.
- `switch`: works on `int`, `byte`, `short`, `char`, their wrappers, `String`, `enum`; NOT on `long`, `float`, `double`, `boolean`. Case values must be compile-time constants. No `break` = fallthrough.
- `if (x = 5)` does not compile: assignment yields `int`, not `boolean`.
- Loop traps: redeclaring a variable in the `for` init when it exists outside; using the loop variable after the loop (out of scope); `while(false) {}` makes following code unreachable (compile error); `do-while` always runs once.
- Labels: `break label` exits the labeled loop; `continue label` jumps to the labeled loop's next iteration.

**Assignments**
- Mon 18 Jan: on paper, predict results of `int x=5, y=10/4, z=10%4;` then run. Test `5/0` (int, exception) vs `5.0/0` (Infinity).
- Tue 19 Jan: write the `x++ + ++x` family of expressions; predict, run, compare.
- Wed 20 Jan: test short-circuit with a method that prints and returns a boolean: `false && m()`, `true | m()`, etc.
- Thu 21 Jan: write `if` with only a semicolon body (`if(true);`) and explain what compiles.
- Fri 22 Jan: build a switch on `String` and one on `int` with deliberate fallthrough; predict outputs.
- Mon 25 Jan: write a `do-while` whose condition is false from the start; count iterations.
- Tue 26 Jan: write 3 `for` loops: infinite, one printing 1..10 skipping multiples of 3, one summing digits of a number.
- Wed 27 Jan: nested loops with a label: break out of both loops from the inner one.
- Thu-Fri 28-29 Jan: review questions + Mock 2.

## Phase 3 - Core Java APIs (1 - 19 Feb)

**Hints**
- Strings are immutable: every "modification" returns a NEW String. `s.toUpperCase()` alone changes nothing unless assigned.
- Method chaining evaluates left to right: `" abc ".trim().charAt(1)` = `'a'`.
- `==` compares references; the pool makes `String a = "x"` and `String b = "x"` equal by `==`, but `new String("x")` is a different object. Use `equals()`.
- `substring(b, e)`: start inclusive, end exclusive. `indexOf` returns -1 when absent. `replace` replaces ALL occurrences. `trim()`/`strip()` remove surrounding whitespace.
- StringBuilder is mutable and chaining works in place; `deleteCharAt`, `insert`, `reverse` are not on String. `length()` vs `capacity()`.
- Arrays have a fixed `length` (field, no parentheses); `ArrayIndexOutOfBoundsException` for `arr[arr.length]`.
- `Arrays.sort` and `Arrays.binarySearch`: on an unsorted array, results are undefined - a classic exam trap.
- Multidimensional arrays: only the first size is required: `int[][] a = new int[3][];`.
- `ArrayList`: `remove(int)` removes by index, `remove(Object)` removes by value; with `List<Integer>`, `remove(1)` removes index 1, not the value 1. `set` returns the OLD element. `size()` not `length`.
- Autoboxing traps: `Integer i1 = 127, i2 = 127;` are `==` (cached); `128` values are not. Unboxing a `null` wrapper throws NPE. `Integer.parseInt("x")` throws NumberFormatException.
- `List.of(...)` (newer JDKs) is immutable; `Arrays.asList` has fixed size.
- Dates are immutable and created via factory methods (`LocalDate.of(...)`), NOT constructors; `plusDays` returns a new object. `Period.between` excludes the end month/day in months/days; `DateTimeFormatter.ofPattern` - remember `yyyy` vs `MM` vs `dd` vs `hh`.

**Assignments**
- Mon-Tue 1-2 Feb: write every String method example in a class `StringDrills`; predict each output first.
- Wed 3 Feb: chain 5 StringBuilder calls in one statement; predict result and capacity.
- Thu 4 Feb: prove pool behavior: literals, `new String`, `intern()`.
- Fri 5 Feb: sort an array of int and of String; binarySearch before and after sorting.
- Mon 8 Feb: build a 2D asymmetric array (triangle) and iterate it with nested loops.
- Tue 9 Feb: ArrayList drill: add, remove by index vs by Integer value, set, clear, contains, indexOf.
- Wed 10 Feb: wrapper drill: `Integer.valueOf("7")`, `parseInt`, comparisons of 127/128, unboxing null in arithmetic (catch the NPE).
- Thu 11 Feb: dates drill: create your birthday, add 100 days, print with a pattern, parse a string back.
- Mon 15 Feb: review questions timed; Tue 16 Feb fix errors; Wed 17 Feb PT Ch 5.
- Thu 18 Feb: 10 tiny programs, one per API type; Fri 19 Feb Mock 3.

## Phase 4 - Methods and Encapsulation (22 Feb - 5 Mar)

**Hints**
- Valid order of optional specifiers: `public/private/protected static abstract final synchronized native strictfp`. Any order among them is allowed; `default` methods live only in interfaces.
- Varargs: only one, must be last. `void m(int... x)` can be called with an int array; `void m(int[] x)` cannot with zero args.
- protected access: visible in the same package plus subclasses (only through subclass references when in another package).
- Static methods cannot use `this` or access instance members directly. Static state is shared by all instances. Static imports can make code ambiguous.
- Java is pass-by-value: primitives copy the value; object references copy the reference, so the object's fields can be mutated but reassigning the parameter does not affect the caller.
- Overload resolution order: exact match, then wider primitives, then autoboxing, then varargs. `short + short` promotes to `int`, so a `short` overload does not win. Wrapper vs primitive overloads: `remove(1)` on `List<Integer>` picks `int` index.
- Constructors: if you write any constructor, the default (no-arg) constructor disappears. `this(...)` or `super(...)` must be the first statement; you cannot have both.
- Encapsulation/JavaBeans: `getX`/`setX`, `isX` for boolean, all properties `private`. Immutable class: `private final` fields, no setters, defensive copies.
- Lambdas: `(a, b) -> a + b`; parameter types optional; one param without parentheses allowed; body `{}` requires `return` and semicolons; `var` parameters only when all have `var` (newer JDKs). Variables used inside must be effectively final.

**Assignments**
- Mon 22 Feb: write 6 legal and 6 illegal method signatures; explain each error.
- Tue 23 Feb: 4-package project testing every access modifier; compile one illegal `protected` access from another package and read the error.
- Wed 24 Feb: counter class with static vs instance counter; static initializer block that runs once; prove both.
- Thu 25 Feb: overload `call(int)`, `call(long)`, `call(Integer)`, `call(int...)`; predict which runs for `call(5)`, `call((short)5)`, `call(Integer.valueOf(5))`, `call()`.
- Fri 26 Feb: class with 3 overloaded constructors chained via `this(...)`; predict the print order.
- Mon 1 Mar: final-field initialization order drill (field init + init block + constructor).
- Tue 2 Mar: write an immutable `Money` class and try to break it from outside.
- Wed 3 Mar: 5 lambdas: no params, one param, two params, block body with return, `Predicate<String>`.
- Thu-Fri 4-5 Mar: review questions + Mock 4.

## Phase 5 - Class Design (8 - 26 Mar)

**Hints**
- Constructor chain: `super(...)` runs first (compiler inserts `super()` if you don't). Print order question: parent constructor body before child constructor body, but field initializers of the child run after `super()` returns.
- `this(...)` and `super(...)` cannot both be in one constructor; both must be first.
- Overriding rules: same signature, covariant return type allowed, cannot reduce visibility, cannot throw new/broader checked exceptions. `private`, `static`, `final` methods are NOT overridden (static = hidden).
- Fields are NOT polymorphic: the reference type decides which field/hiding variable you see; methods use the object type (virtual invocation).
- Abstract: `abstract` classes cannot be instantiated; an abstract method has no body and forces the class to be abstract; a concrete subclass must implement all abstract methods; `abstract` cannot combine with `private`, `final`, or `static`.
- Interfaces: variables are implicitly `public static final`; methods implicitly `public abstract` (unless `default` or `static`); a class implementing two interfaces with the same `default` method MUST override it; an interface can extend several interfaces; an abstract class may implement an interface without implementing all methods.
- Casting: upcast always ok; downcast compiles but may throw ClassCastException at runtime; casting incompatible object types (no relation) is a compile error. `instanceof` guards it.
- Polymorphic parameters: a method taking `Animal` accepts any `Dog`; the overridden method that runs is `Dog`'s.

**Assignments**
- Mon-Tue 8-9 Mar: 3-class chain `A -> B -> C`, constructors printing; predict output before running; add `this(...)` and `super(x)` variants.
- Wed 10 Mar: `super.method()` vs `method()` inside an override; call parent version of an overloaded method.
- Thu 11 Mar: write an illegal override (narrower visibility, different return type, added checked exception) and read each compiler error.
- Fri 12 Mar: hiding drill: parent and child fields with the same name, access via both reference types.
- Mon 15 Mar: abstract `Shape` with abstract `area()`; two concrete subclasses; try `new Shape()` and read the error.
- Tue-Wed 16-17 Mar: two interfaces with a common `default` method; one class implementing both (forced override); then a conflicting static method case.
- Thu 18 Mar: interface extending 2 interfaces; try default + same-named abstract in second interface.
- Fri 19 Mar: polymorphism drill: `Animal a = new Dog();` call overridden method, access field, cast, `instanceof`.
- Mon 22 Mar: virtual-method parameter drill: `feed(Animal)` receiving `Dog`.
- Tue-Fri 23-26 Mar: review questions, PT Ch 8, hierarchy drill, Mock 5.

## Phase 6 - Exceptions (29 Mar - 5 Apr)

**Hints**
- `try` needs `catch` or `finally`; `catch` blocks must go from most specific (subclass) to most general or it will not compile ("already been caught").
- `finally` runs even after `return` in try/catch; a `return` inside `finally` overrides any earlier return value. `finally` does NOT run on `System.exit()`.
- Checked exceptions must be caught or declared (`throws`); `RuntimeException` and `Error` need neither.
- `throw` = statement that throws one exception; `throws` = method declaration clause, comma-separated.
- Runtime traps: `ArithmeticException` for int `/0` (not for double, which gives Infinity); `NullPointerException` on calling a method on `null`; `ArrayIndexOutOfBoundsException`; `ClassCastException`; `NumberFormatException`; `IllegalArgumentException` (thrown programmatically); `StackOverflowError` (JVM, infinite recursion).
- Multi-catch: `catch (IOException | SQLException e)`; the types must not be in a parent-child relation; the parameter is implicitly final.
- A second exception thrown in a catch block replaces the first as the one that propagates.
- Printing: `printStackTrace()`, `getMessage()`, `toString()` differ in detail level.

**Assignments**
- Mon 29 Mar: write and run: `throw new RuntimeException("x")` vs declaring `throws Exception`; then a checked exception caught vs declared.
- Tue 30 Mar: try/catch/finally with a `return` in try and a print in finally; predict the returned value; then add `return` in finally.
- Wed 31 Mar: catch order drill: `catch (Exception)` before `catch (RuntimeException)` and read the compile error; then a legal multi-catch.
- Thu 1 Apr: table of 8 exception types with JVM-thrown vs program-thrown; write one snippet per type that triggers it.
- Fri 2 Apr + Mon 5 Apr: review questions, PT Ch 9, Mock 6.

## Phase 7 - Consolidation (6 - 23 Apr)

**Hints**
- You now know the material; this phase is about SPEED and about reading the question stem: "which two", "what is the result", "does it compile".
- Re-read SG Appendix B "Taking the Test" pp. 359-366: process of elimination and time budgeting.

**Assignments**
- Daily: full PT chapters as scheduled. For every wrong answer write one line in the error log: topic + the rule you missed.
- Fri 16 Apr: Mock 7 (mixed Ch 1-3). Tue 20 Apr: Mock 8 (mixed Ch 4-6). Review each the same day.

## Phase 8 - Simulation (26 Apr - 28 May)

**Hints**
- Simulate the real thing: 70 questions, 150 minutes, no interruptions, no IDE, one sheet of paper.
- Budget 2 minutes per question; flag and skip anything over 2.5 minutes; return at the end. Never leave blanks - there is no penalty for guessing.

**Assignments**
- Follow the simulation calendar; keep the score of every mock in one table: date, mock, score, weakest objective.
- Wed 12 May: Final Mock #1 (70 Q). Thu-Fri 27-28 May: Mock 9 + review.

## Phase 9 - Final sprint (31 May - 25 Jun)

**Hints**
- The last week is for confidence, not new content. Sleep matters more than one more mock (SG p. 366).
- On exam day: read every option before answering; watch "does not compile" vs "exception at runtime" vs "runs fine".

**Assignments**
- Wed 9 Jun: Final Mock #2 under strict conditions; target 70%+.
- Fri 25 Jun: rest completely. Mon 28 Jun: exam.