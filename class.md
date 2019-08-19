### Concise Object Literal Declaration Using Simple Fields

ES6 adds some nicer support for easily defining object literals.

Consider the following code:
```JavaScript
const getMousePosition = (x,y)=>{
  x:x,
  y:y
};
```

```getMousePosition``` is a simple function that returns an object containing two fields.

ES6 provides the syntactic sugar to eliminate the redundancy of having to write ```x:x```. You can simply write ```x``` once, it will be converted to ```x:x```(or something equivalent) under the hood.

Here is the same function from above rewritten to use this new syntax:

```JavaScript
const getMousePosition = (x,y)=>({x,y});
```
### Concise Declarative Functions with ES6

When defining functions within the objects in ES5, we have to use the keyword ```function``` as follows:

```JavaScript
const person = {
  name: "Taylor",
  sayHello: function(){
    return `Hello! My name is ${this.name}.`;
  }
};
```

With ES6, You can remove the ```function``` keyword and colon altogether when defining functions in objects. Here's an example of this syntax:

```JavaScript
const person = {
  name:"Taylor",
  sayHello(){
    return `Hello!, My name is ${this.name}`;
  }
};
```

### Using class Syntax to define Constructor Function

ES6 provides a new syntax to help create objects, using the keyword class.

This is to be noted, that the ```class``` syntax is just a syntax, and not a full-fledged class based implementation of object oriented paradigm, unlike in languages like Java or Python, or Ruby etc.

In ES5, we usually define a constructor function and use the ```new``` keyword to instantiate an object.

```JavaScript
var SpaceShuttle = function(targetPlanet){
  this.targetPlanet = targetPlanet;
}
var zeus = new SpaceShuttle('Jupiter');
```

The class syntax simply replaces the constructor function creation:

```JavaScript
class SpaceShuttle {
  constructor(targetPlanet){
    this.targetPlanet = targetPlanet;
  }
}
const zeus = new SpaceShuttle('Jupiter');
```

Notice that the ```class``` keyword declares a new function, and a constructor was added, which would be invoked when ```new``` is called- to create object.

### Use getter and setter to control access to an object

You can obtain values from an object, and set a value of property within an object.

These are classically called *getters* and *setters*.

Getter functions are meant to simply run(get) the value of an object's private variables to the use without the user directly accessing the private variables.

Setter function are meant to modify(set) the value of an object's private variable based on the value passed into the setter function. This change could involve calculations, or even overwriting the previous values completely.

```JavaScript
class Book {
  constructor(author){
    this._author = author;
  }
  //getter
  get writer(){
    return this._author;
  }
  set writer(updatedAuthor){
    this._author = updatedAuthor;
  }
}
const lol = new Book('anonymous');
console.log(lol.writer); // anonymous
lol.writer = 'wut';
console.log(lol.writer); //wut
```

Notice the syntax, we are using to invoke the getter and setter- as if they are not even function.

Getters and Setters are important, because they hide the internal implementation details.
