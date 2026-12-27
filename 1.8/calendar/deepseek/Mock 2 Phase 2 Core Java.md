Mock 2 — Phase 2: Core Java APIs
Time: 60 minutes. Questions: 30.

What is printed?

java
String s = "hello";
s.toUpperCase();
System.out.println(s);
A) HELLO B) hello C) compile error D) null

What is printed?

java
String a = new String("hi");
String b = "hi";
System.out.println(a == b);
A) true B) false C) compile error D) null

What is printed?

java
String a = "java";
String b = "java";
System.out.println(a == b);
A) true B) false C) compile error D) null

What is printed?

java
StringBuilder sb = new StringBuilder("A");
sb.append("B").append("C");
System.out.println(sb);
A) A B) AB C) ABC D) ABC plus a newline only

Which is true about StringBuilder vs StringBuffer?
A) StringBuilder is synchronized.
B) StringBuffer is synchronized.
C) Both are immutable.
D) StringBuffer is faster than StringBuilder.

What does "abcdef".substring(1, 3) return?
A) "abc" B) "bc" C) "bcd" D) "cd"

What does "java".charAt(1) return?
A) 'a' B) 'j' C) 'v' D) compile error

What does "java".indexOf('v') return?
A) 0 B) 1 C) 2 D) 3

What does "java".replace('a', 'o') do?
A) modifies the original String
B) returns a new String "jovo"
C) returns "java"
D) compile error

What is printed?

java
String s = "A";
s = s.concat("B");
System.out.println(s);
A) A B) AB C) compile error D) null

What does new StringBuilder("abc").reverse().toString() return?
A) "abc" B) "cba" C) "cb" D) compile error

Which array declaration is valid?
A) int[] a = {1,2,3};
B) int a[] = new int[3]{1,2,3};
C) int[] a = new int[3] {1,2,3};
D) int[3] a = {1,2,3};

What are the default values of new int[3]?
A) null B) 0 C) -1 D) compile error

How do you get the length of an array a?
A) a.length() B) a.length C) a.size() D) a.size

What does Arrays.sort(a) do?
A) returns a new sorted array only
B) sorts the original array in place
C) sorts only strings
D) throws an exception

What is required before Arrays.binarySearch(a, key) gives a meaningful result?
A) the array must be sorted
B) the array must be empty
C) the array must contain only primitives
D) the array must be multidimensional

What is printed?

java
ArrayList<Integer> list = new ArrayList<>();
list.add(1); list.add(2); list.add(3);
list.remove(1);
System.out.println(list);
A) [1, 3] B) [2, 3] C) [1, 2] D) [1, 2, 3]

What is printed?

java
ArrayList<Integer> list = new ArrayList<>();
list.add(1); list.add(2);
list.remove(Integer.valueOf(1));
System.out.println(list.size());
A) 0 B) 1 C) 2 D) compile error

Which comparison is guaranteed true?
A) Integer.valueOf(127) == Integer.valueOf(127)
B) Integer.valueOf(200) == Integer.valueOf(200)
C) new Integer(1) == new Integer(1)
D) Integer.valueOf(1).equals(new Integer(1)) — no, this is also true but not a comparison of ==

For question 19, choose the guaranteed == result: A.

What does Integer.parseInt("42") return?
A) Integer object B) int C) String D) long

What is printed?

java
List<Integer> list = new ArrayList<>();
list.add(1);
list.add(2);
System.out.println(list.size());
A) 0 B) 1 C) 2 D) compile error

What is printed?

java
LocalDate d = LocalDate.of(2027, 1, 1);
d.plusDays(1);
System.out.println(d);
A) 2027-01-02 B) 2027-01-01 C) compile error D) 2027-01-01T00:00

Which class is immutable?
A) StringBuilder B) LocalDate C) ArrayList D) StringBuffer

What does Period.ofMonths(1) represent?
A) one month B) one day C) one year D) one hour

Which formatter pattern prints 2027-01-01?
A) "yyyy-MM-dd" B) "dd-MM-yyyy" C) "MM/dd/yyyy" D) "YYYY-MM-DD"

What does LocalTime.of(12, 0) represent?
A) noon B) midnight C) 12 days D) compile error

Which is a valid varargs method?
A) void m(int... x)
B) void m(int x...)
C) void m(...int x)
D) void m(int... x, int y)

What does m() do for void m(int... x)?
A) compile error: varargs requires at least one argument
B) valid; x is an empty array
C) runtime exception
D) valid; x is null

Which is true about String.format?
A) It modifies the format String.
B) It returns a formatted String.
C) It only works with LocalDate.
D) It throws an exception for %s.

What is printed?

java
String s = "A";
StringBuilder sb = new StringBuilder("A");
s.concat("B");
sb.append("B");
System.out.println(s + sb);
A) AA B) ABAB C) AAB D) ABB

Mock 2 — Answer key and explanations
B — Strings are immutable; toUpperCase() returns a new String.

B — new String() creates a separate object; == compares references.

A — string literals are pooled; both references point to the same object.

C — append returns the same StringBuilder, allowing chaining.

B — StringBuffer methods are synchronized.

B — substring(1,3) returns characters at indexes 1 and 2.

A — index 1 is 'a'.

C — 'v' is at index 2.

B — replace returns a new String; original is unchanged.

B — reassignment captures the new String.

B — reverse() reverses in place and returns the builder.

A — array initializer with declaration is valid.

B — numeric arrays default to 0.

B — arrays use the length field.

B — Arrays.sort sorts the original array.

A — binary search requires sorted input.

A — remove(1) removes index 1, value 2.

B — remove(Integer.valueOf(1)) removes the object 1; size is 1.

A — the Integer cache guarantees −128 to 127.

B — parseInt returns primitive int.

C — both adds succeed; size is 2.

B — LocalDate is immutable; the return value is ignored.

B — LocalDate is immutable.

A — Period.ofMonths(1) represents one month.

A — yyyy-MM-dd is the ISO-style pattern.

A — LocalTime.of(12,0) is noon.

A — varargs syntax is type... name.

B — varargs can receive zero arguments; the parameter is an empty array.

B — String.format returns a new formatted String.

C — s.concat("B") is ignored; sb.append("B") changes sb; output is "A" + "AB".


