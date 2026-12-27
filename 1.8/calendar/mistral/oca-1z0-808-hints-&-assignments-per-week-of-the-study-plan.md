# OCA 1Z0-808 — Hints & Assignments

This file follows the weekly calendar in the study plan. Each week has **Hints** (what to watch for) and an **Assignment** (labeled A1–A23, referenced in the calendar). Assignments are done on Fridays unless the calendar says otherwise.

---

## Phase 1 — Foundations (Weeks 1–8)

### Week 1 — Setup and Assessment Test
**Hints**
- Practice compiling from the command line at least once: `javac MyClass.java` then `java MyClass`. The exam expects you to know that a `public` class must be in a file with a matching name, and that `java` runs the class containing the right `main` signature: `public static void main(String[] args)`.
- The Assessment Test result is a baseline, not a judgment. Expect 40–60%. Record every wrong answer in your error log today.
- Do not skip the Introduction (pp. xxi–xxx): it explains how the exam words questions and how to use the book's online test bank.

**Assignment A0 (setup):** Create a folder `oca-practice` with one subfolder per book chapter. In `ch01`, create a class in a package (`package zoo;`), compile it, run it, then deliberately break it (wrong file name, missing `public`, import of a nonexistent class) and read each compiler message. Note in your error log what each message looks like.

### Week 2 — Chapter 1
**Hints**
- Scope trap: a local variable defined inside a loop or `if` block does not exist outside it; the same variable name reused in sibling blocks is fine.
- Default initialization applies only to instance/class variables. A local `int x;` used before assignment is a compile error, even though a field `int x;` would print `0`.
- Order of elements in a class is mostly free (the exam loves odd-but-legal orderings), except: package first, imports after package, methods cannot be declared inside other methods.

**Assignment A1:** Write a class `OrderOfInit` with a static initializer, an instance initializer, two fields, and a constructor, each printing a numbered line. Predict the output on paper first, then run. Repeat with a subclass extending it to see the full static-then-instance-then-constructor chain. Log any surprise.

### Week 3 — Chapter 2 part 1
**Hints**
- Memorize the promotion ladder: `byte → short → int → long → float → double`, with `char → int`. Any operation smaller than `int` is promoted to `int` first.
- `b += 1;` compiles even when `b` is a `byte` (hidden cast); `b = b + 1;` does not.
- `x++` returns the old value, `++x` the new one. On the exam they appear almost exclusively inside expressions or loop conditions.

**Assignment A2:** Write 10 tiny snippets using numeric promotion and increment operators, each with a written prediction of "compiles / does not compile / prints X". Run them all with `javac` and `java`. Examples to include: `byte b = 5; b = b * 2;`, `int x = 3; int y = x++ + ++x;`, `long l = 10; float f = l;`.

### Week 4 — Chapter 2 part 2
**Hints**
- `switch` values must be compile-time constants; the `switch` variable can be `String` or enum. `case` blocks without `break` fall through, and the exam's favorite trick is counting exactly what prints.
- `while(condition)` with a `;` after it is a legal empty loop; the exam uses this to make code "not do what it looks like".
- A `for` loop may omit all three sections (`for(;;)`); the two semicolons are mandatory. Variables declared in the `for` header die with the loop.

**Assignment A3:** Loop puzzles: write the classic triangle-of-stars nested loop, then trace on paper a labeled `break`/`continue` snippet with two nested loops. Predict output for 8 snippets from the chapter examples before running them. Then take a 20-question mixed quiz on operators/loops from Book 2 Ch4, timed 20 min.

### Week 5 — Chapter 3 part 1 (String, StringBuilder)
**Hints**
- Three immutability consequences the exam tests: (1) `s.method()` without assignment does nothing, (2) every "modified" String is a new object, (3) `StringBuilder` methods return `this`, so chaining mutates one object.
- Pool logic: equal literals share one pooled object (`==` true); anything computed at runtime or `new String(...)` is a distinct object. When in doubt on the exam, the safe statement is "literals compare equal with `==`, computed strings do not".
- Method signatures to know cold: `charAt, indexOf (4 forms), substring (2 forms), toLowerCase, toUpperCase, trim, replace, startsWith, endsWith, contains, split, isEmpty, length, equals, equalsIgnoreCase, concat, strip-like trim variants`; and for `StringBuilder`: `append, insert, delete, deleteCharAt, reverse, replace, charAt, indexOf, length, substring`.

**Assignment A4:** String pool lab: write snippets mixing literals, `+` concatenation of literals vs. variables, and `new String(...)`, and test each pair with `==` and `.equals()`. Predict before running. Also write one chained-`StringBuilder` example and one failed-chain example with `String` to see the difference in output.

