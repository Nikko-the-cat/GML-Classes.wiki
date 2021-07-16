With this function you can check if an instance is inherited from a given class.  
Returns `true` or `false`.

***

## Syntax
```gml
cast(inst, classId)
```

| Argument | Description | 
| ------ | ------ |
| inst | The unique class instance ID. |
| class_id | The unique class ID. |

***

## Returns
Boolean

***

## Example
```gml
if(cast(inst, cVehicle))
{
	inst.run(100);
}
```
The above code will check if `inst` is `cVehicle` instance and calls `run` method.

***
