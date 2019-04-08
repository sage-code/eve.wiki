## ΞVΞ Language

ΞVΞ stands for "Extract Verify Export". It is a 4ᵗʰ generation domain specific language. ΞVΞ is a hosted language designed for efficient back-end services, test automation, pipelines and data transformation scripts.  

## Quality goals

EVE is engineered for high quality enterprise business applications:

| # | Goal Summary  |  Details
|---|---------------|---------------------------------------------------------------
| 1 | comprehensive | readable, natural, easy to learn and use
| 2 | maintainable  | refactoring friendly, easy to debug using a simple text editor
| 3 | versatile     | multi-paradigm, with familiar design and structures 

We have make an effort to avoid issues found in other languages like PHP and C++. 

# Program Example

```
----------------------------------------------------------
-- This is a simple program example is written in EVE
----------------------------------------------------------
import
  from console use print;
  
----------------------------------------------------------
function add(Integer: p1, p2) => Integer
  result := p1+p2
over

----------------------------------------------------------
method main(Integer: param1, param2)
  Integer v_var; -- local variable
  print("param1:#n, param2:#n" <+ (param1,param2))
  v_var := add(param1, param2)
  print("result:",v_var)
over
```

## Syntax Highlights
* Keywords are using lowercase letters;
* Statements are terminated at end of line
* Variable type is specified before identifier
* The function result type is defined using =>;
* Use "--" to prefix a single line comment. 
* use ":" to declare Type of variables before using them;
* use ":=" to assign values to new variables;
* modules are organized in regions;
* All basic type names and classes start with uppercase;

## Not like C++ 
We have chosen to use as little as possible from curly bracket languages like C++ and PHP. We consider C symbols and operators inadequate. C++ has 2 or 3 meanings for some symbols depending on the context. This can generate confusion. 

The worst notation is for comments: /* ... */  Both these symbols are also mathematical operators. In addition `*` is used also for pointers with two meanings. Therefore C is space significant while ΞVΞ do not need a space separators.

### Not like Java
* Java is pure object oriented language, while ΞVΞ is a hybrid language. ΞVΞ enable developers to think freely and decide when to declare a class and when to use functions or methods. 
* In Java comparison between two strings using "==" is shallow. In EVE "=" is performing deep value comparison while "≡" is performing a shallow comparison. This give you great control over reference comparisons.
* In Java you can have one single public class in a file. This restriction is lifted in ΞVΞ, you can have as many public classes as you wish in a single module.
* In Java you must use "New" keyword to initialize an object. ΞVΞ use ":=" operator that can create an object using a constructor call. EVE do not use operator "New".

## Bee Design

Some design principles we have used for EVE.

* Modular: A system is an aggregation of multiple source files. The modules collaborate and communicate using messages.
* KIS (Keep It Simple): Just design the features that you need. Architectures that are more complex than necessary will result in sub-optimal systems.
*  Holistic. A good system must define terminology and principles for definition of components and relations between them.
*  Brilliant. A system architecture may be elegant, but architects must not be blinded by the beauty of creation, and always review features with a pragmatic and detail-oriented eye.

## Code design
Aspect of the code is very important. For this we advice using some principles as follows:

1. If the code is difficult to read it is wrong; 
1. Divide a complex problem into modules and methods;
1. Short lines of code are better than long lines of code;
1. Do not stay astray from left side of the screen;
1. Group your global variables in records or ordinal enumerations;
1. It is better to define constants than to use magic literals;
1. Favor explicit declarations. Type declaration is mandatory; 
1. Favor explicit loop and stack over recursive functions or methods;
1. Avoid unnecessary data movement by using explicit references;
1. When you name a method or class think of it like an extension of the language;
1. Do not create functionality that is not required or unnecessary;
1. Favor better algorithms to improve efficiency over concurrency;

**Read next:** [Syntax Index](https://github.com/sage-code/eve/blob/master/manual/overview.md)  