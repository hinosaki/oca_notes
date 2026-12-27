# OCA Java SE 8 (1Z0-808) Study Plan

**Program:** 26 weeks, Monday to Friday (weekends free), starting Monday, December 28, 2026.
**Exam:** 1Z0-808 Oracle Certified Associate, Java SE 8 Programmer — target date **Monday, June 28, 2027** (book it on Pearson VUE early).

## Books used

| Label | Book | How it is used |
| --- | --- | --- |
| **Book 1** | *OCA: Oracle Certified Associate Java SE 8 Programmer I Study Guide, Exam 1Z0-808* — Boyarsky & Selikoff (Sybex) | Main theory. All page references below are from this book. |
| **Book 2** | *OCA/OCP Java SE 8 Programmer Practice Tests* — Selikoff & Boyarsky (Sybex) | Question drills. Referenced by chapter: Ch1 Getting Started, Ch2 Java Basics, Ch3 Java Data Types, Ch4 Operators and Statements, Ch5 Methods and Encapsulation, Ch6 Selected Java Classes, Ch7 OCA Practice Exam. |

## Book 1 map (chapters and pages)

| Chapter | Pages (read) | Review questions | Answers |
| --- | --- | --- | --- |
| Assessment Test | xxxi–xxxvi | — | xxxvii |
| Ch1 Java Building Blocks | 1–41 | 42–49 | App. A, 334–336 |
| Ch2 Operators and Statements | 51–93 | 94–99 | App. A, 336–338 |
| Ch3 Core Java APIs | 101–152 | 153–162 | App. A, 339–342 |
| Ch4 Methods and Encapsulation | 165–217 | 218–230 | App. A, 342–345 |
| Ch5 Class Design | 233–290 | 291–297 | App. A, 346–348 |
| Ch6 Exceptions | 299–324 | 325–331 | App. A, 349–351 |
| App. B Study Tips | 353–366 | — | — |

## Exam format (verify on Oracle's official exam page when booking)

- Roughly 80 multiple-choice questions in about 150 minutes; passing score around 65%. Oracle varies these over time, so check education.oracle.com before the exam.
- Many questions say "choose two" or "choose three" and include "does not compile" options.
- Partial credit does not exist: a "choose two" question is right only if both are right.

## Phase overview

| Phase | Weeks | Dates | Goal |
| --- | --- | --- | --- |
| 1. Foundations | W1–W8 | Dec 28 – Feb 19 | Setup, Assessment Test, Book 1 Ch1–Ch3 with drills |
| 2. OOP and methods | W9–W15 | Feb 22 – Apr 9 | Book 1 Ch4–Ch6 with drills |
| 3. Consolidation and mocks | W16–W23 | Apr 12 – Jun 4 | Full practice exams, weak-area sprints, error log |
| 4. Taper and exam | W24–W26 | Jun 7 – Jun 25 | Final review, rest, exam on Jun 28 |

## Weekly calendar (Monday–Friday)

### Week 1 — Kickoff and setup (Mon Dec 28 – Fri Jan 1)
- **Mon Dec 28:** Install JDK 8 and an editor/IDE; run a first `javac`/`java` compile from the command line. Create a CertView and Pearson VUE account. Read Book 1 Introduction, pp. xxi–xxx.
- **Tue Dec 29:** Take Book 1 Assessment Test, pp. xxxi–xxxvi (untimed). Score it and start your **error log** (a notebook or spreadsheet of every question you get wrong and why).
- **Wed Dec 30:** Book 1 Ch1, pp. 1–15: class structure, fields and methods, comments, classes vs. files, writing `main()`, package declarations and imports, wildcards, naming conflicts, creating a new package.
- **Thu Dec 31:** Book 1 Ch1, pp. 16–29: creating objects, constructors, reading/writing fields, instance initializer blocks, order of initialization, object references vs. primitives, primitive types, declaring/initializing variables, identifiers.
- **Fri Jan 1 (holiday):** Optional 30 min: flashcards on primitive types, identifiers and import rules.