### Week 6 — Chapter 3 part 2 (arrays, ArrayList)
**Hints**
- `int[] a; int a[];` are both legal declarations. `new int[3]` elements default to 0; `new int[]{1,2,3}` is the anonymous-array form used in method calls.
- `Arrays.sort` and `Arrays.binarySearch`: searching an unsorted array gives unpredictable results — the exam tests this exact statement, not a specific output.
- `ArrayList` only holds objects: primitives autobox. Know `add, remove (both overloads), set, get, size, indexOf, clear, isEmpty, contains` and that `remove(int)` vs `remove(Integer)` is decided by the argument's compile-time type.

**Assignment A5:** Build a small program that: creates an `int[]`, a `String[]` and a 2D array; sorts and binary-searches them; creates an `ArrayList<Integer>` with autoboxing, removes by index and by `Integer.valueOf`, and converts it to an array. First write the whole file, predict compile success for 5 variants (e.g., `List<int>`), then run.

### Week 7 — Chapter 3 part 3 (dates) and chapter close
**Hints**
- The immutable-date trap: `LocalDate.now().plusDays(2);` on its own is legal but useless; the result must be assigned. The exam loves asking "what does this print?" after a discarded call.
- `LocalDate` = year/month/day, `LocalTime` = time, `LocalDateTime` = both, `ZonedDateTime` adds a zone. `Period.of...` cannot be chained (`plus` returns a new `Period`); `Duration` is only for time.
- `DateTimeFormatter.ofPattern("MM/dd/yyyy")` for a `LocalDate` is fine; including time fields with a `LocalDate` throws at runtime. `format()` on the formatter or on the date both work.

**Assignment A6:** Date mini-lab: create a `LocalDate` for your birthday, add a `Period` of 6 months and 10 days, format it with a custom pattern, and try to parse a bad string to see `DateTimeParseException`. Write the one-page Ch3 cheat sheet at the end of this session (String rules, array rules, ArrayList rules, date rules).

### Week 8 — Checkpoint 1
**Hints**
- Do not move forward on topics you "recognize but can't produce". The exam tests production: given code, you must predict behavior. Redo the failed review questions of Ch1–Ch3 in full, not just the ones from last week.
- Your error log is now ~40+ entries. Group them by topic; the two biggest groups are your weak areas for Weeks 17–20.

**Assignment A7:** Console mini-project "Library dates": a program with a `String[]` of book titles, an `ArrayList<String>` available list, a loop menu (`while`/`switch`) to borrow/return books, and a due-date computed with `LocalDate.plusDays` and formatted. Compile, run, and push yourself to refactor: encapsulate the list behind methods (preview of Ch4).

---

## Phase 2 — OOP and methods (Weeks 9–15)

### Week 9 — Chapter 4 part 1
**Hints**
- Method signature = name + parameter list (types and order). Return type, access modifier and exceptions are never part of the signature for overloading purposes.
- Varargs: `void go(int... nums)` may be called with zero or more ints, must be the last parameter, and only one varargs per method.
- `protected` = subclass access + same package. From a different package you can only call inherited `protected` members on `this` or on a subclass-typed reference, not on a plain superclass instance.

**Assignment A8:** Access-modifier matrix: create two packages `a` and `b`. In `a`, a class with one `private`, one default, one `protected`, one `public` field and the same four methods. In `b`, a subclass and an unrelated class. Try every combination of access; write down which compile and which do not. Keep the resulting matrix in your cheat sheets.

### Week 10 — Chapter 4 part 2
**Hints**
- Default constructor is generated only if you write no constructor; if you write `Thing(int x)`, then `new Thing()` fails to compile.
- Initialization order inside one class: field initializers and instance initializer blocks in textual order, then the constructor body. Static version of the same runs once, at class load, before `main`-time use.
- Lambda syntax quirks the exam tests: `{ ... }` body requires `return`; omitting types for some parameters only does not compile; a single expression body needs no `return` and no semicolon.

**Assignment A9:** Write five lambdas: one zero-arg `Supplier`-style block, one `Predicate<String>` for non-empty, one `Consumer<Integer>` printing, one with a block body and explicit `return`, and one intentionally invalid (mixed typed/untyped params) — run it, read the compiler error, then fix it. Then write a loop replaced by a `Predicate` filter over an `ArrayList` of names.

### Week 11 — Checkpoint 2 + first full practice exam
**Hints**
- First timed 60-question exam: strictly 90 minutes. If a question takes over 2 minutes, flag it and move on; you need the points from the easy questions first.
- After grading, tag every error with a chapter number. A score of 60–70% at this stage is normal; your goal for the re-take in Week 22 is 90%+.

