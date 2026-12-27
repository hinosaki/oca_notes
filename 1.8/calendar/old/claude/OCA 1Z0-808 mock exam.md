# OCA 1Z0-808 mock exam

56 original exam-style questions. Set a timer for 120 minutes, choose one answer per question, then check the answer key at the end. Pass mark: 37 of 56 (65%). These are practice questions written for this plan, not real exam questions. Java code assumes a surrounding class and main method where none is shown.

# Questions

## Question 1 (Java basics)

Which is a valid entry point?

A. static void main(String\[\] a)

B. public static void main(String... a)

C. public void main(String\[\] a)

D. public static int main(String\[\] a)

## Question 2 (Java basics)

What is the result?

```
int count;
System.out.print(count);
```

A. 0

B. null

C. Compilation fails

D. An exception is thrown

## Question 3 (Java basics)

Which import is redundant?

```
import java.lang.*;
import java.util.*;
```

A. java.lang.\*

B. java.util.\*

C. Both

D. Neither

## Question 4 (Java basics)

What is the result?

```
static class A {
  static { System.out.print("s"); }
  { System.out.print("i"); }
  A() { System.out.print("c"); }
}
// in main:
new A(); new A();
```

A. sicsic

B. sicic

C. icsic

D. scicic

## Question 5 (Java basics)

After line 3, how many of the two objects are eligible for garbage collection?

```
Object a = new Object(), b = new Object();  // 1
Object c = a;                              // 2
a = b; b = null;                           // 3
```

A. 0

B. 1

C. 2

D. It cannot be compiled

## Question 6 (Data types)

Which line compiles?

A. int x = 5.0;

B. float f = 2.5;

C. long n = 3000000000;

D. double d = 10\_000.0;

## Question 7 (Data types)

What is the result?

```
Integer a = null;
int b = a;
System.out.print(b);
```

A. 0

B. null

C. Compilation fails

D. NullPointerException

## Question 8 (Data types)

Which is NOT a legal identifier?

A. \_value

B. $total

C. 2ndPlace

D. Public

## Question 9 (Operators)

What is the result?

```
byte b = 10;
b = b + 5;
System.out.print(b);
```

A. 15

B. 10

C. Compilation fails

D. An exception is thrown

## Question 10 (Operators)

What is the result?

```
int x = 5;
int y = x++ + ++x;
System.out.print(x + " " + y);
```

A. 7 12

B. 7 11

C. 6 12

D. 7 13

## Question 11 (Operators)

What is the result?

```
System.out.print(1 + 2 + "3" + 4 + 5);
```

A. 339

B. 12345

C. 3345

D. 15

## Question 12 (Operators)

What is the result?

```
int i = 0;
boolean r = false && ++i > 0;
System.out.print(r + " " + i);
```

A. false 1

B. false 0

C. true 1

D. true 0

## Question 13 (Operators)

What is the result?

```
System.out.print(7 / 2 + " " + 7 % -3 + " " + 7 / 2.0);
```

A. 3 1 3.5

B. 3.5 1 3.5

C. 3 -1 3.5

D. 3 1 3

## Question 14 (Decisions)

Which type cannot be used in a switch?

A. String

B. char

C. long

D. Integer

## Question 15 (Decisions)

What is the result?

```
int d = 2;
switch (d) {
  case 1: System.out.print("a");
  case 2: System.out.print("b");
  default: System.out.print("d");
  case 3: System.out.print("c"); break;
}
```

A. b

B. bd

C. bdc

D. Compilation fails

## Question 16 (Decisions)

What is the result?

```
int x = 10;
String s = x > 5 ? x < 8 ? "A" : "B" : "C";
System.out.print(s);
```

A. A

B. B

C. C

D. Compilation fails

## Question 17 (Arrays)

What is the result?

```
int[] a = new int[3];
String[] s = new String[2];
System.out.print(a[0] + " " + s[1]);
```

A. 0 null

B. null null

C. Compilation fails

D. ArrayIndexOutOfBoundsException

## Question 18 (Arrays)

Which declaration does NOT compile?

A. int\[\] a\[\] = new int\[2\]\[\];

B. int\[\]\[\] b = new int\[\]\[3\];

C. int c\[\]\[\] = {{1},{2,3}};

