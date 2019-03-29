## Eve Language

EVE Stands for "Extensible Virtual Environment". It is a 4ᵗʰ generation computer language, created for large business projects that require version control and elaborated comments. EVE can be used as PDL = Program Design Language to create back-end services, web applications or database pipelines.

## Quality goals

EVE language have built-in quality attributes to be enterprise class, ready for business.

| # | Goal Summary  |  Details
|---|---------------|---------------------------------------------------------------
| 1 | comprehensive | readable, natural, easy to learn and use
| 2 | maintainable  | refactoring friendly, easy to debug using a simple text editor
| 2 | versatile     | multi-paradigm, with familiar design and structures 
| 3 | efficient     | native types, automatic memory management

EVE is designed to look familiar to developers who have learned other languages. It looks like a combination of Ada, Pascal, Python and Ruby. We have also make an effort to avoid mistakes found in other languages like PHP, C++ and Java.

# Program Example

```
----------------------------------------------------------
-- This is a simple program example is written in EVE
----------------------------------------------------------
import
  from console use print;
  
----------------------------------------------------------
function add(p1, p2: Integer) => (result: Integer) is
  result := p1+p2;
function;

----------------------------------------------------------
aspect main(param1, param2: Integer):
  v_var :Integer; -- local variable
  print("param1:#n, param2:#n" <+ (param1,param2));
  v_var := add(param1, param2);
  print("result:",v_var);
aspect;
```

## Syntax Highlights
* Keywords are using lowercase letters;
* Statements are terminated by semicolon ";"
* End of line comments can start with "--";
* Variable type is specified using ":" last in declaration;
* The function result is explicit defined after symbol =>;

### Like Ada 
* Like Ada EVE use "--" to prefix a single line comment. 
* Like Ada EVE end each subprogram with same keyword;
* Like Ada EVE use "is" to start aspect or function;
* Like Ada EVE use ":" to declare Type of variables before using them;
* Like Ada EVE use ":=" to assign value to new variables;
* Like Ada EVE use an optional subscript from 0 to n or from 1 to n.

### Like Pascal
* Every statement is ending with semicolons ";"
* EVE modules are organized in regions: first declarations then executable;
* Many keywords are inherited from Pascal but not "procedure" that is replaced by "aspect";

### Like Python
* EVE has collection literals mostly like Python: () = Tuple, [] = List {} = Hash Map;
* EVE has similar principles like Python: It is multi-paradigm, gradual typed language.

### Not like C++ 
We have chosen to use as little as possible C languages. We consider C++ symbols and operators inadequate. C++ has 2 or 3 meanings for some symbols depending on context. This can generate confusion when use the symbols side by side. 

The worst notation is for comments: /* ... */  Both these symbols are also mathematical operators. * is used also for pointers with two meanings. If we try to use these type of comments in expressions it may create confusion. Therefore C is space significant while EVE do not need a space separator between operators and operand.

### Not like Java

Java is pure object oriented language. While EVE is a hybrid language. So EVE enable developers to think freely and decide when to declare a class and when to use a function and aspect or a simple block statement. 

In Java a simple comparison between two strings using "==" is not possible. In EVE "=" is performing a value comparison while "==" is performing a shallow comparison. This give greater user control over reference comparisons.

In Java you can have one single public class in a file. This restriction is lifted from EVE, you can have as many public classes as you wish declared in a single larger module.

In Java you must use "New" keyword to define a new object. We use overloaded ":=" operator that can create an object using a constructor as a function call. EVE do not have operator "New".

**Read next:** [Syntax Index]()  

