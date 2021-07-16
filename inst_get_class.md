With this function you can get class ID of a given class instance.

***

## Syntax
```gml
inst_get_class(inst)
```

| Argument | Description | 
| ------ | ------ |
| inst | The unique class instance ID |

***

## Returns
Real (The unique class ID)

***

## Example
```gml
var cls = inst_get_class(inst);
var new_inst = create(cls);
```
The above code will get the class ID from the instance and then create a new instance of the class.

***