D. int\[\] d = new int\[0\];

## Question 19 (Arrays)

What is the result?

```
int[] a = {4, 1, 3};
java.util.Arrays.sort(a);
System.out.print(java.util.Arrays.binarySearch(a, 2));
```

A. -1

B. -2

C. 1

D. 0

## Question 20 (Arrays)

What is the result?

```
int[] a = {1, 2};
int[] b = a;
b[0] = 9;
System.out.print(a[0] + " " + a.equals(b));
```

A. 1 true

B. 9 false

C. 9 true

D. 1 false

## Question 21 (Loops)

What is the result?

```
int i = 0;
do { i++; } while (i < 0);
System.out.print(i);
```

A. 0

B. 1

C. An infinite loop

D. Compilation fails

## Question 22 (Loops)

What is the result?

```
outer:
for (int i = 0; i < 3; i++) {
  for (int j = 0; j < 3; j++) {
    if (j == 1) continue outer;
    if (i == 2) break outer;
    System.out.print("" + i + j + " ");
  }
}
```

A. 00 10

B. 00 10 20

C. 00 01 10 11

D. 00

## Question 23 (Loops)

What is the result?

```
int x = 0;
while (false) { x++; }
System.out.print(x);
```

A. 0

B. 1

C. An exception is thrown

D. Compilation fails

## Question 24 (Loops)

What is the result?

```
int sum = 0;
for (int i = 10; i > 0; i -= 3) sum += i;
System.out.print(sum);
```

A. 22

B. 18

C. 21

D. 25

## Question 25 (Methods)

What is the result?

```
static void f(long x) { System.out.print("long"); }
static void f(Integer x) { System.out.print("Integer"); }
static void f(int... x) { System.out.print("varargs"); }
// in main:
f(5);
```

A. long

B. Integer

C. varargs

D. Compilation fails

## Question 26 (Methods)

What is the result?

```
static void change(StringBuilder s) {
  s.append("b");
  s = new StringBuilder("z");
}
// in main:
StringBuilder s = new StringBuilder("a");
change(s);
System.out.print(s);
```

A. a

B. ab

C. z

D. abz

## Question 27 (Methods)

Which method signature is legal?

A. void m(int... a, int b)

B. void m(int a, int... b)

C. void m(int... a, String... b)

D. static private final m()

## Question 28 (Encapsulation)

Which access level is visible to a subclass in another package but not to unrelated classes there?

A. private

B. package-private

C. protected

D. public

## Question 29 (Encapsulation)

What is the result?

```
static class C {
  static int n = 0;
  int m = 0;
  C() { n++; m++; }
}
// in main:
new C(); new C();
C c = null;
System.out.print(c.n);
```

A. 0

B. 1

C. 2

D. NullPointerException

## Question 30 (Encapsulation)

Which makes a class with a List field immutable?

A. Only mark the field final

B. Private final field, copy it in the constructor, return copies and add no setters

C. Make the class public

D. Return the list from a getter

## Question 31 (Constructors)

What is the result?

```
static class A {
  A(int x) {}
}
static class B extends A {
  B() { System.out.print("B"); }
}
// in main:
new B();
```

A. B

B. Nothing

C. Compilation fails

D. An exception is thrown

## Question 32 (Inheritance)

What is the result?

```
static class P {
  String n = "P";
  String get() { return "P"; }
}
static class K extends P {
  String n = "K";
  String get() { return "K"; }
}
// in main:
P p = new K();
System.out.print(p.n + p.get());
```

A. PP

B. KK

C. KP

D. PK

## Question 33 (Inheritance)

What is the result?

```
static class A {}
static class B extends A {}
// in main:
A a = new A();
B b = (B) a;
System.out.print("ok");
```

A. ok

B. Compilation fails

C. ClassCastException

D. NullPointerException

## Question 34 (Inheritance)

Which statement about interfaces is true in Java 8?

A. They cannot have method bodies

B. Fields are implicitly public static final

C. A class can extend two interfaces

D. Static methods are inherited by implementing classes

## Question 35 (Inheritance)

What is the result?

```
interface X { default String f() { return "X"; } }
interface Y { default String f() { return "Y"; } }
static class Z implements X, Y {}
// in main:
System.out.print(new Z().f());
```

