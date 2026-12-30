Mock 5 — Phase 5: Exceptions
Time: 60 minutes. Questions: 30.

Which is a checked exception?
A) NullPointerException B) IOException C) ArithmeticException D) ArrayIndexOutOfBoundsException

Which is an unchecked exception?
A) IOException B) SQLException C) NumberFormatException D) ClassNotFoundException

A try block must have:
A) only a catch
B) only a finally
C) at least one catch or finally
D) both catch and finally

finally always runs except when:
A) return is used
B) System.exit() is called
C) an exception is thrown
D) the try block is empty

Which catch order compiles?
A) catch (Exception e) then catch (IOException e)
B) catch (IOException e) then catch (Exception e)
C) both orders
D) neither order

Multi-catch syntax:
A) catch (IOException | SQLException e)
B) catch (IOException, SQLException e)
C) catch (IOException e | SQLException e)
D) catch (IOException or SQLException e)

Throwing a checked exception requires:
A) throws or a try/catch
B) nothing
C) final
D) static

throw new RuntimeException() is:
A) checked
B) unchecked
C) a compile error
D) an Error

throws appears in:
A) the method signature
B) the method body
C) the catch block
D) the class declaration

An overriding method cannot throw:
A) any exception
B) broader checked exceptions than the parent
C) runtime exceptions
D) narrower checked exceptions

What is printed?

java
try { return 1; } finally { return 2; }
A) 1 B) 2 C) compile error D) 1 then 2

What is printed?

java
try {
  throw new IllegalArgumentException();
} catch (IllegalArgumentException e) {
  System.out.print("A");
  throw new RuntimeException();
} catch (RuntimeException e) {
  System.out.print("B");
}
A) A B) AB C) B D) compile error

Which is a runtime exception?
A) IOException B) ClassNotFoundException C) NullPointerException D) SQLException

Which is a checked exception?
A) ArithmeticException B) ClassCastException C) FileNotFoundException D) NumberFormatException

Which is an Error?
A) OutOfMemoryError B) IOException C) NullPointerException D) SQLException

NumberFormatException is:
A) checked B) unchecked C) an Error D) a compile error

FileNotFoundException is:
A) checked B) unchecked C) an Error D) a compile error

Try-with-resources requires the resource to implement:
A) AutoCloseable
B) Serializable
C) Cloneable
D) Runnable

Which method prints the stack trace?
A) printStackTrace()
B) getMessage()
C) toString()
D) getCause()

Which method returns the exception message?
A) printStackTrace()
B) getMessage()
C) throw()
D) catch()

catch (Exception e) catches:
A) only checked exceptions
B) only runtime exceptions
C) both checked and runtime exceptions
D) only Error

throw vs throws:
A) throw declares, throws throws
B) throw throws, throws declares
C) both declare
D) both throw

What is printed?

java
try {
  System.out.print("A");
  return;
} finally {
  System.out.print("B");
}
A) A B) AB C) B D) compile error

What is printed?

java
try {
  throw new RuntimeException();
} catch (Exception e) {
  System.out.print("C");
}
A) C B) compile error C) runtime exception D) nothing

What is the result of throw null;?
A) compile error
B) NullPointerException
C) nothing
D) Error

What is the result?

java
void m() {
  try { }
  catch (IOException e) { }
}
A) valid
B) compile error: IOException is never thrown in the try block
C) runtime exception
D) valid only if m declares throws IOException

Which is true?
A) Error is not a Throwable.
B) RuntimeException extends Exception.
C) checked exceptions extend RuntimeException.
D) Throwable extends Exception.

A finally block can:
A) contain return
B) not contain return
C) only print
D) not throw

What is printed?

java
try {
  System.out.print("T");
  throw new RuntimeException();
} catch (RuntimeException e) {
  System.out.print("C");
} finally {
  System.out.print("F");
}
A) TC B) TF C) TCF D) CF

Which exception is thrown by integer division by zero?
A) NullPointerException B) ArithmeticException C) NumberFormatException D) IndexOutOfBoundsException

Mock 5 — Answer key and explanations
B — IOException is checked.

C — NumberFormatException is unchecked.

C — try needs catch or finally.

B — System.exit() prevents finally.

B — subclass catch must come before superclass catch.

A — multi-catch uses |.

A — checked exceptions need throws or handling.

B — RuntimeException is unchecked.

A — throws is in the method signature.

B — overrides cannot broaden checked exceptions.

B — finally return overrides the try return.

A — the second exception is thrown from the catch and is not caught by a sibling catch.

C — NullPointerException is runtime.

C — FileNotFoundException is checked.

A — OutOfMemoryError is an Error.

B — NumberFormatException is unchecked.

A — FileNotFoundException is checked.

A — try-with-resources requires AutoCloseable.

A — printStackTrace() prints the trace.

B — getMessage() returns the message.

C — Exception catches both checked and runtime.

B — throw throws; throws declares.

B — finally runs before the method returns.

A — RuntimeException is an Exception.

B — throw null produces NullPointerException.

B — IOException is checked and never thrown in the try.

B — RuntimeException extends Exception.

A — finally can contain return.

C — try prints T, catch prints C, finally prints F.

B — integer division by zero throws ArithmeticException.


