## Object Oriented Programming

### Create basic JavaScript Object
Think about things people see everyday, like cars, shops, and birds. These are all ```objects```: tangible things people can observe and interact with.

What are some qualities of these ```objects```? A car has wheels. Shops sell items. Birds have wings.

These qualities, or ```properties```, define what makes up an ```object```. Note that similar ```objects```  share same ```properties``` , but may have different values for those ```properties```. For example, all cars have wheels, but not all cars have the same number of wheels.

```Objects``` in JavaScript used to model real-world objects, giving them ```properties``` and behaviors just like their real-world counterparts. Here's an example using these concepts to create a ```duck object```:

```JavaScript
let duck = {
  name: 'Aflac',
  numLegs: 2
};
```
This ```duck object```  has two propery/value pairs: a ```name``` of "Aflac" and a ```numLegs``` of 2.

### Access Properties of an Object

```JavaScript
let duck = {
  name: "Aflac",
  numLegs: 2
};
console.log(duck.name); // This prints "Aflac" to the console.
```
Dot notation is used on the ```object``` name, ```duck```, followed by the name of the ```property```,```name```, to access the value of "Aflac".

### Methods on the JavaScript Objects

```Objects``` can have a special type of ```property```, called a ```method```.

**Methods are properties that are functions.** This adds different behavior to an ```object```. Here is the ```duck``` example with a method.

```JavaScript
let duck = {
  name: "Aflac",
  numLegs: 2,
  sayName: function(){
    return "The name of the duck is " + duck.name + ".";
  }
};
duck.sayName();
//Returns "The name of the duck is Aflac."
```
The example adds the ```sayName method```, which is a function that returns a sentence giving the name of the ```duck```.


### Make code more reusable using this Keyword

In earlier example of ```duck object```, It used ```duck.name``` dot notation to access the value of the ``name``` property within the return statement:

```JavaScript
sayName():function(){
    return "The name of the duck is " + duck.name + ".";
}
```

While this is a valid way to access the object's property, there is a pitfall here. If the variable name changes, any code referencing the original name would need to be updated as well. In a short object definition, it isn't a problem, but if an object has many references to it's properties there is a greater chance for error.

A way to avoid these issues is with the ```this``` keyword:

```JavaScript
let duck = {
  name: "Aflac",
  numLegs: 2,
  sayName: function(){
    return "The name of this duck is " + this.name + ".";
  }
}
```
```this``` is a deep topic, and above example is only one way to use it. In the current context, ```this``` refers to the object that method is associated with: ```duck```.


### Defining a constructor function

```Constructor``` are functions that creates new objects. They define properties and behaviors that will belong to the new objects. Think of them as a blueprint for creation of new objects.

Here is an example of a ```constructor```.

```JavaScript
function Bird(){
  this.name = "Albert";
  this.color = "blue";
  this.numLegs = 2;
}
```
This ```constructor``` defines a ```Bird``` object with properties ```name```, ```color``` and ```numLegs``` set to Albert, blue, and 2 respectively.

```Constructor``` follow a few conventions:
* ```Constructor``` are defined with a capitalized name to distinguish them from other functions that are not ```constructor```.
* ```Constructor``` use the keyword ```this``` to set properties of the object they will create. Inside the ```constructor```, ```this``` refers to the new object it will create.
* ```Constructor``` define properties and behaviors instead of returning a value as other functions might.

### Use Constructor to create Objects

Here's the ```Bird``` constructor.

```JavaScript
function Bird(){
  this.name = "Albert";
  this.color = "Blue";
  this.numLegs = 2;
  // this inside the constructor refers to the object being created.
}
let blueBird = new Bird();
```

Notice that the ```new``` operator is used when calling a constructor. This tells JavaScript to create a new ```instance``` of ```Bird``` called ```blueBird```. Without the ```new``` operator, ```this``` inside the constructor would not point to the newly created object, giving unexpected results.

Now ```blueBird``` has all the properties defined inside the ```Bird``` constructor.

blueBird.name; // Albert
blueBird.color; // Blue
blueBird.numLegs; // 2

Just like any other object, its properties can be accessed and modified:

```JavaScript
blueBird.name = 'Elvira';
blueBird.name; //Elvira
```
### Extend Constructor to receive arguments
The ```Bird``` and ```Dog``` constructor worked well. However, notice that all the ```Birds``` are created with the ```Bird``` constructor are automatically name Albert, are blue in color, and have two legs. What if you want bird with different values for name and color? It's possible to change the properties of each bird manually but that would be a lot of work.

```JavaScript
let swan = new Bird();
swan.name = "Carlos";
swan.color = "white";
```

Suppose that you were writing a program to keep track of hundreds or even thousands of different birds in an aviary. It would take a lot of time to create all the birds, then change the properties to different values for every one.

To more easily create different ```Bird``` Object, you can design your Bird constructor to accept parameters:

```function Bird(name, color){
  this.name = name;
  this.color = color;
  this.numLegs =2;
}
```
Then pass in the values as arguments to define each unique bird in the ```Bird``` Constructor.

```JavaScript
let cardinal = new Bird("Bruce","red");
```
This gives a new instance of ```Bird``` with name and color properties set to Bruce and red respectively. The ```numLegs``` property is still set to 2.

The ```cardinal``` has these properties.

```JavaScript
cardinal.name; // Bruce
cardinal.color; //red
cardinal.numLegs; //2
```

The constructor is more flexible. It's now possible to define the properties for each ```Bird``` at the time it is created, which is one way that JavaScript constructor are so useful. They group objects together based on shared characteristics and behavior and define a blueprint that automates their creation.

### instanceof
Anytime a constructor function creates a new object, that object is said to be an ```instance``` of its constructor. JavaScript gives a convenient way to verify this with ```instanceof``` operator. ```instanceof``` allow you to compare an object to a constructor, returning ```true``` or ```false``` based on whether or not that object was created with the constructor. Here's an example.

```JavaScript
let Bird = function(name, color){
  this.name = name;
  this.color = color;
  this.numLegs = 2;
}

