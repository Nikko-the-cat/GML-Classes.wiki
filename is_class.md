This function can be used to check and see if a variable is a class (it will return `true`) or not (in which case it will return `false`).

***

## Syntax
```gml
is_class(val)
```

| Argument | Description | 
| ------ | ------ |
| val | The value to check. |

***

## Returns
Boolean

***

## Example
```gml
var car_class = cCar;
if(is_class(car_class))
{
	var car_color = make_color_rgb(255, 127, 0)
	inst = create(car_class, car_color);
}
```
The above code will check if `car_class` is a class, and if the function returns `true`, then it creates the class instance.

***