**Assignment A10:** Take the five questions you got wrong that you find most confusing. Rewrite each snippet from scratch, then write one sentence per option explaining why it is right or wrong. This "teach it back" step is where real retention happens.

### Week 12 — Chapter 5 part 1
**Hints**
- A constructor may call `this(...)` or `super(...)` — never both — and it must be the first statement. If the compiler sees no `super(...)` call, it inserts `super()` (which fails to compile if the parent has no no-arg constructor).
- Overriding rule summary: same signature, covariant return, access cannot be more restrictive, cannot throw new/broader checked exceptions. Marking it `final`, `private` or `static` stops overriding entirely (static = hiding).
- Hidden variable access: fields are resolved by reference type; only methods are polymorphic.

**Assignment A11:** Build `Animal → Mammal → Dog` with: a constructor chain printing a line each, an overridden `makeSound()` with a covariant return variant demo, a hidden static method, and a hidden field. Predict the printed result of `Animal a = new Dog(); a.makeSound(); a.staticGreet(); System.out.println(a.name);` on paper, then run and reconcile.

### Week 13 — Chapter 5 part 2
**Hints**
- Abstract classes: cannot be instantiated, can have constructors (called via `super`), can mix abstract and concrete methods, and a concrete subclass must implement all abstract methods.
- Interfaces: methods are `public abstract` by default; `default` methods give a body; `static` interface methods are not inherited by implementing classes. Fields are `public static final`.
- Diamond problem: two inherited default methods with the same signature force the class to override, otherwise the code does not compile.
- Casting: object vs reference. `Dog d = (Dog) new Animal();` compiles but throws at runtime; unrelated classes with no common hierarchy fail to compile (final classes + unrelated interfaces also fail to compile).

**Assignment A12:** Design `interface Swimmer` (with a `default` method), `interface Flyer`, an abstract `Bird` implementing both with a conflict override, and `Duck extends Bird` plus `Fish implements Swimmer`. Demonstrate polymorphism with a `List` of mixed references, one valid cast, one invalid cast caught as `ClassCastException`. 

### Week 14 — Checkpoint 3 (OOP)
**Hints**
- The exam's hardest questions are in this chapter: reference type decides which overloaded/hidden member is used; object type decides which override runs. Say that sentence to yourself on every such question.
- Write the comparison table "override vs overload vs hiding" until you can reproduce it from memory: rows for signature, return, access, exceptions, binding time, `static` allowed.

**Assignment A13:** From-scratch design task (no book): one abstract class `Employee` (abstract method `annualPay()`), interfaces `Taxable` and `Insured`, three concrete classes. In `main`, store them in an `ArrayList<Employee>`, loop with polymorphic calls, and perform one cast. Compile and run; then deliberately introduce a diamond-default conflict and note the exact compiler error.

### Week 15 — Chapter 6 (exceptions)
**Hints**
- Catch order: most specific first. `catch(IOException e)` after `catch(Exception e)` does not compile ("unreachable catch").
- `finally` always runs except on `System.exit` (or JVM crash); if both `catch` and `finally` return, the `finally` value wins.
- One-liners to memorize: `throw new RuntimeException("x")` vs `throws IOException` on the method; unchecked exceptions never need declaration; overriding methods may not add broader checked exceptions but may drop them or add unchecked ones.
- Common types: runtime (`NullPointerException, ArrayIndexOutOfBoundsException, ClassCastException, ArithmeticException, NumberFormatException, IllegalArgumentException, IllegalStateException`), checked (`IOException, Exception`), errors (`StackOverflowError, ExceptionInInitializerError, NoClassDefFoundError, OutOfMemoryError`).

**Assignment A14:** Ten snippets, each mixing try/catch/finally, return values, one re-thrown exception and one `System.exit` case. Write "prints / throws / does not compile" predictions for all ten before running. Then re-do every exception question from Book 2 Ch7 and log the differences.

---

## Phase 3 — Consolidation and mocks (Weeks 16–23)

### Week 16 — Full pass + full practice exam
**Hints**
- This is the first true simulation. Same start time of day as your real exam if you can. No phone, no notes, one sitting.
- Appendix B (pp. 353–366) is short and high-yield; read it the day before the mock so its advice (elimination, flagging, time budget) is fresh during the mock.

**Assignment A15:** Write ten original exam questions in the book's style (mix of "choose two", output prediction and "does not compile"). Write full explanations. Trade a set with a study partner or answer them yourself a week later — authoring questions is one of the strongest memorization techniques.

### Week 17 — Sprint: operators, loops, scope
**Hints**
- Re-derive, don't re-read: for each wrong question, write the rule it violates on paper ("compound assignment casts implicitly", "case values must be constants", ...).
- Time yourself per question: 90 seconds max, then flag.

