## ΞVΞ Language

ΞVΞ stands for "Extensible Virtual Environment". It is a 4ᵗʰ generation domain specific language. ΞVΞ is a hosted language designed for efficient back-end services, test automation, pipelines and data transformation scripts for cloud computing.  

## Quality goals

EVE is engineered for high quality enterprise business applications:

| # | Goal Summary  |  Details
|---|---------------|---------------------------------------------------------------
| 1 | comprehensive | readable, natural, easy to learn and use
| 2 | maintainable  | refactoring friendly, easy to debug using a simple text editor
| 3 | versatile     | multi-paradigm, with familiar design and structures 

I have done a significant effort to avoid issues found in other languages like PHP and C++. 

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
return

*********************************************************
method: main(Integer: param1, param2)
  Integer v_var; -- local variable
process
  print("param1:#n, param2:#n" <+ (param1,param2))
  v_var := add(param1, param2)
  print("result:",v_var)
return
```

## Syntax Highlights
* EVE language is case sensitive
* Use "**" to prefix a single line comment 
* Keywords are using lowercase letters
* Data types start with one capital letter
* End of statement is end of line not ";" 
* Variable type is specified before identifier
* Use ":" to declare identifier category
* Use ":=" to assign values to new variables
* The function result type is defined using =>
* One method or function is ending with "return"

### Compared to Java
* Java is pure object oriented language, while EVE is multi-paradigm. Developers can decide when is the case to declare a class and when to use: functions or methods. We believe Java is too restrictive and therefore the learning curve for Java is very steep in comparison to EVE.
* In Java comparison between two string using "==" is shallow, like in EVE but there is no deep comparison operator. In EVE simple equal "=" is performing deep value comparison. 
* In Java operator "=" is used for assign statement while in EVE we use ":=". There is a fundamental difference how this operator works: It transfer a deep copy for an object. In Java there is no "copy" operator. Assignments are "by value" or "by reference" depending on the value type. This is confusing.
* In Java you can have one single public class in a file. We believe this is an arbitrary restriction, so this restriction is lifted in ΞVΞ, you can have as many public classes as you want in a single module.
* In Java you must use "New" keyword to initialize an object. ΞVΞ use ":=" operator that can initialize an object using a constructor call or can clone an existing object. EVE do not use operator "New".

## Coding rules
Design aspect of EVE code is very important:

1. Divide a complex problem into modules and methods;
1. Type declaration is mandatory even if is only partial; 
1. Whenever you can create local variables and avoid global;
1. Group your global variables in records or enumerations;
1. It is better to define constants than to use magic literals;
1. When you create identifiers think of them like extensions of the language;
1. Use better algorithms to improve efficiency not concurrency;
1. Use explicit loops and stacks not recursive functions;
1. Do not be afraid of long processes. Use trial blocks for this;
1. Do not create functionality that is not required or unnecessary;

**Read next:** [Syntax Index](https://github.com/sage-code/eve/blob/master/manual/overview.md)  