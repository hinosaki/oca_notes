File 3 — Original Mock Tests & Answer Keys
These are original practice questions, not real exam questions. Each phase mock has 30 questions. The final mock has 56 questions and simulates the 120-minute exam. Pass mark: 65% (≥20/30 per phase mock; ≥37/56 for the final mock).

Mock 1 — Phase 1: Java Basics, Data Types, Operators, Statements
Time: 60 minutes — 30 questions

Which signature is a valid main method?
A) public void main(String[] args) B) public static void main(String[] args) C) static public int main(String[] args) D) public static void Main(String[] args)

A source file contains public class Report {}. The file must be named:
A) report.java B) Report.j C) Report.class D) Report.java

Required order in a Java source file:
A) imports, package, class B) package, class, imports C) class, package, imports D) package, imports, class

Which imports only ArrayList?
A) import java.util.*.ArrayList; B) import static java.util.ArrayList; C) import java.util.ArrayList.*; D) import java.util.ArrayList;

Which is a primitive type?
A) String B) Integer C) int D) int[]

Default value of an instance boolean field:
A) true B) false C) null D) 0

int x = 5; int y = x++ + ++x; Result:
A) y=10, x=7 B) y=11, x=7 C) y=12, x=7 D) y=12, x=6

int x = 5; boolean b = (x > 3) || (++x > 5); Value of x:
A) 5 B) 6 C) 7 D) compile error

x=2; switch cases 1,2,3,default with no breaks. Output:
A) B B) BC C) BCD D) ABCD

Which loop always executes its body at least once?
A) for B) while C) do-while D) enhanced for

Scope of a variable declared in a for header:
A) entire method B) only inside the loop C) enclosing class D) after the loop

continue inside a loop:
A) exits the loop B) skips the rest of the current iteration C) restarts the program D) exits the method

Statement that exits only the outer labelled loop:
A) break; B) continue; C) break outer; D) return outer;

byte b = 1; b = b + 1; Result:
A) b=2 B) compile error: result is int C) runtime exception D) b=0

Type of char c = 'A'; int x = c + 1;:
A) char B) int C) long D) short

long x = 5; int y = x; Result:
A) y=5 B) compile error: possible loss of precision C) runtime exception D) y=0

float f = 1.0; Result:
A) valid B) compile error: double to float C) f=1 D) runtime exception

int[] a = new int[3]{1,2,3}; Result:
A) valid B) compile error: both size and initializer C) runtime exception D) length 0

if (true) { int x = 1; } System.out.println(x); Result:
A) 1 B) 0 C) compile error: x out of scope D) null

Instance initializer block runs:
A) before every constructor, before constructor body B) after constructor body C) only when called D) once at class load

Correct initialization order:
A) instance, static, constructor B) static, instance, constructor C) constructor, static, instance D) static, constructor, instance

System.gc() guarantees:
A) immediate GC B) nothing; it is a suggestion C) finalize() runs D) memory cleared

finalize() is:
A) guaranteed to run B) guaranteed exactly once C) not guaranteed to run D) replaces close()

Which main declaration is also valid?
A) public static void main(String... args) B) public static void main(String args) C) public static int main(String[] args) D) static void main(String[] args)

int x; System.out.println(x); Result:
A) 0 B) null C) compile error: might not be initialized D) runtime exception

int x = 1; if (x = 1) { } Result:
A) valid, true B) compile error: int not boolean C) runtime exception D) valid, false

Valid statement:
A) boolean b = true; if (b) ; else ; B) if (1) { } C) if (true) { } else if (1) { } D) if (true) { } else { } else { }

Allowed switch type in Java SE 8:
A) String B) double C) boolean D) Object

Valid for header:
A) for (int i = 0, j = 10; i < j; i++, j--) B) for (int i = 0; int j = 10; i < j; i++) C) for (int i = 0, int j = 10; i < j; i++) D) for (int i = 0; i < 10; i++; )

