# OCA Java SE 8 (1Z0-808)

# Phase Mock Tests & Final

# Simulation

#### 6 phase mocks x 30 questions + final simulation 56 questions / 120 minutes - all

#### with answer keys and explanations

###### Original questions: every question in this file was written for this study plan in exam style, based on

###### the objectives and traps in your two books. They are not copied from the books and are not actual

###### Oracle exam questions.

###### Assumptions (same as Oracle): unless a question is about package/imports, assume needed

###### imports exist, classes are in same package/directory, and code fragments have supporting class/main

###### context. Line breaks in snippets are as shown.

###### How to take phase mocks: on the Friday shown, one sitting, closed book, scrap paper for traces.

###### Mark answers on answer sheet, then check key. For every miss and lucky guess, write trap + rule in

###### error log and redo after 2 days.

###### Gate: 20/30 (67%) minimum to move on comfortably; 21/30 (70%) target; 24/30 (80%) exam-ready

###### for that phase. Below 20/30, repeat weakest two days from File 1 before next phase.

###### Books used

###### SG = Jeanne Boyarsky & Scott Selikoff, OCA: Oracle Certified Associate Java SE 8 Programmer I Study

###### Guide, Exam 1Z0-808 (Sybex).

###### PT = Jeanne Boyarsky & Scott Selikoff, OCA / OCP Java SE 8 Programmer Practice Tests (Sybex), Part I

###### OCA only (Chapters 1-10). Page numbers below are the printed book page numbers from your PDFs'

###### tables of contents.


## Mock schedule

```
Test Take on Covers Book repair pages
Phase 1 Mock (30q, 60 min) Fri 15 Jan 2027 SG Ch.1 Building Blocks SG pp.1-50, essentials p.41; PT Ch.
pp.3-16, Ch.2 pp.17-
Phase 2 Mock (30q, 60 min) Fri 5 Feb 2027 SG Ch.2 Operators/Statements SG pp.51-100, essentials p.92; PT Ch.
pp.33-48, Ch.5 pp.63-
Phase 3 Mock (30q, 65 min) Fri 5 Mar 2027 SG Ch.3 Core APIs SG pp.101-164, essentials p.152; PT Ch.
pp.49-62, Ch.9 pp.135-
Phase 4 Mock (30q, 65 min) Fri 2 Apr 2027 SG Ch.
Methods/Encapsulation/Lambda
```
```
SG pp.165-232, essentials p.216; PT Ch.
pp.79-
Phase 5 Mock (30q, 65 min) Fri 30 Apr 2027 SG Ch.5 Class
Design/Inheritance
```
```
SG pp.233-298, essentials p.289; PT Ch.
pp.97-
Phase 6 Mock (30q, 60 min) Fri 14 May 2027 SG Ch.6 Exceptions SG pp.299-332, essentials p.324; PT Ch.
pp.115-
FINAL Simulation (56q, 120
min)
```
```
Mon 14 Jun 2027 All phases, current Oracle
format
```
```
Repair by topic using SG essentials + PT
objective chapters
```

## Phase 1 Mock - Java Building Blocks

###### Weeks 1-3. SG Ch.1; PT Ch.1-2.

###### Time: 60 minutes Questions: 30 Pass mark for this training test: 20/30 (67%), target 21/30+

###### Rules: closed book, no IDE, scrap paper allowed, one answer per question, never leave blanks.

##### Answer sheet (print or copy; mark one letter per question)

```
Q1 Q2 Q3 Q4 Q5 Q
```
1. ___ 2. ___ 3. ___ 4. ___ 5. ___ 6. ___
7. ___ 8. ___ 9. ___ 10. ___ 11. ___ 12. ___
13. ___ 14. ___ 15. ___ 16. ___ 17. ___ 18. ___
19. ___ 20. ___ 21. ___ 22. ___ 23. ___ 24. ___
25. ___ 26. ___ 27. ___ 28. ___ 29. ___ 30. ___
**1. Which declaration is NOT a valid entry point for a Java application?**

```
A. public void main(String[] args)
B. static public void main(String... args)
C. public static void main(String args[])
D. public static void main(String[] args)
```
**2. Which is a valid Java identifier?**

```
A. my-count
B. 2count
C. class
D. _count$
```
**3. What are the default values of instance fields int n; boolean b; String s;?**

```
A. 0, false, null
B. null, false, null
C. undefined, undefined, undefined
D. 0, true, ""
```
**4. What happens?**
    void m() { int x; System.out.println(x); }
       **A.** Does not compile
       **B.** Throws NullPointerException
       **C.** Prints null
       **D.** Prints 0
**5. What is printed?**
    int x = 1;
    { int y = 2; x += y; }
    System.out.println(x);
       **A.** 3
       **B.** 2
       **C.** Does not compile
       **D.** 1
**6. Which order is required in a .java file?**

```
A. import, package, class
B. package, class, import
```

```
C. class, package, import
D. package, import, class
```
**7. import java.util.*;**
    What does this import?
       **A.** Nothing; wildcard imports are illegal
       **B.** All classes in java.util and its subpackages
       **C.** All classes directly in java.util only
       **D.** All static members of java.util classes
**8. What happens with both lines?**
    import java.util.Date;
    import java.sql.Date;
       **A.** Compiles; java.util.Date wins
       **B.** Compiles; java.sql.Date wins
       **C.** Compiles only if Date is never used
       **D.** Does not compile: naming conflict
**9. File Animal.java contains: public class Dog {} What happens?**

```
A. Does not compile: public class name must match file name
B. Compiles but cannot run
C. Compiles and runs
D. Throws an exception
```
**10. Which comment is legal Java?**

```
A. # comment
B. // comment /*
C. <!-- comment -->
D. /* outer /* inner */ still comment */
```
**11. Which pair of sizes is correct?**

```
A. float 64 bits, double 32 bits
B. int 32 bits, long 64 bits
C. int 16 bits, long 32 bits
D. char 8 bits, boolean 1 bit guaranteed
```
**12. Which literal is of type double?**

```
A. 1.0f
B. 1L
C. '1'
D. 1.
```
**13. Which numeric literal is legal?**

```
A. 1_.
B. 1_000_
C. 1000_
D. _
```
**14. What is printed?**
    System.out.println('a' + 1);
       **A.** a
       **B.** Does not compile
       **C.** a
       **D.** 98


**15. Which assignment compiles?**

```
A. int i = true;
B. boolean b = 1;
C. boolean b = 1 < 2;
D. boolean b = (boolean) 1;
```
**16. What is printed?**

```
StringBuilder a = new StringBuilder("x");
StringBuilder b = a;
b.append("y");
System.out.println(a);
A. x
B. xy
C. Does not compile
D. y
```
**17. class Foo { int n = 5; }**
    What is printed?
    Foo f = new Foo(); System.out.println(f.n);
       **A.** null
       **B.** 0
       **C.** Does not compile
       **D.** 5
**18. class Foo { Foo() {} void Foo() {} }**

```
How many constructors does Foo have?
A. 0
B. 2
C. 1
D. Does not compile
```
**19. What is printed?**

```
class A { static { System.out.print("S"); } { System.out.print("I"); } A() { System.out.print("C");
} }
new A(); new A();
A. SICSIC
B. ICSIC
C. SICIC
D. CIC
```
**20. What is printed?**

```
class A { int x = 1; { x = 2; } A() { x = 3; } }
System.out.println(new A().x);
A. 3
B. 0
C. 1
D. 2
```
**21. When is the object eligible for garbage collection?**
    Object a = new Object(); Object b = a; a = null;
       **A.** Only after b is also null/reassigned or out of scope
       **B.** Immediately after a = null
       **C.** Never, because finalize prevents it
       **D.** After System.gc() is called


**22. Which statement about garbage collection is true?**

```
A. finalize() is guaranteed to run before collection
B. System.gc() guarantees collection
C. An object with no reachable references is eligible for GC
D. GC runs when memory is full only, at a predictable time
```
**23. Which declaration compiles as local variables?**

```
A. String a, int b;
B. int a, String b;
C. int a = 1, int b = 2;
D. int a, b = 2, c;
```
**24. Program run as: java App one two**
    public static void main(String[] args) { System.out.println(args.length); }
       **A.** 0
       **B.** 2
       **C.** Does not compile
       **D.** 1
**25. Which import is redundant but legal?**

```
A. static import java.lang.String;
B. import java.lang.String;
C. import java.String;
D. import String;
```
**26. Which elements may appear in any order inside a class body?**

```
A. package and import
B. main method and package
C. fields, methods and constructors
D. public class and file name
```
**27. Which statement is true?**

```
A. Primitive variables store object addresses
B. int and Integer are the same type
C. A reference variable can call methods on the object it points to
D. A primitive variable can be assigned null
```
**28. What is printed?**

```
byte b = (byte) 128; System.out.println(b);
A. -
B. 0
C. 128
D. Does not compile
```
**29. What is printed?**

```
System.out.println(010 + 0x10 + 0b10);
A. 22
B. 26
C. Does not compile
D. 32
```
**30. class A { int x = 1; void m(int x) { System.out.println(this.x + x); } }**

```
new A().m(10); prints?
A. 20
B. 10
```

**C.** Does not compile
**D.** 11


## Phase 1 Mock - Java Building Blocks - Answer key and

## explanations

```
Q1 Q2 Q3 Q4 Q5 Q
```
1. **A** 2. **D** 3. **A** 4. **A** 5. **A** 6. **D**
7. **C** 8. **D** 9. **A** 10. **B** 11. **B** 12. **D**
13. **B** 14. **D** 15. **C** 16. **B** 17. **D** 18. **C**
19. **C** 20. **A** 21. **A** 22. **C** 23. **D** 24. **B**
25. **B** 26. **C** 27. **C** 28. **A** 29. **B** 30. **D**
    **1. A - public void main(String[] args)** _[main method]_
    main must be public and static, return void, and take String[] / String.... The last is an instance method.
    **2. D - _count$1** _[identifiers]_
    Identifiers may start with a letter, _ or $, and contain letters/digits/_/$. They cannot start with a digit, contain
    -, or be a keyword.
    **3. A - 0, false, null** _[default values]_
    Fields get defaults: numeric 0, boolean false, char '\u0000', references null. Locals do not.
    **4. A - Does not compile** _[local variables]_
    Local variables have no default and must be definitely assigned before use.
    **5. A - 3** _[scope]_
    y is in scope inside the block, so x becomes 3. y would be out of scope after the block.
    **6. D - package, import, class** _[package/imports]_
    Package declaration first (if present), then imports, then type declarations.
    **7. C - All classes directly in java.util only** _[imports]_
    Wildcard imports classes directly in that package, not subpackages and not static members.
    **8. D - Does not compile: naming conflict** _[imports]_
    Explicitly importing two classes with the same simple name is a compile error. Use fully qualified names for
    one/both.
    **9. A - Does not compile: public class name must match file name** _[classes vs files]_
    A public top-level class must be in a file with the same name (Animal.java would need public class Animal).
    **10. B - // comment /*** _[comments]_
    Block comments do not nest: the first */ ends the comment, so the nested-comment attempt leaves code
    that fails. // comments out the rest of the line.
    **11. B - int 32 bits, long 64 bits** _[primitives]_
    byte 8, short 16, int 32, long 64, float 32, double 64, char 16. Boolean size is not specified.
    **12. D - 1.0** _[literals]_
    Floating literal without suffix is double; f/F makes float, L makes long, single quotes make char.
    **13. B - 1_000_000** _[literals]_
    Underscores may appear between digits in numeric literals, not at start/end or next to decimal point.
    **14. D - 98** _[char/promotion]_
    char is promoted to int in arithmetic: 'a' is 97, +1 = 98.
    **15. C - boolean b = 1 < 2;** _[boolean]_
    boolean is not numeric in Java and cannot be cast from int. A comparison produces boolean.
    **16. B - xy** _[references]_
    b copies the reference, so a and b point to same object. Mutating via b is visible via a.
    **17. D - 5** _[objects/fields]_
    Object fields are read with dot notation; initializer sets n to 5.


