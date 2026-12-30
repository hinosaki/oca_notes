# OCA Java SE 8 (1Z0-808)

# Hints, Assignments & Best

# Practices

#### Companion to File 1 calendar: one section per week, aligned to the scheduled

#### programme (28 Dec 2026 - 25 Jun 2027)

**How to use this file:** read the week's hint on Monday, do assignments during the week (predict
before running), and check the 'common trap' before Friday's mock/review. Assignments are
deliberately small: 20-40 minutes each, typed by hand, compiled with JDK 8.
**Lab setup:** install JDK 8, create folders oca/code, oca/error-log, oca/cheat-sheets. Compile with
javac File.java and run with java File at least weekly, even if you also use an IDE. The exam
shows code without IDE help.

**Books used**
SG = Jeanne Boyarsky & Scott Selikoff, _OCA: Oracle Certified Associate Java SE 8 Programmer I Study
Guide, Exam 1Z0-808_ (Sybex).
PT = Jeanne Boyarsky & Scott Selikoff, _OCA / OCP Java SE 8 Programmer Practice Tests_ (Sybex), Part I
OCA only (Chapters 1-10). Page numbers below are the printed book page numbers from your PDFs'
tables of contents.

## Best practices and notes for the OCA SE 8 exam

**Study with JDK 8.** Install a Java 8 JDK (e.g. Eclipse Temurin 8) and compile from command line at
least weekly. Modern Java features (var, modules, text blocks, switch expressions) are not in 1Z0-
and will mislead you.
**Daily session (90-120 min Mon-Thu, 120-150 min Fri):** 10 min recall yesterday closed-book, 45
min read SG pages, 30 min code every example (predict before running), 20 min PT questions, 10 min
error log. Friday is mock/review day in phase weeks.
**Predict before you run.** Write predicted compile/run/output, then compile. The gap between
prediction and reality is the learning.
**Error log is mandatory.** Columns: date, source, objective, trap in one sentence, rule, redo date (+
days, +7 days). Review it every Friday. See Excel tracker sheet.
**Phase gates:** below 65% on a phase mock = repeat weakest 2 days before moving on; 65-79% =
move on but add repair drills; 80%+ = exam-ready for that phase. Book authors suggest consistent
80%+ before real exam (PT Introduction).
**Two-pass exam technique:** first pass answer what you know in under ~2 minutes, flag the rest;
second pass flagged; final pass guess everything remaining. No negative marking.
**Snippet routine:** 1) Does it compile? (types, access, final, abstract, catch order) 2) Does it throw? 3)
Trace values on paper. 4) Eliminate options. Never start by matching output options.


**Read the question stem last-word carefully:** 'which compile', 'which are true', 'choose two', 'what
is output', 'which line causes error' are different tasks. Note how many answers are required.
**Assume exam conventions** (Oracle page): missing imports/package assumed present unless
question is about them; classes in one file or same directory; line wraps are not hard breaks.
**Protect fresh mocks.** PT Chapter 10 and File 3 Final Mock are one-shot simulations. Do not peek,
pause, or split them.
**Sleep and taper.** No new material in exam week, no all-nighter. SG Appendix B p.366 and PT
Introduction both stress rest over cramming.
**Verify before booking:** Oracle format/retirement/ID/proctor rules can change. Check Oracle page in
Week 25 and again in exam week. Current listing checked for this plan: 56 questions, 120 minutes,
65% pass, multiple choice.

### Exam-day notes

#### lArrive / log in early with required ID; follow Oracle proctor/centre rules exactly (no notes, no second

```
screen unless allowed, clear desk for online proctoring).
```
#### lUse scrap paper/whiteboard for trace tables, hierarchy sketches and flag lists. Do not trace loops or

```
polymorphism in your head.
```
#### lIf a question mentions file names, package or imports explicitly, that detail matters. If it does not,

```
apply Oracle's assumptions (imports present, same package/directory, line wrap is not a break).
```
#### lMultiple-answer questions state how many to choose. Count your selections before moving on.

#### lNever leave blanks. Eliminate compile-impossible options first, then guess between what remains.

#### lScore is shown at the end / in CertView per Oracle. Whatever the result, write down topic