### Week 2 — Finish Chapter 1 (Mon Jan 4 – Fri Jan 8)
- **Mon Jan 4:** Book 1 Ch1, pp. 29–41: default initialization of variables, variable scope, ordering elements in a class, garbage collection, `finalize()`, benefits of Java; Summary and Exam Essentials pp. 40–41.
- **Tue Jan 5:** Book 1 Ch1 Review Questions pp. 42–49, timed 20 minutes. Check answers in Appendix A pp. 334–336 and log every mistake.
- **Wed Jan 6:** Book 2 Ch2 "Java Basics": questions 1–20, then read the explanations.
- **Thu Jan 7:** Book 2 Ch2 questions 21–40 and Book 2 Ch3 "Java Data Types" questions on primitives, identifiers and scope.
- **Fri Jan 8:** Assignment A1 (see Hints & Assignments file). Update error log. Weekly self-quiz on Ch1.

### Week 3 — Chapter 2, part 1: operators (Mon Jan 11 – Fri Jan 15)
- **Mon Jan 11:** Book 1 pp. 51–59: Java operators, binary arithmetic operators, numeric promotion, unary operators, increment/decrement.
- **Tue Jan 12:** Book 1 pp. 59–65: assignment operators, compound assignment operators, relational operators, logical operators, equality operators.
- **Wed Jan 13:** Book 1 pp. 66–75: the `if-then` and `if-then-else` statements; start the `switch` statement.
- **Thu Jan 14:** Book 2 Ch4 "Operators and Statements": questions 1–20 with explanations.
- **Fri Jan 15:** Assignment A2. Error log. Flashcards: numeric promotion rules, compound assignment hidden casts, `++x` vs `x++`.

### Week 4 — Chapter 2, part 2: statements and loops (Mon Jan 18 – Fri Jan 22)
- **Mon Jan 18:** Book 1 pp. 75–80: finish `switch`, the `while` and `do-while` statements.
- **Tue Jan 19:** Book 1 pp. 80–86: the `for` statement, early and multiple loop terms.
- **Wed Jan 20:** Book 1 pp. 86–93: nested loops, optional labels, `break` and `continue`; Summary and Exam Essentials pp. 92–93.
- **Thu Jan 21:** Book 1 Review Questions pp. 94–99, timed 25 min + Appendix A pp. 336–338. Book 2 Ch4 questions 21–40.
- **Fri Jan 22:** Assignment A3 (loop puzzles). Redo wrong answers from this week.

### Week 5 — Chapter 3, part 1: String and StringBuilder (Mon Jan 25 – Fri Jan 29)
- **Mon Jan 25:** Book 1 pp. 101–110: creating and concatenating Strings, immutability, the String pool, important String methods, method chaining.
- **Tue Jan 26:** Book 1 pp. 110–118: the `StringBuilder` class, mutability and chaining, creating a StringBuilder, its important methods, `StringBuilder` vs. `StringBuffer`, understanding equality (`==` vs. `equals`).
- **Wed Jan 27:** Book 2 Ch6 "Selected Java Classes": String and StringBuilder questions.
- **Thu Jan 28:** Assignment A4 (String pool lab). Error log.
- **Fri Jan 29:** Flashcards on String methods (`charAt`, `indexOf`, `substring`, `trim`, `replace`, `split`, `toLowerCase`). Weekly quiz.

### Week 6 — Chapter 3, part 2: arrays and ArrayList (Mon Feb 1 – Fri Feb 5)
- **Mon Feb 1:** Book 1 pp. 119–128: creating arrays of primitives and of references, using arrays, sorting, searching, varargs, multidimensional arrays.
- **Tue Feb 2:** Book 1 pp. 129–138: creating and using `ArrayList`, wrapper classes, autoboxing, converting between array and List, sorting.
- **Wed Feb 3:** Book 2 Ch3 "Java Data Types": remaining questions (arrays, wrappers, autoboxing).
- **Thu Feb 4:** Book 2 Ch6 questions on arrays and ArrayList.
- **Fri Feb 5:** Assignment A5 (array and ArrayList drills). Redo wrong answers.