**Assignment A16:** 25-question timed mixed quiz on operators, loops and scope (assemble from Book 2 Ch2/Ch3/Ch4 wrong-answer sets + flashcards). Target 80%. Log every miss with its rule.

### Week 18 — Sprint: core APIs
**Hints**
- Re-test pooling and immutability with fresh snippets; these are the two most repeated Ch3 themes on the real exam.
- Boxing edge cases to nail: unboxing `null`, the -128..127 `Integer` cache, `List.remove` overload selection.

**Assignment A17:** 30-question timed Core APIs quiz (Book 2 Ch3 + Ch6 wrong sets, plus 10 new self-made snippets). Target 85%. Update the Ch3 cheat sheet with anything new.

### Week 19 — Sprint: methods, encapsulation, lambdas
**Hints**
- Overloading priority drill: for `int` argument, order candidates `exact int → long/double (widening) → Integer (boxing) → int... (varargs)` and be able to name the winner instantly.
- Initialization-order drill: static block, instance block, field, constructor, in one class and across a superclass chain.

**Assignment A18:** 30-question timed quiz (Book 2 Ch5 wrong sets + 10 new overloading/constructor snippets). Target 85%.

### Week 20 — Sprint: OOP and exceptions
**Hints**
- For polymorphism questions, first mark every method call with R (resolved by reference type) or O (resolved by object type), then answer. It slows you down for two days and then makes you fast.
- Exception questions: check catch order, then `finally` behavior, then declaration rules — in that order.

**Assignment A19:** 30-question timed quiz (Book 2 Ch5/Ch6/Ch7 exception + OOP wrong sets). Then do a full error-log review session: every entry read aloud, rule restated.

### Week 21 — Mock cycle 1
**Hints**
- Two mocks in one week is deliberate: the second one, taken while the first is still uncomfortable, trains stamina and flagging discipline.
- After each mock, produce a one-page "top 10 mistakes" sheet. Keep it — it feeds Week 24.

**Assignment A20:** Teach-back sheet: one page, ten mistakes, each with (1) the trap, (2) the rule, (3) a 3-line code example. Written in your own words.

### Week 22 — Mock cycle 2
**Hints**
- Book 2 Ch7 re-take target: 90%+. If you memorize an answer instead of re-deriving it, mark it "memorized, not understood" and write a variant of the question.

**Assignment A21:** Speed drill: 30 questions in 30 minutes on your strongest topics. The point is not the score; it is building a reliable 1-minute-per-question rhythm for easy items so hard items get the remaining time.

### Week 23 — Mock cycle 3
**Hints**
- Third mock of the third-party provider. Expect fatigue; schedule it Monday morning and keep Tue/Wed for review only.
- Anything you get wrong in Week 23 becomes a "blocker card": one card per fact, reviewed daily in Week 24.

**Assignment A22:** Explain-aloud session: go through the whole error log and, for each entry, say the rule out loud and rewrite the snippet correctly. Cover the page, redo from memory, uncover, compare.

---

## Phase 4 — Taper and exam (Weeks 24–26)

### Week 24 — Final consolidation
**Hints**
- From here on, no new material. Only: Exam Essentials pages, cheat sheets, blocker cards, top-10 mistakes sheet.
- Reconfirm your exam appointment, ID requirements and (if online-proctored) the room/camera rules.

**Assignment A23:** Final 30-question mixed quiz assembled from your own Blocker cards + 10 random Book 2 questions. Target 90%+. If you miss it, do a targeted 1-hour review of only the missed rules — no general cramming.

### Weeks 25–26 — Taper and exam week
**Hints**
- Taper rules: maximum 45–60 minutes of study per day, no timed tests after Jun 17, nothing at all on Jun 25–27.
- Exam-day strategy recap: 80 questions / ~150 minutes; answer-then-flag on anything over 2 minutes; on "choose two/three" read the count first; expect 8–12 questions you cannot resolve and budget for them; use the review screen at the end for flagged items only.
- Results appear on CertView, usually within an hour or two, not at the test center.

**Assignment A24 (exam-day kit):** Write a one-page plan: wake-up time, route/logistics, what to bring (ID, appointment confirmation), the first-10-minutes routine (brain dump of your promotion rules and exception types onto the scratch material), and the time checkpoints (question 40 by minute 75, all first pass by minute 130, review 20 minutes).

---

## Habit checklist (every study day, 90–120 minutes)

1. 5 min: re-read yesterday's cheat-sheet section.
2. 50–60 min: new pages of Book 1 (or the scheduled practice set).
3. 20–30 min: type and run the chapter's code examples.
4. 10 min: error log + flashcards.
5. Friday: weekly quiz + error-log review + one-page summary of the week.