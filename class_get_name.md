With this function you can get the name of specified class as string.

***

## Syntax
```gml
class_get_name(class_id)
```

| Argument | Description | 
| ------ | ------ |
| class_id | The unique class ID. |

***

## Returns
String

***

## Example
```gml
var class_name = class_get_name(cCar);
show_debug_message(class_name);
```
The above code will show in debug log the name of `cCar` class.

***
