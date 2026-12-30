# OCA Java SE 8 (1Z0-808) 6-Month Study Plan

**Start:** Monday 28 December 2026 - **Exam target:** Monday 28 June 2027
**Schedule:** Monday to Friday (weekends free: only optional flashcards)
**Books used:**
- **SG** = *OCA: Oracle Certified Associate Java SE 8 Programmer I Study Guide, Exam 1Z0-808*, Boyarsky & Selikoff (Sybex/Wiley, 2015). Page numbers below are the printed book pages from its table of contents.
- **PT** = *OCA/OCP Java SE 8 Programmer Practice Tests*, Boyarsky & Selikoff (Sybex/Wiley). Referenced by chapter; page numbers are approximate, verify in your copy (text extraction of this PDF failed on our side, so page ranges could not be confirmed).

**Exam facts (verify on Oracle Education when booking):** 1Z0-808 has about 70 multiple-choice questions (some require multiple answers), 150 minutes, passing score 65%.

**How to use this plan**
1. Each day: read the pages, write and run the code examples, do the listed assignment.
2. Phase-end mock tests are in the "OCA Mock Tests" canvas; the 70-question final simulation is in the "OCA Final Mock Exam" canvas.
3. Daily hints and homework details are in the "OCA Hints & Assignments" canvas.
4. A score below 65% on a mock means you repeat that chapter's review questions before moving on.

## Phase overview and milestones

| Phase | Dates | Topic | Books | Mock test (milestone) |
| --- | --- | --- | --- | --- |
| 0. Diagnostic | 28 Dec 2026 - 1 Jan 2027 | Setup + Assessment Test | SG Introduction, Appendix B | Assessment Test (baseline) |
| 1. Building blocks | 4 - 15 Jan | SG Ch 1 Java Building Blocks | SG pp. 1-49; PT Ch 2, 3 | Mock 1: Fri 15 Jan |
| 2. Operators & statements | 18 - 29 Jan | SG Ch 2 | SG pp. 51-99; PT Ch 4, 6 | Mock 2: Fri 29 Jan |
| 3. Core Java APIs | 1 - 19 Feb | SG Ch 3 | SG pp. 101-163; PT Ch 5, 10 | Mock 3: Fri 19 Feb |
| 4. Methods & encapsulation | 22 Feb - 5 Mar | SG Ch 4 | SG pp. 165-231; PT Ch 7 | Mock 4: Fri 5 Mar |
| 5. Class design | 8 - 26 Mar | SG Ch 5 | SG pp. 233-297; PT Ch 8 | Mock 5: Fri 26 Mar |
| 6. Exceptions | 29 Mar - 5 Apr | SG Ch 6 | SG pp. 299-331; PT Ch 9 | Mock 6: Mon 5 Apr |
| 7. Consolidation | 6 - 23 Apr | Full PT book, Part I | PT Ch 2-10; SG App B | Mock 7: Fri 16 Apr, Mock 8: Tue 20 Apr |
| 8. Simulation | 26 Apr - 28 May | Full timed exams + weak areas | PT + 3rd-party mocks | Final Mock #1: Wed 12 May, Mock 9: Fri 28 May |
| 9. Final sprint | 31 May - 25 Jun | Review, exam essentials, rest | All summaries | Final Mock #2: Wed 9 Jun |
| EXAM | Mon 28 Jun 2027 | Book 1Z0-808 | - | - |

## Phase 0 - Diagnostic (Week 1: 28 Dec 2026 - 1 Jan 2027)

| Day | Date | Study plan |
| --- | --- | --- |
| Mon | 28 Dec | Read SG Introduction pp. xxi-xxv: exam objectives, how the exam works. Skim the full TOC of both books. |
| Tue | 29 Dec | SG Introduction pp. xxvi-xxx: finish objectives mapping; note which objectives you already know. |
| Wed | 30 Dec | Take the SG Assessment Test pp. xxxi-xxxiv, timed (20 questions, 30 minutes). |
| Thu | 31 Dec | Check answers; list your 3 weakest objectives. Read SG Appendix B "Studying for the Test" and "Creating a Study Plan" pp. 353-355. |
| Fri | 1 Jan | Install JDK 8 and an IDE; compile and run a first program with `javac` and `java`. Read PT Ch 1 "Getting Started". |

