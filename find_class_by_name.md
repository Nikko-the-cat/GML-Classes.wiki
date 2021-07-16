With this function you can get the class ID by its name.  
If class was not found, it will return `undefined`.

***

## Syntax
```gml
find_class_by_name(class_name)
```

| Argument | Description | 
| ------ | ------ |
| class_name | The class name as a string. |

***

## Returns
Real (The unique class instance ID.) or `undefined`

***

## Example
```gml
var cls = class_find("cCar");
if(cls!=undefined)
{
	inst = create(cls);
}
```
The above code will get the class by name, and if it exists, it will create an instance of class.

***
