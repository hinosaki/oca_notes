# OCA Java 8 hints and assignments

Dec 22, 2026 · @Yitzpe Labs

Each week of the study calendar has hints to read on Monday and one assignment to finish by Friday. Week codes (W01–W26) match the calendar.

## Weeks 1–8: foundations, operators and loops

| Week | Hints | Assignment (due Friday) |
| --- | --- | --- |
| W01 | The diagnostic score is a baseline, so do not study for it. Keep one error log: question, wrong answer, rule. | Install JDK 8. Compile and run a program with javac and java. Log your Assessment Test score by topic. |
| W02 | main must be public static void with a String\[\] or String... parameter. An explicit import beats a wildcard. java.lang is automatic. | Make two packages and use a class across them. Create an import name clash (java.util.Date and java.sql.Date) and fix it. |
| W03 | Fields get default values, local variables do not. Order: static blocks once, then fields and instance blocks top to bottom, then the constructor. | Predict, then run, a class that prints from a static block, an instance block and a constructor. Write 15 identifiers and mark the illegal ones. |
| W04 | Underscores cannot sit at the start or end of a number or next to the decimal point. An object is eligible for GC when nothing reachable refers to it. | Draw reference diagrams for 5 snippets and mark when each object becomes eligible. Score at least 70% on practice Chapters 1 and 2. |
| W05 | byte, short and char are promoted to int in arithmetic. Compound assignment casts for you; plain assignment does not. | Write 10 expressions mixing types and ++/--. Predict type and value before running. |
| W06 | switch accepts byte, short, char, int, their wrappers, String and enum. Case labels must be compile-time constants. Watch for missing break. | Build a day-name switch, then remove breaks and predict the output. Trace a nested loop with labels on paper. |
| W07 | Check that the loop variable changes and is still in scope after the loop. Unreachable statements do not compile. | Solve FizzBuzz with for, while and do-while. Redo every missed Chapter 2 review question. |
| W08 | A for-each needs an array or Iterable. Strings are immutable, so the result of a method is lost unless assigned. | Print a multiplication table and a triangle with nested loops. Write 8 String calls and predict each result. |

## Weeks 9–16: core APIs and methods

| Week | Hints | Assignment (due Friday) |
| --- | --- | --- |
| W09 | == compares references; equals compares content for String, but StringBuilder does not override it. substring end index is exclusive. | Reverse, insert and delete with StringBuilder. Sort an array and binarySearch it; note what a missing key returns. |
| W10 | list.remove(1) removes by index; remove(Integer.valueOf(1)) removes the value. Date and time objects are immutable. Month values are 1-based. | Build a to-do list with ArrayList. Write a date calculator using LocalDate, Period and DateTimeFormatter. |
| W11 | Arrays.asList is fixed size and backed by the array. An invalid date throws DateTimeException. | Redo the Chapter 3 review until you reach 80%. Make flashcards of String, StringBuilder, ArrayList and java.time methods. |
| W12 | array.length is a field, String.length() is a method, list.size() is a method. | Code a 2D jagged array and print it with nested for-each loops. Score at least 75% on practice Chapters 4 and 9. |
| W13 | Order: modifiers, return type, name, parameters, throws. Varargs must be last and only one. A static method cannot use instance members directly. | Write two packages showing what private, default, protected and public allow from a subclass and from another class. |
| W14 | Java passes everything by value, including the reference. Overloading picks exact match, then widening, then boxing, then varargs. this() must be the first statement. | Write 4 overloads of one method and predict which call hits which. Chain three constructors. |
| W15 | final fields must be set once by the end of construction. A lambda body with braces needs return and semicolons. Defensive copies keep a class immutable. | Write an immutable class with a list field. Filter a list of objects with Predicate lambdas. |
| W16 | A local variable used in a lambda must be final or effectively final. A lambda parameter cannot reuse a local variable name. | Score at least 75% on practice Chapter 6. Rewrite every missed question as a small program. |

## Weeks 17–26: class design, exceptions and mocks

| Week | Hints | Assignment (due Friday) |
| --- | --- | --- |
| W17 | Every constructor starts with this() or super(), written or implied. An override cannot narrow access or add broader checked exceptions. | Build Animal, Mammal, Dog with printing constructors and predict the order. Show the difference between hiding and overriding. |
| W18 | Interface methods are public; fields are public static final. Methods come from the object, fields and static methods from the reference type. | Create two interfaces with the same default method and resolve the clash. Write 6 casts and label each compile error, ClassCastException or fine. |
| W19 | Read the reference type first to see what compiles, then the object to see what runs. | Score at least 75% on practice Chapter 7. Book your Pearson VUE slot. |
| W20 | Checked exceptions must be handled or declared. A subclass catch must come before its superclass. finally runs even after return. | Write snippets that throw each common exception on purpose. Show a finally block overriding a return value. |
| W21 | Know which are runtime (NullPointer, ClassCast, ArrayIndexOutOfBounds, IllegalArgument, NumberFormat), checked (IOException, FileNotFoundException) and Error (StackOverflowError, ExceptionInInitializerError). | Make a three-column table of exceptions from memory. Score at least 75% on practice Chapter 8. |
| W22 | Revise from your error log, not by rereading whole chapters. | Write one page of rules per chapter from memory, then check it against Exam Essentials. |
| W23 | Sit Mock 1 with no notes and a timer: about 2 minutes per question. Mark hard ones and return. | Mock 1 score broken down by objective. |
| W24 | Fix causes, not questions: write code that proves each rule you missed. | Four short programs, one per weak topic. |
| W25 | Aim for 80% on two mocks in a row. Count how many answers the question asks for. | Mock 2 (mock exam document) and Mock 3, both reviewed. |
| W26 | No new topics. Sleep matters more than one more chapter. | Mock 4, then flashcards only. Sit the exam on Friday 25 June. |