```
strengths/weaknesses from the score report the same day.
```

## Common errors catalogue

```
Area Common error / trap Fix / rule
Compile vs run Answering output when code does not compile
(or compiles but throws).
```
```
First pass on every snippet: Does it compile? Does it
throw? Only then, what prints?
Locals / defaults Assuming local variables get defaults like
fields.
```
```
Locals must be definitely assigned. Fields: numeric 0,
boolean false, char '\u0000', reference null.
String immutability Calling s.concat()/toUpperCase() without
assigning result.
```
```
String and java.time are immutable: assign the result.
StringBuilder/ArrayList mutate.
== vs equals Using == for String/wrapper content, or
equals on StringBuilder/arrays.
```
```
== compares references (or primitive values). String
equals compares content. StringBuilder/arrays do not
override equals.
Indexes substring/charAt/remove off-by-one; length vs
length().
```
```
String/ArrayList: length()/size(). Array: length field.
substring end is exclusive.
Promotion /
casting
```
```
byte+byte stays byte; compound assignment
needs cast.
```
```
Binary numeric promotion: at least int. Compound
assignment (+=) has implicit cast; simple assignment
does not.
Pre/post increment Guessing x++ in expressions. Post: use old value, then increment. Pre: increment,
then use. Trace left to right.
Short-circuit Assuming both sides of && / || always run. && stops on false, || stops on true. & and | on booleans
evaluate both sides.
switch Forgetting fall-through; non-constant case;
illegal switch type.
```
```
Entry at matching case/default, then fall through until
break/end. No long/float/double/boolean switch.
Loops Off-by-one, infinite loop, modifying
enhanced-for variable.
```
```
Paper trace table: variable, condition, body, update.
Enhanced-for variable is a copy.
Arrays / ArrayList add on Arrays.asList; remove(1) ambiguity;
binarySearch unsorted.
```
```
asList is fixed-size. remove(int)=index,
remove(Object)=value. binarySearch needs sorted
array.
Date/time Not assigning plusDays result; Period factory
chaining; MM vs mm.
```
```
Immutable: assign result. Period.of(y,m,d).
MM=month, mm=minute.
Overloading Thinking return type distinguishes overloads;
wrong resolution order.
```
```
Signature = name + parameter types. Resolution:
exact > widening > boxing > varargs.
Constructors Default constructor still exists after writing
one; super() not first.
```
```
Any user constructor removes default. this()/super()
must be first statement, only one of them.
Access Protected access misunderstanding across
packages.
```
```
Protected: same package + subclasses; from another
package, access via subclass reference (SG
pp.176-180).
Static Calling instance members from static context;
static init order.
```
```
Static belongs to class, runs once. Instance members
need an object.
Overriding vs
hiding
```
```
Fields/static methods treated as polymorphic. Methods override (virtual). Fields and static methods
hide: reference type decides.
Abstract / interface Instantiating abstract class/interface;
forgetting implied modifiers.
```
```
Interface vars public static final; methods public
abstract unless default/static. First concrete class
implements all.
Casting Downcast without instanceof; calling subclass
method via superclass reference.
```
```
Reference type decides what you can call. Object type
decides which override runs.
Exceptions Catch order, checked vs runtime, finally
return/throw.
```
```
Subclass catch before superclass. Checked: handle or
declare. finally return overrides try return.
Lambda Braces/return/semicolon errors; studying
streams (OCP).
```
```
OCA: simple Predicate lambda only. (x) -> x > 0 ; (x)
-> { return x > 0; }
Time management 5 minutes on one question, blanks at end. Two passes: easy first, flag hard, return. No penalty for
guessing: never leave blanks.
```

## Reference sites to pass the exam

