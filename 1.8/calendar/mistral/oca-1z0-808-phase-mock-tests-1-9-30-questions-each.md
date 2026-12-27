# OCA 1Z0-808: Phase Mock Tests

Nine phase mocks of 30 questions each, mapped to the study plan. Rules: **45 minutes per mock, no IDE, no compiler.** Passing: 65% (20/30). Answer keys with explanations are at the end of each mock. Unless a question says otherwise, assume this header exists:

```java
public class Question {
    public static void main(String[] args) {
        // question code here
    }
}
```

## Mock 1 - Java Building Blocks (take Fri 15 Jan 2027)

**1.** Which method signature is a valid entry point that the JVM can run?
A. `public static int main(String[] args)`
B. `public void main(String[] args)`
C. `public static void main(String... args)`
D. `static void main(String[] args)`

**2.** File `Animal.java` contains:
```java
public class Animal { }
class Dog { }
```
What is the result of compiling and running `java Animal`?
A. Compiles; produces `Animal.class` and `Dog.class`; runs with no output
B. Does not compile: two classes in one file
C. Compiles; only `Animal.class` is produced
D. Does not compile: `Dog` must be in `Dog.java`

**3.** What is the result?
```java
package a;
import java.util.*;
import java.sql.*;
public class Test {
    Date d;
}
```
A. Compiles
B. Does not compile: duplicate wildcard imports
C. Does not compile: `Date` is ambiguous
D. Compiles only if both imports are single-type

**4.** What is the result?
```java
public class Init {
    static { System.out.print("s-"); }
    { System.out.print("i-"); }
    public Init() { System.out.print("c-"); }
    public static void main(String[] args) {
        new Init();
        new Init();
    }
}
```
A. `i-c-i-c-`
B. `s-i-c-i-c-`
C. `s-i-c-s-i-c-`
D. `s-s-i-c-i-c-`

**5.** What is the result?
```java
public class Default {
    static int num;
    boolean flag;
    public static void main(String[] args) {
        Default d = new Default();
        System.out.println(num + " " + d.flag);
    }
}
```
A. `0 false`
B. Does not compile: variables not initialized
C. `null null`
D. `0 true`

**6.** What is the result?
```java
public static void main(String[] args) {
    int x;
    if (args.length > 0) x = 1;
    System.out.println(x);
}
```
A. Prints `0`
B. Prints `1` when an argument is passed
C. Does not compile: `x` may not be initialized
D. Throws an exception at runtime

**7.** Which identifier is valid?
A. `2cool`
B. `_$`
C. `public`
D. `my-value`

**8.** Which line does not compile?
A. `long size = 10_000L;`
B. `float f = 1.5;`
C. `double d = 1_2.5;`
D. `char c = 'a';`

**9.** What is the result?
```java
StringBuilder sb = new StringBuilder("a");
StringBuilder sb2 = sb;
sb.append("b");
System.out.println(sb2);
```
A. `a`
B. `ab`
C. Does not compile
D. An exception is thrown at runtime

**10.** How many reference variables and objects exist just before `main` ends?
```java
public static void main(String[] args) {
    String one = "cat";
    String two = one;
    one = null;
}
```
A. 2 references, 2 objects
B. 2 references, 1 object
C. 1 reference, 1 object
D. 0 references, 0 objects

**11.** In the previous question, how many objects are eligible for garbage collection just before `main` ends?
A. 0
B. 1
C. 2
D. Cannot be determined

**12.** What is the result?
```java
public class Node { Node next;
    public static void main(String[] args) {
        Node n1 = new Node(); Node n2 = new Node();
        n1.next = n2; n2.next = n1;
        n1 = null; n2 = null;
        System.out.println("done");
    }
}
```
How many `Node` objects are eligible for garbage collection after the two assignments to `null`?
A. 0: they still reference each other
B. 1
C. 2: an island of isolation is unreachable
D. The code does not compile

**13.** Which statement about `finalize()` is true?
A. It is guaranteed to run exactly once before GC
B. It may run at most once, but is not guaranteed to run at all
C. It is called when the object goes out of scope
D. Calling `System.gc()` guarantees `finalize()` runs

**14.** What is the result?
```java
int a, b = 3, c = a + b;
System.out.println(c);
```
A. Prints `3`
B. Prints `0`
C. Does not compile: `a` is used before initialization
D. Prints a random number

**15.** Which single line compiles?
A. `long l = 10; int i = l;`
B. `short s = 5; s = s + 3;`
C. `int x = 'a';`
D. `char c = -1;`

**16.** Which statement about Java code formatting on the exam is true?
A. Every statement must be on its own line
B. Extra whitespace and line breaks between tokens are ignored (except inside literals)
C. Indentation changes what the code means
D. `main` must be the first element in the class

**17.** Which statement about a package declaration is true?
A. It may appear anywhere in the file
B. It must be the first non-comment statement of the file
C. A file may contain two package declarations
D. It is required in every Java file

**18.** Which is true about these two import lines together?
```java
import java.util.*;
import java.sql.*;
```
A. They do not compile together
B. They compile; only using an ambiguous name like `Date` unqualified is an error
C. They make all names ambiguous
D. Only the first import is honored

**19.** How many objects are created by this line?
```java
String s = new String("hello");
```
A. 0
B. 1
C. 2: the pooled literal and the new String object
D. Cannot be determined

**20.** Which primitive type can hold a value of 3 billion?
A. `int`
B. `long`
C. `double`
D. `float`

**21.** Which `main` signature is valid?
A. `static public void main(String[] args)`
B. `public static int main(String[] args)`
C. `public static void main()`
D. `public void static main(String[] args)`

**22.** What is the result?
```java
public class T {
    int count;
    public static void main(String[] args) {
        System.out.println(new T().count);
    }
}
```
A. `0`
B. `null`
C. Does not compile
D. Throws an exception

**23.** Which is NOT a primitive type?
A. `char`
B. `boolean`
C. `String`
D. `double`

**24.** What is the result?
```java
int oct = 017, hex = 0xFF, bin = 0b11;
System.out.println(oct + hex + bin);
```
A. `273`
B. `270`
C. Does not compile
D. `32`

**25.** Which statement about constructors is true?
A. Every class always has a no-argument constructor
B. The no-argument constructor exists only if no other constructor is defined
C. Constructors can have any name
D. A constructor must return void

**26.** What is the result?
```java
int a = 5;
int b = a;
b = 10;
System.out.println(a);
```
A. `5`
B. `10`
C. Does not compile
D. `15`

**27.** Which sequence of elements is legal in one file?
A. `import`, `package`, `class`
B. `package`, `import`, `class`
C. `class`, `package`, `import`
D. `package`, `class`, `import`

**28.** What is the result?
```java
int x = 1;
for (int x = 0; x < 3; x++) { }
System.out.println("ok");
```
A. Prints `ok`
B. Prints `ok` three times
C. Does not compile: duplicate local variable
D. Throws an exception

**29.** What is the result?
```java
int[] arr = new int[3];
arr = new int[5];
```
How many objects are eligible for garbage collection after these two lines?
A. 0
B. 1: the `int[3]` array
C. 2
D. 3

**30.** Which statement is true about Java?
A. Java source code is interpreted directly by the operating system
B. Java compiles to bytecode that runs on any JVM, giving platform independence
C. Java does not use pointers or references at all
D. Java requires manual memory deallocation

### Mock 1 - Answer key and explanations

1. **C.** `String...` is a valid varargs form of the main parameter. A is wrong (return type must be `void`), B and D lack `static`/`public` required by the JVM launcher, D also is not static so it compiles but fails at runtime.
2. **A.** Only one class per file can be `public`, and it must match the filename; other non-public classes may share the file.
3. **C.** Both wildcard imports compile together, but using `Date` unqualified is ambiguous (`java.util.Date` and `java.sql.Date`).
4. **B.** The static block runs once when the class is first used; each object runs the instance initializer then the constructor: `s-i-c-i-c-`.
5. **A.** Static and instance fields get defaults: `0` for `int`, `false` for `boolean`.
6. **C.** A local variable is not initialized by default; the compiler sees a path where `x` is never assigned.
7. **B.** `_$` is valid; A starts with a digit, C is a reserved word, D contains a hyphen.
8. **B.** `1.5` is a `double` literal and cannot be assigned to `float` without `f` or a cast. Underscores between digits are fine.
9. **B.** `sb2` points to the same object as `sb`, and `StringBuilder` is mutable, so the append is visible: `ab`.
10. **B.** Two references (`one`, `two`) point to one object; after `one = null` only `two` remains non-null.
11. **A.** The object is still reachable through `two`, so nothing is eligible.
12. **C.** After `n1` and `n2` are null, the two nodes reference only each other: unreachable from live code, so both are eligible (island of isolation).
13. **B.** `finalize()` is called at most once and the JVM may never call it; it is deprecated.
14. **C.** `a` is declared but never assigned before use, so the compiler rejects `a + b`.
15. **C.** `char` widens to `int`. A is a narrowing assignment (compile error), B promotes to `int` (compile error), D cannot be negative.
16. **B.** Whitespace between tokens is free-form on the exam; only string/char literals must stay intact.
17. **B.** The package statement must come before any imports or class declarations (comments may precede it).
18. **B.** Multiple wildcard imports compile; ambiguity only arises when an unqualified name exists in both packages.
19. **C.** The literal `"hello"` goes in the string pool and `new String` creates a second object.
20. **B.** `int` maxes out at 2,147,483,647; `long` handles 3 billion. `double`/`float` hold approximations, not exact integer types.
21. **A.** Modifier order is interchangeable, so `static public` is fine. B has the wrong return type; C has no parameter (JVM rejects at runtime); D is not static.
22. **A.** `count` is an instance field of type `int` with default value `0`.
23. **C.** `String` is a reference type, not a primitive.
24. **A.** `017` octal = 15, `0xFF` = 255, `0b11` = 3; total 273.
25. **B.** The compiler supplies a no-arg constructor only when the class defines none; constructors share the class name and have no return type.
26. **A.** Primitives are copied: changing `b` does not affect `a`.
27. **B.** Order is package, imports, class.
28. **C.** The loop redeclares `x` in the same scope: duplicate local variable, compile error.
29. **B.** The first array object has no references left, so it is eligible.
30. **B.** Java compiles to bytecode executed by a JVM; memory is managed automatically (A, C, D are false).


## Mock 2 - Operators and Statements (take Fri 29 Jan 2027)

**1.** What is the result?
```java
int x = 3;
int y = x++ + ++x;
System.out.println(y + " " + x);
```
A. `8 5`
B. `7 5`
C. `8 4`
D. Does not compile

**2.** What is the result?
```java
byte b = 5;
b = b + 3;
System.out.println(b);
```
A. `8`
B. Does not compile: `b + 3` is an `int`
C. Prints `-124`
D. Throws an exception

