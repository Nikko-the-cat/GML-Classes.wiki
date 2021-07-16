With this function you can create an instance of class.
<br>When instance created, it will execute constructor (method with name `_constructor`).

***

## Syntax
```gml
create(classId, [args0..arg7]);
```

| Argument | Description | 
| ------ | ------ |
| classId | Id of class |
| arg0..arg7 | arguments of constructor |

***

## Returns
Real (The unique class instance ID)

***

## Example
```gml
my_class_inst = create(cMyClass);
```
The above code will create an instance of class ```cMyClass``` and assign it to ```my_class_inst``` variable.

***