do { } while (false);
A) does not compile B) executes body once C) executes zero times D) executes forever

Mock 1 — Answer Key
Q	Ans	Explanation
1	B	main must be public static void and accept String[].
2	D	Public class name must match file name.
3	D	Package, imports, class.
4	D	Single-type import uses exact class name.
5	C	int is primitive; others are reference types.
6	B	Instance boolean defaults to false.
7	C	x++ yields 5, then x=6; ++x makes 7; 5+7=12.
8	A	|| short-circuits because x>3 is true.
9	C	Cases 2, 3, and default fall through.
10	C	do-while checks after body.
11	B	Loop variable scope is limited to loop.
12	B	continue jumps to next iteration.
13	C	Labelled break exits labelled loop.
14	B	byte+int promotes to int.
15	B	char promotes to int in arithmetic.
16	B	long to int is narrowing.
17	B	1.0 is double; use 1.0f.
18	B	Cannot combine new int[3] with {1,2,3}.
19	C	x is scoped to if block.
20	A	Instance initializers run before constructor bodies.
21	B	Static, instance, constructor.
22	B	System.gc() is only a suggestion.
23	C	finalize() is not guaranteed.
24	A	Varargs String... is compatible with String[].
25	C	Local variables must be initialized before use.
26	B	Assignment expression has type int, not boolean.
27	A	Empty statements are valid.
28	A	String is allowed in switch.
29	A	Multiple variables in initialization share the type once.
30	B	do-while always executes once.
Mock 2 — Phase 2: Core Java APIs
Time: 60 minutes — 30 questions

String s = "hello"; s.toUpperCase(); System.out.println(s);
A) HELLO B) hello C) compile error D) null

new String("hi") == "hi":
A) true B) false C) compile error D) null

"java" == "java":
A) true B) false C) compile error D) null

StringBuilder sb = new StringBuilder("A"); sb.append("B").append("C"); System.out.println(sb);
A) A B) AB C) ABC D) ABC with newline only

StringBuffer is:
A) immutable B) synchronized C) primitive D) an interface

"abcdef".substring(1,3) returns:
A) "abc" B) "bc" C) "bcd" D) "cd"

"java".charAt(1) returns:
A) 'a' B) 'j' C) 'v' D) compile error

"java".indexOf('v') returns:
A) 0 B) 1 C) 2 D) 3

"java".replace('a', 'o'):
A) modifies original B) returns new String "jovo" C) returns "java" D) compile error

String s = "A"; s = s.concat("B"); System.out.println(s);
A) A B) AB C) compile error D) null

new StringBuilder("abc").reverse().toString() returns:
A) "abc" B) "cba" C) "cb" D) compile error

Valid array declaration:
A) int[] a = {1,2,3}; B) int a[] = new int[3]{1,2,3}; C) int[] a = new int[3] {1,2,3}; D) int[3] a = {1,2,3};

Default values of new int[3]:
A) null B) 0 C) -1 D) compile error

Length of array a:
A) a.length() B) a.length C) a.size() D) a.size

Arrays.sort(a) does:
A) returns new sorted array only B) sorts original in place C) only Strings D) throws exception

Arrays.binarySearch requires:
A) sorted array B) empty array C) only primitives D) multidimensional array

ArrayList<Integer> list = new ArrayList<>(); list.add(1); list.add(2); list.add(3); list.remove(1);
A) [1, 3] B) [2, 3] C) [1, 2] D) [1, 2, 3]

ArrayList<Integer> list = new ArrayList<>(); list.add(1); list.add(2); list.remove(Integer.valueOf(1)); Size:
A) 0 B) 1 C) 2 D) compile error

Guaranteed true for ==:
A) Integer.valueOf(127) == Integer.valueOf(127) B) Integer.valueOf(200) == Integer.valueOf(200) C) new Integer(1) == new Integer(1) D) Integer.valueOf(1) == new Integer(1)