### Week 7 — Chapter 3, part 3: dates and times (Mon Feb 8 – Fri Feb 12)
- **Mon Feb 8:** Book 1 pp. 138–147: creating and manipulating dates and times, working with `Period`.
- **Tue Feb 9:** Book 1 pp. 147–152: formatting and parsing dates and times; Summary and Exam Essentials pp. 151–152.
- **Wed Feb 10:** Book 1 Review Questions pp. 153–162, timed 25 min + Appendix A pp. 339–342.
- **Thu Feb 11:** Book 2 Ch6 remaining questions (dates, `Period`, `DateTimeFormatter`).
- **Fri Feb 12:** Assignment A6 (date arithmetic mini-lab). Write your one-page Ch3 cheat sheet.

### Week 8 — Checkpoint week 1 (Mon Feb 15 – Fri Feb 19)
- **Mon Feb 15:** Re-read Exam Essentials of Ch1 and Ch2 (pp. 41, 92–93). Redo every wrong review question so far.
- **Tue Feb 16:** Timed mixed quiz: 40 questions from Book 2 Ch2–Ch4 (60 min).
- **Wed Feb 17:** Deep review of your error log; re-read the two weakest Book 1 sections.
- **Thu Feb 18:** Assignment A7 (mini console project combining primitives, loops, String, ArrayList, LocalDate).
- **Fri Feb 19:** From memory, write out: numeric promotion rules, String immutability rules, ArrayList default behaviors. Check against the book.

### Week 9 — Chapter 4, part 1: methods and modifiers (Mon Feb 22 – Fri Feb 26)
- **Mon Feb 22:** Book 1 pp. 165–177: designing methods, optional specifiers, return types, parameter lists, varargs, `private` and default (package-private) access.
- **Tue Feb 23:** Book 1 pp. 177–187: `protected` and `public` access, designing static methods and fields, static initialization, static imports.
- **Wed Feb 24:** Book 1 pp. 188–195: passing data among methods, overloading methods.
- **Thu Feb 25:** Book 2 Ch5 "Methods and Encapsulation": questions 1–20 with explanations.
- **Fri Feb 26:** Assignment A8 (access modifier matrix across packages). Error log. Weekly quiz.

### Week 10 — Chapter 4, part 2: constructors, encapsulation, lambdas (Mon Mar 1 – Fri Mar 5)
- **Mon Mar 1:** Book 1 pp. 196–204: creating constructors, the default constructor, overloading constructors, final fields, order of initialization.
- **Tue Mar 2:** Book 1 pp. 205–217: encapsulating data, creating immutable classes, writing simple lambdas, lambda syntax, predicates; Summary and Exam Essentials pp. 215–216.
- **Wed Mar 3:** Book 1 Review Questions pp. 218–230, in two timed blocks + Appendix A pp. 342–345.
- **Thu Mar 4:** Book 2 Ch5 questions 21–40, plus lambda and `Predicate` extras.
- **Fri Mar 5:** Assignment A9 (write five lambdas and `Predicate` filters). Weekly quiz.

### Week 11 — Checkpoint week 2 + full OCA practice exam (Mon Mar 8 – Fri Mar 12)
- **Mon Mar 8:** Re-read Exam Essentials of Ch3 and Ch4 (pp. 152, 215–216). Error-log sweep.
- **Tue Mar 9:** Book 2 Ch7 "OCA Practice Exam": questions 1–30, timed 40 min.
- **Wed Mar 10:** Review answers 1–30 with explanations; log errors.
- **Thu Mar 11:** Book 2 Ch7 questions 31–60, timed 40 min.
- **Fri Mar 12:** Deep review of answers 31–60. Assignment A10 (rewrite five failed questions and explain each option).

### Week 12 — Chapter 5, part 1: inheritance and constructors (Mon Mar 15 – Fri Mar 19)
- **Mon Mar 15:** Book 1 pp. 233–243: introducing class inheritance, extending a class, class access modifiers, creating Java objects, defining constructors.
- **Tue Mar 16:** Book 1 pp. 243–252: calling inherited class members, `super()` and `this()`, constructor chaining, calling constructors.
- **Wed Mar 17:** Book 1 pp. 252–258: inheriting methods (overriding, generic/overloaded methods, generic and overridden variables hiding).
- **Thu Mar 18:** Redo the inheritance-related wrong questions from Book 2 Ch7.
- **Fri Mar 19:** Assignment A11 (inheritance chain with `super`/`this`). Error log. Weekly quiz.

