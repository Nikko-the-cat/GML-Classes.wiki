This function checks if the supplied value is a class.

***

## Syntax
```gml
is_class(val);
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
if(is_class(carClass))
{
	var carColor = make_color_rgb(255, 127, 0);
	inst = create(carClass, carColor);
}
```
The above code will check if `carClass` is a class, and if the function returns `true`, then it creates the class instance.

***