Integer.parseInt("42") returns:
A) Integer B) int C) String D) long

List<Integer> list = new ArrayList<>(); list.add(1); list.add(2); list.size();
A) 0 B) 1 C) 2 D) compile error

LocalDate d = LocalDate.of(2027,1,1); d.plusDays(1); System.out.println(d);
A) 2027-01-02 B) 2027-01-01 C) compile error D) 2027-01-01T00:00

Immutable class:
A) StringBuilder B) LocalDate C) ArrayList D) StringBuffer

Period.ofMonths(1) represents:
A) one month B) one day C) one year D) one hour

Formatter pattern for 2027-01-01:
A) "yyyy-MM-dd" B) "dd-MM-yyyy" C) "MM/dd/yyyy" D) "YYYY-MM-DD"

LocalTime.of(12,0) represents:
A) noon B) midnight C) 12 days D) compile error

Valid varargs method:
A) void m(int... x) B) void m(int x...) C) void m(...int x) D) void m(int... x, int y)

void m(int... x); m(); Result:
A) compile error: varargs needs at least one argument B) valid; x is empty array C) runtime exception D) valid; x is null

String.format does:
A) modifies format String B) returns formatted String C) only works with LocalDate D) throws exception for %s

String s = "A"; StringBuilder sb = new StringBuilder("A"); s.concat("B"); sb.append("B"); System.out.println(s + sb);
A) AA B) ABAB C) AAB D) ABB

Mock 2 — Answer Key
Q	Ans	Explanation
1	B	Strings are immutable; toUpperCase() returns new String.
2	B	new String() creates separate object.
3	A	Literals are pooled; same reference.
4	C	StringBuilder is mutable; chaining works.
5	B	StringBuffer is synchronized.
6	B	substring(1,3) returns indexes 1 and 2.
7	A	Index 1 is 'a'.
8	C	'v' is at index 2.
9	B	replace returns new String.
10	B	Reassignment captures new String.
11	B	reverse() reverses in place.
12	A	Array initializer with declaration is valid.
13	B	Numeric arrays default to 0.
14	B	Arrays use length field.
15	B	Arrays.sort sorts original array.
16	A	Binary search requires sorted input.
17	A	remove(1) removes index 1 (value 2).
18	B	remove(Object) removes value 1; size is 1.
19	A	Integer cache guarantees −128 to 127.
20	B	parseInt returns primitive int.
21	C	Both adds succeed; size is 2.
22	B	LocalDate is immutable; return ignored.
23	B	LocalDate is immutable.
24	A	Period.ofMonths(1) is one month.
25	A	yyyy-MM-dd is ISO-style pattern.
26	A	LocalTime.of(12,0) is noon.
27	A	Varargs syntax is type... name.
28	B	Varargs can receive zero arguments.
29	B	String.format returns new String.
30	C	s.concat("B") ignored; sb becomes "AB".
Mock 3 — Phase 3: Methods & Encapsulation
Time: 60 minutes — 30 questions

Overloading is based on:
A) return type B) method name and parameter list C) access modifier D) method body

Access modifier allowing access from every class:
A) private B) default C) protected D) public

Package-private by default:
A) private B) no modifier C) protected D) public

protected member is accessible:
A) only same class B) same package + subclasses in other packages C) only subclasses D) nowhere outside class

Calling instance method from static method:
A) valid B) compile error: non-static method cannot be referenced from static context C) runtime exception D) valid if final

static variable is:
A) unique per object B) shared by all objects C) always final D) only package-private

Static initializer runs:
A) every object creation B) once when class is loaded C) after every constructor D) only when called

Valid static import:
A) import static java.lang.Math.*; B) import java.lang.Math.static.*; C) static import java.lang.Math; D) import static java.lang.Math;

Java passes arguments by:
A) reference for all types B) value for all types C) value for primitives, reference copy for objects D) name