**3.** What is the result?
```java
byte b = 5;
b += 3;
System.out.println(b);
```
A. Does not compile
B. `8`
C. `8` only with a cast
D. An exception is thrown

**4.** What is the result?
```java
Object o = true ? new Integer(1) : new Double(2.0);
System.out.println(o);
```
A. `1`
B. `1.0`
C. `2.0`
D. Does not compile

**5.** What is the result?
```java
int count = 0;
boolean b = false && ++count > 0;
System.out.println(count);
```
A. `0`
B. `1`
C. Does not compile
D. `true`

**6.** Given `static boolean m() { System.out.print("m"); return true; }`, what is the result?
```java
System.out.print(m() | false);
```
A. `mtrue`
B. `true`
C. Does not compile
D. `false`

**7.** What is the result?
```java
int day = 2;
switch (day) {
    case 1: System.out.print("M");
    case 2: System.out.print("T");
    case 3: System.out.print("W"); break;
    case 4: System.out.print("T");
    default: System.out.print("?");
}
```
A. `T`
B. `TW`
C. `TWT?`
D. Does not compile

**8.** Which line causes a compile error?
```java
final int a = 1;
int b = 2;
int x = 5;
switch (x) {
    case a: System.out.println("A");
    case b: System.out.println("B");
}
```
A. `case a:`
B. `case b:`
C. `switch (x)`
D. None; the code compiles

**9.** What is the result?
```java
int x = 5;
if (x = 5) System.out.println("five");
```
A. Prints `five`
B. Does not compile: assignment yields `int`, not `boolean`
C. Prints nothing
D. Throws an exception

**10.** What is the result?
```java
while (false) { }
System.out.println("after");
```
A. Prints `after`
B. Does not compile: statement after `while(false)` is unreachable
C. Runs forever
D. Compiles but never prints

**11.** What is the result?
```java
int i = 10;
do { i--; } while (i > 5);
System.out.println(i);
```
A. `5`
B. `6`
C. `4`
D. `10`

**12.** What is the result?
```java
for (int i = 0; i < 3; i++) { }
System.out.println(i);
```
A. Prints `3`
B. Prints `2`
C. Does not compile: `i` is out of scope
D. Throws an exception

**13.** Which `for` statement does not compile?
A. `for (int i = 0, j = 10; i < j; i++, j--) { }`
B. `for (int i = 0; ; ) { break; }`
C. `for (int i = 0, long j = 10; i < j; i++) { }`
D. `for (;;) { break; }`

**14.** What is the result?
```java
outer:
for (int i = 0; i < 3; i++) {
    for (int j = 0; j < 3; j++) {
        if (j == 1) break outer;
        System.out.print(i + "" + j + " ");
    }
}
```
A. `00 10 20 `
B. `00 `
C. `00 01 `
D. Does not compile

**15.** What is the result?
```java
outer:
for (int i = 0; i < 2; i++) {
    for (int j = 0; j < 2; j++) {
        if (i == j) continue outer;
        System.out.print("x");
    }
}
```
A. `xxxx`
B. `xx`
C. `x`
D. Nothing is printed

**16.** What is the result?
```java
short s1 = 1, s2 = 2;
short s3 = s1 + s2;
System.out.println(s3);
```
A. `3`
B. Does not compile: promoted to `int`
C. Does not compile: cannot declare two shorts in one statement
D. `3` with a compiler warning

**17.** What is the result?
```java
int x = 5 % 3 + 5 / 3 * 2;
System.out.println(x);
```
A. `4`
B. `6`
C. `3`
D. `2`

**18.** What is the result?
```java
double d = 5 / 2;
System.out.println(d);
```
A. `2.5`
B. `2.0`
C. `2`
D. Does not compile

**19.** What is the result?
```java
System.out.println(5 == 5.0);
```
A. `true`: numeric promotion makes them equal
B. `false`
C. Does not compile
D. An exception is thrown

**20.** What is the result?
```java
if (true == 1) System.out.println("yes");
```
A. Prints `yes`
B. Does not compile
C. Prints nothing
D. Throws an exception

**21.** What is the result?
```java
String s = 1 + 2 + "3" + 4 + 5;
System.out.println(s);
```
A. `3345`
B. `12345`
C. `311`
D. Does not compile

**22.** What is the result?
```java
int x = 5;
int y = x++ + x--;
System.out.println(y + " " + x);
```
A. `11 5`
B. `10 5`
C. `11 6`
D. `12 4`

**23.** What is the result?
```java
int x = Integer.MAX_VALUE;
x++;
System.out.println(x);
```
A. `2147483648`
B. `-2147483648`
C. Throws an exception
D. Does not compile

**24.** Which statement is true about the `switch` statement?
A. It works with `long` values
B. It works with `String` values
C. Case labels may be any `int` variable
D. It works with `boolean` values

**25.** What is the result?
```java
int i = 0;
while (i++ < 3) ;
System.out.println(i);
```
A. `3`
B. `4`
C. `2`
D. Does not compile: empty body not allowed

**26.** What is the result?
```java
int i = 0;
switch (i) {
    default: i++;
    case 1: i++;
}
System.out.println(i);
```
A. `1`
B. `2`
C. `0`
D. Does not compile

**27.** What is the result?
```java
int a = 2;
int b = a-- - --a;
System.out.println(b + " " + a);
```
A. `2 0`
B. `1 0`
C. `2 1`
D. `3 0`

**28.** Which is true about `for(;;) { }`?
A. Does not compile: missing conditions
B. Compiles and loops forever unless a `break` executes
C. Compiles but never runs the body
D. Runs the body exactly once

**29.** What is the result?
```java
boolean x = false;
boolean y = !x ^ x;
System.out.println(y);
```
A. `true`
B. `false`
C. Does not compile
D. An exception is thrown

**30.** What is the result?
```java
int i = 0;
for (i = 10; i > 5; i -= 2) { }
System.out.println(i);
```
A. `5`
B. `4`
C. `7`
D. Does not compile

### Mock 2 - Answer key and explanations

1. **A.** `x++` yields 3 (x becomes 4), `++x` makes x 5 and yields 5; y = 3 + 5 = 8, x = 5.
2. **B.** Arithmetic promotes `byte` to `int`; assigning back needs an explicit cast.
3. **B.** Compound assignment contains an implicit cast, so it compiles.
4. **B.** The ternary unboxes both operands and promotes to the common type `double`, so the result is boxed as a `Double`: prints `1.0`.
5. **A.** `&&` short-circuits: the right side never runs, so `count` stays 0.
6. **A.** `|` does not short-circuit, so `m()` runs and prints `m`, then prints `true`.
7. **B.** Matches case 2, prints `T`, falls through to case 3 printing `W`, then `break` exits.
8. **B.** Case labels must be compile-time constants; `b` is not `final`.
9. **B.** `x = 5` assigns and evaluates to `int`; `if` requires a `boolean`.
10. **B.** `while(false)` makes the following statement unreachable, which is a compile error.
11. **A.** The body runs while i > 5: i ends at 5 when the condition first fails.
12. **C.** The loop variable's scope is the loop only.
13. **C.** Two variables declared in the init section must share one type.
14. **B.** i=0, j=0 prints `00`; at j=1 `break outer` exits both loops.
15. **C.** i=0,j=0: `continue outer` skips printing. i=1,j=0: prints one `x`. i=1,j=1: `continue outer` again. Total output: one `x`.
16. **B.** `s1 + s2` promotes to `int`; narrowing requires a cast.
17. **A.** `5%3`=2, `5/3`=1, `1*2`=2, `2+2`=4.
18. **B.** `5/2` is integer division = 2, then widened to `2.0`.
19. **A.** `5` is promoted to `5.0`, so the comparison is true.
20. **B.** A `boolean` cannot be compared to an `int`.
21. **A.** Left to right: `1+2`=3, then `"3"` becomes string concatenation: `3345`.
22. **A.** `x++` yields 5 (x=6), `x--` yields 6 (x=5); y=11, x=5.
23. **B.** Integer overflow wraps to `Integer.MIN_VALUE`; no exception.
24. **B.** `switch` supports `String` (and `int`, `byte`, `short`, `char`, wrappers, enums), never `long`/`float`/`double`/`boolean`.
25. **B.** The condition increments i even when it fails: the last check makes i 4.
26. **B.** No case matches 0, so `default` runs (i=1) and falls through into `case 1` (i=2).
27. **A.** `a--` yields 2 (a=1); `--a` makes a=0 and yields 0; b = 2-0 = 2.
28. **B.** All three sections are optional; this is an infinite loop.
29. **A.** `!x` is `true`; `true ^ false` is `true`.
30. **B.** The loop runs with i = 10, 8, 6; after `i -= 2` makes i = 4 the condition fails, so 4 is printed.


## Mock 3 - Core Java APIs (take Fri 19 Feb 2027)

**1.** What is the result?
```java
String s = "abc";
s.toUpperCase();
System.out.println(s);
```
A. `ABC`
B. `abc`
C. Does not compile
D. An exception is thrown

**2.** What is the result?
```java
System.out.println("abcdef".substring(1, 3));
```
A. `bc`
B. `bcd`
C. `bcde`
D. `ab`

**3.** What is the result?
```java
String a = "hello";
String b = "hel";
String c = b + "lo";
System.out.println(a == c);
```
A. `true`
B. `false`
C. Does not compile
D. An exception is thrown

**4.** What is the result?
```java
System.out.println("abcd".indexOf('c'));
```
A. `2`
B. `3`
C. `-1`
D. `c`

**5.** What is the result?
```java
System.out.println("a" + 1 + 2);
System.out.println(1 + 2 + "a");
```
A. `a12` then `3a`
B. `a3` then `3a`
C. `a12` then `12a`
D. Does not compile

**6.** What is the result?
```java
System.out.println("aaa".replace("aa", "b"));
```
A. `ba`
B. `b`
C. `aaa`
D. `aa`

**7.** What is the result?
```java
StringBuilder sb = new StringBuilder("abc");
sb.append("de").insert(0, "x").delete(1, 2);
System.out.println(sb);
```
A. `xbcde`
B. `xabcde`
C. `abcde`
D. `xcde`

**8.** What is the result?
```java
StringBuilder sb = new StringBuilder("abc");
sb.reverse();
System.out.println(sb.length());
```
A. `3`
B. `6`
C. `16`
D. Does not compile: `reverse()` does not exist

**9.** What is the result?
```java
StringBuilder sb = new StringBuilder(10);
sb.append("hi");
System.out.println(sb.length());
```
A. `10`
B. `2`
C. `26`
D. Does not compile

**10.** What is the result?
```java
String s1 = "Java";
String s2 = new String("Java");
System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```
A. `false` then `true`
B. `true` then `true`
C. `false` then `false`
D. Does not compile

**11.** What is the result?
```java
System.out.println("abc".charAt(3));
```
A. `c`
B. Prints nothing
C. An exception is thrown at runtime
D. Does not compile

