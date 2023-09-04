This function creates an instance of class and returns it.  
When instance created, it will execute method named `_constructor`.

***

## Syntax
```gml
create(classID, args...);
```

| Argument | Description | 
| ------ | ------ |
| classID | The unique class ID |
| args... | Constructor arguments |

***

## Returns
The class instance struct.

***

## Example
```gml
my_class_inst = create(MyClass);
```
The above code will create an instance of class `MyClass` and assign it to `my_class_inst` variable.

***