Method receives object reference and calls setter. Result:
A) caller's object state can change B) caller's reference reassigned C) compile error D) only copy changes

Constructor:
A) has return type B) must be void C) has no return type D) always public

Default constructor is provided:
A) always B) only when no constructor is declared C) only when abstract D) only when final

Must be first statement in constructor:
A) this() B) super() C) both this() and super() D) new()

final instance field must be:
A) initialized exactly once B) initialized every time C) static D) public

Correct initialization order:
A) constructor, instance, static B) static, instance, constructor C) instance, static, constructor D) constructor, static, instance

Encapsulation means:
A) public fields B) private fields with controlled access C) multiple inheritance D) static methods

Immutable class should:
A) public non-final fields B) private final fields, no setters C) only static fields D) allow unrestricted subclassing

Valid lambda for Predicate<String> p:
A) p = s -> s.isEmpty(); B) p = (String s) -> s.isEmpty(); C) p = s -> { return s.isEmpty(); }; D) all of the above

Type of x in (x) -> x + 1:
A) int always B) inferred from context C) Object D) compile error

Varargs parameter must be:
A) first B) last C) static D) final

void m(int... a) and void m(int[] a) in same class:
A) valid overload B) compile error: same signature C) valid if one is static D) runtime exception

Valid method declaration:
A) public static void m() B) static public void m() C) both A and B D) void public m()

abstract method cannot be:
A) public B) protected C) private D) package-private

void method can:
A) use return; B) use return 1; C) use return null; D) not use return at all

int x = 5; x = x++ + ++x; Result:
A) x=10 B) x=11 C) x=12 D) compile error

Static method:
A) can be overridden B) can be hidden by subclass static method C) can access this D) must be final

Overloads m(int) and m(Integer), call m(null):
A) m(int) B) m(Integer) C) compile error: ambiguous D) runtime exception

final local variable:
A) can be reassigned once B) cannot be reassigned after initialization C) must be static D) auto-initialized to null

Lambda can capture local variable only if:
A) static B) effectively final C) volatile D) public

Overloading and return type:
A) return type alone can distinguish overloads B) return type cannot distinguish overloads C) overloads must differ in access modifier D) overloads must be static

Mock 3 — Answer Key
Q	Ans	Explanation
1	B	Overloads differ by parameter list.
2	D	public is accessible everywhere.
3	B	No modifier = package-private.
4	B	Protected = package + subclass access.
5	B	Static context cannot directly use instance members.
6	B	Static fields belong to class.
7	B	Static initializers run once at class load.
8	A	Static import uses import static.
9	B	Java is always pass-by-value.
10	A	Copied reference points to same object.
11	C	Constructors have no return type.
12	B	Default constructor only if none declared.
13	C	this() or super() must be first.
14	A	Final fields assigned once.
15	B	Static, instance, constructor.
16	B	Encapsulation hides fields.
17	B	Immutable: private final fields, no setters.
18	D	All forms are valid.
19	B	Lambda parameter types are inferred.
20	B	Varargs must be last.
21	B	Varargs and array parameter have same signature.
22	C	Modifier order is flexible.
23	C	Abstract methods cannot be private.
24	A	return; is valid for void.
25	C	5 + 7 = 12.
26	B	Static methods are hidden, not overridden.
27	B	int not applicable to null; Integer is.
28	B	Final locals cannot be reassigned.
29	B	Captured locals must be effectively final.
30	B	Return type alone cannot distinguish overloads.
Mock 4 — Phase 4: Class Design
Time: 60 minutes — 30 questions

A Java class can extend:
A) multiple classes B) one class C) no class D) only interfaces

Subclass constructor must call super():
A) never B) first if no this() call C) after initialization D) only if parent abstract

Private members of superclass are:
A) directly inherited B) not directly accessible in subclass C) always public in subclass D) automatically overridden

Protected member is inherited by:
A) only same-package classes B) subclasses in other packages C) no classes D) only final classes

