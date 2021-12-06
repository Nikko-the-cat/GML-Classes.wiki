Using keyword `singleton` in the class definition body marks this class as singleton.  
It means that only one instance of this class can exist.  
Instances of classes marked as singleton will be created when your game starts.  

## Example
```gml
class cSingleton {
 singleton;
 
 function _constructor() {
  show_debug_message("cSingleton constructor");
 }

 function do_something() {
  show_debug_message("cSingleton do_something");
 }
}
```

You can access to this instance like this:
```gml
global.cSingleton.do_something();
```