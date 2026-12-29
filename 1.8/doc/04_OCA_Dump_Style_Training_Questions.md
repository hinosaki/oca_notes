# OCA Java SE 8 (1Z0-808)

# Dump-Style Training Questions

#### 60 original, plausible exam-trap questions with answer key and explanations - Set

#### A Q1-30, Set B Q31-

###### About 'dumps': online dump sites were checked while preparing this pack. Actual recalled Oracle

###### exam questions are not reproduced here: using real dumps violates Oracle exam policy, many posted

###### answers are wrong or outdated (format changed from 80 to 70 to current 56 questions), and

###### memorising answers does not teach code tracing. Instead, this file gives you the useful part of dumps -

###### short, trap-heavy, plausible questions in the style candidates report - written originally from the official

###### objectives and your books' trap patterns.

###### How to use: Set A on Mon 17 May 2027 (Week 22) timed 60 minutes. Set B on Fri 21 May 2027 timed

###### 60 minutes. Later, in Weeks 24-26, reuse as rapid-trap recall: cover options, say rule aloud, then

###### check.

###### Assumptions: imports/supporting code assumed unless question is about them, as in real exam. One

###### correct answer per question in this training file; real exam may have multiple-answer questions stating

###### how many to choose.

###### Books used

###### SG = Jeanne Boyarsky & Scott Selikoff, OCA: Oracle Certified Associate Java SE 8 Programmer I Study

###### Guide, Exam 1Z0-808 (Sybex).

###### PT = Jeanne Boyarsky & Scott Selikoff, OCA / OCP Java SE 8 Programmer Practice Tests (Sybex), Part I

###### OCA only (Chapters 1-10). Page numbers below are the printed book page numbers from your PDFs'

###### tables of contents.

## Trap index: what this set drills

#### lCompile-or-not before output: unreachable code, catch order, access, final, abstract/interface

###### modifiers.

#### lIndex and immutability traps: substring/charAt, String vs StringBuilder, ArrayList remove,

###### Arrays.asList.

#### lNumeric traps: promotion, casting overflow, pre/post increment, integer vs floating division,

###### octal/hex literals.

#### lReference traps: == vs equals, pool, autoboxing cache, unboxing null, field/static hiding vs

###### overriding.

#### lFlow traps: switch fall-through, short-circuit, finally return, throw null, loop labels.


## Dump-Style Set A - Q1 to Q30 in plan

###### Week 22 Monday. 30 questions, 60 minutes.

###### Time: 60 minutes Questions: 30 Pass mark for this training test: 20/30 (67%), target 24/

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
**1. Trap: int[] a=new int[0]; System.out.println(a.length);**

```
A. 0
B. Does not compile
C. 1
D. NullPointerException
```
**2. Trap: String s=null; System.out.println(s+"x");**

```
A. nullx
B. x
C. NullPointerException
D. Does not compile
```
**3. Trap: System.out.println(null+"x");**

```
A. NullPointerException
B. x
C. nullx
D. Does not compile: ambiguous +
```
**4. Trap: char c='a'; System.out.println(c+""+1);**

```
A. 98
B. a
C. a
D. Does not compile
```
**5. Trap: int x=5; System.out.println(x>3?x<10?"a":"b":"c");**

```
A. Does not compile
B. b
C. a
D. c
```
**6. Trap: boolean b=false; if(b=true) System.out.println("yes");**

```
A. Nothing
B. yes
C. Throws exception
D. Does not compile
```

**7. Trap: for(;;) break; System.out.println("done");**

```
A. done
B. Does not compile unreachable
C. Nothing
D. Infinite loop
```
**8. Trap: int[] a={1,2}; for(int i:a) System.out.print(i);**

```
A. 01
B. Does not compile
C. [1, 2]
D. 12
```
**9. Trap: ArrayList l=new ArrayList(); l.add("a"); l.add(1); System.out.println(l.size());
(imports assumed)**

```
A. 2
B. 1
C. Does not compile generics
D. Throws exception
```
**10. Trap: List<Integer> l=Arrays.asList(1,2); l.set(0,9); System.out.println(l); (imports
assumed)**

```
A. [9, 2]
B. Does not compile
C. UnsupportedOperationException
D. [1, 2]
```
**11. Trap: System.out.println("abc".charAt(3));**