### Week 13 — Chapter 5, part 2: abstract classes, interfaces, polymorphism (Mon Mar 22 – Fri Mar 26)
- **Mon Mar 22:** Book 1 pp. 259–265: creating abstract classes, defining an abstract class, creating and extending concrete classes.
- **Tue Mar 23:** Book 1 pp. 266–278: implementing interfaces, defining and inheriting interfaces, interface variables, default and static interface methods.
- **Wed Mar 24:** Book 1 pp. 279–290: understanding polymorphism, object vs. reference, casting objects, virtual methods, polymorphic parameters, polymorphism and method overriding; Summary and Exam Essentials pp. 288–289.
- **Thu Mar 25:** Book 1 Review Questions pp. 291–297, timed 25 min + Appendix A pp. 346–348.
- **Fri Mar 26:** Assignment A12 (interface + default method + polymorphism demo). Redo wrong answers.

### Week 14 — Checkpoint week 3: OOP (Mon Mar 29 – Fri Apr 2)
- **Mon Mar 29:** Re-read Ch5 Exam Essentials (pp. 288–289). Error-log sweep. Flashcards on override rules.
- **Tue Mar 30:** Timed mixed quiz: 30 questions on inheritance, interfaces and polymorphism (Book 2 Ch5 + Ch7 redo set).
- **Wed Mar 31:** From memory, write the "override vs. overload vs. hide" comparison; check against Book 1 pp. 246–258.
- **Thu Apr 1:** Assignment A13 (design a small class hierarchy: one abstract class, two interfaces, three concrete classes).
- **Fri Apr 2:** Month-end checkpoint: 20-question mixed self-quiz; review all cheat sheets.

### Week 15 — Chapter 6: exceptions (Mon Apr 5 – Fri Apr 9)
- **Mon Apr 5 (Easter Monday, light day):** Skim Book 1 pp. 299–308: understanding exceptions, exception types, throwing an exception, the `try` statement.
- **Tue Apr 6:** Book 1 pp. 305–313: adding a `finally` block, catching various types of exceptions, throwing a second exception.
- **Wed Apr 7:** Book 1 pp. 313–323: recognizing common exception types (runtime, checked, errors), calling methods that throw, printing an exception; Summary and Exam Essentials pp. 323–324.
- **Thu Apr 8:** Book 1 Review Questions pp. 325–331, timed 20 min + Appendix A pp. 349–351.
- **Fri Apr 9:** Assignment A14 (predict the output of 10 exception snippets). Redo Book 2 Ch7 exception questions.

### Week 16 — Full-book pass and full practice exam (Mon Apr 12 – Fri Apr 16)
- **Mon Apr 12:** Read Appendix B Study Tips, pp. 353–366 (creating a study plan, taking the test, process of elimination, optimizing time).
- **Tue Apr 13:** Book 2 Ch7 full 60-question exam, timed 90 minutes, no interruptions.
- **Wed Apr 14:** Review all 60 answers with explanations; log errors; map each error to a chapter.
- **Thu Apr 15:** Re-read the three weakest Book 1 sections identified by the mock.
- **Fri Apr 16:** Assignment A15 (write ten original exam questions with answers and explanations).

### Week 17 — Weak-area sprint 1: operators, loops, scope (Mon Apr 19 – Fri Apr 23)
- **Mon Apr 19:** Re-do all Ch2 review questions + Book 2 Ch4, timed 30 min.
- **Tue Apr 20:** Code drills: 15 loop/switch output-prediction snippets.
- **Wed Apr 21:** Re-read Book 1 pp. 52–66 and 76–93 as needed; update cheat sheet.
- **Thu Apr 22:** Assignment A16 (25-question mixed quiz: operators, loops, scope).
- **Fri Apr 23:** Error-log review; 10-question quiz.

### Week 18 — Weak-area sprint 2: core APIs (Mon Apr 26 – Fri Apr 30)
- **Mon Apr 26:** Re-do all Ch3 review questions, timed 25 min.
- **Tue Apr 27:** String/StringBuilder drills: 15 snippets on pooling, immutability and chaining.
- **Wed Apr 28:** Arrays, ArrayList and wrapper drills: boxing edge cases (`==`, unboxing `null`).
- **Thu Apr 29:** Date/`Period`/`DateTimeFormatter` drills.
- **Fri Apr 30:** Assignment A17 (30-question timed Core APIs quiz).