```
Site / resource Address How to use it
Oracle University - 1Z0-
exam page
```
```
education.oracle.com (search:
1Z0-808 Java SE 8 Programmer I)
```
```
Authoritative format, topics, booking, retirement date.
Check again before booking: format has changed over
time (book: 80q; many sites: 70q; Oracle listing checked
Dec 2026: 56 questions, 120 min, 65%).
Boyarsky & Selikoff book
site
```
```
selikoff.net/oca and selikoff.net/jpt Errata, objective changes, exam-format updates from
your book authors (cited in both books).
CodeRanch OCAJP forum coderanch.com - OCAJP forum Ask snippet questions; authors moderate there (SG
Introduction). Search before posting.
Enthuware OCAJP 1Z0-
mocks
```
```
enthuware.com/java-certification-
mock-exams/oracle-certified-assoc
iate/ocajp-1z0-
```
```
Widely recommended paid mock simulator with
explanations; good for Weeks 22-25 if you want fresh
timed sets.
Whizlabs OCAJP 8 whizlabs.com (search OCAJP 8 /
1Z0-808)
```
```
Paid/free sample practice tests; use as extra timed sets,
not as theory source.
Oracle Java Tutorials docs.oracle.com/javase/tutorial/ Free official tutorials for weak topics (classes, inheritance,
exceptions, dates).
Java SE 8 API
documentation
```
```
docs.oracle.com/javase/8/docs/api/ Check exact signatures for String, StringBuilder, ArrayList,
Arrays, java.time. Exam is Java 8: do not learn newer APIs.
Udemy 1Z0-808 practice
tests (select carefully)
```
```
udemy.com (search 1Z0-808) Only courses with detailed explanations and recent
reviews; quality varies. Your two books + Enthuware are
enough for most candidates.
Dump sites (ExamTopics
etc.) - caution
```
- **Not recommended as a source.** Actual exam dumps
    violate Oracle exam policy, are often wrong/outdated, and
    memorising them does not build tracing skill. File 4 in this
    pack is original dump- _style_ training written for you
    instead.

### Error-log template (copy into Excel tracker or notebook)

```
Date Source (SG/PT/File) Objective Trap in one sentence Rule to recall Redo +2d Redo +7d
2027-01-15 File 3 Phase 1 Q__ Scope Local used outside block Local scope = enclosing
block
```
```
Done /
score
```
```
Done /
score
```

## Weekly hints and assignments

### Week 1: Mon 28 Dec 2026 - Fri 01 Jan 2027

**Phase 1 - Java Building Blocks - Foundations, class structure, variables and scope
Hint:** Baseline is data, not a verdict. The Assessment Test is meant to expose gaps before Chapter 1.
**Assignments:**

#### 1 Compile and run Hello from command line with javac/java (JDK 8).

#### 2 Print args.length and each argument; run with no args and explain output.

#### 3 Create a study folder: code/, error-log, cheat-sheets/.

**Common trap this week:** Using a modern JDK default and learning Java 17+ features (var, text
blocks) that do not exist in Java 8.
**Days covered:** Setup JDK 8, baseline Assessment Test, how to use both books; Class structure, fields, methods,
comments, classes vs files; main() method, command-line arguments, console output; Packages and imports,
wildcards, redundant imports, naming conflicts; Creating a package, code formatting on exam, creating objects,
constructors, object fields

### Week 2: Mon 04 Jan 2027 - Fri 08 Jan 2027

**Phase 1 - Java Building Blocks - Object creation, primitives, references and declarations
Hint:** Order of initialization is a favourite exam trap: static, then instance, then constructor, in textual
order within each group.
**Assignments:**

#### 1 Write a class with static block, instance block, field initializer and constructor; predict then run.

#### 2 Make a table of primitive sizes/ranges from memory, then check SG pp.20-24.

#### 3 Show reference assignment copies the reference, not the object.

**Common trap this week:** Thinking char is signed, or boolean has a numeric value. It does not.
**Days covered:** Instance initializer blocks and order of initialization; Primitive types, ranges and literals; Reference
types, primitive vs reference, declaring and initializing; Declaring multiple variables, identifiers, literal
suffixes/underscores; Default initialization: local vs instance vs class variables

### Week 3: Mon 11 Jan 2027 - Fri 15 Jan 2027

**Phase 1 - Java Building Blocks - Scope, garbage collection, chapter consolidation and Phase
1 mock
Hint:** Locals have no default and must be definitely assigned before use; fields do get defaults.
**Assignments:**

#### 1 Annotate scope of every variable in a 30-line program.

#### 2 Create 5 GC-eligibility diagrams and count eligible objects.

#### 3 Write your Phase 1 cheat sheet without looking, then correct in another colour.