let crow = new Bird("Alexis","black");

crow instanceof  Bird; // true
```

If an object is created without using a constructor, ```instanceof``` will verify if it not an instance of that constructor:

```JavaScript
let canary = {
  name : "Milred",
  color: "Yellow",
  namLegs:2
};

canary instanceof Bird; // false
```

### Understand Own Properties
In the following example, the ```Bird``` constructor defines two properties: ```name``` and ```numLegs```:

```JavaScript
function Bird(name){
  this.name = name;
  this.numLegs = 2;
}

let duck = new Bird("Donald");
let canary = new Bird("Tweety");
```
```name``` and ```numLegs``` are called ```own``` properties, because they are defined directly on the instance object. That means that ```duck``` and ```canary``` each has it's own separate copy of these properties.

In fact every instance of ```Bird``` will have its own copy of these properties.

The following code adds all of the ```own``` properties of ```duck``` to the array ```ownProps```:

```JavaScript
let ownProps = [];
for(let property in duck){
  if(duck.hasOwnProperty(property)){
    ownProps.push(property);
  }
}
console.log(ownProps); // prints ["name","numLegs"]
```

### Use Prototype Properties to Reduce Duplicate Code

Since ```numLegs``` is probably have the same value for all instances of ```Bird```, you essentially have duplicated variable ```numLegs``` inside each ```Bird``` instance.

This may not be an issue when there are only two instances, but imagine if there are millions of instances. That would be a lot of duplicated variables.

A better way is to use ```Bird's prototype```. The ```prototype``` is an object that is shared among All instances of ```Bird```. Here's how to add ```numLegs``` to the ```Bird prototype```:

```JavaScript
Bird.prototype.numLegs = 2;
```

Now all instances of ```Bird``` have the ```numLegs``` property.

```JavaScript
console.log(duck.numLegs); //prints 2
consle.log(canary.numLegs); //prints 2
```

Since all instances automatically have the properties of the ```prototype``` as a ```receipe``` for creating objects.

Note that the ```prototype``` of ```duck``` or ```canary``` is part of the ```Bird``` constructor as ```Bird.prototype```. Nearly every object in JavaScript has a ```prototype``` prototype property which is part of the constructor function that created it.

### Iterate over all properties
There are two kinds of properties: ```own``` properties and ```prototype``` properties. ```Own``` properties are defined directly on the object instance itself. And ```prototype``` properties are defined on the ```prototype```.

```function Bird(name){
  this.name = name; // own property
}
Bird.prototype.numLegs = 2; //prototype property

let duck = new Bird("Donald");
```

Here's how you add ```duck's own``` properties to the array ```ownProps``` and ```prototype``` properties to the array ```prototypeProps```:

```JavaScript
let ownProps = [];
let prototypeProps = [];

for(let property in duck){
  if(duck.hasOwnProperty(property)){
    ownProps.push(property);
  }else{
    prototypeProps.push(property);
  }
}
console.log(ownProps); // ["name"]
console.log(prototypeProps); // ["numLegs"]
```

### Understanding the Constructor Property