**12.** What is the result?
```java
int[] a = new int[2];
System.out.println(a[0]);
```
A. `0`
B. `null`
C. Does not compile
D. An exception is thrown

**13.** What is the result?
```java
String[] arr = new String[2];
System.out.println(arr[0]);
```
A. `0`
B. `null`
C. An empty string
D. An exception is thrown

**14.** Which line compiles?
A. `int[] a = new int[2]{1, 2};`
B. `int[] a = new int[] {1, 2};`
C. `int a[2] = {1, 2};`
D. `int[] a = new int[2.0];`

**15.** What is the result?
```java
int[] arr = {3, 1, 2};
System.out.println(Arrays.binarySearch(arr, 2));
```
A. `1`
B. `2`
C. An unpredictable negative or wrong index: the array is not sorted
D. Does not compile

**16.** What is the result?
```java
String[] arr = {"b", "A", "c"};
Arrays.sort(arr);
System.out.println(arr[0]);
```
A. `A`
B. `b`
C. `c`
D. An exception is thrown

**17.** What is the result?
```java
int[][] a = new int[2][];
a[0] = new int[1];
System.out.println(a[0][0] + " " + a[1]);
```
A. `0 null`
B. `0 0`
C. Does not compile
D. An exception is thrown

**18.** What is the result?
```java
int[] a = {1, 2, 3};
System.out.println(a[3]);
```
A. `3`
B. `0`
C. Does not compile
D. An exception is thrown at runtime

**19.** What is the result?
```java
List<Integer> list = new ArrayList<>();
list.add(1); list.add(2); list.add(3);
list.remove(1);
System.out.println(list);
```
A. `[1, 3]`
B. `[2, 3]`
C. `[1, 2]`
D. Does not compile

**20.** What is the result?
```java
List<Integer> list = new ArrayList<>();
list.add(1); list.add(2);
list.remove(new Integer(1));
System.out.println(list);
```
A. `[2]`
B. `[1, 2]`
C. Does not compile
D. An exception is thrown

**21.** What is the result?
```java
List<String> list = new ArrayList<>();
list.add("a"); list.add("b");
System.out.println(list.set(0, "z"));
```
A. `a`
B. `z`
C. `[z, b]`
D. Does not compile

**22.** Which is true about an `ArrayList` named `list`?
A. Its number of elements is `list.length`
B. Its number of elements is `list.size()`
C. It can store primitives directly
D. Its size cannot change after creation

**23.** What is the result?
```java
Integer a = 127, b = 127, c = 128, d = 128;
System.out.println((a == b) + " " + (c == d));
```
A. `true true`
B. `true false`
C. `false false`
D. Does not compile

**24.** What is the result?
```java
System.out.println(Integer.parseInt("5.0"));
```
A. `5.0`
B. `5`
C. Does not compile
D. An exception is thrown at runtime

**25.** What is the result?
```java
Integer i = null;
int x = i;
System.out.println(x);
```
A. `0`
B. `null`
C. Does not compile
D. A `NullPointerException` is thrown at runtime

**26.** What is the result?
```java
LocalDate d = LocalDate.of(2027, Month.JANUARY, 31);
d.plusDays(1);
System.out.println(d);
```
A. `2027-01-31`
B. `2027-02-01`
C. Does not compile
D. An exception is thrown

**27.** What is the result?
```java
LocalDate d = LocalDate.of(2027, 2, 30);
```
A. `2027-02-28` is created
B. `2027-03-02` is created
C. Does not compile
D. A `DateTimeException` is thrown at runtime

**28.** What is the result?
```java
LocalDate a = LocalDate.of(2026, 1, 1);
LocalDate b = LocalDate.of(2027, 3, 1);
Period p = Period.between(a, b);
System.out.println(p.getMonths() + " " + p.getDays());
```
A. `2 0`
B. `14 0`
C. `1 28`
D. Does not compile

**29.** What is the result?
```java
LocalDate d = LocalDate.of(2027, 1, 5);
System.out.println(d.format(DateTimeFormatter.ofPattern("M/d/yyyy")));
```
A. `01/05/2027`
B. `1/5/2027`
C. `M/d/yyyy`
D. Does not compile

**30.** Which method exists on `StringBuilder` but NOT on `String`?
A. `append`
B. `charAt`
C. `indexOf`
D. `length`

### Mock 3 - Answer key and explanations

1. **B.** Strings are immutable; `toUpperCase()` returns a new String that is discarded here.
2. **A.** `substring(1, 3)`: start index inclusive, end exclusive -> `bc`.
3. **B.** `b + "lo"` builds a new object at runtime; `a` refers to the pooled literal, so `==` is false. (A compile-time constant concatenation would be pooled, but `b` is a variable.)
4. **A.** `indexOf` returns the 0-based position of the first occurrence: index 2.
5. **A.** Evaluation is left to right: numeric additions happen before any String appears.
6. **A.** `replace` replaces all occurrences left to right: `aaa` -> first two chars become `b`, then `a` remains: `ba`.
7. **A.** `abc` + `de` = `abcde`; insert `x` at 0 = `xabcde`; delete(1,2) removes index 1 (`a`) = `xbcde`.
8. **A.** `reverse()` exists on StringBuilder and mutates it; length is still 3.
9. **B.** `length()` is the number of characters (2); the constructor argument is only the initial capacity.
10. **A.** `new String` creates a separate object, so `==` is false; `equals()` compares content: true.
11. **C.** Valid indices are 0..2; index 3 throws `StringIndexOutOfBoundsException` at runtime.
12. **A.** Numeric arrays are filled with `0`.
13. **B.** Reference arrays are filled with `null`.
14. **B.** You may not specify the size together with an initializer (A); C is invalid syntax; D needs an int.
15. **C.** `binarySearch` requires a sorted array; on unsorted input the result is undefined.
16. **A.** Sorting is case-sensitive: uppercase letters come first, so `A` is first.
17. **A.** The inner int array gets default 0; the second row was never assigned, so it is `null`.
18. **D.** Valid indices are 0..2; index 3 throws `ArrayIndexOutOfBoundsException`.
19. **A.** `remove(1)` matches the `remove(int index)` overload: removes the element at index 1 (`2`), leaving `[1, 3]`.
20. **A.** Passing `new Integer(1)` matches `remove(Object)`: removes the value 1.
21. **A.** `set` replaces the element and returns the OLD element: `a`.
22. **B.** ArrayList uses `size()`; it stores objects (primitives are autoboxed) and grows dynamically.
23. **B.** Integer values -128..127 are cached, so 127s are `==`; 128s are distinct objects.
24. **D.** `parseInt` accepts only an integer literal: `NumberFormatException`.
25. **D.** Unboxing a null wrapper calls `null.intValue()`: NPE.
26. **A.** `LocalDate` is immutable; the returned new date is discarded, so `d` is unchanged.
27. **D.** February 30 does not exist: `DateTimeException` at runtime (the code compiles).
28. **A.** The period is 1 year, 2 months, 0 days; `getMonths()` returns 2, `getDays()` returns 0.
29. **B.** `M` is the month without leading zero, `d` the day without leading zero: `1/5/2027`.
30. **A.** `append` (and `insert`, `reverse`, `delete`) exist only on the mutable `StringBuilder`; `charAt`, `indexOf` and `length` exist on both classes.


## Mock 4 - Methods and Encapsulation (take Fri 5 Mar 2027)

**1.** Which method signature compiles?
A. `public void static run() { }`
B. `public static void run() { }`
C. `static void run() returns void { }`
D. `void public static run() { }`

**2.** Which varargs declaration compiles?
A. `void m(int... nums, String s) { }`
B. `void m(String s, int... nums) { }`
C. `void m(int... a, int... b) { }`
D. `void m(int... nums, String... s) { }`

**3.** Given `void m(int... n) { }`, which call does NOT compile?
A. `m();`
B. `m(1, 2, 3);`
C. `m(new int[]{1, 2});`
D. All three compile

**4.** Class `A` in package `p1` has `protected void go() { }`. Class `B` in package `p2` extends `A`:
```java
package p2;
public class B extends p1.A {
    void test(p1.A a) {
        a.go();          // line t1
        this.go();       // line t2
    }
}
```
What is the result of compiling?
A. Both lines compile
B. Line t1 does not compile; t2 compiles
C. Line t2 does not compile; t1 compiles
D. Neither line compiles

**5.** Two classes in the same file; `Dog` has `private int age;`. `Kennel` writes `Dog d = new Dog(); d.age = 5;`. What is the result?
A. Compiles: same file means same access
B. Does not compile: `age` is private to `Dog`
C. Compiles with a warning
D. Throws an exception at runtime

**6.** What is the result?
```java
public class S {
    static int count;
    public void inc() { count++; }
    public static void main(String[] args) {
        S s1 = new S(); S s2 = new S();
        s1.inc(); s2.inc(); s1.inc();
        System.out.println(S.count);
    }
}
```
A. `1`
B. `2`
C. `3`
D. Does not compile

**7.** Which line causes a compile error?
```java
public class X {
    private int instanceVar = 1;
    static void go() {
        System.out.println(instanceVar);   // line 1
        System.out.println(new X().instanceVar);  // line 2
    }
}
```
A. Line 1
B. Line 2
C. Both lines
D. Neither line

**8.** What is the result?
```java
public class Order {
    static { System.out.print("1"); }
    static int x = print();
    static int print() { System.out.print("2"); return 0; }
    public static void main(String[] args) { System.out.print("3"); }
}
```
A. `123`
B. `213`
C. `312`
D. `132`

**9.** Given overloads `void call(int x)`, `void call(long x)`, `void call(Integer x)`, what does `call(5)` print (each prints its own name)?
A. `int`
B. `long`
C. `Integer`
D. Ambiguous: compile error

**10.** Same overloads as Q9; what does `call(5L)` invoke?
A. `int`
B. `long`
C. `Integer`
D. Does not compile

**11.** Given `void m(long x)` and `void m(Integer x)`, what does `m(5)` invoke?
A. `m(long)`: widening beats autoboxing
B. `m(Integer)`: boxing is preferred
C. Compile error: ambiguous
D. Runtime exception

**12.** What is the result?
```java
public class A {
    public A(int x) { System.out.print("A" + x); }
    public static void main(String[] args) { A a = new A(); }
}
```
A. `A0`
B. Prints nothing
C. Does not compile: no no-arg constructor
D. An exception is thrown

**13.** Which constructor body is legal?
```java
public class B {
    public B() { }
    public B(int x) {
        System.out.println(x);
        this();              // line 1
    }
}
```
A. Compiles as written
B. Line 1 does not compile: `this()` must be the first statement
C. Line 1 does not compile: `this()` cannot be called after a print
D. Both A and B are true

**14.** What is the result?
```java
public class C {
    C() { this(5); System.out.print("1"); }
    C(int x) { System.out.print("2"); }
    public static void main(String[] args) { new C(); }
}
```
A. `21`
B. `12`
C. `5`
D. Does not compile

