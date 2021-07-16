With this function you can destroy an instance of class.  
Instance of class will execute destructor (method with name `_destructor`).

***

## Syntax
```gml
destroy(inst, [arg0..arg7])
```

| Argument | Description | 
| ------ | ------ |
| inst | The unique class instance ID |
| arg0..arg7 | Destructor arguments |

***

## Returns
N/A

***

## Example
```gml
destroy(my_class_inst);
```
The above code will destroy an instance of class.

***