**Common trap this week:** finalize() is not guaranteed to run; GC eligibility is about reachability, not
about setting one reference to null.
**Days covered:** Variable scope (local, instance, class, method parameter); Ordering elements in a class, destroying
objects, garbage collection, finalize(); Benefits of Java, Summary and Exam Essentials; Chapter 1 Review Questions
timed, then check answers; PHASE 1 MOCK (File 3, 30 questions, 60 min) and full review

### Week 4: Mon 18 Jan 2027 - Fri 22 Jan 2027

**Phase 2 - Operators and Statements - Operators, precedence and numeric promotion**


**Hint:** Check type before value. Many operator questions fail to compile because of type, not
arithmetic.
**Assignments:**

#### 1 Trace 15 expressions writing intermediate type and value.

#### 2 Prove compound assignment includes an implicit cast: byte b=1; b+=1 compiles, b=b+1 does not.

#### 3 Write short-circuit examples where right side would throw if evaluated.

**Common trap this week:** Integer division truncates; % sign follows the dividend; promotion makes
byte+byte an int.
**Days covered:** Java operators, precedence, binary arithmetic; Numeric promotion, unary operators, complement and
negation; Increment/decrement, assignment and compound assignment; Relational, logical (short-circuit) and equality
operators; Statements, if-then and if-then-else, ternary introduction

### Week 5: Mon 25 Jan 2027 - Fri 29 Jan 2027

**Phase 2 - Operators and Statements - switch and loops
Hint:** switch fall-through is intentional until break. Trace case entry point, then keep going.
**Assignments:**

#### 1 Write switch on String, enum-like constants, int; add default in middle.

#### 2 Convert loops between while/do-while/for/enhanced for.

#### 3 Trace labelled break/continue in nested loops on paper.

**Common trap this week:** switch case values must be compile-time constants; switch types are
limited (no long, float, double, boolean).
**Days covered:** switch statement: types, case constants, default, fall-through, break; while and do-while loops; for loop
and enhanced for loop; Nested loops, labels and break; continue, comparing loop constructs, unreachable/infinite loops

### Week 6: Mon 01 Feb 2027 - Fri 05 Feb 2027

**Phase 2 - Operators and Statements - Consolidation and Phase 2 mock
Hint:** In loop questions, write the trace table. Guessing loop output is how marks leak.
**Assignments:**

#### 1 Redo every missed PT Ch.3/5 question closed-book next day.

#### 2 Write a loop that prints a pattern using label + continue.

#### 3 Time yourself: 20 operator/loop questions in 25 minutes.

**Common trap this week:** Enhanced for loop variable is a copy; modifying it does not modify the
array/list element.
**Days covered:** Summary and Exam Essentials; Chapter 2 Review Questions timed; Check review answers, redo every
missed question closed-book; Mixed coding lab: operators + decisions + loops; PHASE 2 MOCK (File 3, 30 questions, 60
min) and review

### Week 7: Mon 08 Feb 2027 - Fri 12 Feb 2027

**Phase 3 - Core Java APIs - String and StringBuilder
Hint:** String methods return new Strings. If you do not assign the result, nothing changed.
**Assignments:**

#### 1 Diagram String pool for: literal, new String, concat of literals, concat with variable.

#### 2 Write index diagrams for substring/indexOf on 5 strings.

#### 3 Flashcards: every String method signature in SG pp.105-110.


**Common trap this week:** substring end index is exclusive; indexOf returns -1 when not found;
length() is a method for String, a field for arrays.
**Days covered:** Creating/manipulating Strings, concatenation, immutability, String pool; Important String methods I:
length, charAt, indexOf, substring; String methods II: case, trim, replace, starts/endsWith, contains, equals, chaining;
StringBuilder: mutability, chaining, creating, capacity idea; StringBuilder methods, StringBuilder vs StringBuffer,
equality == vs equals

### Week 8: Mon 15 Feb 2027 - Fri 19 Feb 2027

**Phase 3 - Core Java APIs - Arrays and ArrayList
Hint:** Arrays are objects with fixed length; ArrayList grows. That contrast is tested constantly.
**Assignments:**

#### 1 Compile-or-not 15 array declarations including anonymous arrays.