```
A. null
B. StringIndexOutOfBoundsException
C. c
D. Does not compile
```
**12. Trap: StringBuilder sb=new StringBuilder(); System.out.println(sb.capacity()>=16);**

```
A. 0
B. Does not compile
C. false
D. true
```
**13. Trap: LocalDate.of(2027,2,29);**

```
A. 2027-03-
B. DateTimeException
C. Does not compile
D. 2027-02-
```
**14. Trap: Period.of(0,0,10).plusDays(5) conceptually: Period plusDays returns?**

```
A. LocalDate
B. New Period P15D
C. Same Period mutated
D. Does not compile
```
**15. Trap: void m(){ return; } int n(){ return 1; } Both compile?**

```
A. Yes
B. Only if static
C. No, int return needs cast
```

```
D. No, void return illegal
```
**16. Trap: class A{ A(){} A(int x){this();} } new A(1); compiles?**

```
A. No, this() must be last
B. Only if A public
C. Yes
D. No, constructor overload illegal
```
**17. Trap: final int x=1; x=2;**

```
A. Compiles
B. Throws exception
C. Does not compile: final reassignment
D. Compiles if local
```
**18. Trap: static void m(){} class A{ void test(){ m(); } } assuming m in same class: compiles?**

```
A. Yes
B. Only with this.m()
C. No, static needs class name
D. No, instance cannot call static
```
**19. Trap: interface I{ default void m(){} } class A implements I{ public void m(){} }
compiles?**

```
A. No, default cannot override
B. No, m must be default in A
C. Only if A abstract
D. Yes, override default
```
**20. Trap: class A{ void m(){} } class B extends A{ private void m(){} }**

```
A. Compiles as overload
B. Does not compile: weaker access
C. Compiles
D. Hides method
```
**21. Trap: Object o=new String("x"); System.out.println(o instanceof String);**

```
A. true
B. Does not compile
C. NullPointerException
D. false
```
**22. Trap: try{ return; } finally{ System.out.print("F"); } in void method prints?**

```
A. Throws exception
B. F
C. Does not compile
D. Nothing
```
**23. Trap: catch(Exception e){} catch(RuntimeException e){} after try: compiles?**

```
A. Only if try throws Runtime
B. Yes
C. Yes if finally present
D. No, second catch unreachable
```
**24. Trap: throw new Error(); must caller declare?**

```
A. No, Error unchecked
B. Does not compile
C. Only catch
```

```
D. Yes checked
```
**25. Trap: Integer i=null; int x=i;**

```
A. NullPointerException on unboxing
B. x null
C. 0
D. Does not compile
```
**26. Trap: System.out.println(5/2.0);**

```
A. Infinity
B. 2
C. Does not compile
D. 2.
```
**27. Trap: byte b=127; b++; System.out.println(b);**

```
A. -
B. Does not compile
C. 128
D. 127
```
**28. Trap: String s="a"; s+="b"; System.out.println(s);**

```
A. Does not compile
B. a
C. ab
D. b
```
**29. Trap: int x=1; switch(x){case 1: System.out.print("one");} No default, x=2 would print?**

```
A. Does not compile
B. Nothing
C. default
D. one
```
**30. Trap: Predicate<String> p=(String s)->s.isEmpty(); p.test("") is?**

```
A. false
B. Does not compile
C. true
D. null
```

## Dump-Style Set A - Q1 to Q30 in plan - Answer key and

## explanations

