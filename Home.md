## EVE Language

EVE stands for: Extract View Export. It is a domain specific language designed for data pipeline. It has one specific purpose: to enable fast data replication between two relational databases. It is a Turing complete language so it can be used for general programming.

## EVE Attributes

| # | Goal Summary  |  Details
|---|---------------|--------------------------------------------------------------------------
| 1 | versatile     | enable connection to multiple databases
| 2 | productive    | use ASCII operators easy to type
| 3 | comprehensive | use familiar keywords and easy to remember semantic

## EVE Design

* EVE is down to Earth and pragmatic language;
* EVE is a verbose English based ASCII language;
* EVE is a pragmatic, designed for productivity;
* EVE is modular. A module can be imported in other module;
* EVE is extensible. You can create reusable modules;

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

* EVE is case sensitive,
* EVE is using only American ASCII symbols, 
* EVE is indentation sensitive using two spaces,
* Keywords are using lowercase letters,
* Data types start with one capital letter,
* Variable type is specified before identifier,
* Use "**" before a single line comment,
* Use ":" to define identifier type or category,
* Use ":=" to assign values to new variables,
* Functions are based on a single expression,
* One method is ending with "return" keyword;
* One statement is ending with ";"

## Coding strategy

1. Divide a complex problem into multiple modules;
1. When you are not decided, create parameters;
1. Use global scope for large data sets and constants;
1. Use local scope for faster transient variables; 
1. Use explicit loops and stacks not recursive functions;
1. Do not be afraid of long processes;
1. Do not create functionality that is not required;

## Compared to Java

* Java is pure object oriented language, while EVE is multi-paradigm. Developers can decide when is the case to declare a class. We believe Java is too restrictive and therefore the learning curve for Java is very steep in comparison to EVE.
* In Java comparison between two string using "==" is shallow, like in EVE but there is no deep comparison operator. In EVE symbol equal "=" is performing deep value comparison. 
* In Java operator "=" is used for assign. In EVE I'm using ":=". Operator "=" is a relation operator and it create a Logical response: True or False. It can not be used for assignment.
* In Java you can have one single public class in a file. We believe this is an arbitrary restriction. In EVE module you can have as many public classes as you want.
* In Java you must use "New" keyword to initialize an object. EVE use ":=" operator that can initialize an object using a constructor or can clone reference to an existing object.
* In Java you can declare a variable anywhere. EVE is more organized, you can declare variables only in declaration regions. However, you can define a local context to define variables only when you need them.
* In Java you can use _"try"_ block to handle exceptions. EVE do not have exception block. Any method can have a single exception handler using keyword: _recover_.

**Read next:** [User Manual](https://github.com/sage-code/eve/blob/master/manual/readme.md)  