**15.** What is the result?
```java
public static void change(int[] a) {
    a[0] = 99;
    a = new int[1];
    a[0] = 11;
}
public static void main(String[] args) {
    int[] arr = {1};
    change(arr);
    System.out.println(arr[0]);
}
```
A. `1`
B. `99`
C. `11`
D. Does not compile

**16.** What is the result?
```java
public static void m(StringBuilder sb) {
    sb.append("x");
    sb = new StringBuilder("y");
}
public static void main(String[] args) {
    StringBuilder sb = new StringBuilder("a");
    m(sb);
    System.out.println(sb);
}
```
A. `ax`
B. `y`
C. `ay`
D. `a`

**17.** For a `boolean` property named `active`, which method follows JavaBeans naming?
A. `getActive()`
B. `isActive()`
C. `boolean Active()`
D. `active()`

**18.** Which set of rules makes a class immutable?
A. `private` fields with public getters and setters
B. `private final` fields, no setters, defensive copies of mutable fields
C. All fields `static`
D. Fields with default (package) access and no setters

**19.** Which declaration of a `final` instance field compiles?
A. `final int x;` with no other code
B. `final int x = 5;`
C. `final int x;` inside a class where a static block assigns it
D. `final int x;` assigned only in a non-constructor method

**20.** What is the result?
```java
void go() { return "done"; }
```
A. Compiles
B. Does not compile: `void` methods cannot return a value
C. Compiles but returns nothing
D. Does not compile: missing `String` return type only

**21.** Given:
```java
public int calc(int a) { return a; }
public long calc(int a) { return a; }
```
What is the result?
A. Compiles: different return types
B. Does not compile: only the return type differs
C. Compiles with a warning
D. Runtime ambiguity exception

**22.** Which lambda is valid for `Runnable`?
A. `() -> System.out.println("go")`
B. `r -> System.out.println("go")`
C. `() -> return 5`
D. `Runnable r = "go"`

**23.** What is the result?
```java
Predicate<String> p = s -> s.length() > 3;
System.out.println(p.test("abcd"));
```
A. `true`
B. `false`
C. Does not compile
D. An exception is thrown

**24.** Which lambda does NOT compile?
A. `s -> s.length()`
B. `(String s) -> s.length()`
C. `(s) -> s.length()`
D. `String s -> s.length()`

**25.** What is the result?
```java
int x = 5;
Runnable r = () -> System.out.println(x);
x = 6;
r.run();
```
A. `5`
B. `6`
C. Does not compile: `x` must be effectively final
D. Throws an exception

**26.** Which pair of modifiers is illegal together on a method?
A. `public` and `static`
B. `abstract` and `final`
C. `static` and `final`
D. `protected` and `static`

**27.** Which static import compiles?
A. `import static java.util.Arrays.sort;`
B. `static import java.util.Arrays.sort;`
C. `import java.util.Arrays.static sort;`
D. `import java.util.static.Arrays.sort;`

**28.** What is the result?
```java
void m(final int x) { x = 5; System.out.println(x); }
```
A. Prints `5`
B. Does not compile: cannot assign to a final parameter
C. Prints nothing
D. Compiles with a warning

**29.** What is the output?
```java
public class F {
    private int x = print("1");
    { print("2"); }
    F() { print("3"); }
    int print(String s) { System.out.print(s); return 0; }
    public static void main(String[] a) { new F(); }
}
```
A. `123`
B. `132`
C. `213`
D. `231`

**30.** Given `void m(int x)` and `void m(Integer x)`, what does `m(5)` invoke?
A. `m(int)`
B. `m(Integer)`
C. Ambiguous: compile error
D. `m(Integer)` then autoboxed twice

### Mock 4 - Answer key and explanations

1. **B.** The return type must come after all modifiers: `public static void`. A puts `void` before `static` (type must directly precede the name); C and D mix types and modifiers illegally.
2. **B.** Varargs must be the last parameter and may appear only once.
3. **D.** All three are valid: zero args, individual args, or an array.
4. **B.** A subclass in another package can access protected members only through a reference of its own type (`this`), not through an `A` reference.
5. **B.** `private` is per-class, not per-file; `Kennel` cannot touch `age` directly.
6. **C.** `count` is static and shared: three calls increment it to 3.
7. **A.** A static method has no instance context: line 1 fails; line 2 is fine because it uses an explicit `new X()`.
8. **A.** Static elements run in text order when the class is initialized: block prints `1`, `print()` prints `2`, then `main` prints `3`.
9. **A.** Resolution: exact match first, so `call(int)` wins over widening, boxing, or varargs.
10. **B.** A `long` argument exactly matches `call(long)`.
11. **A.** Primitive widening is preferred over autoboxing.
12. **C.** Defining `A(int)` removes the default no-arg constructor, so `new A()` does not compile.
13. **B.** `this()` (like `super()`) must be the first statement in the constructor body.
14. **A.** `this(5)` runs the int constructor first, printing `2`, then the no-arg body prints `1`.
15. **B.** Java is pass-by-value, but the copied reference still points at the caller's array: `a[0] = 99` is visible. Reassigning `a` afterwards affects only the local copy, so `11` is lost.
16. **A.** The append mutates the shared object; the reassignment is local: caller sees `ax`.
17. **B.** JavaBeans boolean getters use the `is` prefix.
18. **B.** Immutability: private final fields, no setters, and defensive copies so internal mutable state cannot be changed from outside.
19. **B.** A final field must be initialized in its declaration, an initializer block, or every constructor.
20. **B.** A `void` method cannot `return` a value; use `return;` alone.
21. **B.** Overloading requires different parameter lists; a different return type alone is a compile error.
22. **A.** `Runnable.run()` takes no parameters; a zero-parameter lambda with a statement body is correct.
23. **A.** `"abcd".length()` is 4, and 4 > 3, so `test` returns `true`.
24. **D.** A single typed parameter still needs parentheses: `(String s) -> ...`. A, B, C are all valid.
25. **C.** `x` is reassigned after being used in the lambda, so it is not effectively final: compile error.
26. **B.** `abstract` (no body) and `final` (no overriding) contradict each other; the others combine fine.
27. **A.** Syntax: `import static package.Class.member;` (a wildcard `import static java.util.Arrays.*;` would be valid too).
28. **B.** Parameters behave like local variables; a `final` parameter cannot be reassigned.
29. **A.** Field initializer `1`, instance initializer block `2`, constructor body `3`.
30. **A.** Exact primitive match wins over autoboxing.


## Mock 5 - Class Design (take Fri 26 Mar 2027)

**1.** What is the result?
```java
class A { A() { System.out.print("A"); } }
class B extends A { B() { System.out.print("B"); } }
public class C extends B {
    C() { System.out.print("C"); }
    public static void main(String[] args) { new C(); }
}
```
A. `CBA`
B. `ABC`
C. `C`
D. Does not compile

**2.** What is the result?
```java
class A { A(int x) { System.out.print("A" + x); } }
class B extends A {
    B() { super(5); System.out.print("B"); }
    public static void main(String[] args) { new B(); }
}
```
A. `A5B`
B. `BA5`
C. Does not compile: `A` has no no-arg constructor
D. `AB`

**3.** Which constructor body is legal?
A. `B() { super(); this(); }`
B. `B() { this(); super(); }`
C. `B() { super(5); }`
D. `B() { System.out.println(); super(); }`

**4.** Given:
```java
class A { protected void go() { } }
class B extends A { void go() { } }
```
What is the result?
A. Compiles
B. Does not compile: cannot reduce visibility
C. Compiles with a warning
D. Throws an exception at runtime

**5.** Given:
```java
class A { A go() { return new A(); } }
class B extends A { B go() { return new B(); } }
```
What is the result?
A. Does not compile: different return type
B. Compiles: covariant return types are allowed
C. Does not compile: missing parameters
D. Compiles only if `B` is final

**6.** Given:
```java
class A { void hi() { System.out.print("A"); } }
class B extends A { static void hi() { System.out.print("B"); } }
```
What is the result?
A. Compiles; `hi()` is overridden
B. Does not compile: a static method cannot override an instance method
C. Compiles with a warning
D. Runtime exception

**7.** What is the result?
```java
class A { static void hi() { System.out.print("A"); } }
class B extends A { static void hi() { System.out.print("B"); } }
public class Test {
    public static void main(String[] args) {
        A a = new B();
        a.hi();
    }
}
```
A. `A`: static methods are hidden, not overridden; the reference type decides
B. `B`
C. Does not compile
D. Runtime exception

**8.** What is the result?
```java
class A { String name = "A"; }
class B extends A { String name = "B"; }
public class Test {
    public static void main(String[] args) {
        A a = new B();
        System.out.println(a.name);
    }
}
```
A. `B`: fields follow the object type
B. `A`: fields are hidden, the reference type decides
C. Does not compile
D. `AB`

**9.** What is the result?
```java
class A { void go() { System.out.print("A-go"); } }
class B extends A { void go() { System.out.print("B-go"); } }
public class Test {
    public static void main(String[] args) {
        A a = new B();
        a.go();
    }
}
```
A. `A-go`
B. `B-go`: instance methods use the object type (virtual invocation)
C. Does not compile
D. `AB-go`

**10.** Which statement about this class is true?
```java
public abstract class Shape {
    public abstract int area();
}
```
A. It cannot be instantiated with `new Shape()`
B. It must contain at least one abstract method, otherwise it does not compile
C. Its subclasses may omit `area()` only if they are abstract
D. Both A and C

**11.** What is the result?
```java
abstract class X { abstract void go(); }
class Y extends X { }
```
A. Compiles
B. Does not compile: `Y` must implement `go()` or be abstract
C. Compiles with a warning
D. Runtime exception

**12.** Which declaration compiles?
A. `public abstract final class Z { }`
B. `public abstract class Z { }`
C. `private abstract class Z { }` (top-level)
D. `abstract interface Z { }` is the only valid form

**13.** Given:
```java
interface Fly { int WINGS = 2; void fly(); }
```
What are the implicit modifiers of `WINGS`?
A. `public static final`
B. `private final`
C. `static` only
D. No modifiers; it is a normal field

**14.** What is the result?
```java
interface A { default String name() { return "A"; } }
interface B { default String name() { return "B"; } }
class C implements A, B { }
```
A. Compiles: `A` wins
B. Does not compile: `C` must override `name()`
C. Compiles with a warning
D. Runtime exception when `name()` is called

**15.** Given:
```java
interface A { static void s() { System.out.println("A"); } }
class C implements A { }
```
Which call compiles?
A. `new C().s();`
B. `C.s();`
C. `A.s();`
D. All three

**16.** What is the result?
```java
interface A { }
interface B { }
interface C extends A, B { }
```
A. Does not compile: multiple inheritance not allowed
B. Compiles: interfaces may extend multiple interfaces
C. Compiles only if A and B are abstract classes
D. Runtime exception