```
Q1 Q2 Q3 Q4 Q5 Q
```
1. **A** 2. **A** 3. **C** 4. **C** 5. **C** 6. **B**
7. **A** 8. **D** 9. **A** 10. **A** 11. **B** 12. **D**
13. **B** 14. **B** 15. **A** 16. **C** 17. **C** 18. **A**
19. **D** 20. **B** 21. **A** 22. **B** 23. **D** 24. **A**
25. **A** 26. **D** 27. **A** 28. **C** 29. **B** 30. **C**
    **1. A - 0** _[dump arrays]_
    Zero-length array legal, length 0.
    **2. A - nullx** _[dump String]_
    String concat converts null to 'null'. Calling method on null would NPE.
    **3. C - nullx** _[dump String]_
    null + String is String concat? Actually null literal + String compiles? In Java, System.out.println(null+"x")
    compiles and prints nullx because one operand String. Yes.
    **4. C - a1** _[dump concat]_
    c+"" makes String, then +1 appends.
    **5. C - a** _[dump ternary]_
    Nested ternary in true branch: x>3 and x<10 so a.
    **6. B - yes** _[dump if]_
    Assignment b=true has boolean value true; classic trap vs ==.
    **7. A - done** _[dump loops]_
    for(;;) with break can complete, following code reachable.
    **8. D - 12** _[dump loops]_
    Enhanced for gives values, not indexes.
    **9. A - 2** _[dump ArrayList]_
    Raw ArrayList accepts Object; 1 autoboxed. Compiles with warnings.
    **10. A - [9, 2]** _[dump List]_
    asList fixed size but set allowed.
    **11. B - StringIndexOutOfBoundsException** _[dump String]_
    Indexes 0..2; 3 out of range runtime.
    **12. D - true** _[dump StringBuilder]_
    Default capacity 16 (exam may ask exact; SG mentions capacity).
    **13. B - DateTimeException** _[dump date]_
    2027 not leap year, Feb 29 invalid at runtime.
    **14. B - New Period P15D** _[dump Period]_
    Period immutable, plus returns new Period.
    **15. A - Yes** _[dump methods]_
    Bare return in void legal; value return in int legal.
    **16. C - Yes** _[dump constructors]_
    this() first statement delegating to no-arg constructor.
    **17. C - Does not compile: final reassignment** _[dump final]_
    final variable cannot be reassigned.
    **18. A - Yes** _[dump static]_
    Instance method can call static method directly.


**19. D - Yes, override default** _[dump interface]_
Class may override default interface method with public method.
**20. B - Does not compile: weaker access** _[dump overriding]_
Override cannot reduce access to private.
**21. A - true** _[dump instanceof]_
Runtime object is String.
**22. B - F** _[dump finally]_
finally runs even on return.
**23. D - No, second catch unreachable** _[dump catch]_
Superclass Exception catch first makes Runtime catch unreachable.
**24. A - No, Error unchecked** _[dump Error]_
Error unchecked, no handle-or-declare.
**25. A - NullPointerException on unboxing** _[dump autoboxing]_
Unboxing null throws NPE.
**26. D - 2.5** _[dump arithmetic]_
One double operand promotes division to double.
**27. A - -128** _[dump increment]_
b++ includes cast back to byte; overflow wraps to -128.
**28. C - ab** _[dump String]_
+= for String creates new String and assigns back.
**29. B - Nothing** _[dump switch]_
No match and no default: switch does nothing.
**30. C - true** _[dump lambda]_
Explicit parameter type in lambda legal with parentheses.

### Score interpretation and repair

###### Classify misses by trap type in error log. If same trap appears twice, drill that SG section next day (see

###### File 2 common errors catalogue).


## Dump-Style Set B - Q31 to Q60 in plan

###### Week 22 Friday. 30 questions, 60 minutes. (Numbered 1-30 inside this set.)

###### Time: 60 minutes Questions: 30 Pass mark for this training test: 20/30 (67%), target 24/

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
**1. System.out.println(6 + 3 * 2);**

```
A. 12
B. 18
C. 20
D. 13
```
**2. int x=2; System.out.println(x++ + ++x);**

```
A. 5
B. 6
C. 7
D. 4
```
**3. int s=0; for(int i=1;i<=6;i++) s+=i; System.out.println(s);**

```
A. 36
B. 27
C. 21
D. 15
```
**4. System.out.println("developer".substring(3,7));**

```
A. elope
B. elop
C. develop
D. lop
```
**5. StringBuilder sb=new StringBuilder("ocajp8"); sb.delete(2,4); System.out.println(sb);**

```
A. oc
B. p
C. ocp
D. ocajp
```
**6. System.out.println(1 + 9 + "x" + 1 + 9);**

```
A. 10x
B. x
C. 19x
D. 10x
```

**7. int[][] a={{1},{1,1,1,1}}; System.out.println(a.length+" "+a[1].length);**

```
A. 4 2
B. 2 1
C. 2 4
D. 5 4
```
**8. ArrayList<Integer> l=new ArrayList<>(Arrays.asList(5,15,25)); l.remove(0);
System.out.println(l); (imports assumed)**