#### 2 Sort then binarySearch; also binarySearch unsorted and explain nonsense result.

#### 3 Lab: list.remove(1) vs list.remove(new Integer(1)).

**Common trap this week:** Arrays.asList returns a fixed-size list backed by the array; add/remove
throw UnsupportedOperationException.
**Days covered:** Arrays of primitives: declare, instantiate, initialize, anonymous arrays; Arrays of references, using
arrays, sorting; Searching (binarySearch), varargs as arrays, multidimensional/ragged arrays; ArrayList: creating and
using, add/remove/set/get/size/contains/clear/isEmpty; Wrapper classes and autoboxing/unboxing

### Week 9: Mon 22 Feb 2027 - Fri 26 Feb 2027

**Phase 3 - Core Java APIs - List conversion and java.time
Hint:** java.time objects are immutable like String. Assign the result or lose it.
**Assignments:**

#### 1 Create valid/invalid LocalDate/Time/DateTime and note exceptions.

#### 2 Chain plusDays/plusMonths and predict month-end behaviour (Jan 31 + 1 month).

#### 3 Format and parse with yyyy-MM-dd and dd/MM/yyyy; note MM vs mm.

**Common trap this week:** Period.ofYears(1).ofMonths(2) is only 2 months: static factory chaining
does not accumulate. Use Period.of(1,2,0).
**Days covered:** Converting array <-> List, sorting a List, Arrays.asList limits; LocalDate, LocalTime, LocalDateTime:
creating; Manipulating dates/times: plus/minus, immutability of results; Period: creating, plus/minus, chaining trap (only
last unit counts in ofYears().ofMonths style); Formatting and parsing dates/times, DateTimeFormatter patterns

### Week 10: Mon 01 Mar 2027 - Fri 05 Mar 2027

**Phase 3 - Core Java APIs - Consolidation and Phase 3 mock
Hint:** API questions reward signature memory. This is the highest return-on-flashcards phase.
**Assignments:**

#### 1 Write String/StringBuilder/ArrayList signature sheet from memory.

#### 2 Redo missed PT Ch.4/9 questions after 48 hours, not immediately.

#### 3 60-second drill: 20 API questions, flag and move on if stuck.

**Common trap this week:** StringBuilder equals is Object equals (reference); String equals compares
content. StringBuilder has no equals override.
**Days covered:** Summary and Exam Essentials; Chapter 3 Review Questions timed; Check answers, redo missed
closed-book; API speed drills: signatures, indexes, return values; PHASE 3 MOCK (File 3, 30 questions, 65 min) and
review


### Week 11: Mon 08 Mar 2027 - Fri 12 Mar 2027

**Phase 4 - Methods and Encapsulation - Method design, varargs and access modifiers
Hint:** Method signature is name + parameter types. Return type and parameter names do not count.
**Assignments:**

#### 1 Label specifiers/return/name/params/throws/body in 10 declarations.

#### 2 Two-package lab for private/default/protected/public.

#### 3 Varargs: write legal/illegal placements.

**Common trap this week:** Protected access through a subclass reference from another package is the
classic trap (SG pp.176-180).
**Days covered:** Designing methods: optional specifiers, return type, name, parameter list; Exception list, method body,
return rules, varargs; Access modifiers: private and default (package-private); Protected and public access (incl.
protected through subclass reference); Static methods and fields, calling static members

### Week 12: Mon 15 Mar 2027 - Fri 19 Mar 2027

**Phase 4 - Methods and Encapsulation - Static, pass-by-value and overloading
Hint:** Overload resolution ladder: exact, widening, boxing, varargs. Memorise the order.
**Assignments:**

#### 1 Examples for each rung of the ladder, plus ambiguous call.

#### 2 Pass-by-value lab: primitive, String, StringBuilder, array parameter mutation vs reassignment.

#### 3 Static initializer runs once when class loads.

**Common trap this week:** Java is always pass-by-value, even for references: the reference copy is
passed.
**Days covered:** Static vs instance, static variables, static initialization; Static imports: correct and incorrect forms;
Passing data among methods: Java is pass-by-value; Overloading methods I: signature = name + parameter types;
Overloading II: resolution order exact > widening > boxing > varargs