Valid override requires:
A) same name and parameter list, compatible return type B) same return type only C) different parameter list D) final method

Static method in subclass with same signature as parent static method is:
A) overridden B) hidden C) overloaded D) illegal

Instance method cannot override:
A) public B) static C) protected D) abstract

Variables in Java are:
A) polymorphic B) not polymorphic; they are hidden C) always static D) always final

Abstract class can contain:
A) constructors and concrete methods B) only abstract methods C) no fields D) no constructors

Abstract method cannot be:
A) public B) protected C) final D) package-private

Concrete subclass of abstract class must:
A) implement all abstract methods B) be abstract C) have no constructors D) be final

Interface can contain:
A) abstract, default, static methods B) constructors C) instance fields D) final methods only

Interface variables are implicitly:
A) private B) public static final C) protected D) instance variables

Two interfaces with same default method: implementing class must:
A) ignore B) override C) be abstract D) choose automatically

Polymorphism means:
A) one reference type can refer to different object types B) multiple class inheritance C) method overloading D) static binding only

class P { void m(){print("P");} } class C extends P { void m(){print("C");} } P p = new C(); p.m();
A) P B) C C) PC D) compile error

Same classes but s() is static. P p = new C(); p.s();
A) P B) C C) PC D) compile error

P p = new C(); C c = (C) p;
A) compile error B) valid if object is actually C C) always ClassCastException D) always NullPointerException

null instanceof Object:
A) true B) false C) compile error D) NullPointerException

Polymorphic parameter can accept:
A) only declared type B) any subtype of declared type C) only Object D) only interfaces

super.method() calls:
A) current class method B) parent implementation C) static method D) nothing

this refers to:
A) current object B) parent object C) class D) constructor

Constructor chaining uses:
A) this() B) super() C) both this() and super() D) new()

Abstract class:
A) can be instantiated B) cannot be instantiated C) must be final D) cannot have constructors

Class implementing interface but not all abstract methods must be:
A) final B) abstract C) static D) public

Default interface method can be:
A) overridden by implementing class B) never overridden C) static only D) final only

Static interface method is:
A) inherited by implementing classes B) not inherited by implementing classes C) always abstract D) always default

Covariant return types mean:
A) override can return subtype B) override must return void C) override must return same primitive D) return type ignored

Object o = new C(); o.toString(); uses:
A) static binding to Object B) dynamic dispatch to C.toString() if overridden C) compile error D) always Object.toString()

True statement:
A) private methods are overridden B) static methods are overridden C) instance methods can be overridden D) variables are overridden

Mock 4 — Answer Key
Q	Ans	Explanation
1	B	Single class inheritance.
2	B	super() first unless this() is first.
3	B	Private members not directly accessible.
4	B	Protected inherited by subclasses.
5	A	Override requires compatible signature.
6	B	Static methods are hidden.
7	B	Instance method cannot override static.
8	B	Variables are hidden, not polymorphic.
9	A	Abstract classes can have constructors and concrete methods.
10	C	Abstract cannot be final.
11	A	Concrete subclass must implement abstract methods.
12	A	Interfaces support abstract, default, static methods.
13	B	Interface variables are public static final.
14	B	Class must override conflicting default.
15	A	Supertype reference for subtype objects.
16	B	Instance dispatch uses object type.
17	A	Static dispatch uses reference type.
18	B	Cast valid only if object is C.
19	B	null is not an instance.
20	B	Supertype parameter accepts subtypes.
21	B	super calls parent implementation.
22	A	this is current object.
23	C	Both are constructor-chaining tools.
24	B	Abstract classes cannot be instantiated.
25	B	Class must be abstract.
26	A	Default methods can be overridden.
27	B	Static interface methods are not inherited.
28	A	Covariant returns are subtype returns.
29	B	Instance methods use dynamic dispatch.
30	C	Instance methods can be overridden.
Mock 5 — Phase 5: Exceptions
Time: 60 minutes — 30 questions

