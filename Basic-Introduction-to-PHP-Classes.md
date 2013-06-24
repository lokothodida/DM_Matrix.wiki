This very brief introduction exists to make sense of the way that the coding of The Matrix is handled. As opposed to many other GetSimple plugins which rely on global functions, The Matrix is an Object Oriented plugin, meaning that it was build using class-based functions and not global functions.

Global function
DM_query()

Class function
class::query()

The reasoning for this is that OOP programming is easier to manage (from the developer's point of view). You don't need to worry about messing up global variables or functions in the global scope with the same name and it gives a better structure to the code itself.

So, lets begin.

### Classes

Classes are what store all of our new sets of functions, variables and constants. The listed entities can only be accessed once the class has been called upon.

#### Example
``` haxes
class ClassName {
 ...
}

$var = new ClassName; // functions can now be accessed
```

### Properties

Variables within classes are called properties. 