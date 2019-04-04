## ΞVΞ Language

ΞVΞ Stands for "Extensible Virtual Environment". It is a 4ᵗʰ generation computer language. EVE is designed for efficient back-end services, test automation, pipelines and transformation scripts like: 

* ETL (Extract Transform Load);
* LTE (Load Transform Export); 
* ETA (Extract Transform Archive);

## Quality goals

EVE have quality goals for enterprise business class applications:

| # | Goal Summary  |  Details
|---|---------------|---------------------------------------------------------------
| 1 | comprehensive | readable, natural, easy to learn and use
| 2 | maintainable  | refactoring friendly, easy to debug using a simple text editor
| 3 | versatile     | multi-paradigm, with familiar design and structures 
| 4 | safe          | no direct memory access and no pointers

EVE is designed to look familiar to developers who have learned other languages. It looks like a combination of Ada, PL/SQL, Java, Python and Ruby. We have also make an effort to avoid mistakes found in other languages like PHP, C++ and Java.

# Program Example

```
----------------------------------------------------------
-- This is a simple program example is written in EVE
----------------------------------------------------------
import
  from console use print;
  
----------------------------------------------------------
function add(Integer: p1, p2) => Integer is
  result := p1+p2;
function;

----------------------------------------------------------
method main(Integer: param1, param2) is
  Integer: v_var; -- local variable
  print("param1:#n, param2:#n" <+ (param1,param2));
  v_var := add(param1, param2);
  print("result:",v_var);
method;
```

## Syntax Highlights
* Keywords are using lowercase letters;
* Statements are terminated by semicolon `;`
* Variable type is specified first follow by columns `:`
* The function result is explicit defined using `=>`;

### Like Ada 
* every statement ends with ";"
* use "--" to prefix a single line comment. 
* end each subprogram with same keyword;
* use "is" to start method or function;
* use ":" to declare Type of variables before using them;
* use ":=" to assign value to new variables;
* use an subscript count from 1 to n;
* modules are organized in regions;

### Like Ruby
* Use "if" conditional for statements;
* Use "$" prefix for global variables;

### Like Python
* EVE has collection literals mostly like Python: () = Tuple, [] = List {} = Hash Map;
* EVE has similar principles like Python: It is multi-paradigm, gradual typed language.

### Like Java
* All basic type names and classes start with uppercase;
* EVE has classes and is using single inheritance;
* EVE has generics and interfaces called "features";
* EVE is declare type first then the member name;
* EVE is using reference types and native types;

### Not like C++ 
We have chosen to use as little as possible C languages. We consider C++ symbols and operators inadequate. C++ has 2 or 3 meanings for some symbols depending on context. This can generate confusion when use the symbols side by side. 

The worst notation is for comments: /* ... */  Both these symbols are also mathematical operators. * is used also for pointers with two meanings. If we try to use these type of comments in expressions it may create confusion. Therefore C is space significant while EVE do not need a space separator between operators and operand.

### Not like Java
* Java is pure object oriented language. While EVE is a hybrid language. So EVE enable developers to think freely and decide when to declare a class and when to use functions and methods or rogue statements. 
* In Java a simple comparison between two strings using "==" is not possible. In EVE "=" is performing a value comparison while "==" is performing a shallow comparison. This give greater user control over reference comparisons.
* In Java you can have one single public class in a file. This restriction is lifted from EVE, you can have as many public classes as you wish declared in a single larger module.
* In Java you must use "New" keyword to define a new object. We use overloaded ":=" operator that can create an object using a constructor as a function call. EVE do not have operator "New".

**Read next:** [Syntax Index](https://github.com/sage-code/eve/blob/master/manual/overview.md)  