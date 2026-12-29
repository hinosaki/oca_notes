# OCA Java SE 8 Programmer I (Exam 1Z0-808) – 6-Month Study Plan
**Start date: Monday 28 December 2026**  
**Study days: Monday–Friday only**  
**Target exam window: late June / early July 2027**

## Books Used
1. **Study Guide (SG)** – *OCA: Oracle Certified Associate Java SE 8 Programmer I Study Guide* (Boyarsky & Selikoff)
   - Ch 1 Java Building Blocks (pp. 1–50)
   - Ch 2 Operators and Statements (pp. 51–100)
   - Ch 3 Core Java APIs (pp. 101–164)
   - Ch 4 Methods and Encapsulation (pp. 165–232)
   - Ch 5 Class Design (pp. 233–298 approx.)
   - Ch 6 Exceptions (pp. 299–332)
   - Appendix A (Answers), Appendix B (Study Tips)

2. **Practice Tests (PT)** – *OCA/OCP Java SE 8 Programmer Practice Tests* (Boyarsky & Selikoff)
   - OCA Part: Chapters 1–10 (Chapter 10 = full OCA Practice Exam)

## Weekly Calendar (Mon–Fri)

### Week 1: 28 Dec 2026 – 1 Jan 2027
- Mon 28: SG Introduction + Assessment Test
- Tue 29: SG Appendix B (Study Tips) + environment setup (JDK 8)
- Wed 30: PT Introduction
- Thu 31: SG Ch 1 (pp. 1–16) – class structure, main, packages
- Fri 1: SG Ch 1 (pp. 16–30) – objects, primitives vs references

### Week 2: 4–8 Jan 2027
- Mon–Wed: Finish SG Ch 1 (pp. 30–50) + Review Questions
- Thu–Fri: PT Ch 1 (Java Basics) + PT Ch 2 (Java Data Types)

### Week 3: 11–15 Jan
- Mon–Fri: SG Ch 2 (pp. 51–80) – operators, if/switch

### Week 4: 18–22 Jan
- Mon–Wed: SG Ch 2 (pp. 80–100) – loops, break/continue + Review Questions
- Thu–Fri: PT Ch 3 + PT Ch 5 (operators, decision constructs, loops)

### Week 5: 25–29 Jan
- Full review of Ch 1–2 material + extra coding practice

### Week 6: 1–5 Feb
- SG Ch 3 (pp. 101–130) – Strings, StringBuilder, equality

### Week 7: 8–12 Feb
- SG Ch 3 (pp. 130–164) – arrays, ArrayList, wrappers, java.time + Review Questions
- Interleave PT Ch 4 (Arrays) and PT Ch 9 (Selected API classes)

### Week 8–9: 15–26 Feb
- Deep practice on Core APIs (String methods, ArrayList, dates)
- Re-do SG Ch 3 Review Questions + PT questions

### Week 10–11: 1–12 Mar
- SG Ch 4 (pp. 165–200) – methods, access modifiers, static, constructors
- PT Ch 6 (Methods and Encapsulation)

### Week 12–13: 15–26 Mar
- Finish SG Ch 4 (pp. 200–232) – encapsulation, immutable classes, simple lambdas + Review Questions

### Week 14–16: 29 Mar – 16 Apr
- SG Ch 5 (pp. 233–280) – inheritance, abstract classes
- PT Ch 7 (Inheritance)

### Week 17–18: 19–30 Apr
- SG Ch 5 (pp. 280–end) – interfaces, polymorphism + Review Questions

### Week 19–20: 3–14 May
- SG Ch 6 (pp. 299–332) – exceptions + Review Questions
- PT Ch 8 (Handling Exceptions)

### Week 21: 17–21 May
- Exceptions deep practice + catch-up on any weak earlier chapters

### Week 22–23: 24 May – 4 Jun
- PT Ch 10 (full OCA Practice Exam) under timed conditions
- Thorough review of every missed question

### Week 24–25: 7–18 Jun
- Second full timed practice exam + targeted weak-topic drills
- Re-do all previously missed SG Review Questions

### Week 26: 21–25 Jun
- Light review of Exam Essentials sections and personal error log
- Rest and mental preparation for the real exam

---

## Best Practices, Notes & Common Errors for the OCA SE 8 Exam

### Best Practices
- Read every question carefully — many are designed to trick you with subtle syntax or scope issues.
- When the question asks “What is the result?”, always check whether the code compiles first.
- Prefer the most specific correct answer when multiple options look plausible.
- Manage time: ≈ 2–2.5 minutes per question on average. Flag and move on if stuck.
- Use the official Oracle exam objectives list as a checklist near the end.
- Sleep well the night before; do not cram new material on exam day.

### Common Errors / Traps (High Frequency)
1. **main method signature** – wrong parameter type, missing static/public, etc.
2. **Primitives vs references** – default values, null, == vs equals.
3. **String immutability** and the String pool.
4. **Operator precedence** and numeric promotion / casting.
5. **switch** restrictions (no long, boolean, floating-point; String allowed).
6. **Array vs ArrayList** – fixed size vs dynamic, autoboxing issues.
7. **Access modifiers** – especially protected and default (package-private).
8. **Overriding vs overloading** rules (covariant returns, access level, exceptions).
9. **Constructor chaining** – this() / super() must be first statement.
10. **Exception hierarchy** – checked must be handled or declared; order of catch blocks.
11. **Lambda** – only simple Predicate form required; remember the functional interface.
12. **Garbage collection** – when an object becomes eligible (no live references).

### Notes
- The exam is multiple-choice / multiple-select. Partial credit is **not** given on multi-select questions — you must select the exact correct set.
- Java 8 features required: lambdas (basic), java.time API, default/static interface methods, String in switch.
- No I/O, concurrency, JDBC, or advanced collections on the OCA.

---

## Recommended Reference Sites

- Official Oracle Java SE 8 Documentation: https://docs.oracle.com/javase/8/docs/
- Oracle Java Certification page (exam topics): https://education.oracle.com/java-se-8-programmer-i/pexam_1Z0-808
- CodeRanch (active community, many OCA/OCP threads): https://coderanch.com/
- Baeldung Java tutorials (clear explanations): https://www.baeldung.com/
- Official Java Tutorials (Oracle): https://docs.oracle.com/javase/tutorial/
- Practice question sites (use carefully, prefer book questions first): Enthuware, Whizlabs, or free mock exams from reputable sources
- Stack Overflow for specific syntax questions (search before asking)

---

**Companion file**: See `OCA_SE8_Study_Plan_Hints_Assignments.md` for concrete coding assignments, weekly hints, and progress-tracking suggestions.

Stay consistent, review your mistakes thoroughly, and you will be well prepared. Good luck!