### Week 13: Mon 22 Mar 2027 - Fri 26 Mar 2027

**Phase 4 - Methods and Encapsulation - Constructors, encapsulation and immutability
Hint:** If you write any constructor, the default no-arg constructor is gone.
**Assignments:**

#### 1 Hierarchy-free constructor chaining with this() as first statement.

#### 2 Blank final field assigned in initializer, instance block, or every constructor.

#### 3 Encapsulate a class with validation in setter; make an immutable version.

**Common trap this week:** Constructor name must match class and have no return type; void
MyClass() is a method, not a constructor.
**Days covered:** Creating constructors, default constructor trap; Overloading constructors, this() chaining; Final fields
and order of initialization (full picture); Encapsulating data: private fields, getters/setters, validation; Immutable classes
+ start Chapter 4 Review Questions

### Week 14: Mon 29 Mar 2027 - Fri 02 Apr 2027

**Phase 4 - Methods and Encapsulation - Lambdas (Predicate) and Phase 4 mock
Hint:** OCA lambda scope is narrow: simple Predicate lambdas. Do not study streams here.
**Assignments:**

#### 1 20 valid/invalid lambda forms: parentheses, braces, return, semicolon.


#### 2 Write Predicate<String> and Predicate<Integer> examples and call test().

#### 3 Use removeIf with a lambda on an ArrayList.

**Common trap this week:** Lambda with braces needs return + semicolon for a value; without braces,
no return keyword.
**Days covered:** Writing simple lambdas, lambda example (light day if Easter Monday); Lambda syntax: parentheses,
braces, return, semicolons; Predicates: Predicate<T>, test(), removeIf idea; Summary, Exam Essentials, finish Review
Questions, check answers; PHASE 4 MOCK (File 3, 30 questions, 65 min) and review

### Week 15: Mon 05 Apr 2027 - Fri 09 Apr 2027

**Phase 5 - Class Design - Inheritance and constructors in a hierarchy
Hint:** Subclass constructor always calls a superclass constructor first, implicitly or explicitly.
**Assignments:**

#### 1 Fix 5 hierarchies where super() implicit call fails.

#### 2 Trace constructor order in 3-level hierarchy with initializer blocks.

#### 3 List what is not inherited: constructors, private members.

**Common trap this week:** If superclass has only a constructor with args, subclass must call
super(args) explicitly.
**Days covered:** Introducing inheritance, extending a class, single inheritance; Class access modifiers, creating Java
objects, defining constructors; Constructors in hierarchy: implicit super(), explicit super(args), this(); Calling inherited
members: super, this, hiding fields; Inheriting methods: overriding rules I

### Week 16: Mon 12 Apr 2027 - Fri 16 Apr 2027

**Phase 5 - Class Design - Overriding, hiding and abstract classes
Hint:** Overriding: same signature, covariant return, no narrower access, no broader checked
exceptions, not final/static/private.
**Assignments:**

#### 1 Legal/illegal override drill table.

#### 2 Prove fields and static methods are hidden, not overridden: access via reference type.

#### 3 Abstract class with constructor, concrete subclass implementing all abstract methods.

**Common trap this week:** Calling an overridden method from superclass constructor runs subclass
version before subclass fields initialise.
**Days covered:** Overriding: access, return type (covariant), exceptions; Hiding static methods, private/final methods
cannot be overridden; Inheriting variables: field hiding, reference type decides field access; Abstract classes: defining,
abstract methods, concrete subclass; Extending an abstract class, abstract class constructors

### Week 17: Mon 19 Apr 2027 - Fri 23 Apr 2027

**Phase 5 - Class Design - Interfaces and polymorphism
Hint:** Interface variables are public static final; interface methods are public abstract unless
default/static.
**Assignments:**

#### 1 Implement two interfaces with same default method: resolve conflict.

#### 2 Call static interface method via interface name only.

#### 3 Reference vs object table: what can I call, what runs.

**Common trap this week:** A class can extend one class but implement many interfaces; interface
extends interface(s), implements nothing.


**Days covered:** Implementing interfaces, defining an interface; Inheriting/extending interfaces, multiple interfaces;
Interface variables (public static final), default methods I; Default method conflicts, static interface methods;
Polymorphism: object type vs reference type

