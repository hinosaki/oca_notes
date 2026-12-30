# INDEX

- [Chapter 01](#Java-building-blocks)


# Java building blocks
A *class* is essentialy a building block of code.  
An *object* is a runtime instance of a class in memory.
text2

A class has *methods* which are functions/procedures and *fields* which are basically variables.  
Fields keep the states of the program and methods work on that state.  

The simplest java class is this

```java

public class Animal {
}

```

check at this code:

```java
1: public class Animal {
2:   String name;
3:   public String getName() {
4:     return name;
5:   }
6:   public void setName(String newName) {
7:     name = newName;
8:   }
9: }
```
*void* no value is returned  
values passed to the method are called *parameters*  
the full declaration of a method is called *method signature*  

**Comments**

```java
\\ This is a comment

multiline comment using Javadoc format

/**
* line1
* line2
* @author author_name
*/

```


be careful to this error:

```java
/*
* /* some_text */
*/

```

Usually a java class has its own file and the filename's name is the same of the class' filename.  
The visibility of the class is *public* and can be called by everybody.  
But it's possibile to put two classes in the same file:  

```java
1: public class Animal {
2:   private String name;
3: }
4: class Animal2 {
5: }
```

If you are using a public class its filename must be the same of class name.