A. X

B. Y

C. Compilation fails

D. An exception is thrown

## Question 36 (Inheritance)

An abstract class declares abstract void run(). Which override is legal in a concrete subclass?

A. private void run()

B. void run() throws Exception

C. public void run()

D. static void run()

## Question 37 (Exceptions)

What is the result?

```
static int f() {
  try { return 1; }
  finally { return 2; }
}
// in main:
System.out.print(f());
```

A. 1

B. 2

C. 12

D. Compilation fails

## Question 38 (Exceptions)

What is the result?

```
try {
  System.out.print("a");
  throw new IllegalArgumentException();
} catch (RuntimeException e) {
  System.out.print("b");
} finally {
  System.out.print("c");
}
```

A. a

B. ab

C. abc

D. ac

## Question 39 (Exceptions)

What is the result?

```
try { }
catch (java.io.IOException e) { }
System.out.print("ok");
```

A. ok

B. Compilation fails

C. IOException is thrown

D. Nothing

## Question 40 (Exceptions)

Which is a checked exception?

A. NumberFormatException

B. ArrayIndexOutOfBoundsException

C. FileNotFoundException

D. ClassCastException

## Question 41 (Exceptions)

What is the result?

```
static int x = 1 / 0;
// in main:
System.out.print(x);
```

A. 0

B. ArithmeticException is the only error shown

C. ExceptionInInitializerError

D. Compilation fails

## Question 42 (String)

What is the result?

```
String s = "java";
s.toUpperCase();
s.concat("8");
System.out.print(s);
```

A. JAVA8

B. java8

C. java

D. JAVA

## Question 43 (String)

What is the result?

```
String a = "hi";
String b = new String("hi");
System.out.print((a == b) + " " + a.equals(b));
```

A. true true

B. false true

C. false false

D. true false

## Question 44 (String)

What is the result?

```
String s = "certified";
System.out.print(s.substring(2, 5) + s.indexOf('i'));
```

A. rti4

B. rtif4

C. ert4

D. rti5

## Question 45 (StringBuilder)

What is the result?

```
StringBuilder sb = new StringBuilder("abcde");
sb.delete(1, 3).insert(1, "X").reverse();
System.out.print(sb);
```

A. edXa

B. edcXa

C. aXde

D. edXba

## Question 46 (java.time)

What is the result?

```
java.time.LocalDate d = java.time.LocalDate.of(2027, 1, 31);
d.plusDays(5);
System.out.print(d.plusMonths(1));
```

A. 2027-02-28

B. 2027-03-05

C. 2027-03-07

D. 2027-02-31

## Question 47 (java.time)

What is the result?

```
java.time.Period p = java.time.Period.ofMonths(1).ofDays(3);
System.out.print(p);
```

A. P1M3D

B. P3D

C. P1M

D. Compilation fails

## Question 48 (java.time)

What is the result?

```
java.time.LocalDate d = java.time.LocalDate.of(2027, 2, 30);
System.out.print(d);
```

A. 2027-03-02

B. 2027-02-28

C. Compilation fails

D. DateTimeException

## Question 49 (java.time)

What is the result?

```
java.time.LocalTime t = java.time.LocalTime.of(10, 15);
System.out.print(t.plusHours(15));
```

A. 25:15

B. 01:15

C. 10:30

D. DateTimeException

## Question 50 (ArrayList)

What is the result?

```
java.util.List<Integer> l = new java.util.ArrayList<>();
l.add(10); l.add(20); l.add(30);
l.remove(1);
System.out.print(l);
```

A. \[10, 30\]

B. \[20, 30\]

C. \[10, 20, 30\]

D. IndexOutOfBoundsException

## Question 51 (ArrayList)

What is the result?

```
java.util.List<String> l = java.util.Arrays.asList("a", "b");
l.set(0, "z");
l.add("c");
System.out.print(l);
```

A. \[z, b, c\]

B. \[a, b, c\]

C. UnsupportedOperationException

D. Compilation fails

## Question 52 (Lambdas)

Which lambda is valid for Predicate\<String>?

A. s -> { s.isEmpty() }

B. String s -> s.isEmpty()

C. s -> s.isEmpty()

D. (s) -> return s.isEmpty();