### Week 18: Mon 26 Apr 2027 - Fri 30 Apr 2027

**Phase 5 - Class Design - Casting, virtual methods and Phase 5 mock
Hint:** Casting: upcast safe/implicit, downcast explicit and can throw ClassCastException at runtime.
**Assignments:**

#### 1 instanceof guard before downcast lab.

#### 2 Virtual dispatch trace through 3 levels.

#### 3 Polymorphic parameter: method taking superclass/interface type.

**Common trap this week:** Compiler checks reference type for method availability; runtime object
decides overridden implementation.
**Days covered:** Casting objects: upcast implicit, downcast explicit, ClassCastException; Virtual methods and
polymorphic parameters; Polymorphism and overriding, Summary, Exam Essentials; Chapter 5 Review Questions
timed, check answers; PHASE 5 MOCK (File 3, 30 questions, 65 min) and review

### Week 19: Mon 03 May 2027 - Fri 07 May 2027

**Phase 6 - Exceptions - Exception types and try-catch-finally
Hint:** Catch order matters: subclass before superclass, or unreachable catch compile error.
**Assignments:**

#### 1 Draw Throwable hierarchy from memory.

#### 2 Try-catch-finally flow: exception in try, in catch, in finally.

#### 3 throw vs throws examples for checked and unchecked.

**Common trap this week:** finally almost always runs, even with return in try; return in finally
overrides return in try.
**Days covered:** Understanding exceptions, role of exceptions, exception types; Throwing an exception, using a try
statement; finally block, catching various types, catch order; Throwing a second exception, finally pitfalls, common
exception types intro; Runtime exceptions: the list you must recognise

### Week 20: Mon 10 May 2027 - Fri 14 May 2027

**Phase 6 - Exceptions - Checked exceptions, Errors and Phase 6 mock
Hint:** Checked exceptions: handle or declare. Runtime exceptions and Errors: no such requirement.
**Assignments:**

#### 1 Table: runtime vs checked vs Error examples from SG pp.314-318.

#### 2 Override method narrowing/broadening checked exceptions drill.

#### 3 Print exception three ways and note output difference.

**Common trap this week:** NumberFormatException is a RuntimeException (subclass of
IllegalArgumentException), despite sounding checked.
**Days covered:** Checked exceptions and Errors; Calling methods that throw, subclasses and overriding exception rules;
Printing an exception, Summary, Exam Essentials; Chapter 6 Review Questions timed, check answers; PHASE 6 MOCK
(File 3, 30 questions, 60 min) and review

### Week 21: Mon 17 May 2027 - Fri 21 May 2027

**Integration - Selected API and cumulative revision - Reconnect every objective; first
full-book consolidation**


**Hint:** Integration week is about connections: e.g. ArrayList + lambda + exception + polymorphism in
one snippet.
**Assignments:**

#### 1 Objective checklist self-test closed-book.

#### 2 Redo Assessment Test and compare with Week 1.

#### 3 Top-10 error list pinned above desk.

**Common trap this week:** Re-reading passively. Every revision session must produce answers, traces
or code.
**Days covered:** Selected API sprint: String, StringBuilder, ArrayList, date/time, lambda; Java basics + operators/loops
essentials; Core APIs + methods/encapsulation essentials; Inheritance + exceptions essentials; Assessment Test redo
closed-book, compare with Week 1

### Week 22: Mon 24 May 2027 - Fri 28 May 2027

**Exam Simulation I - Book practice exam - PT Chapter 10 under exam conditions, then repair
Hint:** Book practice exam is longer (80q) than current Oracle listing (56q). Treat it as endurance
training.
**Assignments:**

#### 1 One-sitting PT Ch.10 with time checkpoints every 20 questions.

#### 2 Classify every miss into knowledge/tracing/compile-trap/time.

#### 3 Repair weakest objective with fresh questions, not rereading alone.

**Common trap this week:** Checking answers mid-test destroys the simulation value. Finish first.
**Days covered:** Dump-style training Set A (File 4, Q1-30) timed 60 min; PT OCA Practice Exam in ONE sitting (book
format: 80 questions, 150 min); Review PT Ch.10 answers, classify every miss; Targeted repair: weakest objective 1;
Targeted repair: weakest objective 2 + Dump Set B (File 4, Q31-60)

