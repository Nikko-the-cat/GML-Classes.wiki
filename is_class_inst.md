This function checks if the supplied value is a class instance.

***

## Syntax
```gml
is_class_inst(val);
```

| Argument | Description | 
| ------ | ------ |
| val | The value to check |

***

## Returns
Boolean

***

## Example
```gml
if(is_class_inst(inst))
{
	destroy(inst);
}
```
The above code will check if `inst` is a class instance, and if the function returns `true`, then it destroys it.

***
