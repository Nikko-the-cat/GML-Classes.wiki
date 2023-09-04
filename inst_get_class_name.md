This function returns the class name of a given class instance.

***

## Syntax
```gml
inst_get_class_name(inst);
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
var className = inst_class_get_name(inst);
show_debug_message("className is "+className);
```
The above code gets class name of the instance and shows it in the debug console.

***
