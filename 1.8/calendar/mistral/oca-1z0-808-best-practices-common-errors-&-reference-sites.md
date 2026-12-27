# OCA SE 8 Exam: Best Practices, Notes, Common Errors and Resources

## 1. Study best practices

1. **Predict before you run.** Every code example: write your predicted output on paper, then compile. The difference IS your study material.
2. **Error log.** One running file: date / question / topic / the exact rule you missed. Reviewing your own errors is the highest-yield activity in the last 2 months.
3. **Learn Java by the exam's rules, not real-world habits.** The exam tests compilation semantics, not good design. e.g. you must know that `long l = 10; int i = l;` does not compile even though it "would work in real life".
4. **Memorize the small tables.** Primitive sizes/ranges, default values, access-modifier visibility matrix, allowed switch types, exception hierarchy. These earn "free" points.
5. **Time every mock from Phase 2 on.** Real pace: about 2 minutes per question.
6. **Use both books differently:** SG to learn, PT book to test. Never read the SG passively; do its Review Questions.
7. **Spaced repetition:** flashcards on Fridays for the trap list below (Anki or paper).
8. **Simulate, don't cram.** From April, one full 70-question timed exam per week beats hours of re-reading.

## 2. Common errors and traps by topic (the classic "gotchas")

### Java basics (SG Ch 1)
- Wrong filename for a `public` class; more than one `public` class per file.
- Using a local variable before assignment (compile error) vs. relying on field defaults.
- Forgetting that instance initializer blocks run in text order mixed with field assignments, before the constructor.
- Assuming you can call `System.gc()` and have GC run; GC questions ask about *eligibility*, not collection.
- Identifier mistakes: starting with a digit, reserved words, `_` alone.
- `main()` variants: `static` missing compiles but throws runtime error; `String... args` is fine.

### Operators and statements (SG Ch 2)
- Post vs. pre increment order in an expression.
- Numeric promotion destroying `byte`/`short`/`char` in arithmetic.
- Compound assignment `+=` silently casting (compiles when the explicit form does not).
- Ternary with mixed numeric types promotes (int vs double gives double).
- `&&`/`||` short-circuit skipping side effects; `&`/`|` do not.
- `switch` on `long`/`boolean`/`float` (never allowed); missing `break` fallthrough; non-constant case labels.
- Unreachable code after `while(false)` or a `return` (compile error, not a warning).
- Off-by-one and scope errors in `for` loops; using the loop variable after the loop.

### Core APIs (SG Ch 3)
- Believing `String` methods modify the string.
- `==` on Strings (pool vs `new`).
- `substring` end index inclusive vs exclusive; negative `indexOf`.
- `StringBuilder.reverse()`, `insert()`, `deleteCharAt()` - methods that exist there but NOT on `String`.
- `Arrays.binarySearch` on an unsorted array (undefined result).
- `ArrayList.remove(int)` vs `remove(Object)` with autoboxing; `List<Integer>.remove(1)` removes index 1.
- Wrapper caches (`Integer` -128..127) and `==`; unboxing `null` -> NPE.
- Forgetting `java.time` types are immutable and created with factory methods (`of`, `now`, `parse`), not constructors.
- `Period.between` and months/days; pattern letters `M` vs `m`, `h` vs `H` in `DateTimeFormatter`.

### Methods and encapsulation (SG Ch 4)
- Varargs in a non-final position or more than one varargs parameter (compile error).
- Overload resolution: `int` exact beats `long` widening beats `Integer` boxing beats varargs.
- `static` method referencing instance members directly; `this` in static context.
- Forgetting the default constructor disappears when you define any constructor.
- `this(...)`/`super(...)` not on the first line, or both in one constructor.
- JavaBeans: boolean getter is `isX()`, not `getX()`.
- Passing an object reference to a method and expecting reassignment inside to affect the caller.

### Class design (SG Ch 5)
- Output-order questions with constructor chaining (`super()` first, parent body before child body).
- Believing fields are polymorphic (they are not; reference type decides).
- Overriding with reduced visibility, different return type (non-covariant), or a broader checked exception.
- `static` methods "overridden" (they are hidden; reference type decides).
- `abstract` + `final`/`private`/`static` (never compiles); forgetting to implement an abstract method in a concrete subclass.
- Interface member access: forgetting everything is `public`; interface fields are constants; `default`/`static` interface method rules; the diamond conflict requiring an override.
- Downcasting without `instanceof` -> ClassCastException; casting unrelated types -> compile error.

