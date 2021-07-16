With this function you can create an instance of class.  
When instance created, it will execute constructor (method with name `_constructor`).

***

## Syntax
```gml
create(class_id, [args0..arg7]);
```

| Argument | Description | 
| ------ | ------ |
| class_id | The unique class ID |
| arg0..arg7 | Constructor arguments |

***

## Returns
Real (The unique class instance ID)

***

## Example
```gml
my_class_inst = create(cMyClass);
```
The above code will create an instance of class `cMyClass` and assign it to `my_class_inst` variable.

***
