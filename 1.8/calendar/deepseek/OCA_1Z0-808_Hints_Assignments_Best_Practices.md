File 2 — Hints, Assignments, Best Practices & References
Phase Assignments
Phase	Coding Assignment	Mock Deliverable
1	BasicsLab.java: primitives, casts, scope, switch, loops, labels	Mock 1 ≥70%
2	StringLab.java, ArrayLab.java, ArrayListLab.java, DateTimeLab.java	Mock 2 ≥70%
3	MethodLab.java, AccessLab.java, ConstructorLab.java, LambdaLab.java	Mock 3 ≥70%
4	InheritanceLab.java, AbstractInterfaceLab.java, PolymorphismLab.java	Mock 4 ≥70%
5	ExceptionLab.java: try/catch/finally, checked/unchecked, rethrow	Mock 5 ≥70%
6	Error-log review, two full timed mocks, final mock	Final mock ≥65%
Best Practices & Common Exam Traps
Trace, don't guess. The exam tests your ability to mentally compile and run code. Always trace variable values after each operator, especially ++, --, +=, and short-circuit &&/||.

Check types before output. byte + byte → int; int + long → long; float/double literals are double unless suffixed.

Watch for scope issues. Variables declared in for, if, try, or block statements are not visible outside.

Switch fall-through. Without break, execution continues into subsequent cases, including default.

Pass-by-value. Java always passes arguments by value. For objects, the value is a copy of the reference—the caller's reference cannot be reassigned, but the object's state can be mutated.

Static vs. instance. Static methods cannot directly access instance members. Static methods are hidden, not overridden.

String immutability. s.toUpperCase() returns a new String; the original is unchanged. == compares references, .equals() compares content. String literals are pooled; new String() bypasses the pool.

ArrayList.remove. remove(int) removes by index; remove(Object) removes by value.

java.time immutability. LocalDate.plusDays(1) returns a new object. If you ignore the return value, nothing changes.

Exception flow. finally runs even if there is a return, unless System.exit() is called. A catch block's exception is not caught by a sibling catch of the same try.

Checked vs. unchecked. Checked exceptions (e.g., IOException, SQLException) must be caught or declared. Unchecked exceptions (RuntimeException subclasses like NullPointerException, ArithmeticException) do not.

Reference Sites
Oracle MyLearn 1Z0-808 exam page — official format, objectives, and scheduling.

Oracle Java SE 8 API docs — authoritative reference for String, StringBuilder, ArrayList, java.time.

Java Language Specification, Java SE 8 — the definitive rules for operators, inheritance, and exceptions.

OpenExamPrep — free, original practice questions with explanations.

CodeRanch OCA forum — ask concept questions and read explanations from the community.

GitHub OCA simulator — browser-based practice, not real dumps.

Paid simulators (Enthuware, Whizlabs) — optional timed practice.

Avoid “real exam dump” sites — they violate Oracle policy and can invalidate your certification.