### Week 19 — Weak-area sprint 3: methods, encapsulation, lambdas (Mon May 3 – Fri May 7)
- **Mon May 3:** Re-do all Ch4 review questions, timed 30 min.
- **Tue May 4:** Overloading puzzles: widening vs. boxing vs. varargs priority.
- **Wed May 5:** Constructors and order-of-initialization drills.
- **Thu May 6:** Lambda and `Predicate` syntax drills.
- **Fri May 7:** Assignment A18 (30-question timed quiz).

### Week 20 — Weak-area sprint 4: OOP and exceptions (Mon May 10 – Fri May 14)
- **Mon May 10:** Re-do all Ch5 review questions, timed 25 min.
- **Tue May 11:** Polymorphism and casting drills; trace virtual method calls on paper.
- **Wed May 12:** Interface rules drills: default methods, the diamond rule, static methods.
- **Thu May 13:** Exception drills: catch order, `finally`, subclass throws rules.
- **Fri May 14:** Assignment A19 (30-question timed quiz + full error-log review).

### Week 21 — Mock exam cycle 1 (Mon May 17 – Fri May 21)
- **Mon May 17:** Book 2 Ch7 full timed mock, 90 min.
- **Tue May 18:** Full review; log errors; map to chapters.
- **Wed May 19:** Third-party mock 1 (Enthuware or Whizlabs standard test), timed 90 min.
- **Thu May 20:** Review; re-read the weak sections it reveals.
- **Fri May 21:** Assignment A20 (one-page "teach-back" explanation of your ten most common mistakes).

### Week 22 — Mock exam cycle 2 (Mon May 24 – Fri May 28)
- **Mon May 24:** Third-party mock 2, timed 90 min.
- **Tue May 25:** Review and targeted re-reading.
- **Wed May 26:** Book 2 Ch7 re-take (target: 90% or better).
- **Thu May 27:** Review wrong answers; flashcard blitz on logged traps.
- **Fri May 28:** Assignment A21 (speed drill: 30 questions in 30 minutes on your strongest topics).

### Week 23 — Mock exam cycle 3 (Mon May 31 – Fri Jun 4)
- **Mon May 31:** Third-party mock 3, timed 90 min.
- **Tue Jun 1:** Review; re-read weak pages (note: Jun 2 is a public holiday in Italy).
- **Wed Jun 2 (holiday):** Optional light review only.
- **Thu Jun 3:** Mixed 40-question quiz from all Book 2 chapters, timed 50 min; review.
- **Fri Jun 4:** Assignment A22 (explain each error-log entry aloud; rewrite the code snippets correctly).

### Week 24 — Final consolidation (Mon Jun 7 – Fri Jun 11)
- **Mon Jun 7:** Re-read all six Exam Essentials pages: pp. 41, 92–93, 152, 215–216, 288–289, 323–324.
- **Tue Jun 8:** Timed mixed mock (any remaining third-party test).
- **Wed Jun 9:** Review; re-read the two weakest sections one final time.
- **Thu Jun 10:** Assignment A23 (final 30-question mixed quiz, target 90% or better).
- **Fri Jun 11:** Light review; confirm exam logistics and appointment details.

### Week 25 — Taper week (Mon Jun 14 – Fri Jun 18)
- **Mon Jun 14:** Cheat-sheet review + flashcards only (45 min).
- **Tue Jun 15:** One 30-question set, untimed, confidence-focused.
- **Wed Jun 16:** Final read-through of your error log.
- **Thu Jun 17:** 20-question quick quiz on your single weakest topic.
- **Fri Jun 18:** Rest. No heavy study.