Checked exception:
A) NullPointerException B) IOException C) ArithmeticException D) ArrayIndexOutOfBoundsException

Unchecked exception:
A) IOException B) SQLException C) NumberFormatException D) ClassNotFoundException

try block must have:
A) only catch B) only finally C) at least one catch or finally D) both

finally always runs except when:
A) return is used B) System.exit() is called C) exception is thrown D) try is empty

Valid catch order:
A) catch(Exception) then catch(IOException) B) catch(IOException) then catch(Exception) C) both D) neither

Multi-catch syntax:
A) catch(IOException | SQLException e) B) catch(IOException, SQLException e) C) catch(IOException e | SQLException e) D) catch(IOException or SQLException e)

Throwing checked exception requires:
A) throws or try/catch B) nothing C) final D) static

throw new RuntimeException() is:
A) checked B) unchecked C) compile error D) Error

throws appears in:
A) method signature B) method body C) catch block D) class declaration

Overriding method cannot throw:
A) any exception B) broader checked exceptions than parent C) runtime exceptions D) narrower checked exceptions

try { return 1; } finally { return 2; }
A) 1 B) 2 C) compile error D) 1 then 2

try { throw new IllegalArgumentException(); } catch(IllegalArgumentException e) { print("A"); throw new RuntimeException(); } catch(RuntimeException e) { print("B"); }
A) A B) AB C) B D) compile error

Runtime exception:
A) IOException B) ClassNotFoundException C) NullPointerException D) SQLException

Checked exception:
A) ArithmeticException B) ClassCastException C) FileNotFoundException D) NumberFormatException

Error:
A) OutOfMemoryError B) IOException C) NullPointerException D) SQLException

NumberFormatException is:
A) checked B) unchecked C) Error D) compile error

FileNotFoundException is:
A) checked B) unchecked C) Error D) compile error

Try-with-resources requires resource to implement:
A) AutoCloseable B) Serializable C) Cloneable D) Runnable

Method that prints stack trace:
A) printStackTrace() B) getMessage() C) toString() D) getCause()

Method that returns exception message:
A) printStackTrace() B) getMessage() C) throw() D) catch()

catch(Exception e) catches:
A) only checked B) only runtime C) both checked and runtime D) only Error

throw vs throws:
A) throw declares, throws throws B) throw throws, throws declares C) both declare D) both throw

try { print("A"); return; } finally { print("B"); }
A) A B) AB C) B D) compile error

try { throw new RuntimeException(); } catch(Exception e) { print("C"); }
A) C B) compile error C) runtime exception D) nothing

throw null;
A) compile error B) NullPointerException C) nothing D) Error

void m() { try { } catch(IOException e) { } }
A) valid B) compile error: IOException never thrown in try C) runtime exception D) valid only if m declares throws IOException

True statement:
A) Error is not Throwable B) RuntimeException extends Exception C) checked exceptions extend RuntimeException D) Throwable extends Exception

finally block can:
A) contain return B) not contain return C) only print D) not throw

try { print("T"); throw new RuntimeException(); } catch(RuntimeException e) { print("C"); } finally { print("F"); }
A) TC B) TF C) TCF D) CF

Integer division by zero throws:
A) NullPointerException B) ArithmeticException C) NumberFormatException D) IndexOutOfBoundsException