**18. C - 1** _[constructors]_
Foo() is a constructor. void Foo() has a return type, so it is a method that happens to share the class name.
**19. C - SICIC** _[initialization order]_
Static initializer runs once when class loads. Instance initializer + constructor run per object: S I C I C.
**20. A - 3** _[initialization order]_
Field initializers and instance blocks run in textual order before constructor body, which sets x=3 last.
**21. A - Only after b is also null/reassigned or out of scope** _[garbage collection]_
b still references the object, so it is reachable. Eligibility is about reachability, not one reference being nulled.
**22. C - An object with no reachable references is eligible for GC** _[garbage collection]_
Eligibility does not guarantee when/if collection or finalize() happens.
**23. D - int a, b = 2, c;** _[declarations]_
Multiple variables in one declaration must share the same type; only b is initialized here.
**24. B - 2** _[main/args]_
Command-line arguments after class name are passed in args; here two arguments.
**25. B - import java.lang.String;** _[imports]_
java.lang is automatically imported, so importing String explicitly is redundant but allowed.
**26. C - fields, methods and constructors** _[class structure]_
Members inside class body can be in any order. Package/import order outside class is fixed.
**27. C - A reference variable can call methods on the object it points to** _[primitive vs reference]_
References point to objects and can be null; primitives store values and cannot be null. Integer is wrapper
class.
**28. A - -128** _[casting]_
Narrowing cast to byte keeps low 8 bits: 128 becomes -128.
**29. B - 26** _[literals]_
010 octal = 8, 0x10 hex = 16, 0b10 binary = 2. Total 26.
**30. D - 11** _[scope/this]_
Parameter x shadows field x. this.x is field (1), x is parameter (10).

### Score interpretation and repair

###### Below 20/30: repeat SG scope/defaults/initialization days (File 1 Weeks 2-3) and PT Ch.1-2 missed

###### questions before Phase 2. Common repair: locals vs fields, package/import order, initializer order, GC

###### reachability.


## Phase 2 Mock - Operators and Statements

###### Weeks 4-6. SG Ch.2; PT Ch.3 and Ch.5.

###### Time: 60 minutes Questions: 30 Pass mark for this training test: 20/30 (67%), target 21/30+

###### Rules: closed book, no IDE, scrap paper allowed, one answer per question, never leave blanks.

##### Answer sheet (print or copy; mark one letter per question)

```
Q1 Q2 Q3 Q4 Q5 Q
```
1. ___ 2. ___ 3. ___ 4. ___ 5. ___ 6. ___
7. ___ 8. ___ 9. ___ 10. ___ 11. ___ 12. ___
13. ___ 14. ___ 15. ___ 16. ___ 17. ___ 18. ___
19. ___ 20. ___ 21. ___ 22. ___ 23. ___ 24. ___
25. ___ 26. ___ 27. ___ 28. ___ 29. ___ 30. ___
**1. What is printed? System.out.println(2 + 3 * 4);**

```
A. 14
B. 20
C. 9
D. 24
```
**2. What is printed? System.out.println(10 % 3 + 10 / 3);**

```
A. 1
B. 6
C. 3
D. 4
```
**3. byte a = 1; byte b = 2; byte c = a + b; What happens?**

```
A. Compiles only with final a,b
B. Does not compile: int cannot assign to byte without cast
C. Throws exception
D. Compiles, c=
```
**4. byte b = 1; b += 1; What happens?**

```
A. Throws exception
B. Does not compile
C. Compiles, b=
D. Compiles, b=
```
**5. int x = 5; System.out.println(x++ + ++x);**

```
A. 10
B. Does not compile
C. 12
D. 11
```
**6. Which expression compiles?**

```
A. -true
B. ~true
C.!
D. !false
```

**7. int x = 0; boolean b = (x != 0) && (++x > 0); System.out.println(x);**

```
A. 1
B. Does not compile
C. 0
D. Throws exception
```
**8. int x = 0; boolean b = true | (++x > 0); System.out.println(x);**

```
A. 1
B. Does not compile
C. Throws exception
D. 0
```
**9. Which is true about ==?**

```
A. It always calls equals()
B. It cannot compare char with int
C. It compares primitive values and reference identity
D. It compares String content
```
**10. What is printed? System.out.println('a' < 'b');**

```
A. 97
B. false
C. true
D. Does not compile
```
**11. int x = 5; System.out.println(x > 3? "big" : "small");**

```
A. Does not compile
B. true
C. big
D. small
```
**12. int x = 1; if (x = 1) System.out.println("hi"); What happens?**

```
A. Throws exception
B. Prints hi
C. Prints nothing
D. Does not compile: int cannot convert to boolean
```
**13. int x = 1; if (x > 0) if (x > 5) System.out.println("A"); else System.out.println("B");**

```
A. Does not compile
B. A
C. Nothing
D. B
```
**14. int x = 2; switch(x){case 1: System.out.print("1"); case 2: System.out.print("2"); case 3:
System.out.print("3"); break; default: System.out.print("D");}**

```
A. 2
B. 23D
C. 123
D. 23
```
**15. int x = 9; switch(x){default: System.out.print("D"); case 1: System.out.print("1"); break;
case 2: System.out.print("2");}**

```
A. 1
B. Nothing
C. D
```

```
D. D
```
**16. Which switch will NOT compile?**

```
A. switch(String s) with case "a"
B. switch(long l) with case 1L
C. switch(char c) with case 'a'
D. switch(int i) with case 1
```
**17. String s = null; switch(s){case "a": System.out.println(1); break; default:
System.out.println(2);}**

```
A. Does not compile
B. NullPointerException
C. 2
D. 1
```
**18. int sum=0; for(int i=1;i<=4;i++) sum+=i; System.out.println(sum);**

```
A. 4
B. 10
C. 6
D. Does not compile
```
**19. int x=10; do { x++; } while(x<10); System.out.println(x);**

```
A. Infinite loop
B. 11
C. Does not compile
D. 10
```
**20. What is printed? for(int i=0, j=10; i<j; i++, j--) System.out.print(i);**

```
A. Does not compile
B. 1234
C. 01234
D. 012345
```
**21. int[] a={1,2,3}; int s=0; for(int n:a){ n=99; s+=n; } System.out.println(a[0]+" "+s);**

```
A. Does not compile
B. 1 297
C. 99 297
D. 1 6
```
**22. outer: for(int i=0;i<3;i++){ for(int j=0;j<3;j++){ if(j==1) break outer;
System.out.print(i+""+j+" "); } }**

```
A. 00
B. 00 10 20
C. 00 01 02
D. Does not compile
```
**23. outer: for(int i=0;i<2;i++){ for(int j=0;j<2;j++){ if(j==0) continue outer;
System.out.print(i+""+j+" "); } }**

```
A. 00 10
B. Does not compile
C. Nothing
D. 01 11
```
**24. for(int i=0;i<3;i++){} System.out.println(i);**

```
A. Does not compile: i out of scope
```

```
B. 3
C. 0
D. 2
```
**25. while(true){} System.out.println("hi"); (in a method) What happens?**

```
A. Prints hi
B. Infinite loop, compiles
C. Does not compile: unreachable statement
D. Throws exception
```
**26. System.out.println(true? 1 : 2.0);**

```
A. 2.
B. 1.
C. Does not compile
D. 1
```
**27. int x=3; x += x++; System.out.println(x);**

```
A. 3
B. Does not compile
C. 7
D. 6
```
**28. System.out.println(true || false && false);**

```
A. true
B. Does not compile
C. null
D. false
```
**29. Which comparison compiles and is true?**

```
A. null == null
B. null < null
C. "a" == 'a'
D. true == 1
```
**30. Which for loop declaration compiles?**

```
A. for(int i=0, long j=0; i<3; i++){}
B. for(int i=0; i<3, i++){}
C. for(int i=0, j=0; i<3; i++){}
D. for(i=0; i<3; i++){} with no i declared
```

## Phase 2 Mock - Operators and Statements - Answer

## key and explanations

```
Q1 Q2 Q3 Q4 Q5 Q
```
1. **A** 2. **D** 3. **B** 4. **D** 5. **C** 6. **D**
7. **C** 8. **A** 9. **C** 10. **C** 11. **C** 12. **D**
13. **D** 14. **D** 15. **C** 16. **B** 17. **B** 18. **B**
19. **B** 20. **C** 21. **B** 22. **A** 23. **C** 24. **A**
25. **C** 26. **B** 27. **D** 28. **A** 29. **A** 30. **C**
    **1. A - 14** _[precedence]_
    Multiplication before addition: 2 + 12 = 14.
    **2. D - 4** _[arithmetic]_
    10%3=1, integer 10/3=3, total 4.
    **3. B - Does not compile: int cannot assign to byte without cast** _[numeric promotion]_
    byte+byte promotes to int. Assigning int to byte needs cast (unless compile-time constant fits).
    **4. D - Compiles, b=2** _[compound assignment]_
    Compound assignment includes implicit cast to byte, unlike b = b + 1.
    **5. C - 12** _[increment]_
    Left to right: x++ uses 5 then x=6; ++x makes x=7 and uses 7. 5+7=12.
    **6. D - !false** _[unary operators]_
   ! is logical complement for boolean only. - is numeric negation.
    **7. C - 0** _[short-circuit]_
    && short-circuits when left is false, so ++x never runs.
    **8. A - 1** _[logical operators]_
    Single | on booleans evaluates both sides, so ++x runs.
    **9. C - It compares primitive values and reference identity** _[equality]_
    == compares values for primitives (with promotion) and whether references point to same object.
    **10. C - true** _[relational]_
    char values compare numerically: 97 < 98.
    **11. C - big** _[ternary]_
    Condition true, so first ternary branch is chosen.
    **12. D - Does not compile: int cannot convert to boolean** _[if statement]_
    if condition must be boolean. Assignment x=1 has int value. Note if (booleanVar = true) would compile.
    **13. D - B** _[if/else]_
    else belongs to nearest if (x>5), which is false, so B prints. Dangling-else rule.
    **14. D - 23** _[switch]_
    Entry at case 2, fall through to case 3, break stops before default.
    **15. C - D1** _[switch]_
    No match, enter at default wherever it is, then fall through to case 1 until break.
    **16. B - switch(long l) with case 1L** _[switch types]_
    switch supports byte/short/char/int, wrappers, enum and String. Not long/float/double/boolean.
    **17. B - NullPointerException** _[switch]_
    switch on null String throws NullPointerException.
    **18. B - 10** _[for loop]_
    1+2+3+4=10.


