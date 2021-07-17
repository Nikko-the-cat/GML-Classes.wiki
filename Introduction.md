When writing code, you may need to implement more complex structures, as well as their interaction.  
If you are familiar with OOP, you might want to use classes because they are well suited for this task.  
  
But in GML, there is no concept of classes by default.  
To fix that, a special script called **GML-Classes** was created.  
It is based on structs, but makes them more class-like in use.  

Thanks to **GML-Classes** you can define and use classes like this:  
![example](https://marketplacecdn.yoyogames.com/images/assets/10050/screenshots/21295_original.png?1626456028)
[full size](https://marketplacecdn.yoyogames.com/images/assets/10050/screenshots/21295_original.png?1626456028)
  
### GML-Classes provides the following features:
1. Constructor  
The constructor initializes the object (class instance) at the time of its creation.  
Here you can initialize data, reserve memory, resources, assign links, etc.  
  
2. Destructor  
The destructor is executed when the object is destroyed.  
Thanks to it, you can deinitialize the object as you need.  
For example, break links, free memory, resources, etc.  
  
3. Calling parent method  
The ability to call the parent methods allows you to get rid of duplication of the parent code in the overridden methods, which reduces the amount of code and, as a result, makes the code more maintainable and easier to read.  

### Important notes:
* Class names must have a special prefix **c_** or **c**_X_, where _X_ is any upper character.  
Thank to it, GMLC finds your classes.
* `register_as_super( <parent_class> );`  
Unfortunately, this line is necessary to make GMLC know about an inheritance.  
In other way, when you will try call parent method using `super(...)`, it will not work.
* It works only in GameMaker Studio v2.3+
* I also recommend reading about the [Limitations](https://github.com/Nikko-the-cat/GML-Classes/wiki/Limitations-(ATTENTION!))