Mock 5 — Answer Key
Q	Ans	Explanation
1	B	IOException is checked.
2	C	NumberFormatException is unchecked.
3	C	try needs catch or finally.
4	B	System.exit() prevents finally.
5	B	Subclass catch must come before superclass catch.
6	A	Multi-catch uses |.
7	A	Checked exceptions need throws or handling.
8	B	RuntimeException is unchecked.
9	A	throws is in method signature.
10	B	Overrides cannot broaden checked exceptions.
11	B	finally return overrides try return.
12	A	Second exception thrown from catch not caught by sibling catch.
13	C	NullPointerException is runtime.
14	C	FileNotFoundException is checked.
15	A	OutOfMemoryError is an Error.
16	B	NumberFormatException is unchecked.
17	A	FileNotFoundException is checked.
18	A	Try-with-resources requires AutoCloseable.
19	A	printStackTrace() prints trace.
20	B	getMessage() returns message.
21	C	Exception catches checked and runtime.
22	B	throw throws; throws declares.
23	B	finally runs before method returns.
24	A	RuntimeException is an Exception.
25	B	throw null produces NullPointerException.
26	B	IOException is checked and never thrown in try.
27	B	RuntimeException extends Exception.
28	A	finally can contain return.
29	C	try prints T, catch prints C, finally prints F.
30	B	Integer division by zero throws ArithmeticException.
Final Mock — 56 Questions, 120 Minutes
Pass mark: 65% = 37/56.
Instructions: Timed, no notes, no compiler. Mark answers, then score.

Valid main method:
A) public static void main(String[] args) B) public void main(String[] args) C) static int main(String[] args) D) public static void Main(String[] args)

File with public class Test must be named:
A) Test.java B) test.java C) Test.class D) Test.j

Correct order:
A) imports, package, class B) package, imports, class C) class, package, imports D) package, class, imports

Imports only List:
A) import java.util.*; B) import java.util.List; C) import java.util.List.*; D) import static java.util.List;

Primitive:
A) String B) Integer C) int D) Object

Default value of instance double field:
A) 0.0 B) null C) 0 D) NaN

int x = 5; int y = x++ + ++x;
A) y=10 B) y=11 C) y=12 D) compile error

int x = 5; boolean b = (x > 3) || (++x > 5); Value of x:
A) 5 B) 6 C) 7 D) compile error

switch fall-through: x=2, cases 1,2,3,default no breaks. Output:
A) B B) BC C) BCD D) ABCD

Loop always executes once:
A) for B) while C) do-while D) enhanced for

byte b = 1; b = b + 1; Result:
A) b=2 B) compile error C) runtime exception D) b=0

float f = 1.0; Result:
A) valid B) compile error C) runtime exception D) f=0.0

int[] a = new int[3]{1,2,3}; Result:
A) valid B) compile error C) runtime exception D) length 0

Variable declared inside if block is visible:
A) everywhere B) only inside block C) after block D) in class

System.gc() guarantees:
A) immediate GC B) nothing C) finalize() runs D) memory cleared

finalize() is:
A) guaranteed B) runs once C) not guaranteed D) replaces close()

int x; System.out.println(x); Result:
A) 0 B) null C) compile error D) runtime exception

if (x = 1) where x is int:
A) valid B) compile error C) runtime exception D) always true

Allowed switch type:
A) String B) double C) boolean D) Object

String s = "hello"; s.toUpperCase(); System.out.println(s);
A) HELLO B) hello C) compile error D) null

new String("hi") == "hi":
A) true B) false C) compile error D) null

"java" == "java":
A) true B) false C) compile error D) null

"abcdef".substring(1,3) returns:
A) "abc" B) "bc" C) "bcd" D) "cd"

"java".charAt(1) returns:
A) 'a' B) 'j' C) 'v' D) compile error

StringBuilder sb = new StringBuilder("A"); sb.append("B").append("C");
A) A B) AB C) ABC D) ABC only with new

StringBuffer is:
A) immutable B) synchronized C) primitive D) an interface

int[] a = {1,2,3}; a.length is:
A) 2 B) 3 C) length() D) compile error

Arrays.binarySearch requires:
A) sorted array B) empty array C) only Strings D) multidimensional array

ArrayList<Integer> list = new ArrayList<>(); list.add(1); list.add(2); list.remove(1);
A) [1] B) [2] C) [1,2] D) []

list.remove(Integer.valueOf(1)) removes:
A) index 1 B) object 1 C) all elements D) nothing