## Phase 1 - Java Building Blocks (Weeks 2-3: 4-15 Jan)

**SG Ch 1, pp. 1-49 (Review Questions pp. 42-47, answers p. 334). PT Ch 2 "Java Basics", PT Ch 3 "Java Data Types".**

| Day | Date | Study plan |
| --- | --- | --- |
| Mon | 4 Jan | Class structure, fields and methods, comments, classes vs. files, writing `main()` (SG pp. 2-9). |
| Tue | 5 Jan | Package declarations and imports, wildcards, redundant imports, naming conflicts, creating packages (SG pp. 9-16). |
| Wed | 6 Jan | Creating objects, constructors, reading/writing fields, instance initializer blocks, order of initialization (SG pp. 16-20). |
| Thu | 7 Jan | Object references vs. primitives; primitive types and ranges; key differences (SG pp. 20-25). |
| Fri | 8 Jan | Declaring and initializing variables; declaring multiple variables; identifiers (SG pp. 25-29). |
| Mon | 11 Jan | Default initialization of variables (local vs. instance/class) (SG pp. 29-31). |
| Tue | 12 Jan | Variable scope (SG pp. 31-34). |
| Wed | 13 Jan | Ordering elements in a class (SG pp. 34-36); garbage collection and `finalize()` (SG pp. 36-39); benefits of Java (SG pp. 39-40). |
| Thu | 14 Jan | Summary + Exam Essentials (SG pp. 40-41); take Review Questions pp. 42-47, timed 30 min. |
| Fri | 15 Jan | Check answers (SG p. 334); redo errors; **MOCK 1 (30 questions)**. |

## Phase 2 - Operators and Statements (Weeks 4-5: 18-29 Jan)

**SG Ch 2, pp. 51-99 (Review Questions pp. 94-97, answers p. 336). PT Ch 4 "Using Operators and Decision Constructs", PT Ch 6 "Using Loop Constructs".**

| Day | Date | Study plan |
| --- | --- | --- |
| Mon | 18 Jan | Binary arithmetic operators, numeric promotion (SG pp. 52-57). |
| Tue | 19 Jan | Unary operators, increment/decrement; assignment and compound assignment operators (SG pp. 57-63). |
| Wed | 20 Jan | Relational, logical (`&&`, `||`, `&`, `|`, `^`) and equality operators (SG pp. 63-66). |
| Thu | 21 Jan | `if-then` and `if-then-else` statements (SG pp. 66-72). |
| Fri | 22 Jan | `switch` statement (SG pp. 72-76); PT Ch 4 questions (do 20). |
| Mon | 25 Jan | `while` and `do-while` statements (SG pp. 76-80). |
| Tue | 26 Jan | `for` statement, all three sections, multiple declarations (SG pp. 80-86). |
| Wed | 27 Jan | Nested loops, optional labels, `break`, `continue` (SG pp. 86-92). |
| Thu | 28 Jan | Summary + Exam Essentials (SG p. 92); Review Questions pp. 94-97, timed 30 min. |
| Fri | 29 Jan | Check answers (SG p. 336); PT Ch 6 questions (do 20); **MOCK 2 (30 questions)**. |

## Phase 3 - Core Java APIs (Weeks 6-8: 1-19 Feb)

**SG Ch 3, pp. 101-163 (Review Questions pp. 153-158, answers p. 339). PT Ch 5 "Creating and Using Arrays", PT Ch 10 "Working with Selected Classes from the Java API". This is the biggest chapter: 3 weeks.**

