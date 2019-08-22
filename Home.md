## EVE Machine

EVE is a declarative scripting language for test automation. It is inspired from Ada and Python. 

## EVE Functions

EVE stands for: Effective Verification Environment.

| # | Goal Summary  |  Details
|---|---------------|--------------------------------------------------------------------------
| 1 | Effective     | Enable usage of SQL for multiple database engines
| 2 | Validation    | Specialized in data validation and verification
| 3 | Environment   | Enable programming using EVE language

## EVE Scripting
EVE is has a scripting language used to create server side back-end services.

* EVE is a modular language;
* EVE is a descriptive language;
* EVE scripts have extension *.eve;

# Program Example

```
+--------------------------------------------------------
|   This is a simple program example written in EVE     |
+-------------------------------------------------------+
import
  con := $lib.console:(*); ! external library
  
** declare a function
function: add(Integer: p1, p2) => Integer: (p1+p2);

** declare a method
method main(Integer: param1, param2):
  Integer: v_var; ! local variable
process
  con.print ("param1:#n, param2:#n" ? (param1, param2));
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
* Single line comments are using two stars   "**"
* End of line comments are using two slashes "//"

## Compared to Java

* EVE is a declarative language unlike Java that is object oriented. In EVE you can use objects, methods, procedures, functions and statements. You can create new class if you need to, but most of the time you don't. 
* In EVE symbol equal "=" is performing a deep value comparison while "==" perform an shalow comparison. In Java there is no deep comparison operator, only shallow comparison. 
* In EVE assign operator is ":=" inherited from Ada. Operator "=" is a relation operator and it create a Logical response: True or False. It can not be used for assignment.
* In Java you must use "New" keyword to initialize an object. But this must be used after "=" and is not a function. Its design is inconsistent with imperative design pattern. Most beginners will forget to use this keyword. EVE use keyword "forge" to create new objects.
* In Java you can have one single public class in a file. We believe this is an arbitrary restriction. One EVE module can have as many public classes as you want.
* In Java you can declare a variable anywhere. EVE is more organized, you can declare variables only in declaration regions. However, you can define a local context to define variables only when you need them.
* In Java you can use _"try"_ block to handle exceptions. EVE do not have exception block. Any method can have an exception handling region using keyword: _recover_.

**Read next:** [User Manual](https://github.com/sage-code/eve/blob/master/manual/readme.md)