### Exceptions (SG Ch 6)
- Catching a superclass before a subclass (compile error).
- `try` with neither `catch` nor `finally`.
- Assuming `finally` is skipped after `return` (it is not) or after an exception (it is not); it IS skipped by `System.exit`.
- `return` inside `finally` overriding the try/catch return value.
- Declaring `throws` for unchecked exceptions unnecessarily vs failing to declare checked ones.
- `throw new Exception` vs `throw new RuntimeException("msg")`; which exceptions the JVM throws vs the program throws.
- Multi-catch with related types; reassigning the multi-catch parameter (it is final).

## 3. Exam-day strategy

1. **Two-pass method.** First pass: answer everything you can in under 90 seconds, flag the rest. Second pass: come back with remaining time.
2. **Read the stem keywords:** "Which two..." (must pick exactly 2), "What is the result?" vs "Does the code compile?" vs "What is the outcome?". Options often include "Compilation fails" and "An exception is thrown at runtime".
3. **When you see `void` return type used in an expression, or a missing semicolon, look for "does not compile".**
4. **No penalty for guessing:** never leave a blank.
5. **Change an answer only with a concrete reason** (found a compile error, misread the stem).
6. **Use the provided scrap paper/whiteboard** to trace variables: `x = ...`, line by line.
7. Bring required ID; arrive 30 minutes early for test centers, or do the Pearson VUE OnVUE system test the day before if online.

## 4. Reference sites to pass the exam

- **Oracle - official exam page 1Z0-808** (objectives, booking, pricing): https://education.oracle.com/java-se-8-programmer-i/pexam_1Z0-808
- **Oracle Java Tutorials** (free, official, for API topics): https://docs.oracle.com/javase/tutorial/
- **Enthuware - 1Z0-808 mock exams** (the most recommended paid question bank; realistic difficulty): https://enthuware.com/index.php/mock-exams/oracle-certified-associate/oca-java-8
- **Whizlabs - free OCAJP 8 sample questions + paid course**: https://www.whizlabs.com/blog/oracle-certified-associate-java-se-8-programmer/
- **CodeRanch OCA forum** (free help, book authors answer questions): https://coderanch.com/f/24/java
- **Selikoff.net** (Jeanne Boyarsky & Scott Selikoff's site: errata, free bonus material for the Sybex books): https://www.selikoff.net/oca-8/
- **Wiley/Sybex online test bank** (the 3 practice exams and flashcards included with the Study Guide): https://sybextestbanks.wiley.com/
- **MyExamCloud - free OCAJP 8 mock exam (30 questions)**: https://www.myexamcloud.com/onlineexam/ocajp-8-1z0-808-practice-mock-exam.course
- **javinpaul's list of 7 free 1Z0-808/809 practice resources**: https://medium.com/javarevisited/7-free-java-8-certification-practice-questions-and-mock-tests-to-crack-1z0-808-and-1z0-809-exam-fa4be2c85d34
- **Udemy - Java Certification OCA (1Z0-808) Exam Simulation** (6 timed tests, 424 questions, paid): https://www.udemy.com/course/java-oca/
- **ExamTopics - 1Z0-808 community question discussions** (free; quality varies, verify answers in comments): https://www.examtopics.com/exams/oracle/1z0-808/
- **Baeldung** (deep dives on String, ArrayList, java.time when a chapter topic is unclear): https://www.baeldung.com/

*Note on "dumps":* real exam dumps circulate on free sites, but they violate Oracle's exam security policy and their answers are frequently wrong. The Question Bank canvas in this workspace contains 60+ original questions written in the real exam's style and covering every objective, which trains the same skills legitimately.

## 5. Final notes

- Confirm exam details (number of questions, duration, passing score) on the Oracle page when you book: Oracle periodically revises its Java certification lineup.
- The Sybex book's online resources (3 exams + flashcards) are activated with the code inside the book cover; use them in Phase 8.
- If you score 65-75% on Final Mock #2, delay the exam by one or two weeks rather than sitting it unprepared.