This function checks if the supplied value is a class.

***

## Syntax
```gml
is_class(val)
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
if(is_class(car_class))
{
	var car_color = make_color_rgb(255, 127, 0);
	inst = create(car_class, car_color);
}
```
The above code will check if `car_class` is a class, and if the function returns `true`, then it creates the class instance.

***
