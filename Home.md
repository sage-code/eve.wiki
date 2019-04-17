## ΞVΞ Language

ΞVΞ stands for "Extensible Virtual Environment". ΞVΞ is a hosting a scripting language designed for efficient back-end services, test automation, pipelines and data transformation scripts and cloud computing.  

## Quality goals

EVE is engineered for high quality enterprise business applications:

| # | Goal Summary  |  Details
|---|---------------|---------------------------------------------------------------
| 1 | comprehensive | readable, natural, easy to learn and use
| 2 | maintainable  | refactoring friendly, easy to debug using a simple text editor
| 3 | versatile     | multi-paradigm, with familiar design and structures 

## Design principles

Some design principles we have used for EVE.

* EVE is modular. We separate concerns in modules;
* EVE designed to be versatile and compatible;
* EVE implements only features that you need;
* EVE is pragmatic easy to learn and productive;

# Program Example

```
*********************************************************
**   This is a simple program example written in EVE
*********************************************************
import
  from console use print
  
*********************************************************
function: add(Integer: p1, p2) => Integer
process
  result := p1+p2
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
* EVE syntax is case sensitive
* Keywords are using lowercase letters
* Data types start with one capital letter
* Variable type is specified before identifier
* End of statement ";" is seldom used
* Use "**" to prefix a single line comment 
* Use ":" to declare identifier category
* Use ":=" to assign values to new variables
* The function result type is defined using =>
* One method or function is ending with "return;"
* One block of code is ending with keyword: "ready;"
* Last method or function in a module is ending with "."

### Compared to Java
* Java is pure object oriented language, while EVE is multi-paradigm. Developers can decide when is the case to declare a class and when to use: functions or methods. We believe Java is too restrictive and therefore the learning curve for Java is very steep in comparison to EVE.
* In Java comparison between two string using "==" is shallow, like in EVE but there is no deep comparison operator. In EVE simple equal "=" is performing deep value comparison. 
* In Java operator "=" is used for assign statement while in EVE we use ":=". There is a fundamental difference how this operator works: It transfer a deep copy for an object. In Java there is no "copy" operator. Assignments are "by value" or "by reference" depending on the value type. This is confusing.
* In Java you can have one single public class in a file. We believe this is an arbitrary restriction, so this restriction is lifted in ΞVΞ, you can have as many public classes as you want in a single module.
* In Java you must use "New" keyword to initialize an object. ΞVΞ use ":=" operator that can initialize an object using a constructor call or can clone an existing object. EVE do not use operator "New".

## Coding rules
Design aspect of EVE code:

1. Divide a complex problem into modules;
1. Type declarations are mandatory even if is only partial; 
1. Whenever you can create local variables and avoid global;
1. When you create identifiers think of them like extensions of the language;
1. Use better algorithms to improve efficiency not concurrency;
1. Use explicit loops and stacks not recursive functions;
1. Do not be afraid of long processes;
1. Do not create functionality that is not required;

**Read next:** [Syntax Index](https://github.com/sage-code/eve/blob/master/manual/overview.md)  