## Question 53 (Lambdas)

What is the result?

```
java.util.function.Predicate<Integer> even = n -> n % 2 == 0;
System.out.print(even.test(4) + " " + even.negate().test(4));
```

A. true false

B. true true

C. false true

D. Compilation fails

## Question 54 (Lambdas)

What is the result?

```
int limit = 3;
java.util.function.Predicate<Integer> p = n -> n > limit;
limit = 4;
System.out.print(p.test(4));
```

A. true

B. false

C. Compilation fails

D. An exception is thrown

## Question 55 (Java basics)

Which statement about Java is true?

A. Source code runs directly on any machine

B. Bytecode runs on any platform with a suitable JVM

C. Developers must free memory manually

D. Java has no objects

## Question 56 (Java basics)

A file Zoo.java declares package a.b; and class Zoo with a main method. After javac -d out Zoo.java, which command runs it?

A. java -cp out Zoo

B. java -cp out a.b.Zoo

C. java out/a/b/Zoo.class

D. java -cp out a/b/Zoo.java

# Answer key

| Q | Answer | Why |
| --- | --- | --- |
| 1 | B | It must be public, static, void, with a String array or varargs. |
| 2 | C | Local variables have no default value. |
| 3 | A | java.lang is imported automatically. |
| 4 | B | The static block runs once; the instance block runs before each constructor. |
| 5 | A | c still refers to the first object and a to the second. |
| 6 | D | The others assign a double or an oversized int literal. |
| 7 | D | Unboxing null throws. |
| 8 | C | An identifier cannot start with a digit. Java is case sensitive. |
| 9 | C | b + 5 is an int. |
| 10 | A | 5 is used, x becomes 6, then 7. |
| 11 | C | Evaluation is left to right. |
| 12 | B | && short-circuits. |
| 13 | A | Integer division truncates; the sign of % follows the left operand. |
| 14 | C | long, float, double and boolean are not allowed. |
| 15 | C | Execution falls through until break. |
| 16 | B | The nested ternary groups to the right. |
| 17 | A | Array elements get default values. |
| 18 | B | The first dimension must have a size. |
| 19 | B | Missing key: -(insertion point) - 1, here -2. |
| 20 | C | Both variables refer to one array. |
| 21 | B | The body runs at least once. |
| 22 | A | continue outer skips to the next i; i == 2 ends both loops. |
| 23 | D | The body of while (false) is unreachable. |
| 24 | A | 10 + 7 + 4 + 1. |
| 25 | A | Widening beats boxing, which beats varargs. |
| 26 | B | The reference is passed by value. |
| 27 | B | Only one varargs, and it comes last. |
| 28 | C | protected adds subclass access to package access. |
| 29 | C | A static member is resolved by the reference type, so null is fine. |
| 30 | B | final alone does not stop changes to the list. |
| 31 | C | The implicit super() has no matching constructor. |
| 32 | D | Fields follow the reference type; methods follow the object. |
| 33 | C | The object is not a B. |
| 34 | B | Interface fields are constants. |
| 35 | C | Z must override the conflicting default. |
| 36 | C | Access may widen; checked exceptions may not be added. |
| 37 | B | The finally return wins. |
| 38 | C | The subclass is caught, then finally runs. |
| 39 | B | A checked exception that cannot be thrown may not be caught. |
| 40 | C | The others extend RuntimeException. |
| 41 | C | An exception in static initialisation is wrapped. |
| 42 | C | The results were never assigned. |
| 43 | B | new creates a different object. |
| 44 | A | Characters 2 to 4, and the first i is at index 4. |
| 45 | A | abcde, ade, aXde, then reversed. |
| 46 | A | plusDays result is discarded; month end is adjusted. |
| 47 | B | ofDays is static and replaces the earlier value. |
| 48 | D | Invalid dates are rejected at run time. |
| 49 | B | Time wraps past midnight. |
| 50 | A | remove(int) removes by index. |
| 51 | C | The list is fixed size. |
| 52 | C | Braces need return and a semicolon; a declared type needs parentheses. |
| 53 | A | negate reverses the result. |
| 54 | C | limit is not effectively final. |
| 55 | B | The JVM gives platform independence. |
| 56 | B | Use the fully qualified class name. |