**17.** Given:
```java
interface Worker { void work(); void rest(); }
abstract class Partial implements Worker { public void work() { } }
```
What is the result?
A. Does not compile: all methods must be implemented
B. Compiles: an abstract class may implement only part of an interface
C. Compiles with a warning
D. Runtime exception

**18.** What is the result?
```java
interface A { void fly(); }
class C implements A { void fly() { } }
```
A. Compiles
B. Does not compile: the implementing method must be `public`
C. Compiles with a warning
D. Runtime exception

**19.** What is the result?
```java
Object o = "str";
Integer i = (Integer) o;
System.out.println(i);
```
A. Prints `str`
B. Does not compile
C. A `ClassCastException` is thrown at runtime
D. Prints `null`

**20.** What is the result?
```java
String s = "abc";
Integer i = (Integer) s;
```
A. Compiles; exception at runtime
B. Does not compile: `String` and `Integer` have no inheritance relationship
C. Compiles with a warning
D. Prints `abc`

**21.** What is the result?
```java
Object o = "abc";
System.out.println(o instanceof String);
```
A. `true`
B. `false`
C. Does not compile
D. An exception is thrown

**22.** Given `class Animal { void eat() { System.out.print("Animal"); } }` and `class Dog extends Animal { void eat() { System.out.print("Dog"); } }`, what is the result?
```java
public static void feed(Animal a) { a.eat(); }
public static void main(String[] args) { feed(new Dog()); }
```
A. `Animal`
B. `Dog`: the overridden method of the runtime type runs
C. Does not compile
D. Runtime exception

**23.** What is the result?
```java
class A { void go() { System.out.print("A"); } }
class B extends A { void go() { super.go(); System.out.print("B"); } }
public class Test { public static void main(String[] args) { new B().go(); } }
```
A. `B`
B. `AB`
C. `BA`
D. Does not compile

**24.** What is the result?
```java
class A { A() { System.out.print("A-cons"); } }
class B extends A {
    int x = 10;
    B() { System.out.print("B-cons"); }
    public static void main(String[] args) { new B(); }
}
```
A. `B-consA-cons`
B. `A-consB-cons`
C. `A-cons10B-cons`
D. Does not compile

**25.** Which is a valid override of `public Number get() { return null; }` in a subclass?
A. `public Integer get() { return 1; }`
B. `protected Number get() { return null; }`
C. `public String get() { return ""; }`
D. `public Number get(int x) { return 1; }`

**26.** Which statement about `String` is true?
A. It is a final class and cannot be extended
B. It can be extended to add methods
C. It is abstract
D. It cannot be instantiated

**27.** Given:
```java
interface I { int X = 1; }
class C implements I {
    C() { X = 2; }
}
```
What is the result?
A. Compiles
B. Does not compile: `X` is implicitly `final`
C. Compiles with a warning
D. Runtime exception

**28.** What is the result?
```java
class A { void go() throws Exception { System.out.print("A"); } }
class B extends A { void go() { System.out.print("B"); } }
```
A. Does not compile: `B` must declare the exception
B. Compiles: an override may declare fewer or no exceptions
C. Compiles with a warning
D. Runtime exception

**29.** Which is a valid way to write a class that cannot be subclassed?
A. Declare the class `final`
B. Make all constructors `private` with no public factory
C. Declare all methods `final`
D. Both A and B

**30.** What is the result?
```java
abstract class Bird {
    abstract void sing();
    void fly() { System.out.print("fly"); }
}
class Sparrow extends Bird {
    void sing() { System.out.print("sing"); }
}
public class Test {
    public static void main(String[] args) {
        Bird b = new Sparrow();
        b.fly(); b.sing();
    }
}
```
A. `flysing`
B. `singfly`
C. Does not compile
D. Runtime exception

### Mock 5 - Answer key and explanations

1. **B.** Constructor chaining runs parent first: `A`, then `B`, then `C`.
2. **A.** `super(5)` explicitly calls the int constructor of `A`, printing `A5`, then the `B` body prints `B`.
3. **C.** `super(...)` and `this(...)` cannot both appear, and each must be the first statement. Only C is legal.
4. **B.** An override may not reduce visibility: `protected` cannot become package-private.
5. **B.** Java 8 allows covariant return types: `B` is a subtype of `A`.
6. **B.** A static method cannot override an instance method; hiding an instance method with a static one is a compile error.
7. **A.** Static methods are resolved on the reference type at compile time: `A`.
8. **B.** Fields are not polymorphic: the reference type (`A`) decides.
9. **B.** Instance methods are virtual: the runtime object's override runs.
10. **D.** Abstract classes cannot be instantiated, and a subclass must implement all abstract methods unless it is abstract too. (B is false: an abstract class may have zero abstract methods.)
11. **B.** A concrete subclass must implement every inherited abstract method.
12. **B.** `abstract final` is contradictory (A); a top-level class cannot be `private` (C); D is just wrong syntax for the claim.
13. **A.** Interface fields are implicitly `public static final` constants.
14. **B.** Two inherited default methods with the same signature force the class to override the method.
15. **C.** Static interface methods are inherited by name only via the interface itself: call `A.s()`, never through the class or an instance.
16. **B.** Interfaces may extend any number of interfaces; only classes are single-extend.
17. **B.** An abstract class may leave interface methods unimplemented, deferring them to concrete subclasses.
18. **B.** Interface methods are implicitly `public`; reducing to package access is a compile error.
19. **C.** The cast compiles (`Object` can be cast to anything), and fails at runtime because the object is a `String`.
20. **B.** Casting unrelated reference types is a compile-time error ("inconvertible types").
21. **A.** `o` refers to a `String`, so `instanceof String` is true.
22. **B.** Polymorphic parameters: the runtime type's overridden method executes.
23. **B.** `super.go()` prints `A`, then `B` prints: `AB`.
24. **B.** The parent constructor runs first (`A-cons`), then the child's field initializers and constructor body (`B-cons`). The field initializer itself prints nothing here.
25. **A.** `Integer` is a covariant return subtype of `Number`. B reduces visibility; C's `String` is not a subtype of `Number`; D changes the parameter list (overload).
26. **A.** `String` is `final`.
27. **B.** Interface constants are `final`; assigning `2` does not compile.
28. **B.** An override may narrow or remove checked exceptions, never broaden them.
29. **D.** Both prevent subclassing: `final` class, or a class with only private constructors.
30. **A.** `b.fly()` runs the inherited concrete method (`fly`), `b.sing()` runs the Sparrow override (`sing`).


## Mock 6 - Exceptions (take Mon 5 Apr 2027)

**1.** Which statement compiles?
A. `try { }`
B. `try { } catch (Exception e) { }`
C. `try { } finally { }`
D. Both B and C

**2.** What is the result?
```java
try {
    throw new RuntimeException();
} catch (Exception e) {
    System.out.println("A");
} catch (RuntimeException e) {
    System.out.println("B");
}
```
A. Prints `A`
B. Prints `B`
C. Does not compile: unreachable catch block
D. Prints `AB`

**3.** What is the result?
```java
public static int go() {
    try {
        return 1;
    } finally {
        System.out.print("finally ");
    }
}
public static void main(String[] args) {
    System.out.println(go());
}
```
A. `finally 1`
B. `1` only
C. `finally` only
D. Does not compile

**4.** What is the result?
```java
public static int go() {
    try {
        return 1;
    } finally {
        return 2;
    }
}
```
A. Returns `1`
B. Returns `2`: the finally block's return overrides
C. Does not compile
D. Throws an exception

**5.** What is the result?
```java
public static void go() {
    try {
        System.exit(0);
    } finally {
        System.out.println("finally");
    }
}
```
A. Prints `finally`
B. Nothing is printed: `finally` does not run after `System.exit`
C. Does not compile
D. Prints `finally` only if an exception occurred

**6.** Which method compiles?
A. `void go() { throw new RuntimeException(); }`
B. `void go() { throw new Exception(); }`
C. `void go() { throw new IOException(); }`
D. `void go() { throw new Throwable(); }`

**7.** What is the result?
```java
public static void go() throws Exception {
    throw new Exception("boom");
}
public static void main(String[] args) {
    go();
}
```
A. Prints `boom`
B. Does not compile: the checked exception must be handled or declared in `main`
C. Compiles: `main` may ignore exceptions
D. Throws an `Error` at runtime

**8.** What is the result?
```java
int[] a = new int[2];
a[2] = 1;
```
A. Compiles and assigns
B. Does not compile: index 2 invalid
C. Compiles; `ArrayIndexOutOfBoundsException` at runtime
D. Compiles; `IndexOutOfBoundsError` at runtime

**9.** What is the result?
```java
Object o = null;
o.toString();
```
A. Prints `null`
B. Does not compile
C. `NullPointerException` at runtime
D. `ClassCastException` at runtime

**10.** What is the result?
```java
String s = "a";
Object o = s;
Integer i = (Integer) o;
```
A. `ClassCastException` at runtime
B. Does not compile
C. Prints `a`
D. Compiles with a warning and runs

**11.** What is the result?
```java
System.out.println(1 / 0);
```
A. `Infinity`
B. `ArithmeticException` at runtime
C. Does not compile
D. `0`

**12.** What is the result?
```java
System.out.println(1.0 / 0);
```
A. `ArithmeticException`
B. `Infinity`
C. `0.0`
D. Does not compile

**13.** What is the result?
```java
System.out.println(Integer.parseInt("abc"));
```
A. `0`
B. Prints `abc`
C. Does not compile
D. `NumberFormatException` at runtime

**14.** An infinite recursion (a method calling itself forever) most directly causes:
A. `OutOfMemoryError`
B. `StackOverflowError`
C. `RuntimeException`
D. `IllegalArgumentException`

**15.** Which exception is most commonly thrown programmatically (by `throw`) rather than by the JVM?
A. `NullPointerException`
B. `ArrayIndexOutOfBoundsException`
C. `IllegalArgumentException`
D. `StackOverflowError`

**16.** What is the result?
```java
try {
    throw new java.io.IOException();
} catch (java.io.IOException | Exception e) {
    System.out.println("caught");
}
```
A. Prints `caught`
B. Does not compile: multi-catch types must not be in a parent-child relation
C. Does not compile: IOException is checked
D. Prints nothing

**17.** What is the result?
```java
try {
    Integer.parseInt("x");
    System.out.println(1 / 0);
} catch (NumberFormatException e) {
    System.out.println("A");
} catch (ArithmeticException e) {
    System.out.println("B");
}
```
A. `AB`
B. `A`
C. `B`
D. Does not compile

**18.** What is the result?
```java
try {
    throw new RuntimeException("1");
} catch (RuntimeException e) {
    throw new RuntimeException("2");
}
```
What does the caller of this code observe?
A. The exception with message `1`
B. The exception with message `2`: a second exception replaces the first
C. Both exceptions
D. Nothing: the code compiles to no-op

**19.** What is the result?
```java
try {
    throw new Exception("boom");
} catch (Exception e) {
    System.out.println(e.getMessage());
}
```
A. `boom`
B. `java.lang.Exception: boom`
C. Does not compile
D. An exception propagates

