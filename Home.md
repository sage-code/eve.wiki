## EVE Environment

EVE is a general purpose virtual environment: EVE stands for  _Effective Virtual Environment_.

## EVE Goals

| # | Goal Summary  |  Details
|---|---------------|--------------------------------------------------------------------------
| 1 | efficient     | designed for modern computers with multi-code processors
| 2 | productive    | enable developers create large programs, easy to refactor and maintain
| 3 | comprehensive | use a familiar design and concepts so developers can understand it

## EVE Language

EVE is a programmable virtual environment using EVE language.

* EVE is a verbose English based ASCII language;
* EVE is a pragmatic, designed for productivity;
* EVE is modular. A module can be imported in other module;
* EVE is extensible. You can create and share a library;

# Program Example

```
*********************************************************
**   This is a simple program example written in EVE
*********************************************************
import
  con := $lib.console:(*);
  
*********************************************************
function: add(Integer: p1, p2) => Integer: (p1+p2)
*********************************************************

method: main(Integer: param1, param2) => ()
  Integer: v_var;
process
  con.print "param1:#n, param2:#n" <+ (param1, param2);
  v_var := add(param1, param2);
  con.print("result:",v_var);
return;
```

## Syntax Highlights

* EVE is case sensitive,
* EVE is using only American ASCII symbols, 
* Keywords are using lowercase letters,
* Data types start with one capital letter,
* Variable type is specified before identifier,
* Use "**" before a single line comment,
* Use ":" to define identifier type or category,
* Use ":=" to assign values to new variables,
* Functions are based on a single expression,
* One statement is ending with ";"
* One method is ending with "return" keyword.

## Coding strategy

1. Divide a complex problem into multiple scripts;
1. When you are not decided, create parameters;
1. Use local scope for transient variables; 
1. Use global scope for large data sets and constants;
1. Use explicit loops and stacks not recursive functions;
1. Do not be afraid of long processes;
1. Do not create functionality that is not required;

## Compared to Java

* Java is pure object oriented language, while EVE is multi-paradigm. Developers can decide when is the case to declare a class. We believe Java is too restrictive and therefore the learning curve for Java is very steep in comparison to EVE.
* In Java comparison between two string using "==" is shallow, like in EVE but there is no deep comparison operator. In EVE symbol equal "=" is performing deep value comparison. 
* In Java operator "=" is used for assign. In EVE I'm using ":=". There is a fundamental difference how this operator works: In EVE it transfer a deep copy if the object. For reference transfer you can use "::". 
Assignments are "by value" or "by reference" depending on the value type.
* In Java you can have one single public class in a file. We believe this is an arbitrary restriction. In ΞVΞ, you can have as many public classes as you want in a module file.
* In Java you must use "New" keyword to initialize an object. EVE use ":=" operator that can initialize an object using a constructor or can clone an existing object.
* In Java you can declare a variable anywhere. EVE is more organized, you can declare variables only in declaration regions. However, you can define a local context to define variables only when you need them.
* In Java you can use _"try"_ block to handle exceptions. EVE do not have exception block. Any method can have a single exception handler using keyword: _recover_.

**Read next:** [User Manual](https://github.com/sage-code/eve/blob/master/manual/readme.md)  