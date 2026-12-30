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