**19. B - 11** _[do-while]_
do-while body runs once before condition is checked.
**20. C - 01234** _[for loop]_
Pairs: i=0..4 while i<j; stops when i=5,j=5.
**21. B - 1 297** _[enhanced for]_
Enhanced-for variable n is a copy; assigning n does not change array. s adds 99 three times.
**22. A - 00** _[labels/break]_
break outer exits both loops at i=0,j=1 after printing 00.
**23. C - Nothing** _[labels/continue]_
continue outer jumps to update of outer loop whenever j==0. j never reaches 1 because each i starts at j=
and immediately continues outer. Nothing prints.
**24. A - Does not compile: i out of scope** _[loop scope]_
Variable declared in for initialization is scoped to the for statement.
**25. C - Does not compile: unreachable statement** _[unreachable code]_
Compiler knows while(true) never completes normally, so following statement is unreachable. Note for(;;)
same.
**26. B - 1.0** _[ternary promotion]_
Ternary numeric branches promote to double, so int 1 becomes 1.0.
**27. D - 6** _[compound assignment]_
Compound assignment: left value 3 saved, x++ yields 3 (x becomes 4), sum 6 assigned back.
**28. A - true** _[precedence]_
&& binds tighter than ||: true || (false && false) = true.
**29. A - null == null** _[equality]_
null can be compared with == to null/reference. Relational and mixed boolean/int comparisons do not
compile.
**30. C - for(int i=0, j=0; i<3; i++){}** _[for loop]_
Multiple init variables must share same type. Semicolons separate for parts.

### Score interpretation and repair

###### Below 20/30: drill precedence/promotion tables and paper loop traces; redo PT Ch.3/5 missed. Tracing

###### errors are fixed by trace tables, not rereading.


## Phase 3 Mock - Core Java APIs

###### Weeks 7-10. SG Ch.3; PT Ch.4 and Ch.9.

###### Time: 65 minutes Questions: 30 Pass mark for this training test: 20/30 (67%), target 21/30+

###### Rules: closed book, no IDE, scrap paper allowed, one answer per question, never leave blanks.

##### Answer sheet (print or copy; mark one letter per question)

```
Q1 Q2 Q3 Q4 Q5 Q
```
1. ___ 2. ___ 3. ___ 4. ___ 5. ___ 6. ___
7. ___ 8. ___ 9. ___ 10. ___ 11. ___ 12. ___
13. ___ 14. ___ 15. ___ 16. ___ 17. ___ 18. ___
19. ___ 20. ___ 21. ___ 22. ___ 23. ___ 24. ___
25. ___ 26. ___ 27. ___ 28. ___ 29. ___ 30. ___
**1. System.out.println(1 + 2 + "x" + 1 + 2);**

```
A. 12x
B. x
C. 3x
D. 3x
```
**2. String s="hi"; s.concat("!"); System.out.println(s);**