Integer.valueOf(127) == Integer.valueOf(127) is guaranteed:
A) true B) false C) compile error D) runtime exception

LocalDate d = LocalDate.of(2027,1,1); d.plusDays(1); Result:
A) 2027-01-02 B) 2027-01-01 C) compile error D) 2027-01-01T00:00

Period.ofMonths(1) represents:
A) one month B) one day C) one year D) one hour

Overloading is based on:
A) return type B) parameter list C) access modifier D) body

static method can directly access:
A) instance fields B) instance methods C) static fields D) this

this() and super() must be:
A) last statement B) first statement C) in static block D) in interface

Default constructor is provided when:
A) always B) no constructor is declared C) class is abstract D) class is final

final instance field:
A) can be reassigned B) must be initialized once C) is static D) is public

Encapsulation means:
A) public fields B) private fields with controlled access C) multiple inheritance D) static methods

Immutable class:
A) public non-final fields B) private final fields and no setters C) only static fields D) allows unrestricted subclassing

Predicate<String> p = s -> s.isEmpty(); is:
A) valid B) invalid C) only valid with final D) only valid with static

A class can extend:
A) multiple classes B) one class C) no class D) only interfaces

super() in subclass constructor:
A) never needed B) first if no this() C) last D) only for abstract parents

Static method hiding is:
A) overriding B) hiding C) overloading D) illegal

P p = new C(); p.m(); where m is instance method overridden in C:
A) P B) C C) compile error D) PC

P p = new C(); p.s(); where s is static method hidden in C:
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

catch(Exception e) catches:
A) only checked B) only runtime C) both D) only Error

Integer division by zero throws:
A) NullPointerException B) ArithmeticException C) NumberFormatException D) IndexOutOfBoundsException

Final Mock — Answer Key
Q	Ans	Explanation	Q	Ans	Explanation
1	A	Correct main signature.	29	A	remove(1) removes index 1, leaving [1].
2	A	Public class name matches file.	30	B	remove(Object) removes by value.
3	B	Package, imports, class.	31	A	Integer cache guarantees −128 to 127.
4	B	Single-type import.	32	B	LocalDate immutable; return ignored.
5	C	int is primitive.	33	A	Period.ofMonths(1) is one month.
6	A	double defaults to 0.0.	34	B	Parameter list.
7	C	5 + 7 = 12.	35	C	Static methods access static members.
8	A	Short-circuit prevents ++x.	36	B	Must be first.
9	C	Fall-through from case 2.	37	B	Only if no constructor declared.
10	C	do-while executes once.	38	B	Final field assigned once.
11	B	byte + int promotes to int.	39	B	Private fields + controlled access.
12	B	1.0 is double.	40	B	Private final fields, no setters.
13	B	Cannot specify size and initializer.	41	A	Valid lambda.
14	B	Block scope.	42	B	Single class inheritance.
15	B	GC is a suggestion.	43	B	super() first if no this().
16	C	finalize() not guaranteed.	44	B	Static methods are hidden.
17	C	Local variable must be initialized.	45	B	Instance dispatch uses object type.
18	B	int is not boolean.	46	A	Static dispatch uses reference type.
19	A	String is allowed.	47	B	null is not an instance.
20	B	String is immutable.	48	B	Abstract classes cannot be instantiated.
21	B	new String bypasses pool.	49	B	Interface variables are public static final.
22	A	Literals share pool.	50	B	Must override conflicting default.
23	B	Indexes 1 and 2.	51	B	IOException is checked.
24	A	Index 1 is 'a'.	52	C	try needs catch or finally.
25	C	StringBuilder is mutable.	53	B	System.exit() prevents finally.
26	B	StringBuffer is synchronized.	54	B	throw throws; throws declares.
27	B	Array length is 3.	55	C	Exception catches checked and runtime.
28	A	Binary search needs sorted data.	56	B	Integer division by zero throws ArithmeticException.

