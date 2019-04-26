## ΞVΞ Language

ΞVΞ stands for "Extensible Virtual Environment". It is a hosted scripting language designed for back-end services, test automation, pipelines and data transformation scripts. EVE is domain specific and interpreted: DSL

## Quality goals

EVE is engineered for high quality enterprise business applications:

| # | Goal Summary  |  Details
|---|---------------|---------------------------------------------------------------
| 1 | comprehensive | readable, natural, easy to learn and use
| 2 | maintainable  | refactoring friendly, easy to debug using a simple text editor
| 3 | versatile     | multi-paradigm, with familiar design and structures 

## Design principles

Some design principles for EVE:

* EVE is pragmatic easy to learn and productive;
* EVE is designed to be versatile and compatible;
* EVE is modular, all modules have same structure;
* EVE is extensible: component oriented;
* EVE is a verbose English based language;

# Program Example

```
*********************************************************
**   This is a simple program example written in EVE
*********************************************************
import
  from console use print;
  
*********************************************************
function: add(Integer: p1, p2) => Integer
process
  result := p1+p2;
return;

*********************************************************
method: main(Integer: param1, param2)
  Integer v_var; -- local variable
process
  print("param1:#n, param2:#n" <+ (param1,param2))
  v_var := add(param1, param2)
  print("result:",v_var)
return.
```

## Syntax Highlights
* EVE syntax is case sensitive,
* EVE syntax is using only American ASCII symbols, 
* Keywords are using lowercase letters,
* Data types start with one capital letter,
* Variable type is specified before identifier,
* End of statement ";" is mandatory
* Use "**" to prefix a single line comment 
* Use ":" to after identifier type or category
* Use ":=" to assign values to new variables
* The function result type is defined after symbol: =>
* One method or function is ending with "return;" keyword
* One block of code is ending with: "ready;" keyword
* Last method or function in a module is ending with "."

### Compared to Java
* Java is pure object oriented language, while ΞVΞ is multi-paradigm. Developers can decide when is the case to declare a class and when to use only: functions or methods. We believe Java is too restrictive and therefore the learning curve for Java is very steep in comparison to EVE.
* In Java comparison between two string using "==" is shallow, like in ΞVΞ but there is no deep comparison operator. In EVE symbol equal "=" is performing deep value comparison. 
* In Java operator "=" is used for assign statement while ΞVΞ is using ":=". There is a fundamental difference how this operator works: It transfer a deep copy of an object. In Java there is no "deep copy" operator. Assignments are "by value" or "by reference" depending on the value type.
* In Java you can have one single public class in a file. We believe this is an arbitrary restriction, so this restriction is lifted in ΞVΞ, you can have as many public classes as you want in a single module.
* In Java you must use "New" keyword to initialize an object. ΞVΞ use ":=" operator that can initialize an object using a constructor call or can clone an existing object. ΞVΞ do not use operator "New".
* In Java you can declare a variable anywhere. ΞVΞ is more organized, you can declare variables only in declaration regions. However, you can define a local context to define variables only when you need them. 

## Coding rules
When you use ΞVΞ here are some basic practice rules:

1. Divide a complex problem into small modules;
1. Type declarations are mandatory, but can be partial; 
1. Use local scope for native transient variables; 
1. Use global scope for reusable data sets and constants;
1. When you create identifiers think of them as language extension;
1. Use explicit loops and stacks not recursive functions;
1. Do not be afraid of long processes;
1. Do not create functionality that is not required;

**Read next:** [Syntax Index](https://github.com/sage-code/eve/blob/master/manual/overview.md)  