**20.** What is the result?
```java
public static void main(String[] args) {
    try {
        System.out.print("t");
        throw new RuntimeException();
    } catch (Exception e) {
        System.out.print("c");
    } finally {
        System.out.print("f");
    }
}
```
A. `tcf`
B. `tf`
C. `tc`
D. `cf`

**21.** Given `void a() throws Exception`, what is the result of:
```java
public static void main(String[] args) {
    a();
}
```
(assuming `a` is a static method that throws an `Exception`)
A. Compiles
B. Does not compile: `main` must handle or declare the checked exception
C. Compiles with a warning
D. Runtime `Error`

**22.** Given:
```java
class A { void go() throws java.io.IOException { } }
class B extends A { void go() { } }
class C extends A { void go() throws Exception { } }
```
Which class fails to compile?
A. `B` only
B. `C` only: cannot broaden the exception
C. Both `B` and `C`
D. Neither

**23.** Which is an unchecked exception?
A. `java.io.IOException`
B. `NullPointerException`
C. `Exception`
D. `Throwable`

**24.** Which statement about `Error` is true?
A. Errors must always be caught or declared
B. Errors indicate serious JVM-level problems and need not be caught or declared
C. `Error` extends `Exception`
D. Errors are always thrown programmatically

**25.** What is the result?
```java
try {
    throw new RuntimeException("x");
} catch (RuntimeException e) {
    e = new RuntimeException("y");
    System.out.println("reassigned");
}
```
A. Prints `reassigned`
B. Does not compile: the catch parameter is final
C. Prints nothing
D. Runtime error

**26.** What is the result?
```java
try {
    throw new RuntimeException("x");
} catch (RuntimeException | Exception e) {
    e = new RuntimeException("y");
}
```
A. Compiles
B. Does not compile: multi-catch parameter is effectively final
C. Compiles with a warning
D. Runtime error

**27.** What is the result?
```java
public static int go() {
    try {
        throw new RuntimeException();
    } catch (RuntimeException e) {
        return 1;
    } finally {
        System.out.print("f");
    }
}
public static void main(String[] args) {
    System.out.println(go());
}
```
A. `f1`
B. `1f`
C. `1`
D. Does not compile

**28.** What is the result?
```java
try {
    try {
        throw new RuntimeException("inner");
    } finally {
        System.out.print("f");
    }
} catch (RuntimeException e) {
    System.out.print("c");
}
```
A. `fc`
B. `cf`
C. `f`
D. Does not compile

**29.** Which method prints the full stack trace of an exception `e`?
A. `e.getMessage()`
B. `e.toString()`
C. `e.printStackTrace()`
D. `e.getStackTrace()`

**30.** What is the result?
```java
public static void main(String[] args) {
    try {
        int[] a = new int[1];
        a[1] = 5;
    } catch (ArrayIndexOutOfBoundsException e) {
        System.out.println("array");
    } catch (IndexOutOfBoundsException e) {
        System.out.println("index");
    }
}
```
A. `array`: the most specific matching catch runs
B. `index`
C. Does not compile
D. Both are printed

### Mock 6 - Answer key and explanations

1. **D.** `try` requires at least one `catch` or one `finally`; B and C are both valid.
2. **C.** `RuntimeException` is a subclass of `Exception`, so the second catch can never run: unreachable, compile error. Reverse the order to fix.
3. **A.** `finally` runs before the method actually returns, printing first, then `1` is returned.
4. **B.** A `return` in `finally` discards any earlier return value; avoid this pattern in real code.
5. **B.** `System.exit` terminates the JVM; `finally` never runs.
6. **A.** Unchecked exceptions need no `throws`. B, C, D throw checked types that must be declared or caught.
7. **B.** `main` calls a method declaring a checked exception without handling or declaring it.
8. **C.** Valid indices are 0 and 1; index 2 compiles but throws at runtime.
9. **C.** Calling a method on a null reference throws NPE.
10. **A.** The cast compiles (both are objects) and fails at runtime: the object is a `String`.
11. **B.** Integer division by zero throws `ArithmeticException`.
12. **B.** Floating-point division by zero yields `Infinity`, no exception.
13. **D.** `"abc"` is not a number: `NumberFormatException` (unchecked).
14. **B.** Each call adds a stack frame until the stack is exhausted: `StackOverflowError`.
15. **C.** `IllegalArgumentException` is conventionally thrown by application code; the others are typically JVM-thrown.
16. **B.** In a multi-catch, no type may be a subclass of another listed type.
17. **B.** Execution stops at the first exception: `parseInt("x")` throws, so only `A` prints.
18. **B.** The exception thrown in the catch block propagates to the caller; the original is lost (unless chained).
19. **A.** `getMessage()` returns the message passed to the constructor: `boom`.
20. **A.** Order: try body, catch, finally: `tcf`.
21. **B.** Checked exceptions must be caught or declared by the caller.
22. **B.** `C` declares a broader checked exception than the parent: not allowed. `B` removing the exception is fine.
23. **B.** `RuntimeException` and its subclasses are unchecked; `IOException` is checked, and `Exception`/`Throwable` are checked types.
24. **B.** `Error` and its subclasses (like `StackOverflowError`) are unchecked and signal serious JVM problems.
25. **A.** A single-type catch parameter is not final: reassignment compiles (but is bad style).
26. **B.** A multi-catch parameter is implicitly final; reassigning it is a compile error.
27. **A.** `finally` prints before the value returns from the catch block: `f` then `1`.
28. **A.** The inner `finally` runs while the exception propagates, then the outer catch handles it: `fc`.
29. **C.** `printStackTrace()` prints the exception type, message, and full stack trace.
30. **A.** `ArrayIndexOutOfBoundsException` is a subclass of `IndexOutOfBoundsException`; the first (most specific) matching catch runs.


## Mock 7 - Mixed, Chapters 1-3 (take Fri 16 Apr 2027)

**1.** Which order lists primitive types from smallest to largest storage?
A. `byte, short, int, long`
B. `short, byte, int, long`
C. `byte, int, short, long`
D. `int, byte, short, long`

**2.** What is the result of `System.out.println("a" + true);`?
A. Does not compile
B. `atrue`
C. `a`
D. `true`

**3.** Which line does NOT compile?
A. `StringBuilder sb = new StringBuilder();`
B. `StringBuilder sb = new StringBuilder("x");`
C. `StringBuilder sb = "x";`
D. `StringBuilder sb = new StringBuilder(10);`

**4.** What is the result?
```java
int[] a = {1, 2, 3};
System.out.println(a.length);
```
A. `2`
B. `3`
C. Does not compile: use `length()`
D. `0`

**5.** What is the result?
```java
System.out.println(new StringBuilder("abc").insert(1, "-"));
```
A. `a-bc`
B. `abc-`
C. `-abc`
D. `ab-c`

**6.** What is the result?
```java
char c = 'a';
c += 1;
System.out.println(c);
```
A. `b`
B. Does not compile
C. `98`
D. `a1`

**7.** What is the result?
```java
String s = "x";
String t = "x";
System.out.println(s == t);
```
A. `true`: both refer to the pooled literal
B. `false`
C. Does not compile
D. Sometimes true, depends on the JVM

**8.** Which line compiles?
A. `long big = 2147483648;`
B. `long big = 2147483648L;`
C. `int big = 2147483648;`
D. `int big = 2147483648L;`

**9.** Which import is required for `List<String> list = new ArrayList<>();` to compile?
A. `java.util.*` only
B. `java.util.List` and `java.util.ArrayList`
C. `java.util.ArrayList` only
D. No import: both are in `java.lang`

**10.** What is the result?
```java
public class P {
    static String s;
    public static void main(String[] args) { System.out.println(s); }
}
```
A. `null`
B. Prints nothing
C. Does not compile
D. Empty line (empty string)

**11.** What is the result of `System.out.println("3" + 3 + 3);`?
A. `333`
B. `9`
C. `36`
D. Does not compile

**12.** What is the result?
```java
int i = 0;
do { i++; } while (i < 2);
System.out.println(i);
```
A. `1`
B. `2`
C. `3`
D. Infinite loop

**13.** Which is true about `switch (c)` where `c` is a `char`?
A. It does not compile: switch needs int
B. It compiles: `char` is a valid switch type
C. It compiles only if c is `final`
D. It throws an exception

**14.** What is the result of `System.out.println(10 / 3.0);`?
A. `3`
B. `3.0`
C. `3.3333333333333335`
D. Does not compile

**15.** What is the result of `System.out.println("Hello World".substring(6));`?
A. `World`
B. `Hello`
C. ` World`
D. An exception

**16.** What is the result of `System.out.println("abcdef".length());`?
A. `5`
B. `6`
C. Does not compile: use `length` without parentheses
D. `7`

**17.** What are the default values of `new boolean[1][0]` and `new int[1][0]`?
A. `false` and `0`
B. `null` and `null`
C. `false` and `null`
D. `0` and `0`

**18.** What is the result?
```java
int[] a = {1, 3, 5};
System.out.println(Arrays.binarySearch(a, 3));
```
A. `1`
B. `2`
C. `-1`
D. `0`

**19.** What is the result?
```java
String[] a = {"10", "9", "100"};
Arrays.sort(a);
System.out.println(a[0]);
```
A. `9`
B. `10`
C. `100`
D. An exception

**20.** What is the result?
```java
Integer i = Integer.valueOf(5);
int x = i;
System.out.println(x);
```
A. `5`
B. Does not compile
C. `null`
D. An exception

**21.** What is the result of `System.out.println(Integer.parseInt("-5"));`?
A. `-5`
B. Does not compile
C. `5`
D. An exception

**22.** What is the result?
```java
LocalDate d = LocalDate.of(2027, 1, 1).plusMonths(2).minusDays(1);
System.out.println(d);
```
A. `2027-02-28`
B. `2027-03-01`
C. `2027-02-31`
D. Does not compile

**23.** What is the result?
```java
LocalTime t = LocalTime.of(23, 0).plusHours(2);
System.out.println(t);
```
A. `25:00`
B. `01:00`
C. Does not compile
D. An exception

**24.** What is the result of `System.out.println(Period.ofMonths(1).getDays());`?
A. `0`
B. `30`
C. `31`
D. Does not compile

**25.** What is the result?
```java
byte b = (byte) 130;
System.out.println(b);
```
A. `130`
B. `-126`
C. Does not compile
D. `127`

**26.** What is the result?
```java
char c = 65;
System.out.println(c);
```
A. `65`
B. `A`
C. Does not compile
D. An exception

**27.** Which declaration compiles?
A. `int $x;`
B. `int #x;`
C. `int x-y;`
D. `int 2x;`

**28.** What is the result?
```java
public static void main(String[] args) {
    int x = 1;
    {
        int y = 2;
    }
    System.out.println(x + y);
}
```
A. `3`
B. `1`
C. Does not compile: `y` is out of scope
D. `12`

