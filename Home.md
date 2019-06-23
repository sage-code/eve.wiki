## EVE Machine

EVE is a virtual machine with a domain specific language. It can be used for test automation and data transformation jobs. It has ready made scripts and data structures prepared to assist business processes. It can be used to generate software specific to databases. 

## EVE Function

EVE has 3 main functions: Extraction Virtual Environment.

| # | Goal Summary  |  Details
|---|---------------|--------------------------------------------------------------------------
| 1 | Extraction    | Extract data from data source that can be a database
| 1 | Virtual       | Create in memory data model and business rules
| 2 | Environment   | Include stored procedures and intelligent data structures

## EVE Scripting
EVE is programmable using a scripting language.

* EVE scripts have extension *.eve;
* EVE is a verbose language;
* EVE is a modular language;
* EVE is a descriptive language;

# Program Example

```
*********************************************************
**   This is a simple program example written in EVE
*********************************************************
import
  con := $lib.console:(*); ! external library
  
** declare a function
function: add(Integer: p1, p2) => Integer: (p1+p2);

** declare a method
method main(Integer: param1, param2):
  Integer: v_var; ! local variable
process
  con.print ("param1:#n, param2:#n" <+ (param1, param2));
  v_var := add(param1, param2);
  con.print ("result:",v_var);
return;
```

**Syntax Attributes**
In previous example you can observe following attributes:

* EVE is using only American ASCII symbols, 
* Keywords are using lowercase letters,
* Data types start with one capital letter,
* Variable type is specified before identifier,
* Support nested statements indented at two spaces;
* One statement is ending with ";"
* Single line comments are using two stars "**"
* End of line comments are using bang operator "!"

## Compared to Java

* EVE is a declarative language unlike Java that is object oriented. In EVE you can use objects, statements, methods and functions. You can create new class if you need to but most of the time you just use SQL. 
* In EVE symbol equal "=" is performing a deep value comparison while "==" perform a shallow comparison. In Java there is no deep comparison operator, only shallow comparison "==". 
* In EVE I'm using ":=" to assign "by value". Operator "=" is a relation operator and it create a Logical response: True or False. It can not be used for assignment.
* In EVE I'm using "::" to assign "by copy". In Java this operation is called "deep copy" and it require call of method "clone()" that is harder to remember. I think an operator is better choice for this purpose.
* In Java you must use "New" keyword to initialize an object. But this must be used after "=" and is not a function. So it is inconsistent with imperative statements. Most beginners forget to use this keyword. EVE use "forge" keyword to create a new object and operator ":=" to bind a reference to it.
* In Java you can have one single public class in a file. We believe this is an arbitrary restriction. One EVE module can have as many public classes as you want.
* In Java you can declare a variable anywhere. EVE is more organized, you can declare variables only in declaration regions. However, you can define a local context to define variables only when you need them.
* In Java you can use _"try"_ block to handle exceptions. EVE do not have exception block. Any method can have an exception handling region using keyword: _recover_.

**Read next:** [User Manual](https://github.com/sage-code/eve/blob/master/manual/readme.md)