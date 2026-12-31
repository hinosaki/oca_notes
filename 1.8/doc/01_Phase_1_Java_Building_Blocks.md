# INDEX

- [Chapter 01](#Chapter-01)



# Chapter 01

*building block* is a block of code.
*classes* are the basic of building blocks. They describe the parts and characteristics building block. 
*object* is a runtime instance of a class in memory.  
  
A class has 2 primary elements: *methods* and *fields*.  
methods = functions of the class.  
fields = variables (they containes the state of a class).  
*members* = methods + fields  

*keyword* a word with special meaning  
  
*public* keyword means that the class can be accessed by other classes  


```java
public class Animal {
  String name;
  public String getName() {
    return name;
  }
  
  public void setName(String newName) {
    name = newName;
  }
}
```  

```text
public class Animal --> the class can be accessed by other classes  
String name --> the variable name is of type String
public String getName() --> public the method can be called by other classes  
                            void is the return type of the class
                            getName() is the name of the class                         
```  

public String getName() = *method signature* is the full declaration of the method

in the method setNmae() the String newName waits a value of type String.  
int the declaration of the method newName is a *parameter*. the value passed is called *argument*


**Comments**  
  
// single line comment  

the following is a multiline comment  
```text
/*
  ..
  ..
  ..
*/
```  

be careful to this syntax:  
```text
/**  
  ..
  ..
  ..
*/
```  
  
it's a Javadoc comment and it's formatted by Java as a JavaDoc syntax

**Classes vs Files**  

Every class has its own .java file.  
Usually it's *public* so it can be called by other classes.  
If it's a *public* class the filename must match the same name's class.  
  
```java
public class Animal {
  String name;
  public String getName() {
    return name;
  }
  
  public void setName(String newName) {
    name = newName;
  }
}
```  

the file name is Animal.java  

you can put multiple classes inside a .java file. but a public class must match hte filename

```java
public class Animal2 {
  private String name;
}
class Animal {
}
```  
 the filename is Animal2.java


**main() method**  

The *main()* method is the method that is launched by the program and then managed by the Java Virtual Machine (JVM) 
that allocate system resources (CPU, memory etc etc) by the underlying system.  

```java
public class Zoo {
    public static void main(String[] args) {
        ...
    }
}
```  

1. the file must be a .java file
2. the filename must have the same class name

the .java file must be compiled by *javac* and it generates a .class file which is a *bytecode* file. A bytecode is a file
that the JVM knows how to read and to handle.  
Once generated the .class file it can be executed by java command line.  

Let's decode the main() instruction:
* *public* is an *access modifier* and it defines how the mehod can be accessed by the application
* *static* makes it possible to be launched without the creation of the object (for example it can be launched with Zoo.main() )  
  * if the class doesn't contain a main() method it returns an error
  * if the class contains a main() but it's not static it return an error
* *void* is a *return type*. In this case void = nothing. putting void it means the method doesn't return any value
* *String[]* defines an array of type String whose name is *args*. An array is a fixed size list of items (starting from index 0) 
  which is opposite of ... (three full stops) which are used for *vararg* arrays (a variable size arrays)


```java
public class Zoo {
    public static void main(String[] args) {
        System.out.println(args[0]);
        System.out.println(args[1]);
    } 
}

```

compiling with  

```text
java Zoo.java
```  

and launched with  

```java
javac Zoo element1 element2

```

In this case args[0] is *element1* and args[1] is *element2*  

in the case there are no element linke in the command:  

```java
java Zoo
```  

you will get the error (an *Exception*):  

```text
ZooException in thread "main"
java.lang.ArrayIndexOutOfBoundsException: 1
at mainmethod.Zoo.main(Zoo.java:7)
```
