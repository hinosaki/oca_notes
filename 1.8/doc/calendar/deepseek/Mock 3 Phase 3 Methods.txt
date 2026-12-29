Mock 3 — Phase 3: Methods and Encapsulation
Time: 60 minutes. Questions: 30.

Overloading is based on:
A) return type B) method name and parameter list C) access modifier D) method body

Which access modifier allows access from every class?
A) private B) default C) protected D) public

Which access modifier is package-private by default?
A) private B) no modifier C) protected D) public

A protected member can be accessed:
A) only in the same class
B) in the same package and by subclasses in other packages
C) only in subclasses
D) nowhere outside the class

What is the result of calling an instance method directly from a static method?
A) valid
B) compile error: non-static method cannot be referenced from a static context
C) runtime exception
D) valid only if the method is final

A static variable is:
A) unique per object
B) shared by all objects of the class
C) always final
D) only accessible in the same package

When does a static initializer run?
A) every time an object is created
B) once when the class is loaded
C) after every constructor
D) only when explicitly called

Which is a valid static import?
A) import static java.lang.Math.*;
B) import java.lang.Math.static.*;
C) static import java.lang.Math;
D) import static java.lang.Math;

Java passes arguments by:
A) reference for all types
B) value for all types
C) value for primitives and reference copy for objects
D) name

A method receives an object reference and calls a setter. What happens?
A) the caller’s object state can change
B) the caller’s reference is reassigned
C) compile error
D) only a copy of the object changes

A constructor:
A) has a return type
B) must be void
C) has no return type
D) is always public

When is a default constructor provided?
A) always
B) only when no constructor is declared
C) only when the class is abstract
D) only when the class is final

Which constructor call must be the first statement?
A) this() B) super() C) both this() and super() D) new()

A final instance field must be:
A) initialized exactly once
B) initialized every time
C) static
D) public

Which initialization order is correct?
A) constructor, instance init, static init
B) static init, instance init, constructor
C) instance init, static init, constructor
D) constructor, static init, instance init

Encapsulation is best described as:
A) public fields
B) private fields with controlled access
C) multiple inheritance
D) static methods

An immutable class should:
A) have public non-final fields
B) have private final fields and no setters
C) have only static fields
D) allow subclassing without restriction

Which lambda is valid for Predicate<String> p?
A) p = s -> s.isEmpty();
B) p = (String s) -> s.isEmpty();
C) p = s -> { return s.isEmpty(); };
D) all of the above

What is the type of x in (x) -> x + 1?
A) int always
B) inferred from context
C) Object
D) compile error

Varargs parameter must be:
A) first
B) last
C) static
D) final

What is the result of void m(int... a) and void m(int[] a) in the same class?
A) valid overload
B) compile error: same signature
C) valid if one is static
D) runtime exception

Which method declaration is valid?
A) public static void m()
B) static public void m()
C) both A and B
D) void public m()

An abstract method cannot be:
A) public B) protected C) private D) package-private

A method with void return type can:
A) use return;
B) use return 1;
C) use return null;
D) not use return at all

What is the result of int x = 5; x = x++ + ++x; in a method?
A) x = 10 B) x = 11 C) x = 12 D) compile error

Which is true about a static method?
A) It can be overridden.
B) It can be hidden by a subclass static method.
C) It can access this.
D) It must be final.

For overloads m(int) and m(Integer), what does m(null) call?
A) m(int)
B) m(Integer)
C) compile error: ambiguous
D) runtime exception

A final local variable:
A) can be reassigned once
B) cannot be reassigned after initialization
C) must be static
D) is automatically initialized to null

A lambda can capture a local variable only if it is:
A) static
B) effectively final
C) volatile
D) public

Which is true about method overloading and return type?
A) Return type alone can distinguish overloads.
B) Return type cannot be used to distinguish overloads.
C) Overloads must have different access modifiers.
D) Overloads must be static.

Mock 3 — Answer key and explanations
B — overloads differ by parameter list, not return type.

D — public is accessible everywhere.

B — no modifier means package-private.

B — protected is package access plus subclass access.

B — static context cannot directly use instance members.

B — static fields belong to the class, shared by objects.

B — static initializers run once at class load.

A — static import uses import static.

B — Java is always pass-by-value.

A — the copied reference points to the same object, so state can change.

C — constructors have no return type.

B — default constructor is inserted only if no constructor is declared.

C — this() or super() must be first.

A — final fields must be assigned once.

B — static, instance, constructor.

B — encapsulation hides fields and exposes controlled access.

B — immutable classes use private final fields and no setters.

D — all forms are valid.

B — lambda parameter types are inferred from context.

B — varargs must be the last parameter.

B — varargs and array parameter have the same erasure/signature.

C — modifier order public static and static public are both legal.

C — abstract methods cannot be private.

A — return; is valid for void.

C — same evaluation order as Mock 1: 5 + 7 = 12.

B — static methods are hidden, not overridden.

B — int is not applicable to null; Integer is.

B — final local variables cannot be reassigned.

B — captured locals must be effectively final.

B — return type alone cannot distinguish overloads.