**29.** What is the result of `System.out.println(new int[0].length);`?
A. `0`
B. Does not compile
C. `-1`
D. An exception

**30.** What is the result?
```java
StringBuilder sb = new StringBuilder();
sb.deleteCharAt(0);
```
A. Compiles with no effect
B. Does not compile
C. `StringIndexOutOfBoundsException` at runtime
D. Prints nothing

### Mock 7 - Answer key and explanations

1. **A.** 1, 2, 4, 8 bytes: byte, short, int, long.
2. **B.** `+` with a String concatenates any operand: `atrue`.
3. **C.** A String literal cannot be assigned to a StringBuilder variable.
4. **B.** Arrays have a `length` field, not a method.
5. **A.** `insert(1, "-")` places `-` at index 1: `a-bc`.
6. **A.** Compound assignment applies an implicit cast, so `c += 1` stays a `char`: `b`.
7. **A.** String literals are interned in the pool; both variables reference one object.
8. **B.** The literal `2147483648` exceeds int range; the `L` makes it a long literal. D fails: a long literal cannot go into int.
9. **B.** Both `List` and `ArrayList` live in `java.util` (a wildcard import would also work, but B is correct as written).
10. **A.** Static fields get default value `null`.
11. **A.** Left to right: `"3" + 3` = `"33"`, then + 3 = `"333"`.
12. **B.** The do-while runs twice (i=1, i=2), then `2 < 2` is false.
13. **B.** `char` is a valid switch operand.
14. **C.** `10 / 3.0` is floating-point division: `3.3333333333333335`.
15. **A.** `substring(6)` returns from index 6 to the end: `World`.
16. **B.** `length()` is a method on String (unlike arrays).
17. **A.** Element defaults apply: `false` for boolean, `0` for int.
18. **A.** The array is sorted; binarySearch finds 3 at index 1.
19. **B.** Strings sort lexicographically: `"10" < "100" < "9"` since `1` < `9`.
20. **A.** Autoboxing/unboxing: `i` unboxes to 5.
21. **A.** `parseInt` accepts a leading minus sign.
22. **A.** Jan 1 + 2 months = Mar 1; minus 1 day = Feb 28, 2027 (not a leap year).
23. **B.** Time wraps around midnight: 23:00 + 2h = 01:00.
24. **A.** A period of 1 month has 0 days; `getDays()` counts only the days part.
25. **B.** 130 does not fit in a byte; the cast wraps to -126.
26. **B.** An int literal up to 65535 is a valid char value: 65 is `A`.
27. **A.** `$` is a legal identifier character.
28. **C.** `y`'s scope ends with its block.
29. **A.** An empty array has length 0.
30. **C.** `deleteCharAt` on an empty StringBuilder throws at runtime.

## Mock 8 - Mixed, Chapters 4-6 (take Tue 20 Apr 2027)

**1.** Which declaration compiles in a concrete class?
A. `public abstract void go() { }`
B. `static abstract void go();`
C. `protected static final void go() { }`
D. `abstract void go() { }`

**2.** Given `void m(int... x)`, which call compiles?
A. `m(new int[]{1, 2})`
B. `m(1, 2)`
C. `m()`
D. All three

**3.** Given `void m(Object o)` and `void m(String s)`, what does `m("a")` call?
A. `m(Object)`
B. `m(String)`: the most specific match wins
C. Ambiguous
D. Runtime error

**4.** Given `void m(int x)` and `void m(double x)`, what does `m(5)` call?
A. `m(int)`
B. `m(double)`
C. Ambiguous
D. Compile error

**5.** What is the result?
```java
public class Counter {
    static int s; int i;
    void bump() { s++; i++; }
    public static void main(String[] a) {
        Counter c1 = new Counter(), c2 = new Counter();
        c1.bump(); c1.bump(); c2.bump();
        System.out.println(c1.s + " " + c2.i);
    }
}
```
A. `3 1`
B. `3 0`
C. `2 1`
D. Does not compile

**6.** What is the result?
```java
public class S {
    static { System.out.print("static "); }
    public static void main(String[] args) { System.out.print("main "); }
}
public class T {
    public static void main(String[] args) { S.main(null); S.main(null); }
}
```
A. `static main main `
B. `static main static main `
C. `main main `
D. Does not compile: two main methods

**7.** Class `A` has only `private A() { }`. Class `B` (different class) writes `new A()`. What is the result?
A. Compiles
B. Does not compile: the constructor is not accessible
C. Runtime exception
D. Compiles with a warning

**8.** What is the result?
```java
public class C {
    C() { this(1); System.out.print("1"); }
    C(int x) { System.out.print("2"); }
    public static void main(String[] a) { new C(); }
}
```
A. `21`
B. `12`
C. `1`
D. Does not compile

**9.** What is the result?
```java
public static void bump(int x) { x++; }
public static void main(String[] a) {
    int x = 1;
    bump(x);
    System.out.println(x);
}
```
A. `2`
B. `1`
C. Does not compile
D. `0`

**10.** Which change keeps a class immutable?
A. Adding a setter for a field
B. Returning a reference to an internal mutable `List` from a getter
C. Storing a defensive copy when a mutable object is passed in
D. Making fields package-accessible

**11.** For property `name` of type `String`, which is a valid JavaBeans setter?
A. `void name(String n) { }`
B. `void setName(String n) { }`
C. `String setName(String n) { }`
D. `void setname(String n) { }`

**12.** What is the result?
```java
Predicate<Integer> p = i -> i < 10;
System.out.println(p.test(5));
```
A. `true`
B. `false`
C. Does not compile
D. An exception

**13.** Which lambda compiles for `Runnable`?
A. `() -> {}`
B. `() -> return;`
C. `r -> {}`
D. `(Runnable) -> {}`

**14.** A top-level class with default (package) access is visible:
A. Everywhere
B. Only within the same package
C. Only to subclasses
D. Nowhere outside its file

**15.** What is the result?
```java
class A { A() { System.out.print("A"); } }
class B extends A {
    B() { this("x"); System.out.print("B"); }
    B(String s) { System.out.print("B2"); }
}
new B();
```
A. `AB2B`
B. `AB`
C. `B2B`
D. Does not compile

**16.** Given `class P { public P make() { return new P(); } }` and `class Q extends P { public Q make() { return new Q(); } }`, what is the result?
A. Does not compile
B. Compiles: covariant return type
C. Compiles with a warning
D. Runtime exception

**17.** What is the result?
```java
class A { static void hi() { System.out.print("A"); } }
class B extends A { static void hi() { System.out.print("B"); } }
A a = new B(); a.hi();
```
A. `A`
B. `B`
C. Does not compile
D. Runtime exception

**18.** Given:
```java
interface I { default String m() { return "I"; } }
class C implements I { public String m() { return "C"; } }
```
What does `new C().m()` return?
A. `I`
B. `C`: a class override wins over the default
C. Compile error
D. Runtime exception

**19.** What is the result?
```java
interface I { int V = 1; }
class C implements I { C() { V++; } }
```
A. Compiles
B. Does not compile: `V` is final
C. Compiles with a warning
D. Runtime exception

**20.** What is the result of `new Shape()` where `Shape` is an abstract class?
A. Compiles; all abstract methods throw
B. Does not compile
C. Runtime exception
D. Compiles if Shape has a constructor

**21.** Given `interface I { void go(); }` and `class C implements I`, what is the result of:
```java
I i = new C();
i.go();   // C's go prints "C-go"
```
A. `C-go`: the runtime type's implementation runs
B. Compile error
C. Nothing
D. Runtime exception

**22.** What is the result of `System.out.println(new Object() instanceof String);`?
A. `true`
B. `false`
C. Does not compile
D. Runtime exception

**23.** Which multi-catch compiles?
A. `catch (java.io.IOException | java.sql.SQLException e)`
B. `catch (Exception | RuntimeException e)`
C. `catch (java.io.IOException | Exception e)`
D. `catch (Exception | Throwable e)`

**24.** What is the result?
```java
try {
    System.out.print("1");
} finally {
    System.out.print("2");
}
```
A. `12`
B. `1`
C. `2`
D. Does not compile

**25.** Which exception must be caught or declared?
A. `ArithmeticException`
B. `java.io.FileNotFoundException`
C. `NullPointerException`
D. `ClassCastException`

**26.** Which compiles?
A. `void go() { throw new Error(); }`
B. `void go() { throw new Exception(); }`
C. `void go() { throw new java.io.IOException(); }`
D. None of them

**27.** What is the result?
```java
try {
    throw new RuntimeException();
} catch (RuntimeException | Exception e) {
    System.out.println("A");
}
```
A. Prints `A`
B. Does not compile: types related in a multi-catch
C. Prints nothing
D. Runtime error

**28.** What is the result?
```java
public static int go() {
    try { return 1; }
    finally { return 3; }
}
```
A. `1`
B. `3`
C. Compile error
D. Runtime exception

**29.** Which prints the message only?
A. `e.getMessage()`
B. `e.printStackTrace()`
C. `e.toString()`
D. `e.getCause()`

**30.** Given:
```java
class A { void go() throws java.io.IOException { } }
class B extends A { void go() throws java.io.FileNotFoundException { } }
```
(`FileNotFoundException extends IOException`) What is the result?
A. Does not compile
B. Compiles: the override narrowed the exception
C. Compiles with a warning
D. Runtime exception

### Mock 8 - Answer key and explanations

1. **C.** `protected static final void go() { }` is a normal concrete method. A and D declare `abstract` methods with a body (illegal), and B combines `abstract` with `static` (illegal).
2. **D.** A varargs parameter accepts zero or more args or an int array.
3. **B.** Overload resolution picks the most specific applicable type: `String`.
4. **A.** Exact primitive match `int` wins over widening to `double`.
5. **A.** `s` is shared: three bumps make it 3. `c2.i` was bumped once: 1.
6. **A.** The static initializer of `S` runs once, on first use, printing `static ` before the first `main` call.
7. **B.** A private constructor prevents instantiation from other classes.
8. **A.** `this(1)` runs the int constructor first (prints `2`), then the no-arg body prints `1`.
9. **B.** Primitives are passed by value; the change is local.
10. **C.** Defensive copies (in and out) are required to protect mutable internal state.
11. **B.** Setters are `setX` with void return; `setname` has the wrong capitalization.
12. **A.** 5 < 10 is true.
13. **A.** `Runnable`'s method takes no parameters; the empty body lambda is valid. (`() -> return;` is not: a block body is needed for statements; `r -> {}` has a parameter.)
14. **B.** Default access is package-private.
15. **A.** `new B()` calls `this("x")`, so `B(String)` runs first: its implicit `super()` prints `A`, then its body prints `B2`; then the first constructor's body prints `B`. Output: `AB2B`.
16. **B.** Covariant return types: `Q` is a subtype of `P`.
17. **A.** Static methods are hidden, resolved by reference type `A`.
18. **B.** The class's own override takes precedence over the interface default.
19. **B.** Interface fields are constants (public static final); `V++` is an assignment.
20. **B.** Abstract classes cannot be instantiated.
21. **A.** Virtual method invocation: the implementation of the runtime type runs.
22. **B.** A plain `Object` is not a `String`: instanceof is false, not an error.
23. **A.** The two exceptions are siblings (unrelated types), which is required. B, C, D list parent-child pairs.
24. **A.** try runs, then finally: `12`.
25. **B.** `FileNotFoundException` is a checked exception (extends `Exception` via `IOException`); the others are runtime exceptions.
26. **A.** `Error` is unchecked: throwing it needs no declaration. B and C throw checked exceptions without declaring.
27. **B.** `RuntimeException` is a subclass of `Exception`: illegal multi-catch.
28. **B.** The finally return wins.
29. **A.** `getMessage()` returns just the message; `toString` includes the class name; `printStackTrace` prints everything.
30. **B.** Narrowing the checked exception in an override is allowed.


