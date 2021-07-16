With this function you can call the parent method.

***

## Syntax
```gml
super(method_func, [arg0..arg7])
```

| Argument | Description | 
| ------ | ------ |
| method_func | The method to call |
| arg0..arg7 | Method arguments |

***

## Returns
Depends of what value parent method returns.

***

## Example
```gml
class cCar extends cVehicle define
{
	register_as_super(cVehicle);
	
	function run(_power)
	{
		super(run, _power);
		// do something else
	}
}
```
The above code will define class `cCar` inherited from `cVehicle` containing method `run`.  
In `run` method of `cCar` will be executed parent's `run` method and after that it will do something else.

***
