This function returns the class name (as a string) of a given class instance.

***

## Syntax
```gml
inst_get_class_name(inst)
```

| Argument | Description | 
| ------ | ------ |
| inst | The unique class instance ID |

***

## Returns
String

***

## Example
```gml
var classname = inst_class_get_name(inst);
show_debug_message("classname is "+classname);
```
The above code gets class name of the instance and shows it in the debug console.

***
