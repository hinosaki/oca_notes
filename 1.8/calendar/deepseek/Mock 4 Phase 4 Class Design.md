Mock 4 — Phase 4: Class Design
Time: 60 minutes. Questions: 30.

A Java class can extend:
A) multiple classes B) one class C) no class D) only interfaces

A constructor in a subclass must call super():
A) never B) as its first statement if no this() call C) after initialization D) only if the parent is abstract

Private members of a superclass are:
A) directly inherited
B) not directly accessible in the subclass
C) always public in the subclass
D) overridden automatically

A protected member is inherited by:
A) only same-package classes
B) subclasses in other packages
C) no classes
D) only final classes

Which is required for a valid override?
A) same method name and parameter list, compatible return type
B) same return type only
C) different parameter list
D) final method

A static method in a subclass with the same signature as a static method in the parent is:
A) overridden B) hidden C) overloaded D) illegal

An instance method cannot override:
A) a public method B) a static method C) a protected method D) an abstract method

Variables in Java are:
A) polymorphic
B) not polymorphic; they are hidden
C) always static
D) always final

An abstract class can contain:
A) constructors and concrete methods
B) only abstract methods
C) no fields
D) no constructors

An abstract method cannot be:
A) public B) protected C) final D) package-private

A concrete subclass of an abstract class must:
A) implement all abstract methods
B) be abstract
C) have no constructors
D) be final

An interface can contain:
A) abstract methods, default methods, static methods
B) constructors
C) instance fields
D) final methods only

Interface variables are implicitly:
A) private
B) public static final
C) protected
D) instance variables

If two interfaces provide the same default method, the implementing class must:
A) ignore it
B) override it
C) be abstract
D) choose one automatically

Polymorphism means:
A) one reference type can refer to different object types
B) multiple inheritance of classes
C) method overloading
D) static binding only

What is printed?

java
class P { void m() { System.out.print("P"); } }
class C extends P { void m() { System.out.print("C"); } }
P p = new C();
p.m();
A) P B) C C) PC D) compile error

What is printed?

java
class P { static void s() { System.out.print("P"); } }
class C extends P { static void s() { System.out.print("C"); } }
P p = new C();
p.s();
A) P B) C C) PC D) compile error

What is printed?

java
P p = new C();
C c = (C) p;
A) compile error
B) valid if the object is actually a C
C) always ClassCastException
D) always NullPointerException

What is the result of null instanceof Object?
A) true B) false C) compile error D) NullPointerException

A polymorphic parameter can accept:
A) only the declared type
B) any subtype of the declared type
C) only Object
D) only interfaces

super.method() calls:
A) the current class method
B) the parent implementation
C) a static method
D) nothing

this refers to:
A) the current object
B) the parent object
C) the class
D) the constructor

Constructor chaining uses:
A) this()
B) super()
C) both this() and super()
D) new()

An abstract class:
A) can be instantiated
B) cannot be instantiated
C) must be final
D) cannot have constructors

A class that implements an interface but does not implement all abstract methods must be:
A) final
B) abstract
C) static
D) public

A default interface method can be:
A) overridden by an implementing class
B) never overridden
C) static only
D) final only

A static interface method is:
A) inherited by implementing classes
B) not inherited by implementing classes
C) always abstract
D) always default

Covariant return types mean:
A) the override can return a subtype
B) the override must return void
C) the override must return the same primitive
D) return type is ignored

Object o = new C(); o.toString(); uses:
A) static binding to Object
B) dynamic dispatch to C.toString() if overridden
C) compile error
D) always Object.toString()

Which statement is true?
A) private methods are overridden.
B) static methods are overridden.
C) instance methods can be overridden.
D) variables are overridden.

Mock 4 — Answer key and explanations
B — Java supports single class inheritance.

B — super() must be first unless this() is first.

B — private members are not directly accessible.

B — protected is inherited by subclasses.

A — override requires compatible signature and return type.

B — static methods are hidden.

B — an instance method cannot override a static method.

B — variables are hidden, not polymorphic.

A — abstract classes can have constructors and concrete methods.

C — abstract cannot be final.

A — concrete subclass must implement abstract methods.

A — interfaces support abstract, default, and static methods.

B — interface variables are public static final.

B — the class must override the conflicting default.

A — polymorphism uses a supertype reference for subtype objects.

B — instance method dispatch uses the object type.

A — static method dispatch uses the reference type.

B — cast is valid only if the object is a C.

B — null is not an instance of anything.

B — a supertype parameter accepts subtypes.

B — super calls the parent implementation.

A — this is the current object.

C — both are constructor-chaining tools.

B — abstract classes cannot be instantiated.

B — the class must be abstract.

A — default methods can be overridden.

B — static interface methods are not inherited.

A — covariant returns are subtype returns.

B — instance methods use dynamic dispatch.

C — instance methods can be overridden.