## Mock 9 - Mixed, All Chapters (take Thu-Fri 27-28 May 2027)

**1.** Which compiles?
A. `public static void Main(String[] args)`
B. `public static void main(string[] args)`
C. `public static void main(String... args)`
D. `public static int main(String[] args)`

**2.** Which identifier does NOT compile?
A. `_x`
B. `$money`
C. `null`
D. `true1`

**3.** What is the result?
```java
public class D {
    static boolean b;
    public static void main(String[] args) { System.out.println(b); }
}
```
A. `false`
B. `true`
C. Does not compile
D. `null`

**4.** How many objects are eligible for GC?
```java
String s1 = new String("a");   // line 1
String s2 = s1;                // line 2
s1 = null;                     // line 3
s2 = null;                     // line 4
```
A. 0 after line 3; 1 after line 4
B. 0 after line 4
C. 1 after line 4
D. 2 after line 4

**5.** What is the result?
```java
public class O {
    static { System.out.print("s"); }
    { System.out.print("i"); }
    O() { System.out.print("c"); }
    public static void main(String[] a) { new O(); }
}
```
A. `sic`
B. `ics`
C. `sci`
D. `scc`

**6.** What is the result?
```java
int x = 4;
int y = x-- + --x;
System.out.println(y + " " + x);
```
A. `6 2`
B. `7 2`
C. `6 3`
D. `5 2`

**7.** What is the result?
```java
short s = 10;
s = s * 2;
System.out.println(s);
```
A. `20`
B. Does not compile
C. `20` with a warning
D. An exception

**8.** What is the result?
```java
Object o = 5 > 3 ? 1 : 2.0;
System.out.println(o.getClass().getSimpleName());
```
A. `Integer`
B. `Double`
C. `Object`
D. Does not compile

**9.** What is the result?
```java
int x = 3;
switch (x) {
    default: System.out.print("D");
    case 1: System.out.print("1"); break;
    case 2: System.out.print("2");
}
```
A. `D1`
B. `D`
C. `D12`
D. Does not compile

**10.** What is the result?
```java
int count = 0;
loop: for (int i = 0; i < 5; i++) {
    for (int j = 0; j < 5; j++) {
        count++;
        if (count == 3) break loop;
    }
}
System.out.println(count);
```
A. `3`
B. `5`
C. `25`
D. Does not compile

**11.** What is the result?
```java
String s = "abc";
s.concat("def");
s.toUpperCase();
System.out.println(s);
```
A. `ABCDEF`
B. `abc`
C. `ABC`
D. `abcDEF`

**12.** What is the result?
```java
String a = "bug";
String b = "bu" + "g";
System.out.println(a == b);
```
A. `true`: both are compile-time pooled constants
B. `false`
C. Does not compile
D. An exception

**13.** What is the result?
```java
System.out.println("orchestra".substring(2, 6));
```
A. `rche`
B. `chest`
C. `rch`
D. `chest` with exception

**14.** What is the result?
```java
StringBuilder sb = new StringBuilder("bead");
sb.delete(1, 3).insert(1, "ea");
System.out.println(sb);
```
A. `bead`
B. `beaad`
C. `bd`
D. `beaad` with exception

**15.** What is the result?
```java
int[] a = new int[1];
a[1] = 5;
```
A. Compiles; exception at runtime
B. Does not compile
C. Assigns 5
D. Compiles with a warning

**16.** What is the result?
```java
int[][] a = {{1}, {2, 3}, {4, 5, 6}};
System.out.println(a[2][1] + " " + a[1].length);
```
A. `5 2`
B. `3 2`
C. `5 3`
D. Does not compile

**17.** What is the result?
```java
List<String> list = new ArrayList<>();
list.add("a"); list.add("b"); list.add("c");
list.remove("b");
System.out.println(list);
```
A. `[a, c]`
B. `[a, b, c]`
C. `[b, c]`
D. Does not compile

**18.** What is the result?
```java
Integer a = 100, b = 100;
Integer c = 200, d = 200;
System.out.println((a == b) + " " + (c == d));
```
A. `true true`
B. `true false`
C. `false true`
D. `false false`

**19.** What is the result?
```java
Integer i = 10;
Integer j = null;
System.out.println(i + j);
```
A. `10`
B. Does not compile
C. `NullPointerException` at runtime
D. `0`

**20.** What is the result?
```java
LocalDate d = LocalDate.of(2027, 3, 31).plusMonths(1);
System.out.println(d);
```
A. `2027-04-30`
B. `2027-05-01`
C. `2027-04-31`
D. Exception at runtime

**21.** Which method signature is valid?
A. `public void go(int a, int b...) { }`
B. `public void go(int... a, int b) { }`
C. `public void go(int... a) { }`
D. `public void go(int... a, int... b) { }`

**22.** What is the result?
```java
public class X {
    static int go() { return 1; }
    public static void main(String[] a) { System.out.println(go() + go()); }
}
```
A. `2`
B. `11`
C. Does not compile
D. `1`

**23.** Given `void m(Number n)` and `void m(Integer n)`, what does `m(Integer.valueOf(5))` call?
A. `m(Number)`
B. `m(Integer)`: exact type wins
C. Ambiguous
D. Compile error

**24.** What is the result?
```java
public class T {
    T() { System.out.print("T"); }
    T(int x) { this(); System.out.print(x); }
    public static void main(String[] a) { new T(5); }
}
```
A. `T5`
B. `5T`
C. `5`
D. Does not compile

**25.** What is the result?
```java
public static void twist(StringBuilder sb) { sb.append("!"); }
public static void main(String[] a) {
    StringBuilder sb = new StringBuilder("hi");
    twist(sb);
    System.out.println(sb);
}
```
A. `hi`
B. `hi!`
C. Does not compile
D. An exception

**26.** Given:
```java
class A { public void go() { } }
class B extends A { void go() { } }
```
A. Compiles
B. Does not compile: reduced visibility
C. Compiles with a warning
D. Runtime exception

**27.** What is the result?
```java
abstract class Top { abstract void go(); }
class Mid extends Top { void go() { System.out.print("Mid"); } }
public class Test {
    public static void main(String[] a) {
        Top t = new Mid();
        t.go();
    }
}
```
A. `Mid`
B. Does not compile
C. Runtime exception
D. Nothing

**28.** What is the result?
```java
interface P { default String s() { return "P"; } }
interface Q { default String s() { return "Q"; } }
class R implements P, Q {
    public String s() { return P.s() + Q.s(); }
}
```
(Java 8 interface default methods can be called via `InterfaceName.super.method()`; here assume `R.s()` returns `P.s() + Q.s()` using that syntax.)
What does `new R().s()` return?
A. `PQ`
B. `P`
C. Compile error regardless
D. Runtime exception

**29.** What is the result?
```java
try {
    throw new RuntimeException();
} catch (Exception e) {
    System.out.print("c");
} finally {
    System.out.print("f");
}
```
A. `cf`
B. `fc`
C. `c`
D. Does not compile

**30.** What is the result?
```java
public static String go() {
    try {
        throw new RuntimeException();
    } catch (RuntimeException e) {
        return "catch";
    } finally {
        return "finally";
    }
}
public static void main(String[] a) {
    System.out.println(go());
}
```
A. `catch`
B. `finally`
C. `catchfinally`
D. Does not compile

### Mock 9 - Answer key and explanations

1. **C.** `String...` varargs is valid; A has a capitalized method name (compiles but is not the JVM entry point), B uses a nonexistent `string` type, D has the wrong return type.
2. **C.** `null` is a reserved word; `_x`, `$money`, `true1` are valid.
3. **A.** Static fields default to `false`.
4. **A.** After line 3, `s2` still references the object; after line 4 no reference remains: 1 object eligible.
5. **A.** Static block once (`s`), then instance initializer (`i`), then constructor (`c`).
6. **A.** `x--` yields 4 (x=3); `--x` makes x=2, yields 2; y = 6, x = 2.
7. **B.** `s * 2` promotes to int; assignment back to short needs a cast.
8. **B.** The ternary promotes int to double, boxing a `Double`.
9. **A.** No case matches, `default` runs (`D`), falls through into case 1 (`1`), then `break`.
10. **A.** count reaches 3 on the first inner iteration set; `break loop` exits immediately.
11. **B.** Strings are immutable; `concat` and `toUpperCase` return new Strings that are discarded, so `s` is still `abc`.
12. **A.** Constant expressions are computed at compile time and pooled, so both references are equal.
13. **A.** substring(2,6) takes indexes 2..5: `rche`.
14. **A.** `delete(1,3)` removes indexes 1-2: `bd`; `insert(1,"ea")`: `bead`.
15. **A.** Valid indices are 0 only; index 1 compiles and throws at runtime.
16. **A.** `a[2][1]` is 5; `a[1].length` is 2.
17. **A.** `remove("b")` matches `remove(Object)`: removes the value `b`.
18. **B.** The Integer cache covers -128..127: 100s are the same object, 200s are not.
19. **C.** Unboxing `j` (null) throws NPE.
20. **A.** When adding a month would give an invalid date (April 31), java.time adjusts to the last valid day: `2027-04-30`.
21. **C.** Only one varargs parameter, and it must be last.
22. **A.** `go()` returns 1; 1 + 1 = 2.
23. **B.** The exact parameter type `Integer` beats the supertype `Number`.
24. **A.** `this()` runs the no-arg constructor (`T`), then the int constructor's body prints `5`.
25. **B.** The method mutates the object through the copied reference: `hi!`.
26. **B.** An override cannot reduce visibility from `public` to package-private.
27. **A.** Polymorphism through an abstract type: `Mid`'s implementation runs.
28. **A.** The class must override the conflicting default methods (which it does) and may call `P.super.s()` and `Q.super.s()` explicitly: `PQ`.
29. **A.** Order: try throws, catch prints `c`, finally prints `f`.
30. **B.** A return in `finally` overrides the value from `catch`.