| Day | Date | Study plan |
| --- | --- | --- |
| Mon | 1 Feb | Creating and manipulating Strings: concatenation, immutability (SG pp. 102-105). |
| Tue | 2 Feb | String pool, important String methods, method chaining (SG pp. 105-111). |
| Wed | 3 Feb | StringBuilder: creating, mutability, chaining, all methods (SG pp. 111-117). |
| Thu | 4 Feb | Understanding equality: `==` vs. `equals()` (SG pp. 117-119). |
| Fri | 5 Feb | Arrays of primitives and references; using arrays; sorting; searching (SG pp. 119-126). |
| Mon | 8 Feb | Varargs; multidimensional arrays (SG pp. 126-129). |
| Tue | 9 Feb | ArrayList: creating and using, all methods, `remove()` overloads (SG pp. 129-134). |
| Wed | 10 Feb | Wrapper classes, autoboxing, converting array/list, sorting (SG pp. 134-138). |
| Thu | 11 Feb | Dates and times: creating and manipulating `LocalDate`/`LocalTime`/`LocalDateTime` (SG pp. 138-145). |
| Fri | 12 Feb | Periods; formatting and parsing dates and times (SG pp. 145-151); PT Ch 10 questions (do 20). |
| Mon | 15 Feb | Summary + Exam Essentials (SG p. 152); Review Questions pp. 153-158, timed 40 min. |
| Tue | 16 Feb | Check answers (SG p. 339); redo every wrong question. |
| Wed | 17 Feb | PT Ch 5 "Creating and Using Arrays" questions (do 20). |
| Thu | 18 Feb | Code drills: write 10 tiny programs using String, StringBuilder, arrays, ArrayList, LocalDate. |
| Fri | 19 Feb | **MOCK 3 (30 questions)**. |

## Phase 4 - Methods and Encapsulation (Weeks 9-10: 22 Feb - 5 Mar)

**SG Ch 4, pp. 165-231 (Review Questions pp. 218-223, answers p. 342). PT Ch 7 "Working with Methods and Encapsulation".**

| Day | Date | Study plan |
| --- | --- | --- |
| Mon | 22 Feb | Designing methods: specifiers, return type, name, parameter list, varargs (SG pp. 166-173). |
| Tue | 23 Feb | Access modifiers: private, default (package private), protected, public (SG pp. 173-181). |
| Wed | 24 Feb | Static methods and fields, static vs. instance, static initialization, static imports (SG pp. 181-188). |
| Thu | 25 Feb | Passing data among methods; overloading methods and resolution order (SG pp. 188-196). |
| Fri | 26 Feb | Creating constructors: default constructor, overloading constructors (SG pp. 196-202). |
| Mon | 1 Mar | Final fields; order of initialization (SG pp. 202-205). |
| Tue | 2 Mar | Encapsulating data, immutable classes, JavaBeans naming (SG pp. 205-208). |
| Wed | 3 Mar | Writing simple lambdas: syntax, `Predicate` (SG pp. 208-215). |
| Thu | 4 Mar | Summary + Exam Essentials (SG p. 216); Review Questions pp. 218-223, timed 40 min. |
| Fri | 5 Mar | Check answers (SG p. 342); PT Ch 7 questions (do 20); **MOCK 4 (30 questions)**. |

## Phase 5 - Class Design (Weeks 11-13: 8 Mar - 26 Mar)

**SG Ch 5, pp. 233-297 (Review Questions pp. 291-296, answers p. 346). PT Ch 8 "Working with Inheritance".**

