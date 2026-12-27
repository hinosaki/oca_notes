Final Mock — 56 Questions, 120 Minutes
Pass mark: 65% = 37/56.
Instructions: timed, no notes, no compiler. Mark answers, then score.

Which is a valid main method?
A) public static void main(String[] args) B) public void main(String[] args) C) static int main(String[] args) D) public static void Main(String[] args)

A file with public class Test must be named:
A) Test.java B) test.java C) Test.class D) Test.j

Which is the correct order?
A) imports, package, class B) package, imports, class C) class, package, imports D) package, class, imports

Which import imports only List?
A) import java.util.*; B) import java.util.List; C) import java.util.List.*; D) import static java.util.List;

Which is primitive?
A) String B) Integer C) int D) Object

Default value of an instance double field:
A) 0.0 B) null C) 0 D) NaN

int x = 5; int y = x++ + ++x; result:
A) y=10 B) y=11 C) y=12 D) compile error

int x = 5; boolean b = (x > 3) || (++x > 5); value of x:
A) 5 B) 6 C) 7 D) compile error

switch fall-through: x=2, cases 1,2,3,default no breaks. Output:
A) B B) BC C) BCD D) ABCD

Which loop always executes once?
A) for B) while C) do-while D) enhanced for

byte b = 1; b = b + 1; result:
A) b=2 B) compile error C) runtime exception D) b=0

float f = 1.0; result:
A) valid B) compile error C) runtime exception D) f=0.0

int[] a = new int[3]{1,2,3}; result:
A) valid B) compile error C) runtime exception D) length 0

Scope: variable declared inside if block is visible:
A) everywhere B) only inside the block C) after the block D) in the class

System.gc() guarantees:
A) immediate GC B) nothing C) finalize() runs D) memory cleared

Which is true about finalize()?
A) guaranteed B) runs once C) not guaranteed D) replaces close()

int x; System.out.println(x); result:
A) 0 B) null C) compile error D) runtime exception

if (x = 1) where x is int:
A) valid B) compile error C) runtime exception D) always true

switch allowed type:
A) String B) double C) boolean D) Object

String immutability:

java
String s = "hello"; s.toUpperCase(); System.out.println(s);
A) HELLO B) hello C) compile error D) null

new String("hi") == "hi" result:
A) true B) false C) compile error D) null

"java" == "java" result:
A) true B) false C) compile error D) null

"abcdef".substring(1,3) returns:
A) "abc" B) "bc" C) "bcd" D) "cd"

"java".charAt(1) returns:
A) 'a' B) 'j' C) 'v' D) compile error

StringBuilder sb = new StringBuilder("A"); sb.append("B").append("C"); result:
A) A B) AB C) ABC D) ABC only with new

StringBuffer is:
A) immutable B) synchronized C) primitive D) an interface

int[] a = {1,2,3}; a.length is:
A) 2 B) 3 C) length() D) compile error

Arrays.binarySearch requires:
A) sorted array B) empty array C) only Strings D) multidimensional array

ArrayList<Integer> list = new ArrayList<>(); list.add(1); list.add(2); list.remove(1); result:
A) [1] B) [2] C) [1,2] D) []

list.remove(Integer.valueOf(1)) removes:
A) index 1 B) object 1 C) all elements D) nothing

Integer.valueOf(127) == Integer.valueOf(127) is guaranteed:
A) true B) false C) compile error D) runtime exception

LocalDate d = LocalDate.of(2027,1,1); d.plusDays(1); result:
A) 2027-01-02 B) 2027-01-01 C) compile error D) 2027-01-01T00:00

Period.ofMonths(1) represents:
A) one month B) one day C) one year D) one hour

Overloading is based on:
A) return type B) parameter list C) access modifier D) body

static method can directly access:
A) instance fields B) instance methods C) static fields D) this

this() and super() must be:
A) last statement B) first statement C) in a static block D) in an interface

A default constructor is provided when:
A) always B) no constructor is declared C) class is abstract D) class is final

A final instance field:
A) can be reassigned B) must be initialized once C) is static D) is public

Encapsulation means:
A) public fields B) private fields with controlled access C) multiple inheritance D) static methods

Immutable class:
A) public non-final fields B) private final fields and no setters C) only static fields D) allows unrestricted subclassing

Lambda Predicate<String> p = s -> s.isEmpty(); is:
A) valid B) invalid C) only valid with final D) only valid with static

A class can extend:
A) multiple classes B) one class C) no class D) only interfaces

super() in a subclass constructor:
A) never needed B) first if no this() C) last D) only for abstract parents

Static method hiding is:
A) overriding B) hiding C) overloading D) illegal

P p = new C(); p.m(); where m is an instance method overridden in C:
A) P B) C C) compile error D) PC

P p = new C(); p.s(); where s is a static method hidden in C:
A) P B) C C) compile error D) PC

null instanceof Object is:
A) true B) false C) compile error D) NullPointerException

Abstract class:
A) can be instantiated B) cannot be instantiated C) must be final D) has no constructors

Interface variables are:
A) private B) public static final C) protected D) instance variables

Two interfaces with same default method: implementing class must:
A) ignore B) override C) be abstract D) choose automatically

Checked exception:
A) NullPointerException B) IOException C) ArithmeticException D) ArrayIndexOutOfBoundsException

try must have:
A) only catch B) only finally C) at least one catch or finally D) both

finally runs unless:
A) return B) System.exit() C) exception D) empty try

throw vs throws:
A) throw declares, throws throws B) throw throws, throws declares C) both declare D) both throw

catch (Exception e) catches:
A) only checked B) only runtime C) both D) only Error

Integer division by zero throws:
A) NullPointerException B) ArithmeticException C) NumberFormatException D) IndexOutOfBoundsException

Final Mock — Answer key and explanations
A — correct main signature.

A — public class name must match file.

B — package, imports, class.

B — single-type import.

C — int is primitive.

A — double defaults to 0.0.

C — 5 + 7 = 12.

A — short-circuit prevents ++x.

C — fall-through from case 2.

C — do-while executes once.

B — byte + int promotes to int.

B — 1.0 is double.

B — cannot specify size and initializer.

B — block scope.

B — GC is a suggestion.

C — finalize() is not guaranteed.

C — local variable must be initialized.

B — int is not boolean.

A — String is allowed.

B — String is immutable.

B — new String bypasses pool.

A — literals share the pool.

B — indexes 1 and 2.

A — index 1 is 'a'.

C — StringBuilder is mutable.

B — StringBuffer is synchronized.

B — array length is 3.

A — binary search needs sorted data.

A — remove(1) removes index 1, leaving [1].

B — remove(Object) removes by value.

A — Integer cache guarantees −128 to 127.

B — LocalDate is immutable; return ignored.

A — Period.ofMonths(1) is one month.

B — parameter list.

C — static methods access static members directly.

B — must be first.

B — only if no constructor is declared.

B — final field assigned once.

B — private fields + controlled access.

B — private final fields, no setters.

A — valid lambda.

B — single class inheritance.

B — super() first if no this().

B — static methods are hidden.

B — instance dispatch uses object type.

A — static dispatch uses reference type.

B — null is not an instance.

B — abstract classes cannot be instantiated.

B — interface variables are public static final.

B — must override the conflicting default.

B — IOException is checked.

C — try needs catch or finally.

B — System.exit() prevents finally.

B — throw throws; throws declares.

C — Exception catches checked and runtime.

B — integer division by zero throws ArithmeticException.