```
A.!
B. hi!
C. Does not compile
D. hi
```
**3. String a="cat"; String b="cat"; String c=new String("cat"); System.out.println((a==b)+"
"+(a==c)+" "+a.equals(c));**

```
A. true true true
B. true false true
C. false false true
D. true false false
```
**4. System.out.println("Java".equalsIgnoreCase("JAVA"));**

```
A. Does not compile
B. false
C. true
D. null
```
**5. String s="abcdef"; System.out.println(s.length()+" "+s.charAt(2));**

```
A. 5 c
B. Does not compile
C. 6 c
D. 6 b
```
**6. System.out.println("abcdef".substring(1,4));**

```
A. bcd
B. bcde
C. cde
D. abc
```

**7. System.out.println("banana".indexOf("na",3));**

```
A. 3
B. 2
C. 4
D. -
```
**8. System.out.println("aaa".replace('a','b'));**

```
A. aaa
B. baa
C. bbb
D. Does not compile
```
**9. String s=" Hi "; s.trim().toLowerCase(); System.out.println("["+s+"]");**

```
A. [ hi ]
B. [ Hi ]
C. [Hi]
D. [hi]
```
**10. System.out.println("java".startsWith("ja")+" "+"java".contains("av"));**

```
A. true true
B. Does not compile
C. true false
D. false true
```
**11. StringBuilder sb=new StringBuilder("a"); sb.append("b").append("c");
System.out.println(sb);**

```
A. abc
B. cba
C. Does not compile
D. a
```
**12. StringBuilder sb=new StringBuilder("abcd"); sb.delete(1,3); System.out.println(sb);**

```
A. d
B. a
C. ad
D. abcd
```
**13. StringBuilder sb=new StringBuilder("abc"); sb.insert(1,"XY"); System.out.println(sb);**

```
A. abXYc
B. XYabc
C. Does not compile
D. aXYbc
```
**14. StringBuilder sb=new StringBuilder("abc"); String s=sb.substring(1);
System.out.println(sb+" "+s);**

```
A. abc abc
B. bc bc
C. abc bc
D. Does not compile
```
**15. StringBuilder a=new StringBuilder("x"); StringBuilder b=new StringBuilder("x");
System.out.println(a.equals(b));**

```
A. null
B. false
C. Does not compile
```

```
D. true
```
**16. int[] a, b; What are a and b?**

```
A. Does not compile
B. a array, b int
C. a int, b array
D. both int arrays
```
**17. int[] a=new int[3]; System.out.println(a.length+" "+a[0]);**

```
A. 3 0
B. 2 0
C. 3 null
D. Does not compile
```
**18. Which array creation compiles?**

```
A. int[] a = new int[];
B. int a = new int[3];
C. int[] a = new int[3]{1,2,3};
D. int[] a = {1,2,3};
```
**19. String[] a={"10","9","a","A"}; java.util.Arrays.sort(a);
System.out.println(java.util.Arrays.toString(a));**

```
A. [10, 9, A, a]
B. [A, a, 9, 10]
C. [9, 10, A, a]
D. [10, 9, a, A]
```
**20. int[] a={1,3,5}; System.out.println(java.util.Arrays.binarySearch(a,4));**

```
A. Does not compile
B. -
C. 2
D. -
```
**21. int[][] a={{1,2},{3}}; System.out.println(a.length+" "+a[1].length);**

```
A. 2 1
B. 3 1
C. Does not compile
D. 2 2
```
**22. java.util.ArrayList<String> l=new java.util.ArrayList<>(); l.add("a"); l.add("c");
l.add(1,"b"); System.out.println(l);**

```
A. [b, a, c]
B. Does not compile
C. [a, c, b]
D. [a, b, c]
```
**23. ArrayList<Integer> l = new ArrayList<>(Arrays.asList(10,20,30)); l.remove(1);
System.out.println(l); (imports assumed)**

```
A. [10, 30]
B. Does not compile
C. [20, 30]
D. [10, 20]
```

**24. ArrayList<String> l=new ArrayList<>(Arrays.asList("a","b"));
System.out.println(l.set(0,"z")+" "+l); (imports assumed)**

```
A. a [a, b]
B. Does not compile
C. a [z, b]
D. z [z, b]
```
**25. List<String> l=Arrays.asList("a","b"); l.set(0,"z"); l.add("c"); System.out.println(l);
(imports assumed)**

```
A. [z, b]
B. UnsupportedOperationException
C. Does not compile
D. [z, b, c]
```
**26. System.out.println(Integer.parseInt("42")+1);**

```
A. 43
B. NumberFormatException
C. 421
D. Does not compile
```
**27. Integer a=100; Integer b=100; Integer c=200; Integer d=200;
System.out.println((a==b)+" "+(c==d));**

```
A. true false
B. true true
C. Does not compile
D. false false
```
**28. java.time.LocalDate d=java.time.LocalDate.of(2027,1,31);
System.out.println(d.plusMonths(1));**

```
A. 2027-03-
B. 2027-02-
C. 2027-02-
D. Throws exception
```
**29. java.time.Period p=java.time.Period.ofYears(1).ofMonths(2); System.out.println(p);**

```
A. P1Y
B. Does not compile
C. P1Y2M
D. P2M
```
**30. LocalDate d=LocalDate.of(2027,3,5);
System.out.println(d.format(DateTimeFormatter.ofPattern("dd/MM/yyyy"))); (imports
assumed)**

```
A. Does not compile
B. 03/05/
C. 5/3/
D. 05/03/
```

## Phase 3 Mock - Core Java APIs - Answer key and

## explanations

```
Q1 Q2 Q3 Q4 Q5 Q
```
1. **C** 2. **D** 3. **B** 4. **C** 5. **C** 6. **A**
7. **C** 8. **C** 9. **B** 10. **A** 11. **A** 12. **C**
13. **D** 14. **C** 15. **B** 16. **D** 17. **A** 18. **D**
19. **A** 20. **D** 21. **A** 22. **D** 23. **A** 24. **C**
25. **B** 26. **A** 27. **A** 28. **B** 29. **D** 30. **D**
    **1. C - 3x12** _[String concat]_
    Left to right: 1+2=3 numeric, then String concat: 3x, then 3x1, then 3x12.
    **2. D - hi** _[immutability]_
    String immutable; concat returns new String which is discarded.
    **3. B - true false true** _[String pool]_
    Literals pooled so a==b. new String creates distinct object so a!=c, but equals compares content.
    **4. C - true** _[String methods]_
    equalsIgnoreCase ignores case differences.
    **5. C - 6 c** _[String methods]_
    length() is 6; indexes 0-based so charAt(2)='c'.
    **6. A - bcd** _[substring]_
    Start inclusive, end exclusive: indexes 1,2,3 = bcd.
    **7. C - 4** _[indexOf]_
    Search starting at index 3 finds 'na' at index 4.
    **8. C - bbb** _[replace]_
    replace replaces all occurrences and returns new String.
    **9. B - [ Hi ]** _[immutability]_
    Chained results discarded; s unchanged because String immutable.
    **10. A - true true** _[String methods]_
    Both return true.
    **11. A - abc** _[StringBuilder]_
    append mutates same StringBuilder and returns it for chaining.
    **12. C - ad** _[StringBuilder]_
    delete start inclusive end exclusive removes b,c leaving ad.
    **13. D - aXYbc** _[StringBuilder]_
    insert at index 1 shifts existing chars right.
    **14. C - abc bc** _[StringBuilder]_
    StringBuilder.substring returns a String and does not modify the builder.
    **15. B - false** _[equals]_
    StringBuilder does not override equals; reference comparison, distinct objects.
    **16. D - both int arrays** _[arrays]_
    Brackets before variable list apply to all: both are int[]. Contrast int a[], b; where b is int.
    **17. A - 3 0** _[arrays]_
    length field is 3; int elements default 0.
    **18. D - int[] a = {1,2,3};** _[arrays]_
    Array initializer {..} only in declaration. Anonymous array needs values: new int[]{1,2,3} without size.


**19. A - [10, 9, A, a]** _[sorting]_
String sort is lexicographic by Unicode: digits before uppercase before lowercase; '10' < '9'.
**20. D - -3** _[binarySearch]_
Not found: return -(insertion point)-1. Insertion point for 4 is 2, so -3. Array must be sorted.
**21. A - 2 1** _[multidimensional arrays]_
Outer length 2; second row ragged length 1.
**22. D - [a, b, c]** _[ArrayList]_
add(index, element) inserts and shifts right.
**23. A - [10, 30]** _[ArrayList remove]_
remove(1) with int removes index 1 (value 20). remove(new Integer(1)) would remove value 1.
**24. C - a [z, b]** _[ArrayList]_
set returns previous element at index.
**25. B - UnsupportedOperationException** _[Arrays.asList]_
Arrays.asList is fixed-size: set allowed, add/remove throw UnsupportedOperationException at runtime.
**26. A - 43** _[wrappers]_
parseInt returns primitive int 42; +1 arithmetic =43. valueOf would return Integer.
**27. A - true false** _[autoboxing]_
Autoboxing cache required for -128..127, so 100 same object; 200 may be distinct. Never rely on == for
wrappers.
**28. B - 2027-02-28** _[LocalDate]_
plusMonths adjusts to last valid day of February 2027 (not leap year): Feb 28. Original d unchanged.
**29. D - P2M** _[Period]_
Static factory chaining does not accumulate; second call replaces. Use Period.of(1,2,0) for 1y2m.
**30. D - 05/03/2027** _[DateTimeFormatter]_
dd day, MM month (uppercase), yyyy year. mm would be minutes.

### Score interpretation and repair

###### Below 20/30: rebuild signature flashcards for String/StringBuilder/ArrayList/date-time and redo PT

###### Ch.4/9 missed after 48 hours. API marks are memory + index discipline.


## Phase 4 Mock - Methods and Encapsulation

###### Weeks 11-14. SG Ch.4; PT Ch.6 (+ lambda).

###### Time: 65 minutes Questions: 30 Pass mark for this training test: 20/30 (67%), target 21/30+

###### Rules: closed book, no IDE, scrap paper allowed, one answer per question, never leave blanks.

##### Answer sheet (print or copy; mark one letter per question)

```
Q1 Q2 Q3 Q4 Q5 Q6
```
1. ___ 2. ___ 3. ___ 4. ___ 5. ___ 6. ___
7. ___ 8. ___ 9. ___ 10. ___ 11. ___ 12. ___
13. ___ 14. ___ 15. ___ 16. ___ 17. ___ 18. ___
19. ___ 20. ___ 21. ___ 22. ___ 23. ___ 24. ___
25. ___ 26. ___ 27. ___ 28. ___ 29. ___ 30. ___
**1. Which method declaration compiles in a class?**

```
A. m() void {}
B. void m() {}
C. void m {}
D. public void m()
```
**2. void m(){ return 5; } What happens?**

```
A. Does not compile: void method cannot return value
B. Compiles
C. Throws exception
D. Returns 5 anyway
```
**3. Which varargs declaration compiles?**

```
A. void m(...int a){}
B. void m(int... a, int b){}
C. void m(int a, int... b){}
D. void m(int... a, int... b){}
```
**4. class A{ private int x=1; } class B{ void m(){ System.out.println(new A().x); } }**

```
A. Prints 1
B. Throws exception
C. Prints 0
D. Does not compile: private access
```
**5. Two classes in same package: class A{ int x=1; } class B uses new A().x. Result?**

```
A. Does not compile: default means private
B. Throws exception
C. Compiles only if B extends A
D. Compiles: default is package-private
```
**6. Package p1: public class A{ protected int x=1; } Package p2: public class B extends A{
void m(A a){ System.out.println(a.x); } }**

```
A. Prints 0
B. Compiles
C. Compiles only if x static
D. Does not compile: protected access via A reference from other package
```

**7. Which member is accessible from any package (assuming class is public)?**

```
A. int x;
B. protected int x;
C. private int x;
D. public int x;
```
**8. class A{ int x=1; static void m(){ System.out.println(x); } }**

```
A. Prints 1
B. Does not compile: instance field from static context
C. Throws NullPointerException
D. Prints 0
```
**9. class A{ static int c=0; A(){c++;} } new A(); new A(); System.out.println(A.c);**

```
A. Does not compile
B. 1
C. 0
D. 2
```
**10. Which static import compiles?**

```
A. static import java.lang.Math.PI;
B. import static java.lang.Math;
C. import java.lang.Math.PI;
D. import static java.lang.Math.PI;
```
**11. void m(int x){ x=99; } int a=1; m(a); System.out.println(a); (inside class/main context)**

```
A. 0
B. 99
C. Does not compile
D. 1
```
**12. void m(StringBuilder s){ s.append("!"); s=new StringBuilder("new"); } StringBuilder
b=new StringBuilder("hi"); m(b); System.out.println(b);**

```
A. hi
B. new
C. Does not compile
D. hi!
```
**13. class A{ int m(){return 1;} String m(){return "x";} }**

```
A. Compiles only if one is static
B. Does not compile: same signature, return type alone cannot overload
C. Compiles; caller chooses by assignment
D. Throws exception
```
**14. void m(long x){System.out.print("long");} void m(Integer
x){System.out.print("Integer");} m(5); prints?**

```
A. Integer
B. long
C. Ambiguous, does not compile
D. Nothing
```
**15. void m(Integer x){System.out.print("Integer");} void m(int...
x){System.out.print("varargs");} m(5); prints?**

```
A. varargs
B. Ambiguous
C. Does not compile
```

```
D. Integer
```
**16. void m(String s){} void m(Integer i){} m(null); What happens?**

```
A. Throws NullPointerException
B. Calls String version
C. Calls Integer version
D. Does not compile: ambiguous
```
**17. class A{ A(int x){} } A a=new A(); What happens?**

```
A. Does not compile: no no-arg constructor
B. Throws exception
C. Compiles using default constructor
D. Compiles, x defaults 0
```
**18. class A{ A(){ this(1); System.out.print("a"); } A(int x){ System.out.print("b"); } } new
A(); prints?**

```
A. ba
B. a
C. Does not compile
D. ab
```
**19. class A{ final int x; A(){ x=5; } } What happens?**

```
A. Compiles only if static
B. Does not compile: final must initialize at declaration
C. Compiles: blank final assigned in constructor
D. Throws exception
```
**20. Which best encapsulates a field?**

```
A. private int age; with public getter/setter validating value
B. public int age;
C. protected int age; no methods
D. static int age;
```
**21. Which is NOT required for a simple immutable class?**

```
A. Fields private final
B. No setters
C. All fields must be String
D. Class or methods prevent overriding changing behaviour (e.g. final class)
```
**22. Which lambda compiles for Predicate<String> p = ___?**

```
A. s -> { s.length()>3; }
B. s -> s.length()>3
C. s => s.length()>3
D. (String s) -> return s.length()>3;
```
**23. Which lambda compiles for Predicate<Integer> p = ___?**

```
A. x -> return x>0;
B. (x) -> { return x>0 }
C. x -> { return x>0; }
D. x -> { x>0 }
```
**24. Predicate<String> p = s -> s.startsWith("a"); System.out.println(p.test("apple")); (import
assumed)**

```
A. true
B. Does not compile
```

```
C. false
D. apple
```
**25. Which declaration compiles?**

```
A. final static void m(){}
B. void final static m(){}
C. Both final static and static final compile
D. static final void m(){}
```
**26. class A{ private A(){} } class B{ A a=new A(); }**

```
A. Compiles only if B extends A
B. Does not compile: private constructor
C. Throws exception
D. Compiles
```
**27. class A{ static { System.out.print("S"); } } class B{ public static void main(String[] a){
new A(); new A(); } } prints?**

```
A. SS
B. S
C. Does not compile
D. Nothing
```
**28. class A{ int x=1; void m(){ System.out.println(x); } static int y=2; } Which access inside
m compiles?**

```
A. Neither
B. Only y
C. Both x and y
D. Only x
```
**29. int m(){ return 1; System.out.println("hi"); }**

```
A. Compiles, never prints
B. Does not compile: unreachable statement
C. Throws exception
D. Compiles, prints hi
```
**30. class A{ A(){System.out.print("1");} A(int x){this(); System.out.print("2");} } new A(5);
prints?**

```
A. 2
B. Does not compile
C. 12
D. 21
```

## Phase 4 Mock - Methods and Encapsulation - Answer

## key and explanations

```
Q1 Q2 Q3 Q4 Q5 Q6
```
1. **B** 2. **A** 3. **C** 4. **D** 5. **D** 6. **D**
7. **D** 8. **B** 9. **D** 10. **D** 11. **D** 12. **D**
13. **B** 14. **B** 15. **D** 16. **D** 17. **A** 18. **A**
19. **C** 20. **A** 21. **C** 22. **B** 23. **C** 24. **A**
25. **C** 26. **B** 27. **B** 28. **C** 29. **B** 30. **C**
    **1. B - void m() {}** _[method design]_
    Return type before name, parameter list parentheses, body braces (or abstract/semicolon in
    abstract/interface context).
    **2. A - Does not compile: void method cannot return value** _[return type]_
    void method may use bare return; but cannot return a value.
    **3. C - void m(int a, int... b){}** _[varargs]_
    Varargs must be last and only one varargs parameter.
    **4. D - Does not compile: private access** _[access modifiers]_
    private members accessible only within same class (top-level).
    **5. D - Compiles: default is package-private** _[access modifiers]_
    No modifier = package-private access.
    **6. D - Does not compile: protected access via A reference from other package** _[protected access]_
    In another package, subclass accesses protected member through B (subclass) reference, not A reference.
    **7. D - public int x;** _[access modifiers]_
    public is widest access.
    **8. B - Does not compile: instance field from static context** _[static]_
    Static method has no this; needs an A instance to access x.
    **9. D - 2** _[static]_
    Static variable shared by all instances.
    **10. D - import static java.lang.Math.PI;** _[static imports]_
    Syntax is import static, and it imports static members, not the class itself.
    **11. D - 1** _[pass by value]_
    Primitive argument copied; assignment in method does not affect caller. Pass-by-value.
    **12. D - hi!** _[pass by value]_
    Reference copy points to same object, so append visible. Reassigning parameter s does not change caller b.
    **13. B - Does not compile: same signature, return type alone cannot overload** _[overloading]_
    Signature is name + parameter types. Return type not part of signature.
    **14. B - long** _[overload resolution]_
    Exact/widening (int->long) chosen before boxing (int->Integer).
    **15. D - Integer** _[overload resolution]_
    Boxing chosen before varargs in overload resolution.
    **16. D - Does not compile: ambiguous** _[overloading]_
    null fits both unrelated types equally; ambiguous call.
    **17. A - Does not compile: no no-arg constructor** _[constructors]_
    Writing any constructor removes compiler-supplied default constructor.
    **18. A - ba** _[constructor chaining]_
    this(1) runs first, prints b, then rest of no-arg constructor prints a.


**19. C - Compiles: blank final assigned in constructor** _[final fields]_
Blank final instance field must be assigned by end of every constructor (or initializer).
**20. A - private int age; with public getter/setter validating value** _[encapsulation]_
Private field plus controlled access is encapsulation.
**21. C - All fields must be String** _[immutability]_
Immutability needs private final fields, no mutators, defensive copies for mutable fields; field types can vary.
**22. B - s -> s.length()>3** _[lambda]_
Single param no parens needed, expression body no return/semicolon. Braces body needs return.
**23. C - x -> { return x>0; }** _[lambda]_
Block body: braces, return, semicolons. Expression body: no return keyword.
**24. A - true** _[Predicate]_
Predicate<T> has boolean test(T).
**25. C - Both final static and static final compile** _[method specifiers]_
Optional specifiers can be in either order before return type. Return type must immediately precede name
(with params after).
**26. B - Does not compile: private constructor** _[constructors/access]_
Private constructor prevents instantiation from other classes.
**27. B - S** _[static initialization]_
Static initializer runs once when class first loaded/initialized.
**28. C - Both x and y** _[static vs instance]_
Instance method can access instance and static members.
**29. B - Does not compile: unreachable statement** _[return/unreachable]_
Statement after return in same block is unreachable.
**30. C - 12** _[constructor chaining]_
this() delegates to no-arg constructor first (prints 1), then prints 2.

### Score interpretation and repair

###### Below 20/30: rehearse access matrix, overload ladder, constructor rules and lambda forms aloud; redo

###### PT Ch.6 missed.


## Phase 5 Mock - Class Design and Inheritance

###### Weeks 15-18. SG Ch.5; PT Ch.7.

###### Time: 65 minutes Questions: 30 Pass mark for this training test: 20/30 (67%), target 21/30+

###### Rules: closed book, no IDE, scrap paper allowed, one answer per question, never leave blanks.

##### Answer sheet (print or copy; mark one letter per question)

```
Q1 Q2 Q3 Q4 Q5 Q6
```
1. ___ 2. ___ 3. ___ 4. ___ 5. ___ 6. ___
7. ___ 8. ___ 9. ___ 10. ___ 11. ___ 12. ___
13. ___ 14. ___ 15. ___ 16. ___ 17. ___ 18. ___
19. ___ 20. ___ 21. ___ 22. ___ 23. ___ 24. ___
25. ___ 26. ___ 27. ___ 28. ___ 29. ___ 30. ___
**1. Which declaration compiles? interface I{} class A{}**

```
A. class B extends I {}
B. class B implements A {}
C. class B implements I {}
D. interface J implements I {}
```
**2. Which is NOT inherited by a subclass?**

```
A. protected field
B. public method
C. constructor
D. private method (direct access)
```
**3. class A{ A(int x){} } class B extends A{ B(){} }**

```
A. Throws exception
B. Does not compile: implicit super() has no matching A constructor
C. Compiles, x defaults
D. Compiles
```
**4. class A{ A(int x){System.out.print(x);} } class B extends A{ B(){ super(5);
System.out.print("b"); } } new B(); prints?**

```
A. Does not compile
B. b
C. 5b
D. b5
```
**5. class A{ int x=1; } class B extends A{ int x=2; void m(){ System.out.println(super.x+"
"+this.x); } } new B().m();**

```
A. 1 2
B. 1 1
C. Does not compile
D. 2 2
```
**6. class A{ public void m(){} } class B extends A{ void m(){} } (same package)**

```
A. Compiles: package-private override
B. Does not compile: override cannot reduce access
C. Compiles only if B abstract
D. Throws exception
```

**7. class A{ Number m(){return 1;} } class B extends A{ Integer m(){return 2;} }**

```
A. Throws exception
B. Compiles only if static
C. Compiles: covariant return
D. Does not compile: return must match exactly
```
**8. class A{ void m() throws java.io.IOException{} } class B extends A{ void m() throws
Exception{} }**

```
A. Does not compile: override broadens checked exception
B. Throws IOException
C. Compiles
D. Compiles only if B abstract
```
**9. class A{ final void m(){} } class B extends A{ void m(){} }**

```
A. Compiles
B. Does not compile: final method cannot be overridden
C. Compiles if m public
D. Hides method
```
**10. class A{ static void m(){System.out.print("A");} } class B extends A{ static void
m(){System.out.print("B");} } A a=new B(); a.m();**

```
A. AB
B. B
C. Does not compile
D. A
```
**11. class A{ private void m(){System.out.print("A");} void call(){m();} } class B extends A{
void m(){System.out.print("B");} } new B().call();**

```
A. B
B. A
C. Does not compile
D. AB
```
**12. abstract class A{ abstract void m(); } A a=new A();**

```
A. Does not compile: cannot instantiate abstract class
B. Compiles if m implemented later
C. Compiles
D. Throws exception
```
**13. Which abstract method declaration compiles in abstract class?**

```
A. public abstract void m();
B. private abstract void m();
C. static abstract void m();
D. final abstract void m();
```
**14. interface I{ int X=5; } class A implements I{ void m(){ X=6; } }**

```
A. Compiles only if X static
B. Does not compile: interface variable is public static final
C. Throws exception
D. Compiles
```
**15. interface I{ void m(); } class A implements I{ void m(){} } (same package)**

```
A. Compiles if A abstract only
B. Does not compile: implementation must be public
C. Compiles
```

```
D. Throws exception
```
**16. interface I{ default void m(){System.out.print("I");} } class A implements I{} new
A().m();**

```
A. I
B. Nothing
C. Throws exception
D. Does not compile
```
**17. interface I{ static void m(){} } class A implements I{} Which call compiles?**

```
A. I.m();
B. new A().m();
C. A.m();
D. m(); in unrelated class
```
**18. interface I{ default void m(){} } interface J{ default void m(){} } class A implements
I,J{}**

```
A. Compiles, I wins
B. Compiles, J wins
C. Does not compile: A must override m to resolve conflict
D. Throws exception
```
**19. class A{} class B extends A{ void extra(){} } A a=new B(); a.extra();**

```
A. Does not compile: A reference has no extra()
B. Throws ClassCastException
C. Compiles, runs extra
D. Compiles only with cast in B
```
**20. class A{ void m(){System.out.print("A");} } class B extends A{ void
m(){System.out.print("B");} } A a=new B(); a.m();**

```
A. A
B. Does not compile
C. AB
D. B
```
**21. class A{ int x=1; } class B extends A{ int x=2; } A a=new B(); System.out.println(a.x);**

```
A. 1
B. 0
C. Does not compile
D. 2
```
**22. class A{} class B extends A{} A a=new A(); B b=(B)a;**

```
A. Compiles and runs
B. Does not compile
C. b is null
D. Compiles, throws ClassCastException
```
**23. class A{} class B extends A{} B b=null; System.out.println(b instanceof B);**

```
A. true
B. Does not compile
C. NullPointerException
D. false
```

**24. class Animal{} class Dog extends Animal{} void m(Animal
a){System.out.print("Animal");} void m(Dog d){System.out.print("Dog");} Animal a=new
Dog(); m(a); (in class)**

```
A. Dog
B. Does not compile
C. Animal
D. Ambiguous
```
**25. class A{ A(){System.out.print("A");} } class B extends A{ B(){System.out.print("B");} }
new B(); prints?**

```
A. Does not compile
B. B
C. AB
D. BA
```
**26. class A{ protected void m(){} } class B extends A{ void test(){ m(); } } (different
packages, A/B public)**

```
A. Compiles only if m static
B. Does not compile
C. Throws exception
D. Compiles: inherited protected via inheritance
```
**27. class A{ void m(){System.out.print("A");} } class B extends A{ void m(){super.m();
System.out.print("B");} } new B().m();**

```
A. B
B. BA
C. Does not compile
D. AB
```
**28. abstract class A{ abstract void m(); } abstract class B extends A{} class C extends B{
void m(){} }**

```
A. Compiles
B. Does not compile: B must implement m
C. Does not compile: C cannot extend abstract B
D. Throws exception
```
**29. interface I{} interface J{} class A{} Which declaration compiles?**

```
A. class B implements A,I {}
B. class B extends A implements I,J {}
C. class B implements I extends A {}
D. class B extends A,I {}
```
**30. class A{ void m(){System.out.print("A");} } class B extends A{ void
extra(){System.out.print("E");} } Object o=new B(); ((B)o).extra();**

```
A. ClassCastException
B. A
C. E
D. Does not compile
```

## Phase 5 Mock - Class Design and Inheritance - Answer

## key and explanations

```
Q1 Q2 Q3 Q4 Q5 Q6
```
1. **C** 2. **C** 3. **B** 4. **C** 5. **A** 6. **B**
7. **C** 8. **A** 9. **B** 10. **D** 11. **B** 12. **A**
13. **A** 14. **B** 15. **B** 16. **A** 17. **A** 18. **C**
19. **A** 20. **D** 21. **A** 22. **D** 23. **D** 24. **C**
25. **C** 26. **D** 27. **D** 28. **A** 29. **B** 30. **C**
    **1. C - class B implements I {}** _[inheritance syntax]_
    Class implements interface; interface extends interface; class extends class.
    **2. C - constructor** _[inheritance]_
    Constructors are not inherited. Private members exist in object but are not directly accessible/inherited as
    members.
    **3. B - Does not compile: implicit super() has no matching A constructor** _[super constructor]_
    B() implicitly calls super(), but A has only A(int). B must call super(someInt).
    **4. C - 5b** _[super]_
    Explicit super(5) first, then B constructor body.
    **5. A - 1 2** _[field hiding]_
    Field hiding: super.x is A field, this.x is B field.
    **6. B - Does not compile: override cannot reduce access** _[overriding]_
    Overriding method cannot be less accessible than superclass method.
    **7. C - Compiles: covariant return** _[overriding]_
    Return type may be subtype of superclass return (covariant) for reference types.
    **8. A - Does not compile: override broadens checked exception** _[overriding exceptions]_
    Override may throw narrower/no checked exceptions, not broader. Runtime exceptions unrestricted.
    **9. B - Does not compile: final method cannot be overridden** _[final method]_
    final prevents overriding.
    **10. D - A** _[static hiding]_
    Static methods are hidden, not overridden; reference type A decides.
    **11. B - A** _[private methods]_
    Private method not overridden; A.call uses A.m. B.m is separate method.
    **12. A - Does not compile: cannot instantiate abstract class** _[abstract class]_
    Abstract class cannot be instantiated directly.
    **13. A - public abstract void m();** _[abstract methods]_
    Abstract cannot combine with private/final/static (all prevent overriding/implementation).
    **14. B - Does not compile: interface variable is public static final** _[interface variables]_
    Interface variables implicitly public static final; cannot reassign.
    **15. B - Does not compile: implementation must be public** _[interface methods]_
    Interface method implicitly public abstract; implementing method cannot reduce access, must be public.
    **16. A - I** _[default methods]_
    Default interface method inherited if class does not override.
    **17. A - I.m();** _[static interface methods]_
    Static interface method called via interface name only, not inherited by implementing class.
    **18. C - Does not compile: A must override m to resolve conflict** _[default conflict]_
    Conflicting defaults require class to override; can call I.super.m() inside.


**19. A - Does not compile: A reference has no extra()** _[polymorphism]_
Reference type decides what methods can be called. Cast to B first.
**20. D - B** _[virtual methods]_
Virtual method dispatch: object type B decides override implementation.
**21. A - 1** _[field hiding]_
Fields are hidden not polymorphic; reference type A gives A.x.
**22. D - Compiles, throws ClassCastException** _[casting]_
Downcast compiles because B is subclass, but object is only A, so runtime ClassCastException.
**23. D - false** _[instanceof]_
instanceof with null is always false.
**24. C - Animal** _[overload vs override]_
Overload chosen at compile time by reference type Animal. Overriding would be runtime.
**25. C - AB** _[constructor order]_
Superclass constructor runs before subclass constructor body.
**26. D - Compiles: inherited protected via inheritance** _[protected inheritance]_
Subclass inherits protected member and can call it on itself/this.
**27. D - AB** _[super method]_
super.m() calls superclass version explicitly.
**28. A - Compiles** _[abstract classes]_
Intermediate abstract class may defer implementation; first concrete class C must implement.
**29. B - class B extends A implements I,J {}** _[class declaration]_
Order: extends one class first, then implements interfaces.
**30. C - E** _[casting]_
Cast Object reference down to B (object really is B), then extra() available.

### Score interpretation and repair

###### Below 20/30: redraw hierarchy examples for overriding vs hiding, abstract/interface rules, reference vs

###### object. Redo PT Ch.7 missed with diagrams.


## Phase 6 Mock - Exceptions

###### Weeks 19-20. SG Ch.6; PT Ch.8.

###### Time: 60 minutes Questions: 30 Pass mark for this training test: 20/30 (67%), target 21/30+

###### Rules: closed book, no IDE, scrap paper allowed, one answer per question, never leave blanks.

##### Answer sheet (print or copy; mark one letter per question)

```
Q1 Q2 Q3 Q4 Q5 Q6
```
1. ___ 2. ___ 3. ___ 4. ___ 5. ___ 6. ___
7. ___ 8. ___ 9. ___ 10. ___ 11. ___ 12. ___
13. ___ 14. ___ 15. ___ 16. ___ 17. ___ 18. ___
19. ___ 20. ___ 21. ___ 22. ___ 23. ___ 24. ___
25. ___ 26. ___ 27. ___ 28. ___ 29. ___ 30. ___
**1. Which hierarchy is correct?**

```
A. Error > Exception > RuntimeException
B. Throwable > Error and Exception; RuntimeException under Exception
C. Exception > Throwable > Error
D. Throwable > Exception > Error
```
**2. Which is a checked exception?**

```
A. ArithmeticException
B. NullPointerException
C. ClassCastException
D. java.io.IOException
```
**3. Which is a runtime (unchecked) exception?**

```
A. NumberFormatException
B. java.sql.SQLException
C. java.io.FileNotFoundException
D. ClassNotFoundException
```
**4. Which is an Error?**

```
A. IllegalStateException
B. IOException
C. NullPointerException
D. StackOverflowError
```
**5. Which syntax compiles in a method that may throw IOException?**

```
A. void m() throws IOException {}
B. void m() { throws IOException; }
C. void m() throws new IOException {}
D. void m() throw IOException {}
```
**6. Which try construct compiles?**

```
A. try catch(Exception e){}
B. try { }
C. catch(Exception e){}
D. try { } finally { }
```

**7. try{ throw new java.io.FileNotFoundException(); } catch(java.io.IOException
e){System.out.print("IO");} catch(java.io.FileNotFoundException
e){System.out.print("FNF");}**

```
A. FNF
B. Does not compile: unreachable catch
C. IO
D. Nothing
```
**8. try{ System.out.println("hi"); } catch(java.io.IOException e){}**

```
A. Compiles
B. Throws IOException
C. Does not compile: IOException never thrown in try
D. Prints hi then exception
```
**9. int m(){ try{ return 1; } finally{ System.out.print("F"); } } System.out.println(m()); (in
class)**

```
A. Does not compile
B. F1
C. F
D. 1
```
**10. int m(){ try{ return 1; } finally{ return 2; } } System.out.println(m());**

```
A. Throws exception
B. 1
C. 2
D. Does not compile
```
**11. void m() throws java.io.IOException{} void caller(){ m(); }**

```
A. Throws at compile time
B. Does not compile: caller must handle or declare IOException
C. Compiles
D. Compiles only if caller static
```
**12. class A{ void m(){} } class B extends A{ void m() throws java.io.IOException{} }**

```
A. Compiles
B. Compiles if B abstract
C. Throws IOException
D. Does not compile: override adds checked exception
```
**13. try{ throw new RuntimeException("x"); System.out.println("after"); }
catch(RuntimeException e){ System.out.println("caught"); }**

```
A. caught
B. after caught
C. Throws uncaught
D. Does not compile: unreachable after throw
```
**14. String s=null; System.out.println(s.length());**

```
A. Does not compile
B. NullPointerException
C. null
D. 0
```
**15. System.out.println(1/0); vs System.out.println(1.0/0);**

```
A. Does not compile
B. Both Infinity
```

```
C. Both ArithmeticException
D. First ArithmeticException, second Infinity
```
**16. int[] a={1}; System.out.println(a[1]);**

```
A. Does not compile
B. NullPointerException
C. 0
D. ArrayIndexOutOfBoundsException
```
**17. Object o="hi"; Integer i=(Integer)o;**

```
A. Compiles and runs
B. ClassCastException
C. i is null
D. Does not compile
```
**18. Integer.parseInt("abc"); throws?**

```
A. IOException
B. NumberFormatException
C. ClassCastException
D. IllegalStateException
```
**19. Which exception is subclass of IllegalArgumentException?**

```
A. ArithmeticException
B. NullPointerException
C. NumberFormatException
D. ClassCastException
```
**20. static initializer throws RuntimeException when class first used. What error is typically
seen?**

```
A. IOException
B. ExceptionInInitializerError
C. StackOverflowError
D. NoClassDefFoundError only
```
**21. Infinite recursion typically throws?**

```
A. NullPointerException
B. OutOfMemoryError
C. IllegalStateException
D. StackOverflowError
```
**22. Which is checked?**

```
A. NoClassDefFoundError
B. ClassNotFoundException
C. StackOverflowError
D. NullPointerException
```
**23. try{ throw new Exception("msg"); } catch(Exception e){
System.out.println(e.getMessage()); }**

```
A. null
B. Exception: msg
C. msg
D. Does not compile
```
**24. int m(){ int x=1; try{ return x; } finally{ x=99; } } System.out.println(m());**

```
A. 1
```

```
B. Does not compile
C. 99
D. 0
```
**25. try{ throw new RuntimeException(); } catch(RuntimeException e){}
System.out.println(e);**

```
A. Throws exception
B. Prints null
C. Prints exception
D. Does not compile: e out of scope
```
**26. throw null; inside method (as statement) results in?**

```
A. Compiles, throws NullPointerException at runtime
B. Does not compile
C. Throws nothing
D. Throws Error
```
**27. Which statement about finally is true?**

```
A. finally runs before catch
B. finally cannot contain return
C. finally runs after try/catch in almost all cases, even with return
D. finally runs only if exception occurs
```
**28. try{ throw new java.io.FileNotFoundException(); } catch(java.io.IOException
e){System.out.print("caught");}**

```
A. caught
B. Nothing
C. Throws FileNotFoundException
D. Does not compile
```
**29. Which is an advantage of exception handling?**

```
A. It prevents all runtime errors
B. It makes code compile without types
C. It replaces return types
D. It separates error-handling code from normal flow and propagates errors up call stack
```
**30. void m(){ throw new IllegalArgumentException(); } Caller must?**

```
A. Catch or declare it
B. Nothing: runtime exception need not be declared/caught (but will propagate if uncaught)
C. Catch Error
D. Declare throws Error
```

## Phase 6 Mock - Exceptions - Answer key and

## explanations

```
Q1 Q2 Q3 Q4 Q5 Q6
```
1. **B** 2. **D** 3. **A** 4. **D** 5. **A** 6. **D**
7. **B** 8. **C** 9. **B** 10. **C** 11. **B** 12. **D**
13. **D** 14. **B** 15. **D** 16. **D** 17. **B** 18. **B**
19. **C** 20. **B** 21. **D** 22. **B** 23. **C** 24. **A**
25. **D** 26. **A** 27. **C** 28. **A** 29. **D** 30. **B**
    **1. B - Throwable > Error and Exception; RuntimeException under Exception** _[exception hierarchy]_
    Throwable is root. Error and Exception branch; RuntimeException is subclass of Exception.
    **2. D - java.io.IOException** _[checked exceptions]_
    IOException is checked (not RuntimeException/Error): handle or declare.
    **3. A - NumberFormatException** _[runtime exceptions]_
    NumberFormatException extends IllegalArgumentException extends RuntimeException.
    **4. D - StackOverflowError** _[Errors]_
    StackOverflowError and OutOfMemoryError are Errors, generally not caught.
    **5. A - void m() throws IOException {}** _[throw vs throws]_
    throws in declaration lists types; throw statement throws an object: throw new IOException();
    **6. D - try { } finally { }** _[try statement]_
    try must have catch and/or finally. try-finally is legal.
    **7. B - Does not compile: unreachable catch** _[catch order]_
    Superclass catch first makes subclass catch unreachable: compile error. Reverse order.
    **8. C - Does not compile: IOException never thrown in try** _[catch checked]_
    Catching checked exception that try cannot throw is compile error. Catching Exception/Throwable allowed.
    **9. B - F1** _[finally]_
    finally runs before return completes, prints F, then caller prints 1.
    **10. C - 2** _[finally return]_
    Return in finally overrides return in try (bad practice, exam trap).
    **11. B - Does not compile: caller must handle or declare IOException** _[checked handling]_
    Checked exception propagates: handle with try-catch or declare throws.
    **12. D - Does not compile: override adds checked exception** _[overriding exceptions]_
    Override cannot throw broader/new checked exceptions than superclass method.
    **13. D - Does not compile: unreachable after throw** _[throw flow]_
    Statement after throw in same block unreachable: compile error. If removed, prints caught.
    **14. B - NullPointerException** _[common exceptions]_
    Calling method on null reference throws NullPointerException at runtime.
    **15. D - First ArithmeticException, second Infinity** _[ArithmeticException]_
    Integer division by zero throws; floating division yields Infinity.
    **16. D - ArrayIndexOutOfBoundsException** _[common exceptions]_
    Index out of range at runtime. String charAt similar gives StringIndexOutOfBoundsException.
    **17. B - ClassCastException** _[ClassCastException]_
    Downcast to unrelated type compiles via Object but fails at runtime.
    **18. B - NumberFormatException** _[common exceptions]_
    parseInt invalid format: NumberFormatException (runtime, subclass of IllegalArgumentException).


**19. C - NumberFormatException** _[exception hierarchy]_
NumberFormatException extends IllegalArgumentException.
**20. B - ExceptionInInitializerError** _[Errors]_
Failure in static initializer wrapped in ExceptionInInitializerError.
**21. D - StackOverflowError** _[Errors]_
Each call adds stack frame until StackOverflowError.
**22. B - ClassNotFoundException** _[checked vs Error]_
ClassNotFoundException checked; NoClassDefFoundError is Error (class present at compile, missing at
runtime).
**23. C - msg** _[printing exceptions]_
getMessage returns detail message. toString would include class name; printStackTrace prints stack.
**24. A - 1** _[finally]_
Return value evaluated/copied before finally; changing x in finally does not change returned 1 (unless finally
returns).
**25. D - Does not compile: e out of scope** _[catch scope]_
Catch parameter scoped to catch block.
**26. A - Compiles, throws NullPointerException at runtime** _[throw]_
throwing null reference causes NullPointerException when executed.
**27. C - finally runs after try/catch in almost all cases, even with return** _[finally]_
finally after try/catch, even on return/break/continue (except System.exit / JVM crash).
**28. A - caught** _[catch polymorphism]_
Catch superclass handles subclass exception.
**29. D - It separates error-handling code from normal flow and propagates errors up call stack**
_[exception advantages]_
Exceptions separate handling, propagate to caller that can handle, carry type/message/stack.
**30. B - Nothing: runtime exception need not be declared/caught (but will propagate if uncaught)**
_[runtime exceptions]_
Unchecked exceptions do not require handle-or-declare, though uncaught they terminate thread/program.

### Score interpretation and repair

###### Below 20/30: write Throwable hierarchy and runtime/checked/Error lists from memory daily for a week;

###### redo PT Ch.8 missed.


## FINAL SIMULATION - Certification exam dress

## rehearsal

###### Take on Monday 14 June 2027 (Week 25), ideally at same time of day as your booked exam. This

###### simulates Oracle's current listing checked for this plan: 56 questions, 120 minutes, 65% pass.

###### Verify format on Oracle University before booking, because older books/sites quote 80 or 70 questions.

###### Pass = 37/56. Target = 45/56 (80%) for safety margin. Two passes: flag hard questions, return later,

###### guess everything remaining. No pauses, no IDE, no notes.

###### Coverage: Java basics/data types, operators/decisions/loops, arrays,

###### String/StringBuilder/ArrayList/date-time, methods/encapsulation/lambda, inheritance/polymorphism,

###### exceptions - mixed in exam order, not grouped by chapter.

## Final Mock - 56 questions

###### All phases mixed. Closed book, one sitting.

###### Time: 120 minutes Questions: 56 Pass mark for this training test: 37/56 (65%) pass, 45/56

###### (80%) target Rules: closed book, no IDE, scrap paper allowed, one answer per question, never leave

###### blanks.

##### Answer sheet (print or copy; mark one letter per question)

```
Q1 Q2 Q3 Q4 Q5 Q6 Q7
```
1. ___ 2. ___ 3. ___ 4. ___ 5. ___ 6. ___ 7. ___
8. ___ 9. ___ 10. ___ 11. ___ 12. ___ 13. ___ 14. ___
15. ___ 16. ___ 17. ___ 18. ___ 19. ___ 20. ___ 21. ___
22. ___ 23. ___ 24. ___ 25. ___ 26. ___ 27. ___ 28. ___
29. ___ 30. ___ 31. ___ 32. ___ 33. ___ 34. ___ 35. ___
36. ___ 37. ___ 38. ___ 39. ___ 40. ___ 41. ___ 42. ___
43. ___ 44. ___ 45. ___ 46. ___ 47. ___ 48. ___ 49. ___
50. ___ 51. ___ 52. ___ 53. ___ 54. ___ 55. ___ 56. ___
**1. Which is a valid main method?**

```
A. private static void main(String[] args)
B. public static void main(String... args)
C. public static int main(String[] args)
D. public void main(String[] args)
```
**2. class A{ int x; boolean b; } System.out.println(new A().x+" "+new A().b);**

```
A. Does not compile
B. 0 true
C. 0 false
D. null false
```
**3. void m(){ { int x=1; } System.out.println(x); }**

```
A. Prints 1
B. Does not compile: x out of scope
C. Throws exception
D. Prints 0
```

**4. import java.util.*; import java.sql.*; class A{ Date d; } What happens?**

```
A. Does not compile: ambiguous Date
B. Compiles, sql Date
C. Compiles, util Date
D. d is null so compiles
```
**5. Which assignment compiles?**

```
A. double d = 1L;
B. float f = 1.0;
C. int i = 1L;
D. long l = 1.0;
```
**6. Object a=new Object(); Object b=a; a=null; b=null; Object is now?**

```
A. Not eligible because finalize
B. Guaranteed collected immediately
C. Eligible for GC
D. Eligible only after System.gc()
```
**7. byte b=2; b = b + 1; What happens?**

```
A. Does not compile without cast
B. Throws exception
C. Compiles b=2
D. Compiles b=3
```
**8. int x=0; boolean r = true || (++x>0); System.out.println(x);**

```
A. 1
B. 0
C. Throws exception
D. Does not compile
```
**9. String s="a"; switch(s){case "a": System.out.print(1); case "b": System.out.print(2);
break; default: System.out.print(3);}**

```
A. 3
B. 123
C. 12
D. 1
```
**10. int i=0; while(i<3){ i++; if(i==2) continue; System.out.print(i); }**

```
A. Does not compile
B. 1
C. 13
D. 123
```
**11. for(String s: new String[]{"a","b"}) System.out.print(s);**

```
A. ab
B. ba
C. Does not compile
D. [a, b]
```
**12. System.out.println("java".indexOf('z'));**

```
A. Throws exception
B. 0
C. null
D. -1
```

**13. String s=" Hi "; System.out.println(s.trim().length());**

```
A. 4
B. Does not compile
C. 3
D. 2
```
**14. StringBuilder sb=new StringBuilder("abc"); sb.reverse(); System.out.println(sb);**

```
A. abc
B. acb
C. Does not compile
D. cba
```
**15. int[] a={3,1,2}; Arrays.sort(a); System.out.println(Arrays.binarySearch(a,2)); (imports
assumed)**

```
A. -1
B. 0
C. 2
D. 1
```
**16. ArrayList<String> l=new ArrayList<>(); l.add("a"); System.out.println(l.contains("a")+"
"+l.size()); (imports assumed)**

```
A. Does not compile
B. true 0
C. true 1
D. false 1
```
**17. System.out.println(Integer.valueOf("7")+1);**

```
A. 8
B. NumberFormatException
C. 71
D. Does not compile
```
**18. LocalTime t=LocalTime.of(23,30); System.out.println(t.plusHours(2)); (imports assumed)**

```
A. 01:30
B. 25:30
C. 23:30
D. Throws exception
```
**19. void m(int... a){System.out.print(a.length);} m(); m(1,2); (in class)**

```
A. 12
B. Does not compile
C. 20
D. 02
```
**20. class A{ private int x=1; int get(){return x;} } System.out.println(new A().get());**

```
A. 0
B. 1
C. Does not compile
D. null
```
**21. void m(long x){System.out.print("L");} void m(double x){System.out.print("D");} m(5);**

```
A. L
B. Does not compile
C. Ambiguous
```

```
D. D
```
**22. class A{ A(){System.out.print("A");} } class B extends A{ B(){System.out.print("B");} }
new B();**

```
A. AB
B. BA
C. Does not compile
D. B
```
**23. class A{ void m(){System.out.print("A");} } class B extends A{ void
m(){System.out.print("B");} } B b=new B(); b.m();**

```
A. Does not compile
B. AB
C. A
D. B
```
**24. interface I{ int X=1; } System.out.println(I.X); (in class)**

```
A. Does not compile
B. 0
C. 1
D. null
```
**25. abstract class A{ abstract void m(); } class B extends A{}**

```
A. Compiles
B. Compiles if B public
C. Throws exception
D. Does not compile: B must implement m or be abstract
```
**26. class A{} class B extends A{} A a=new B(); System.out.println(a instanceof B);**

```
A. Does not compile
B. NullPointerException
C. false
D. true
```
**27. try{ int x=1/0; } catch(ArithmeticException e){System.out.print("caught");}
finally{System.out.print(" finally");}**

```
A. Throws ArithmeticException
B. caught finally
C. Does not compile
D. finally
```
**28. Which must be handled or declared?**

```
A. NullPointerException
B. IOException
C. RuntimeException
D. Error
```
**29. void m() throws Exception{} class B extends A with override m() throws IOException:
assuming A.m throws Exception, override is?**

```
A. Illegal: any checked
B. Legal only if static
C. Legal: narrower checked exception
D. Illegal: broader
```

**30. Predicate<Integer> p=x->x%2==0; System.out.println(p.test(4)); (imports assumed)**

```
A. Does not compile
B. 4
C. false
D. true
```
**31. class A{ static int x=1; } class B extends A{} System.out.println(B.x);**

```
A. Does not compile
B. 1
C. 0
D. null
```
**32. String a="x"; String b=a+"y"; String c="xy"; System.out.println(b==c);**

```
A. true
B. Does not compile
C. false
D. null
```
**33. System.out.println(3 + 4 * 5);**

```
A. 24
B. 23
C. 17
D. 35
```
**34. int x=4; System.out.println(x++ + ++x);**

```
A. 9
B. 10
C. 8
D. 11
```
**35. int s=0; for(int i=1;i<=5;i++) s+=i; System.out.println(s);**

```
A. 20
B. 25
C. 10
D. 15
```
**36. System.out.println("programmer".substring(2,6));**

```
A. gra
B. ogra
C. ogram
D. progra
```
**37. StringBuilder sb=new StringBuilder("abcdef"); sb.delete(1,4); System.out.println(sb);**

```
A. ef
B. abcdef
C. aef
D. a
```
**38. System.out.println(2 + 3 + "x" + 2 + 3);**

```
A. x23
B. 5x5
C. 5x23
D. 23x5
```

**39. int[][] a={{1,1},{1,1,1},{1}}; System.out.println(a.length+" "+a[2].length);**

```
A. 6 1
B. 1 3
C. 3 1
D. 3 2
```
**40. ArrayList<Integer> l=new ArrayList<>(Arrays.asList(10,20,30,40)); l.remove(2);
System.out.println(l); (imports assumed)**

```
A. Does not compile
B. [10, 20, 30, 40]
C. Throws an exception
D. [10, 20, 40]
```
**41. LocalDate d=LocalDate.of(2027,2,27); System.out.println(d.plusDays(3)); (imports
assumed)**

```
A. Throws exception
B. 2027-03-02
C. 2027-02-27
D. 2027-03-03
```
**42. int x=2; switch(x){case 1:System.out.print("A"); case 2:System.out.print("B"); case
3:System.out.print("C"); break; default:System.out.print("D");}**

```
A. BC
B. ABC
C. Does not compile
D. D
```
**43. byte b=(byte)200; System.out.println(b);**

```
A. 0
B. -56
C. 200
D. 127
```
**44. int x=7; System.out.println(x>10? "big" : "small");**

```
A. small
B. true
C. big
D. Does not compile
```
**45. Period p=Period.ofYears(2).ofMonths(3); System.out.println(p); (imports assumed)**

```
A. P3M
B. P2Y
C. Does not compile
D. P2Y3M
```
**46. System.out.println(012 + 0xA);**

```
A. 20
B. 21
C. 22
D. 19
```
**47. System.out.println(10 + 2 * 3);**

```
A. 16
B. 17
C. 36
```

```
D. 23
```
**48. int x=7; System.out.println(x++ + ++x);**

```
A. 16
B. 17
C. 14
D. 15
```
**49. int s=0; for(int i=1;i<=4;i++) s+=i; System.out.println(s);**

```
A. 14
B. 10
C. 16
D. 6
```
**50. System.out.println("certification".substring(0,4));**

```
A. certi
B. cert
C. ert
D. Does not compile
```
**51. StringBuilder sb=new StringBuilder("java8"); sb.delete(1,3); System.out.println(sb);**

```
A. j
B. ja8
C. a8
D. java8
```
**52. System.out.println(5 + 5 + "x" + 5 + 5);**

```
A. x55
B. 10x55
C. 55x10
D. 10x10
```
**53. LocalDate d=LocalDate.of(2027,12,31); System.out.println(d.plusDays(1)); (imports
assumed)**

```
A. 2028-01-01
B. 2027-12-31
C. 2028-01-02
D. Throws exception
```
**54. int x=9; switch(x){case 1:System.out.print("A"); case 2:System.out.print("B"); case
3:System.out.print("C"); break; default:System.out.print("D");}**

```
A. D
B. ABC
C. Nothing
D. C
```
**55. ArrayList<Integer> l=new ArrayList<>(Arrays.asList(7,8,9,10)); l.remove(3);
System.out.println(l); (imports assumed)**

```
A. Does not compile
B. [7, 8, 9, 10]
C. [7, 8, 9]
D. Throws an exception
```
**56. int[][] a={{1,1,1,1,1},{1,1}}; System.out.println(a.length+" "+a[1].length);**

```
A. 2 2
```

**B.** 2 5
**C.** 7 2
**D.** Does not compile


## Final Mock - 56 questions - Answer key and

## explanations

```
Q1 Q2 Q3 Q4 Q5 Q6
```
1. **B** 2. **C** 3. **B** 4. **A** 5. **A** 6. **C**
7. **A** 8. **B** 9. **C** 10. **C** 11. **A** 12. **D**
13. **D** 14. **D** 15. **D** 16. **C** 17. **A** 18. **A**
19. **D** 20. **B** 21. **A** 22. **A** 23. **D** 24. **C**
25. **D** 26. **D** 27. **B** 28. **B** 29. **C** 30. **D**
31. **B** 32. **C** 33. **B** 34. **B** 35. **D** 36. **B**
37. **C** 38. **C** 39. **C** 40. **D** 41. **B** 42. **A**
43. **B** 44. **A** 45. **A** 46. **A** 47. **A** 48. **A**
49. **B** 50. **B** 51. **B** 52. **B** 53. **A** 54. **A**
55. **C** 56. **A**
    **1. B - public static void main(String... args)** _[Phase 1 main]_
    public static void main with String[] or String....
    **2. C - 0 false** _[Phase 1 defaults]_
    Field defaults numeric 0, boolean false.
    **3. B - Does not compile: x out of scope** _[Phase 1 scope]_
    Local x scoped to inner block only.
    **4. A - Does not compile: ambiguous Date** _[Phase 1 imports]_
    Wildcard imports of two packages both containing Date make simple name ambiguous when used.
    **5. A - double d = 1L;** _[Phase 1 types]_
    Widening long->double ok. double->long/float and long->int narrowing need cast; 1.0 is double not float.
    **6. C - Eligible for GC** _[Phase 1 GC]_
    No reachable references: eligible, not guaranteed collected.
    **7. A - Does not compile without cast** _[Phase 2 promotion]_
    b+1 promotes to int; assign to byte needs cast. b+=1 would compile.
    **8. B - 0** _[Phase 2 logical]_
    || short-circuits on true.
    **9. C - 12** _[Phase 2 switch]_
    Fall through from case a to b, break before default.
    **10. C - 13** _[Phase 2 loops]_
    i=1 print, i=2 continue skips print, i=3 print.
    **11. A - ab** _[Phase 2 loops]_
    Enhanced for iterates array in order.
    **12. D - -1** _[Phase 3 String]_
    indexOf returns -1 when not found.
    **13. D - 2** _[Phase 3 String]_
    trim returns 'Hi' length 2; original unchanged.
    **14. D - cba** _[Phase 3 StringBuilder]_
    reverse mutates builder in place.
    **15. D - 1** _[Phase 3 arrays]_
    Sorted [1,2,3]; 2 at index1.


**16. C - true 1** _[Phase 3 ArrayList]_
contains uses equals; size 1.
**17. A - 8** _[Phase 3 wrappers]_
valueOf returns Integer 7, unboxed for +1 =8.
**18. A - 01:30** _[Phase 3 date/time]_
LocalTime wraps around midnight to 01:30; no date change tracked.
**19. D - 02** _[Phase 4 varargs]_
Varargs can be called with zero or many args; inside method a is array.
**20. B - 1** _[Phase 4 encapsulation]_
Public/package method can expose private field value; encapsulation.
**21. A - L** _[Phase 4 overloading]_
int widening to long preferred over double? Both widening, long more specific than double because long can
widen to double. So L.
**22. A - AB** _[Phase 5 inheritance]_
Implicit super() runs A constructor first.
**23. D - B** _[Phase 5 overriding]_
Override in B runs.
**24. C - 1** _[Phase 5 interface]_
Interface variable public static final, accessed via interface.
**25. D - Does not compile: B must implement m or be abstract** _[Phase 5 abstract]_
Concrete subclass must implement abstract methods.
**26. D - true** _[Phase 5 polymorphism]_
Object really is B, instanceof true.
**27. B - caught finally** _[Phase 6 exceptions]_
Catch handles, finally always runs after.
**28. B - IOException** _[Phase 6 checked]_
Checked IOException handle-or-declare.
**29. C - Legal: narrower checked exception** _[Phase 6/5 exceptions]_
Override may narrow checked exceptions.
**30. D - true** _[Phase 4 lambda]_
Lambda tests even; 4 is even.
**31. B - 1** _[Phase 4/5 static]_
Static field inherited/accessible via subclass name (shared).
**32. C - false** _[Phase 3 String pool]_
Concat with variable creates new String at runtime, not pooled literal; equals would be true.
**33. B - 23** _[Phase 2 operators]_
Multiplication first: 3 + 20 = 23.
**34. B - 10** _[Phase 2 increment]_
x++ yields 4 then x=5; ++x makes x=6 and yields 6; sum 10.
**35. D - 15** _[Phase 2 loops]_
Sum 1..5 = 15. Trace loop or use n(n+1)/2.
**36. B - ogra** _[Phase 3 String]_
substring start inclusive (2), end exclusive (6) gives ogra.
**37. C - aef** _[Phase 3 StringBuilder]_
delete(1,4) removes indexes 1 to 3, leaving aef.
**38. C - 5x23** _[Phase 3 String]_
Left to right: 2+3 numeric first, then String concatenation appends digits.


**39. C - 3 1** _[Phase 3 arrays]_
Outer length is number of rows; a[last].length is that row's length (ragged arrays allowed).
**40. D - [10, 20, 40]** _[Phase 3 ArrayList]_
remove(2) with int removes index 2 (value 30), not value 2.
**41. B - 2027-03-02** _[Phase 3 date/time]_
plusDays returns new LocalDate 2027-03-02; original unchanged.
**42. A - BC** _[Phase 2 switch]_
Enter at matching case/default, fall through until break.
**43. B - -56** _[Phase 1 casting]_
Narrowing to byte keeps low 8 bits; 200 becomes -56.
**44. A - small** _[Phase 2 ternary]_
Condition x>10 is false, so small branch chosen.
**45. A - P3M** _[Phase 3 Period]_
Static factory chaining does not accumulate; only last ofMonths counts. Use Period.of(y,m,0).
**46. A - 20** _[Phase 1 literals]_
012 is octal = 10; 0xA hex = 10; sum 20.
**47. A - 16** _[Phase 2 operators]_
Multiplication first: 10 + 6 = 16.
**48. A - 16** _[Phase 2 increment]_
x++ yields 7 then x=8; ++x makes x=9 and yields 9; sum 16.
**49. B - 10** _[Phase 2 loops]_
Sum 1..4 = 10. Trace loop or use n(n+1)/2.
**50. B - cert** _[Phase 3 String]_
substring start inclusive (0), end exclusive (4) gives cert.
**51. B - ja8** _[Phase 3 StringBuilder]_
delete(1,3) removes indexes 1 to 2, leaving ja8.
**52. B - 10x55** _[Phase 3 String]_
Left to right: 5+5 numeric first, then String concatenation appends digits.
**53. A - 2028-01-01** _[Phase 3 date/time]_
plusDays returns new LocalDate 2028-01-01; original unchanged.
**54. A - D** _[Phase 2 switch]_
Enter at matching case/default, fall through until break.
**55. C - [7, 8, 9]** _[Phase 3 ArrayList]_
remove(3) with int removes index 3 (value 10), not value 3.
**56. A - 2 2** _[Phase 3 arrays]_
Outer length is number of rows; a[last].length is that row's length (ragged arrays allowed).

### Score interpretation and repair

###### 45-56: exam-ready, taper and book/keep exam date. 37-44: pass zone but repair weakest two topics in

###### Week 25 and take one more fresh timed set. Below 37: postpone exam 2-3 weeks, repeat Weeks 23-24

###### objective sprints with fresh mocks (PT Ch.10 missed, Enthuware/Whizlabs, File 4), then retake a

###### different final set. Do not retake this same final immediately and call memorised answers readiness.


