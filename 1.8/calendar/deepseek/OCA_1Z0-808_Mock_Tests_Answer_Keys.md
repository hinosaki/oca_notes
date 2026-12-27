File 3 — Mock Tests and Answer Keys
These are original practice questions, not real exam questions. They follow the style and objectives of 1Z0-808. Each phase mock has 30 questions. The final mock has 56 questions and is timed at 120 minutes. Pass mark used here: 65%; for 56 questions that is 37 correct.

Mock 1 — Phase 1: Java Basics, Data Types, Operators, Statements
Time: 60 minutes. Questions: 30.

Which signature is a valid main method for launching a Java SE 8 application?
A) public void main(String[] args)
B) public static void main(String[] args)
C) static public int main(String[] args)
D) public static void Main(String[] args)

A source file contains public class Report {}. What must the file be named?
A) report.java B) Report.j C) Report.class D) Report.java

Which order is required in a Java source file?
A) imports, package, class
B) package, class, imports
C) class, package, imports
D) package, imports, class

Which import imports only ArrayList from java.util?
A) import java.util.*.ArrayList;
B) import static java.util.ArrayList;
C) import java.util.ArrayList.*;
D) import java.util.ArrayList;

Which is a primitive type?
A) String B) Integer C) int D) int[]

What is the default value of an instance boolean field?
A) true B) false C) null D) 0

What is the result of int x = 5; int y = x++ + ++x;?
A) y = 10, x = 7 B) y = 11, x = 7 C) y = 12, x = 7 D) y = 12, x = 6

What is x after int x = 5; boolean b = (x > 3) || (++x > 5);?
A) 5 B) 6 C) 7 D) compile error

What is printed?

java
int x = 2;
switch (x) {
  case 1: System.out.print("A");
  case 2: System.out.print("B");
  case 3: System.out.print("C");
  default: System.out.print("D");
}
A) B B) BC C) BCD D) ABCD

Which loop always executes its body at least once?
A) for B) while C) do-while D) enhanced for

A variable declared in the header of a for loop is visible:
A) everywhere in the method
B) only inside the loop
C) in the enclosing class
D) after the loop

What does continue do inside a loop?
A) exits the loop
B) skips the rest of the current iteration
C) restarts the entire program
D) exits the method

Which statement exits only the outer labelled loop?
A) break; B) continue; C) break outer; D) return outer;

What is the result of byte b = 1; b = b + 1;?
A) b becomes 2
B) compile error: result is int
C) runtime ArithmeticException
D) b becomes 0

What is the type of char c = 'A'; int x = c + 1;?
A) char B) int C) long D) short

What is the result of long x = 5; int y = x;?
A) y = 5 B) compile error: possible loss of precision C) runtime exception D) y = 0

What is the result of float f = 1.0;?
A) f = 1.0 B) compile error: double cannot be converted to float C) f = 1 D) runtime exception

What is the result of int[] a = new int[3]{1,2,3};?
A) valid array of length 3
B) compile error: cannot specify both size and initializer
C) runtime exception
D) array of length 0

What is printed?

java
if (true) { int x = 1; }
System.out.println(x);
A) 1 B) 0 C) compile error: x is out of scope D) null

When does an instance initializer block run?
A) before every constructor call, before the constructor body
B) after the constructor body
C) only when explicitly called
D) only once when the class is loaded

Which is the correct order of initialization for a class?
A) instance init, static init, constructor
B) static init, instance init, constructor
C) constructor, static init, instance init
D) static init, constructor, instance init

What does System.gc() guarantee?
A) the JVM immediately frees all unreachable objects
B) nothing; it is only a suggestion
C) finalize() runs immediately
D) memory is cleared

Which statement about finalize() is correct?
A) It is guaranteed to run before garbage collection.
B) It is guaranteed to run exactly once.
C) It is not guaranteed to run.
D) It replaces close().

Which main declaration is also valid?
A) public static void main(String... args)
B) public static void main(String args)
C) public static int main(String[] args)
D) static void main(String[] args)

What is printed?

java
int x;
System.out.println(x);
A) 0 B) null C) compile error: variable x might not have been initialized D) runtime exception

What is the result of int x = 1; if (x = 1) { }?
A) valid, condition is true
B) compile error: int cannot be converted to boolean
C) runtime exception
D) valid, condition is false

Which statement is valid?
A) boolean b = true; if (b) ; else ;
B) if (1) { }
C) if (true) { } else if (1) { }
D) if (true) { } else { } else { }

Which type can be used in a Java SE 8 switch?
A) String B) double C) boolean D) Object

Which for header is valid?
A) for (int i = 0, j = 10; i < j; i++, j--)
B) for (int i = 0; int j = 10; i < j; i++)
C) for (int i = 0, int j = 10; i < j; i++)
D) for (int i = 0; i < 10; i++; )

Which statement is true about do { } while (false);?
A) It does not compile.
B) It executes the body once.
C) It executes zero times.
D) It executes forever.


Mock 1 — Answer key and explanations
B — main must be public static void and accept String[].

D — public top-level class name must match the file name.

D — package, imports, type declarations.

D — single-type import uses the exact class name.

C — int is primitive; the others are reference types.

B — instance boolean defaults to false.

C — x++ yields 5, then x becomes 6; ++x makes 7; 5 + 7 = 12.

A — || short-circuits because x > 3 is true; ++x never runs.

C — cases 2, 3, and default fall through.

C — do-while checks after the body.

B — loop variable scope is limited to the loop.

B — continue jumps to the next iteration.

C — labelled break exits the labelled loop.

B — byte + int promotes to int; needs cast.

B — char promotes to int in arithmetic.

B — long to int is a narrowing conversion.

B — 1.0 is a double literal; use 1.0f.

B — you cannot combine new int[3] with {1,2,3}.

C — x is scoped to the if block.

A — instance initializers run before constructor bodies.

B — static initialization, then instance initialization, then constructor.

B — System.gc() is only a suggestion.

C — finalize() is not guaranteed.

A — varargs String... is compatible with String[] for main.

C — local variables must be initialized before use.

B — assignment expression x = 1 has type int, not boolean.

A — empty statements are valid.

A — String is allowed in switch since Java 7.

A — multiple variables in the initialization section must share the type once.

B — do-while always executes once.





