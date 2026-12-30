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
String name --> the variable *name* is of type String
public String getName() --> *public* the method can be called by other classes  
                            *void* is the return type of the class
```
