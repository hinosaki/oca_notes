# OCA Java SE 8 (1Z0-808) – Hints, Assignments & Practice Tasks
**Companion to the 6-month weekly study plan (starts 28 Dec 2026)**

Use this file together with the main calendar. Do **not** copy large blocks of text from the books — work from the page/chapter references and create your own notes and code.

---

## General Daily/Weekly Habits

- Keep a personal **Error Log** (simple text or markdown file). For every wrong review question or practice question write:
  - Question ID / topic
  - What you chose and why
  - Correct answer + explanation in your own words
  - Rule you will remember next time
- Code **every** example yourself (type it, do not just read).
- After finishing a SG chapter, do the Review Questions **without looking** at the answers first. Then check Appendix A.
- Aim for ≥ 80 % correct on Review Questions before moving on permanently. Revisit weak topics later.
- Use JDK 8 (or a later JDK in compatibility mode). Compile and run from the command line at least a few times per week so you are comfortable with `javac` / `java`.

---

## Week-by-Week Hints & Assignments

### Weeks 1–2 (Foundation + SG Ch 1)
**Hints**
- Memorize the exact signature of a valid `main` method.
- Understand the difference between the reference and the object it points to.
- Default values of instance variables vs local variables is a classic trap.

**Assignments**
1. Write 5 different valid and 5 invalid class/file combinations (public class name vs file name, package declaration placement, etc.).
2. Create a small program that declares every primitive type, initializes some, leaves others default, and prints them.
3. Draw the lifecycle of an object (creation → use → eligible for GC) for at least 3 different scenarios.
4. Complete all SG Ch 1 Review Questions and PT Ch 1 + Ch 2 questions. Log every mistake.

### Weeks 3–5 (Operators & Control Flow – SG Ch 2)
**Hints**
- Operator precedence table is worth memorizing (or knowing where to look quickly).
- `switch` on String is allowed in Java 7/8; `switch` on long is **not**.
- Labels + break/continue are rarely used in real code but appear on the exam.

**Assignments**
1. Write expressions that demonstrate numeric promotion and casting side-effects.
2. Rewrite the same logic using if-else, ternary, and switch (where possible).
3. Create nested loops with labels and practice `break` / `continue` to specific labels.
4. Finish SG Ch 2 Review Questions + PT Ch 3 and Ch 5. Time yourself on a subset.

### Weeks 6–9 (Core APIs – SG Ch 3)
**Hints**
- Strings are immutable → every “modification” returns a new String.
- `==` vs `.equals()` for Strings and other objects is heavily tested.
- ArrayList methods: `add`, `remove`, `set`, `size`, `isEmpty`, `contains`, `clear` — know the signatures and what happens with wrong index.
- `java.time` classes are immutable; Period is for date-based amounts.

**Assignments**
1. Implement a small “String playground” that exercises concat, substring, indexOf, replace, length, charAt, equalsIgnoreCase, etc.
2. Build programs that create, sort, search, and convert between arrays and ArrayLists.
3. Write date arithmetic examples with LocalDate, LocalTime, LocalDateTime, Period, and DateTimeFormatter.
4. Complete SG Ch 3 Review Questions + PT Ch 4 and Ch 9. Re-do any question you miss after one week.

### Weeks 10–13 (Methods, Encapsulation, Lambdas – SG Ch 4)
**Hints**
- Access modifiers (private / default / protected / public) and their exact visibility rules are critical.
- Overloading is resolved at compile time; know the rules for which method is chosen.
- Order of initialization (static → instance → constructor) appears frequently.
- Simple Predicate lambda is the only lambda form required for OCA.

**Assignments**
1. Write a class with private fields, public getters/setters, and validate data in the setters (encapsulation).
2. Create overloaded methods and constructors; test which version is called with different argument types.
3. Write static and instance initializer blocks and observe the order of execution.
4. Implement 5–10 simple Predicate lambdas (e.g., filter even numbers, strings longer than N, etc.).
5. Finish SG Ch 4 Review Questions + PT Ch 6.

### Weeks 14–18 (Class Design – SG Ch 5)
**Hints**
- Single inheritance only for classes; multiple interfaces allowed.
- `super()` must be the first statement in a constructor (if present).
- Abstract classes can have constructors, concrete methods, and abstract methods.
- Default and static methods in interfaces (Java 8).
- Polymorphism: reference type determines which methods are visible; object type determines which implementation runs.

**Assignments**
1. Build a small inheritance hierarchy (Animal → Dog/Cat, etc.) and practice overriding, overloading, and casting.
2. Create abstract classes and interfaces; implement them in concrete classes.
3. Write code that demonstrates covariant return types and the rules for overriding (access level, exceptions, return type).
4. Practice polymorphic method calls and “is-a” relationships.
5. Complete SG Ch 5 Review Questions + PT Ch 7. Revisit any polymorphism questions you miss.

### Weeks 19–21 (Exceptions – SG Ch 6)
**Hints**
- Checked vs unchecked vs Error — know the hierarchy and which ones must be handled/declared.
- Multi-catch and the order of catch blocks matter.
- Common exceptions: NullPointerException, ArrayIndexOutOfBoundsException, ClassCastException, ArithmeticException, NumberFormatException, etc.

**Assignments**
1. Write methods that throw checked and unchecked exceptions; call them with and without handling.
2. Experiment with try-catch-finally and observe when finally executes (including return statements).
3. Create scenarios that produce the common runtime exceptions and catch them appropriately.
4. Finish SG Ch 6 Review Questions + PT Ch 8.

### Weeks 22–26 (Practice Exams & Final Polish)
**Assignments**
1. Take PT Chapter 10 (full OCA Practice Exam) under timed conditions (≈ 2.5 hours). Simulate exam environment.
2. After each practice exam, spend at least as much time reviewing every wrong and guessed answer as you spent taking the exam.
3. Create a “final weak topics” list and drill only those areas for 3–4 days.
4. Re-do all SG Review Questions you previously got wrong.
5. Final week: light review only — do **not** learn new material. Sleep well and stay calm.

---

## Coding Practice Ideas (Reuse Across Weeks)

- Small console programs that exercise one topic thoroughly.
- “Broken code” challenges: take a correct snippet and introduce one common error; fix it.
- Flashcards for: operator precedence, access modifiers, exception hierarchy, String/StringBuilder methods, ArrayList methods, java.time key classes.

---

## Tracking Progress

Create a simple checklist or spreadsheet with columns:
- Week / Date
- Chapters read
- Review Questions score
- PT questions score
- Personal notes / confidence (1–5)

Update it every Friday.

Good luck — consistent daily work and thorough review of mistakes are the two biggest success factors for the OCA.