### Week 26 — Exam week (Mon Jun 21 – Fri Jun 25, exam Mon Jun 28)
- **Mon Jun 21:** Super-light: read your own cheat sheets (30–45 min).
- **Tue Jun 22:** Ten easy questions, untimed.
- **Wed Jun 23:** Skim Appendix B pp. 359–366 once more (taking the test, process of elimination, time optimization).
- **Thu Jun 24:** Prepare exam-day kit: passport/ID, appointment confirmation, route to the test center or online-proctor setup. No study.
- **Fri Jun 25:** Full rest. Sleep early.
- **Sat/Sun Jun 26–27:** No code. Light walk, normal routine.
- **Mon Jun 28, 2027: EXAM DAY.** Arrive 30 minutes early. 80 questions, ~150 minutes: about 1.8 minutes per question. Flag hard questions and return to them.

## Best practices and study notes

1. **Type every example yourself.** Do not read code samples; type, compile and run them. Errors you make while compiling are exactly the errors the exam asks about.
2. **Keep an error log from day one.** Every wrong answer goes in with: the topic, the page, why the right answer is right and why your choice was wrong. Reread it every Friday. This is the single highest-value habit for this exam.
3. **Study the topic, not the question bank.** The books' own advice: the exam questions are not repeated from any book or dump; you pass by understanding, not memorizing.
4. **Read the answers first on "choose two" questions.** Know how many answers you need before reading the options; it changes how you judge each option.
5. **Treat "does not compile" as a candidate answer.** Scan the code for compile issues (missing semicolons, invalid modifiers, unreachable code, wrong imports) before evaluating runtime behavior.
6. **Simulate exam conditions weekly.** From Week 11 on, at least one timed block per week. Never do timed practice with the book open.
7. **Cheat sheets.** Keep one page per chapter with the rules you keep forgetting. Final review in Weeks 24–26 uses only these pages and your error log.
8. **Spaced repetition.** Re-do wrong questions 3 days later, then a week later, then before each mock. Use Anki or paper flashcards for method signatures and traps.
9. **Do not let a plateau stop you.** Weeks 17–20 exist because everyone has weak areas; use your error log, not a feeling, to pick them.
10. **Protect the taper.** Weeks 25–26 are deliberately light. Cramming in the last 48 hours costs more points than it adds.
11. **Know the exam mechanics.** Score arrives on CertView (certview.oracle.com), not at the test center. Results usually appear within an hour or two.
12. **Verify current facts before booking.** Oracle changes question counts, duration, passing score and price; check the official 1Z0-808 exam page on education.oracle.com.

## Common errors and traps (review before every mock)

**Chapter 1 traps**
- Local variables are not default-initialized; using one before assignment is a compile error. Instance and class variables are defaulted (`0`, `false`, `null`).
- Only primitive literals have defaults on the exam's reasoning; watch `long value = 10;` vs `long value = 10_000_000_000;` (int literal too big).
- Identifiers: cannot start with a digit, cannot be a reserved word; `$` and `_` are legal.
- Garbage collection: an object is eligible when no live reference reaches it; `finalize()` runs at most once (deprecated concept, still on the exam).
- Order of initialization: fields and instance initializer blocks in textual order, then the constructor; static blocks run once at class load, before anything else.

**Chapter 2 traps**
- `byte + byte` promotes to `int`; assigning back needs a cast. Compound assignment (`b += 1`) hides the cast and compiles.
- `x++` returns the old value; `++x` returns the new one. Watch them inside expressions.
- `switch` works on `int`, `byte`, `short`, `char`, their wrappers, `String` and enums. Not on `long`, `float`, `double` or `boolean`. Missing `break` falls through.
- A `for` loop's update section runs after each iteration; multiple sections are separated by commas; infinite `for(;;)` is legal.
- `do-while` always runs the body once; a semicolon after `while(...)` or `if(...)` creates an empty statement.

**Chapter 3 traps**
- Strings are immutable: `s.concat("x");` discards the result unless assigned.
- The String pool: literals and compile-time constants are pooled, so `==` can be true for equal-looking strings; `new String(...)` is a new object. Use `equals()`.
- `substring(2, 5)` returns indexes 2,3,4 (end exclusive); `charAt` on an empty string throws; `indexOf` returns -1 when absent.
- `ArrayList.remove(int)` removes by index; `remove(Integer)` removes by object. With a `List<Integer>`, `remove(1)` removes index 1, not the value 1.
- Autoboxing: `Integer a = null; int b = a;` throws `NullPointerException`; boxed `Integer == Integer` compares references except for the -128..127 cache.
- `Arrays.binarySearch` gives undefined results on an unsorted array.
- `LocalDate`/`LocalTime`/`LocalDateTime` are immutable: `date.plusDays(1);` alone changes nothing. `LocalDate` has no time fields; passing time to `DateTimeFormatter` for a `LocalDate` throws.
- `Period` is date-based (years/months/days), `Duration` is time-based; `Period.ofDays(1).plus(Period.ofMonths(1))` is fine, mixing with `Duration` is not.

