This function returns all method names of a given class.

***

## Syntax
```gml
class_get_method_names(classID);
```

| Argument | Description | 
| ------ | ------ |
| classID | The unique class ID |

***

## Returns
Array of String

***

## Example
```gml
var methodNames = class_get_method_names(MyClass);
show_debug_message(methodNames);
```
The above code will get all the method names of `MyClass` and put them in the debug log.

***