```
A. [15, 25]
B. Does not compile
C. [5, 15, 25]
D. Throws an exception
```
**9. LocalDate d=LocalDate.of(2027,1,30); System.out.println(d.plusDays(2)); (imports
assumed)**

```
A. 2027-02-
B. 2027-01-
C. 2027-02-
D. Throws exception
```
**10. int x=1; switch(x){case 1:System.out.print("A"); case 2:System.out.print("B"); case
3:System.out.print("C"); break; default:System.out.print("D");}**

```
A. D
B. ABC
C. BC
D. Does not compile
```
**11. byte b=(byte)130; System.out.println(b);**

```
A. 127
B. 0
C. -
D. 130
```
**12. int x=15; System.out.println(x>10? "big" : "small");**

```
A. Does not compile
B. small
C. big
D. true
```
**13. Period p=Period.ofYears(1).ofMonths(6); System.out.println(p); (imports assumed)**

```
A. Does not compile
B. P6M
C. P1Y
D. P1Y6M
```
**14. System.out.println(017 + 0xF);**

```
A. 29
B. 31
C. 32
D. 30
```
**15. System.out.println(2 + 8 * 2);**

```
A. 20
B. 19
C. Does not compile
```

```
D. 18
```
**16. int x=9; System.out.println(x++ + ++x);**

```
A. 20
B. 19
C. 21
D. 18
```
**17. int s=0; for(int i=1;i<=3;i++) s+=i; System.out.println(s);**

```
A. 9
B. 3
C. Does not compile
D. 6
```
**18. System.out.println("exception".substring(2,5));**

```
A. cept
B. excep
C. ep
D. cep
```
**19. StringBuilder sb=new StringBuilder("inheritance"); sb.delete(0,2);
System.out.println(sb);**

```
A.
B. inheritance
C. heritance
D. Does not compile
```
**20. System.out.println(7 + 1 + "x" + 7 + 1);**

```
A. 8x
B. 71x
C. 8x
D. x
```
**21. int[][] a={{1,1,1},{1,1,1},{1,1,1},{1}}; System.out.println(a.length+" "+a[3].length);**

```
A. 4 1
B. 4 3
C. 10 1
D. 1 4
```
**22. ArrayList<Integer> l=new ArrayList<>(Arrays.asList(100,200,300)); l.remove(1);
System.out.println(l); (imports assumed)**

```
A. Throws an exception
B. [100, 200, 300]
C. Does not compile
D. [100, 300]
```
**23. LocalDate d=LocalDate.of(2027,6,25); System.out.println(d.plusDays(3)); (imports
assumed)**

```
A. 2027-06-
B. 2027-06-
C. 2027-06-
D. Throws exception
```

**24. int x=3; switch(x){case 1:System.out.print("A"); case 2:System.out.print("B"); case
3:System.out.print("C"); break; default:System.out.print("D");}**

```
A. C
B. BC
C. D
D. ABC
```
**25. byte b=(byte)255; System.out.println(b);**

```
A. 127
B. 255
C. -
D. 0
```
**26. int x=10; System.out.println(x>10? "big" : "small");**

```
A. big
B. true
C. small
D. Does not compile
```
**27. Period p=Period.ofYears(3).ofMonths(0); System.out.println(p); (imports assumed)**

```
A. P3Y
B. P0M
C. P3Y0M
D. Does not compile
```
**28. System.out.println(010 + 0x8);**

```
A. 17
B. 16
C. 15
D. 18
```
**29. System.out.println(5 + 5 * 5);**

```
A. 50
B. 31
C. Does not compile
D. 30
```
**30. int s=0; for(int i=1;i<=10;i++) s+=i; System.out.println(s);**

```
A. 65
B. 45
C. 55
D. 100
```

## Dump-Style Set B - Q31 to Q60 in plan - Answer key

## and explanations