| Day | Date | Study plan |
| --- | --- | --- |
| Mon | 8 Mar | Class inheritance, extending a class, class access modifiers, creating Java objects (SG pp. 234-238). |
| Tue | 9 Mar | Defining constructors: `super()`, `this()`, order of constructor calls (SG pp. 238-244). |
| Wed | 10 Mar | Calling inherited class members with `super` (SG pp. 244-246). |
| Thu | 11 Mar | Inheriting methods: overriding rules, calling the overridden version (SG pp. 246-257). |
| Fri | 12 Mar | Hiding vs. inheriting variables (SG pp. 257-259). |
| Mon | 15 Mar | Abstract classes: defining, extending, abstract members (SG pp. 259-266). |
| Tue | 16 Mar | Interfaces: defining, implementing, inheriting interfaces (SG pp. 266-273). |
| Wed | 17 Mar | Interface variables; default interface methods (SG pp. 273-278). |
| Thu | 18 Mar | Static interface methods; multiple inheritance of interfaces and the diamond problem (SG pp. 278-279). |
| Fri | 19 Mar | Polymorphism: object vs. reference, casting objects (SG pp. 279-284). |
| Mon | 22 Mar | Virtual methods, polymorphic parameters, polymorphism and overriding (SG pp. 284-288). |
| Tue | 23 Mar | Summary + Exam Essentials (SG p. 289); Review Questions pp. 291-296, timed 40 min. |
| Wed | 24 Mar | Check answers (SG p. 346); PT Ch 8 questions (do 20). |
| Thu | 25 Mar | Code drills: build a small hierarchy (abstract class + 2 interfaces + 2 concrete classes), then predict output before running. |
| Fri | 26 Mar | **MOCK 5 (30 questions)**. |

## Phase 6 - Exceptions (Week 14: 29 Mar - 5 Apr)

**SG Ch 6, pp. 299-331 (Review Questions pp. 325-330, answers p. 349). PT Ch 9 "Handling Exceptions".**

| Day | Date | Study plan |
| --- | --- | --- |
| Mon | 29 Mar | Role of exceptions, exception types, throwing an exception (`throw` vs. `throws`) (SG pp. 300-305). |
| Tue | 30 Mar | `try` statement, `catch`, `finally`, order of blocks (SG pp. 305-309). |
| Wed | 31 Mar | Catching various types; throwing a second exception; multi-catch (SG pp. 309-313). |
| Thu | 1 Apr | Common runtime exceptions, checked exceptions, errors; calling methods that throw (SG pp. 313-321). |
| Fri | 2 Apr | Summary + Exam Essentials (SG p. 324); Review Questions pp. 325-330; check answers (SG p. 349); PT Ch 9 questions (do 20). |
| Mon | 5 Apr | **MOCK 6 (30 questions)** + review errors. |

## Phase 7 - Consolidation with the Practice Tests book (Weeks 15-17: 6-23 Apr)

**Goal: convert knowledge into speed. Work through PT Part I (OCA) chapters end to end; re-read SG Appendix B "Taking the Test" pp. 359-366.**

| Day | Date | Study plan |
| --- | --- | --- |
| Tue | 6 Apr | PT Ch 2 "Java Basics" + PT Ch 3 "Java Data Types" (all questions). Log every wrong answer by topic. |
| Wed | 7 Apr | PT Ch 4 "Operators and Decision Constructs" (all questions). |
| Thu | 8 Apr | PT Ch 5 "Creating and Using Arrays" + PT Ch 6 "Loop Constructs". |
| Fri | 9 Apr | PT Ch 7 "Methods and Encapsulation". |
| Mon | 12 Apr | PT Ch 8 "Working with Inheritance" + PT Ch 9 "Handling Exceptions". |
| Tue | 13 Apr | PT Ch 10 "Selected classes from the Java API". Read SG Appendix B "Taking the Test" pp. 359-366. |
| Wed | 14 Apr | Re-do ALL SG review questions for Ch 1-3 (pp. 42-47, 94-97, 153-158). |
| Thu | 15 Apr | Re-do ALL SG review questions for Ch 4-6 (pp. 218-223, 291-296, 325-330). |
| Fri | 16 Apr | **MOCK 7 (30 questions, mixed Ch 1-3)** + review. |
| Mon | 19 Apr | Review Mock 7 errors; flashcards for Ch 1-3 traps. |
| Tue | 20 Apr | **MOCK 8 (30 questions, mixed Ch 4-6)** + review. |
| Wed | 21 Apr | Review Mock 8 errors; flashcards for Ch 4-6 traps. |
| Thu | 22 Apr | Code drills on your weakest 2 objectives so far. |
| Fri | 23 Apr | Re-take any PT chapter where you scored under 70%. |

## Phase 8 - Simulation (Weeks 18-22: 26 Apr - 28 May)