### Week 23: Mon 31 May 2027 - Fri 04 Jun 2027

**Exam Simulation II - Objective sprints - Second pass through PT objective chapters at speed
Hint:** Speed comes from recognition: compile-or-not first, then trace, then options.
**Assignments:**

#### 1 Objective sprints at 1 minute/question average.

#### 2 Flag-and-return practice: never spend >3 minutes on first pass.

#### 3 Write one-sentence trap summary for each miss.

**Common trap this week:** Spending 5 minutes on one question and rushing the last 10.
**Days covered:** Sprint: Java basics + data types; Sprint: operators, arrays, loops; Sprint: methods, encapsulation,
inheritance; Sprint: exceptions + selected API; Timed mixed 56-question set (external mock or File 4 reshuffled)

### Week 24: Mon 07 Jun 2027 - Fri 11 Jun 2027

**Weak-Area Sprint - Compile traps and tracing - Turn your error log into marks
Hint:** Your error log is now the syllabus. Study your traps, not the whole book again.
**Assignments:**

#### 1 Compile-or-not drill set from missed pool.

#### 2 Paper trace tables for loops/polymorphism/finally.

#### 3 Five decision trees from memory.


**Common trap this week:** Repeating a mock immediately and memorising answers instead of rules.
Wait 48h+ and change values.
**Days covered:** Compile-or-not drills across all chapters; Output-tracing drills: loops, increments, polymorphism,
finally; API signature recall: String, StringBuilder, ArrayList, Arrays, Period, formatter; Decision trees: overloading,
overriding, casting, catch order, access; Timed mixed 56-question set + review

### Week 25: Mon 14 Jun 2027 - Fri 18 Jun 2027

**Final Simulation - Dress rehearsal - Final mock, repair, taper begins
Hint:** Dress rehearsal: same time of day as real exam if possible, same breaks (none), scrap paper
only.
**Assignments:**

#### 1 Final Mock 56/120 in one sitting.

#### 2 Review explanations, repair only repeated errors.

#### 3 Verify Oracle booking, ID and proctor/centre rules.

**Common trap this week:** Cramming new material after final mock. Repair, taper, sleep.
**Days covered:** FINAL MOCK (File 3): 56 questions, 120 min, closed book, one sitting; Review Final Mock explanations,
classify every miss; Repair weakest 2 topics only, light drills; Second timed set: external mock / PT Ch.10 missed
reshuffled / File 4; Taper: cheat-sheet recall, exam logistics, verify Oracle format/booking

### Week 26: Mon 21 Jun 2027 - Fri 25 Jun 2027

**Exam Week - Light revision and rest - No new material; confidence and sleep
Hint:** Confidence is a performance factor. Light recall, early nights.
**Assignments:**

#### 1 Five tables from memory: defaults, precedence, hierarchy, signatures, access.

#### 2 30 rapid traps, then stop.

#### 3 Logistics check and rest.

**Common trap this week:** All-night cramming the day before. SG App. B p.366 says the opposite for a
reason.
**Days covered:** 30 rapid traps (File 4 answer-key scan after attempting); Light mixed 25 questions, untimed review;
Final recall: defaults, precedence, exception hierarchy, API signatures, access matrix; Rest / walk, documents and
logistics check, early night; OPTION A: Exam day (Fri 25 Jun) OR light final review if exam booked Mon 28 Jun 2027

## Code-from-memory checklist (Weeks 24-26)

You are ready when you can write these without looking, then check against SG:

#### lPrimitive types, ranges, defaults for fields; local definite-assignment rule.

#### lOperator precedence groups and numeric promotion rules.

#### lString, StringBuilder, ArrayList, Arrays method signatures used in SG Ch.3.

#### lAccess matrix (private/default/protected/public) and protected-through-subclass rule.

#### lOverload resolution ladder; overriding rules; hiding vs overriding.

#### lThrowable hierarchy with runtime/checked/Error examples.

#### lLocalDate/Time/DateTime creation, Period, DateTimeFormatter patterns.

#### lPredicate lambda valid forms.