**Chapter 4 traps**
- The default constructor exists only when the class defines no constructor at all.
- `this()` and `super()` must be the first statement of a constructor; you cannot have both.
- Overloading resolution order: exact match, then widening primitives, then autoboxing, then varargs. Widening beats boxing: `go(long)` wins over `go(Integer)` for an `int`.
- Java is pass-by-value; reassigning a parameter inside a method does not affect the caller, but mutating the object the parameter points to does.
- `protected` access from another package is allowed only through inheritance (via `this` or a subclass instance).
- Lambdas: parameter types are all-or-nothing (no mix of typed and untyped); a lambda body with braces needs an explicit `return`; `Predicate.test()` is the method to call.
- Static methods and static initializer blocks cannot use instance variables or `this`.

**Chapter 5 traps**
- Overriding requires the same signature and a covariant return; you cannot reduce visibility, but you can widen it; new unchecked exceptions are fine, new broader checked ones are not.
- Overloaded methods are chosen at compile time using the reference type; overridden methods are chosen at runtime using the object type.
- Hiding: `static` methods and variables are resolved by reference type, not object type; overriding them does not give polymorphism.
- A concrete class must implement all abstract methods or be declared abstract.
- Interface fields are implicitly `public static final`; interface methods are implicitly `public abstract` unless `default` or `static`.
- If a class inherits two default methods with the same signature, it must override one, or it does not compile.
- Casting: an incompatible cast to an unrelated class does not compile; a cast between an unrelated interface and a final class does not compile; otherwise it compiles and may throw `ClassCastException` at runtime.

**Chapter 6 traps**
- Subclass exceptions must be caught before their parents; `catch(Exception)` before `catch(IOException)` does not compile.
- `finally` runs even after `return` in `try` or `catch` (but not after `System.exit`); a `return` in `finally` swallows exceptions and results.
- A `try` block needs either `catch` or `finally` (or both); `try` with `finally` is legal.
- Unchecked exceptions extend `RuntimeException`; checked exceptions must be declared or handled; `Error` and `RuntimeException` do not require handling.
- Know the common types cold: `ArrayIndexOutOfBoundsException`, `NullPointerException`, `ClassCastException`, `ArithmeticException` (integer divide by zero only), `NumberFormatException`, `IllegalArgumentException`, `IllegalStateException`; errors: `StackOverflowError`, `ExceptionInInitializerError`, `NoClassDefFoundError`, `OutOfMemoryError`.
- When a `finally` block itself throws, the original exception is lost.

## Reference sites to pass the exam

- **Oracle official exam page (1Z0-808):** education.oracle.com — objectives, current duration, price, passing score. Book through **Pearson VUE**.
- **Oracle CertView:** certview.oracle.com — your results and certificate.
- **Selikoff & Boyarsky official book pages and errata:** selikoff.net — free errata for both books and exam updates blog.
- **CodeRanch OCA forum:** coderanch.com — the authors moderate here; ask questions about anything you do not understand.
- **Enthuware ( enthuware.com , "JA+ V8" mock exams):** widely considered the closest to the real exam's difficulty; use from Week 21.
- **Whizlabs (whizlabs.com) OCA JP 8 practice tests:** alternative mock provider for cycles 2–3.
- **Oracle Java Tutorials:** docs.oracle.com/javase/tutorial — free, official explanations of any topic you want a second view on.
- **Baeldung (baeldung.com):** practical articles on String, dates, lambdas and exceptions for deeper understanding.
- **Anki (apps.ankiweb.net):** flashcard tool for spaced repetition of traps and method signatures.
- **Study Guide's online environment:** the Wiley/Sybex online test bank that comes with Book 1 (3 practice exams + 200+ flashcards) — register it in Week 1 and use it in Weeks 16–24.