**Goal: full timed exams under real conditions (70 questions, 150 minutes, 65% to pass) plus targeted repair of weak areas. Use the SG's 3 online practice exams, an Enthuware/Whizlabs bank, or any 3rd-party mock; alternates with the built-in mocks.**

| Day | Date | Study plan |
| --- | --- | --- |
| Mon-Tue | 26-27 Apr | Full simulation #1 (3rd-party). Score it, sort errors by objective. |
| Wed | 28 Apr | Review simulation #1: re-read SG sections for every wrong question. |
| Thu-Fri | 29-30 Apr | Drills + flashcards on your 3 weakest objectives. |
| Mon-Tue | 3-4 May | Full simulation #2 (3rd-party). Score and log. |
| Wed | 5 May | Review simulation #2; re-take the PT chapter with your lowest score. |
| Thu-Fri | 6-7 May | Drills: write one small program per weak topic and predict output on paper first. |
| Mon-Tue | 10-11 May | Review all SG "Exam Essentials" sections (pp. 41, 92, 152, 216, 289, 324). |
| Wed | 12 May | **FINAL MOCK #1 (70 questions, 150 minutes, exam conditions)**. |
| Thu-Fri | 13-14 May | Deep review of Final Mock #1; update your error log. |
| Mon-Tue | 17-18 May | Full simulation #3 (3rd-party). Score and log. |
| Wed | 19 May | Review simulation #3. |
| Thu-Fri | 20-21 May | Weak-area repair: re-read SG chapters of your 2 lowest objectives. |
| Mon-Tue | 24-25 May | Re-take every SG review question you ever got wrong. |
| Wed | 26 May | Flashcards: all "common errors" from the Best Practices canvas. |
| Thu-Fri | 27-28 May | **MOCK 9 (30 questions, mixed all chapters)** + review. |

## Phase 9 - Final sprint (Weeks 23-26: 31 May - 25 Jun)

**Goal: polish, confidence, and rest. No new material.**

| Day | Date | Study plan |
| --- | --- | --- |
| Mon-Wed | 31 May - 2 Jun | Re-read all 6 chapter summaries + Exam Essentials of SG. Check off every Oracle exam objective. |
| Thu-Fri | 3-4 Jun | Light drills: 15 mixed questions per day from the Question Bank canvas. |
| Mon-Tue | 7-8 Jun | Light review: your error log, flashcards. |
| Wed | 9 Jun | **FINAL MOCK #2 (70 questions, 150 minutes, exam conditions)** - must score 70%+ . |
| Thu-Fri | 10-11 Jun | Deep review of Final Mock #2. If under 70%, repeat Phase 8 pattern for one more week. |
| Mon-Tue | 14-15 Jun | Final cleanup: re-read "Best Practices, Notes & Common Errors" canvas top to bottom. |
| Wed-Thu | 16-17 Jun | Light mixed drills (20 questions/day) on remaining weak spots only. |
| Fri | 18 Jun | Book/confirm exam appointment for Mon 28 Jun. Review the exam booking checklist. |
| Mon-Tue | 21-22 Jun | Light flashcards; re-read SG Appendix B "Getting a Good Night's Rest" p. 366. |
| Wed | 23 Jun | Light: 15 mixed questions, stop after 1 hour. |
| Thu | 24 Jun | Very light: skim Exam Essentials only. Prepare ID, route, confirmation email. |
| Fri | 25 Jun | REST. No studying. |
| **Mon** | **28 Jun 2027** | **EXAM DAY: 1Z0-808, Java SE 8 Programmer I.** |

## Rules that make this plan work

1. **Never skip a mock.** The mock dates are the milestones that tell you whether to continue or repeat a phase.
2. **Error log.** Keep one running list: date, question, topic, why you got it wrong. Re-do the whole log every Friday of Phases 7-9.
3. **Timing discipline.** From Phase 7 on, always time yourself: the real exam gives you about 2 minutes per question.
4. **Code by hand.** For every drill, predict the output on paper before compiling. The exam asks "what is the result" hundreds of times.
5. **Weekend rule.** Weekends are off. If you miss a weekday, do not compress the weekend; shift the plan by one day instead.