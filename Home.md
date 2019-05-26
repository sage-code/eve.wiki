## EVE Language

EVE is a domain specific language for back-end data services. It has one specific purpose: to enable data replication between two databases. It is a Turing complete language so it can be used for general programming.

## EVE Function

EVE has 3 main functions: Extract View Export.

| # | Goal Summary  |  Details
|---|---------------|--------------------------------------------------------------------------
| 1 | Extract       | Extract data from data source
| 1 | View          | Create visual data representation
| 2 | Export        | Export data to designated data storage

## EVE Design

* EVE is verbose: use English based ASCII language;
* EVE is modular: a module can be imported in other modules;
* EVE is descriptive: it use SQL to access data from databases;

# Program Example

```
*********************************************************
**   This is a simple program example written in EVE
*********************************************************
import
  con := $lib.console:(*);
  
** declare a function
function: add(Integer: p1, p2) => Integer: (p1+p2);

** declare a method
method main(Integer: param1, param2):
  Integer: v_var;
process
  con.print "param1:#n, param2:#n" <+ (param1, param2);
  v_var := add(param1, param2);
  con.print("result:",v_var);
return;
```

## Syntax Highlights

EVE is case sensitive English based declarative programming language.

**Attributes:**

* EVE is using only American ASCII symbols, 
* Keywords are using lowercase letters,
* Data types start with one capital letter,
* Variable type is specified before identifier,
* Use "**" before a single line comment,
* Use ":" to define identifier type or category,
* Use ":=" to assign values to new variables,
* Functions are based on a single expression,
* One method is ending with "return" keyword;
* Support nested statements indented at two spaces;
* One statement is ending with ";"

## Compared to Java

* EVE is a pragmatic multi-paradigm language. You can use objects, statements, methods and functions to create a full application. Only expert developers need to create new class. Java is pure object oriented, therefore the learning curve for Java is very steep.
* In EVE symbol equal "=" is performing a deep value comparison while "==" perform a shallow comparison. In Java there is no deep comparison operator, only shallow comparison "==". 
* In EVE I'm using ":=" to assign "by value". Operator "=" is a relation operator and it create a Logical response: True or False. It can not be used for assignment.
* In EVE I'm using ":+" to assign "by copy". In Java this operation is called "deep copy" and it require call of method "clone()" that is harder to remember. I think an operator is better choice for this purpose.
* In Java you must use "New" keyword to initialize an object. Most beginners forget to use this keyword. EVE use ":=" operator that can initialize new reference or reset a reference.
* In Java you can have one single public class in a file. We believe this is an arbitrary restriction. One EVE module can have as many public classes as you want.
* In Java you can declare a variable anywhere. EVE is more organized, you can declare variables only in declaration regions. However, you can define a local context to define variables only when you need them.
* In Java you can use _"try"_ block to handle exceptions. EVE do not have exception block. Any method can have an exception handling region using keyword: _recover_.

**Read next:** [User Manual](https://github.com/sage-code/eve/blob/master/manual/readme.md)  