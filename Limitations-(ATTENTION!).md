Because this is not official GML features and particularly based on tricks, it is not perfect, and it's very important to know about its limitations.

***

## 1. Class definition scopes.
You must define classes only in a global scope.
<br>You can not define class inside of other class or function.
<br>If you define your class not in the global scope, it will not be registered.

***

## 2. Class names.
Your class names must contain prefix **c_** or **c**_X_, where _X_ is any upper character.

### Examples:
* c_my_class - :heavy_check_mark:
* c_MyClass - :heavy_check_mark:
* cMyClass - :heavy_check_mark:
* my_class - :x: (does not contain a special prefix)
* MyClass - :x: (does not contain a special prefix)

If you will not use prefix in class name, then GMLC will not register this class.

***

## 3. Conflicts between method names and global function names.
The names of the global functions cannot be the same as the names of the methods from the classes.  
Maybe some code style rule can help to avoid these conflicts.

***

## 4. Method argument number.
Methods cannot receive more than 8 arguments.

***

## 5. Performance.
Unfortunately, in places where performance is very important, you should minimize using of GMLC, because function ```"super"``` is quite heavy.

***