```
Q1 Q2 Q3 Q4 Q5 Q
```
1. **A** 2. **B** 3. **C** 4. **B** 5. **C** 6. **D**
7. **C** 8. **A** 9. **A** 10. **B** 11. **C** 12. **C**
13. **B** 14. **D** 15. **D** 16. **A** 17. **D** 18. **D**
19. **C** 20. **A** 21. **A** 22. **D** 23. **C** 24. **A**
25. **C** 26. **C** 27. **B** 28. **B** 29. **D** 30. **C**
    **1. A - 12** _[Phase 2 operators]_
    Multiplication first: 6 + 6 = 12.
    **2. B - 6** _[Phase 2 increment]_
    x++ yields 2 then x=3; ++x makes x=4 and yields 4; sum 6.
    **3. C - 21** _[Phase 2 loops]_
    Sum 1..6 = 21. Trace loop or use n(n+1)/2.
    **4. B - elop** _[Phase 3 String]_
    substring start inclusive (3), end exclusive (7) gives elop.
    **5. C - ocp8** _[Phase 3 StringBuilder]_
    delete(2,4) removes indexes 2 to 3, leaving ocp8.
    **6. D - 10x19** _[Phase 3 String]_
    Left to right: 1+9 numeric first, then String concatenation appends digits.
    **7. C - 2 4** _[Phase 3 arrays]_
    Outer length is number of rows; a[last].length is that row's length (ragged arrays allowed).
    **8. A - [15, 25]** _[Phase 3 ArrayList]_
    remove(0) with int removes index 0 (value 5), not value 0.
    **9. A - 2027-02-01** _[Phase 3 date/time]_
    plusDays returns new LocalDate 2027-02-01; original unchanged.
    **10. B - ABC** _[Phase 2 switch]_
    Enter at matching case/default, fall through until break.
    **11. C - -126** _[Phase 1 casting]_
    Narrowing to byte keeps low 8 bits; 130 becomes -126.
    **12. C - big** _[Phase 2 ternary]_
    Condition x>10 is true, so big branch chosen.
    **13. B - P6M** _[Phase 3 Period]_
    Static factory chaining does not accumulate; only last ofMonths counts. Use Period.of(y,m,0).
    **14. D - 30** _[Phase 1 literals]_
    017 is octal = 15; 0xF hex = 15; sum 30.
    **15. D - 18** _[Phase 2 operators]_
    Multiplication first: 2 + 16 = 18.
    **16. A - 20** _[Phase 2 increment]_
    x++ yields 9 then x=10; ++x makes x=11 and yields 11; sum 20.
    **17. D - 6** _[Phase 2 loops]_
    Sum 1..3 = 6. Trace loop or use n(n+1)/2.
    **18. D - cep** _[Phase 3 String]_
    substring start inclusive (2), end exclusive (5) gives cep.


**19. C - heritance** _[Phase 3 StringBuilder]_
delete(0,2) removes indexes 0 to 1, leaving heritance.
**20. A - 8x71** _[Phase 3 String]_
Left to right: 7+1 numeric first, then String concatenation appends digits.
**21. A - 4 1** _[Phase 3 arrays]_
Outer length is number of rows; a[last].length is that row's length (ragged arrays allowed).
**22. D - [100, 300]** _[Phase 3 ArrayList]_
remove(1) with int removes index 1 (value 200), not value 1.
**23. C - 2027-06-28** _[Phase 3 date/time]_
plusDays returns new LocalDate 2027-06-28; original unchanged.
**24. A - C** _[Phase 2 switch]_
Enter at matching case/default, fall through until break.
**25. C - -1** _[Phase 1 casting]_
Narrowing to byte keeps low 8 bits; 255 becomes -1.
**26. C - small** _[Phase 2 ternary]_
Condition x>10 is false, so small branch chosen.
**27. B - P0M** _[Phase 3 Period]_
Static factory chaining does not accumulate; only last ofMonths counts. Use Period.of(y,m,0).
**28. B - 16** _[Phase 1 literals]_
010 is octal = 8; 0x8 hex = 8; sum 16.
**29. D - 30** _[Phase 2 operators]_
Multiplication first: 5 + 25 = 30.
**30. C - 55** _[Phase 2 loops]_
Sum 1..10 = 55. Trace loop or use n(n+1)/2.

### Score interpretation and repair

###### Compare Set A vs Set B trap types. Repeated traps become Week 23-24 sprint topics.


## Rapid recall checklist after both sets

#### lCan you state, without looking: defaults, precedence groups, String/SB/ArrayList signatures, access

###### matrix, overload ladder, overriding rules, Throwable hierarchy?

#### lCan you trace, on paper: increment expressions, switch fall-through, nested loops with labels,

###### polymorphism dispatch, try-catch-finally with return?

#### lIf not, that item goes into Week 24 weak-area sprint, not into more random questions.


