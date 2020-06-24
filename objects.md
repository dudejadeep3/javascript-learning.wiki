## JavaScript Objects

JavaScript is an Object-Oriented Programming language, however it is not class-based. There are no classes in JavaScript. JavaScript Objects are essentially free form, they are not bound to a particular class. There is **no accessor limitation** (public,private,protected etc.). Any property of object is accessible anywhere in the code.

JavaScript Objects are similar to `arrays`, except that instead of using indexed to access and modify their data, you access the data in objects through what are called `properties`.

Objects are useful for storing data in a structured way, and can represent real world objects, like a cat.

Here's a sample cat object:

```JavaScript
var cat = {
  "name": "Whiskers",
  "legs": 4,
  "tails": 1,
  "enemies": ["Water", "Dogs"]
}
// Assigning cat variable to Object literal.
```

In this example, all the properties are stored in strings, such as- `"name"`, `"legs"`, and `"tails"`. However, you can also use numbers as properties. **You can even omit the quotes for single-word string properties**, as follows:

```JavaScript
var anotherObject = {
  make : "Ford",
  5 : "five",
  "model": "focus"
}
```

\*\* **Note**: However, if your object has any non-string properties, JavaScript will automatically typecast them as strings.

### Accessing object Properties with Dot Notation

There are two ways to access properties of an object: _dot notation_ (`.`) and the _bracket notations_ (`[]`) similar to array.

Dot Notation is what you use when you know the name of the property you're trying to access ahead of time.

Here is a sample of using dot notation (`.`) to read an object's property:

```JavaScript
var myObj = {
  prop1 : "val1",
  prop2 : "val2"
};

var prop1val = myObj.prop1; // val1
var prop2val = myObj.prop2; // val2
```

**Note**: Accessing a property which is not defined doesn't throw an error but just gives `undefined`.

### Accessing Object Properties with Bracket Notation

The second way to access the properties of an object is bracket notation (`[]`). If property of the object you are trying to access has a space in its name, you will need to use bracket notation.

However, you can still use bracket notation on object properties without spaces.

Here is a sample of using bracket notation to read an object's property:

```JavaScript
var myObj = {
  "Space Name": "Kirk",
  "More Spaces" : "Spock",
  "NoSpaces" : "USS Enterprise"
}

myObj["Space Name"]; // Kirk
myObj["More Space"]; // Spock
myObj["NoSpace"]; //USS Enterprise
```

**Note that the property names with spaces in them must be in quotes(single or double).**

Other scenarios where dot notation doesn't work is in the case when:

- Property name is a reserve word / invalid identifier.

```JavaScript
  var myObj = {
    "1":"Hello"
  }
```

Here `1` is not a valid variable name. In this case `myObj.1` will not work as `1` is not a valid indentifier.

### Accessing Object properties with variables

Another use of bracket notation on objects is to access a property which is stored as the value of a variable. This can be useful for iterating through an object's properties or when accessing a lookup table.

Here is an example of using a variable to access a property:

```JavaScript
var dogs = {
  Fido : "Mutt", Hunter: "Doberman", Snoopie: "Beagle"
}
var myDog = "Hunter";
var myBreed = dogs[myDog];
console.log(myBread); // "Doberman"
```

Another way you can use this concept is when the property's name is collected dynamically during the program execution, as follows:

```JavaScript
var somObj = {
  propName: "John"
}

function propPrefix(str){
  var s = "prop";
  return s + str;
}
var someProp = propPrefix("Name"); // someProp now hold the value of propName
console.log(someObj[someProp]);
```

**Note that we don't use quotes around the variable name when using it to access the property because we are using the value of the variable, not the name.**

When we have `[]` notation, it reduces the opportunity for the JavaScipt engine to optimize. When we have dot notation, engine know upfront what the code is going to do. So it could do some optimzation. But when we are using the square bracked notation, it has no idea of the property it needs to pull up. There may not be opportunity for JavaScript engine to optimize. So there is change that dot notation is faster than the square backet notation.

### Updating Object Properties

After you've created a JavaScript object, you can update it's properties at any time just like you would updated any other variable. You can either use dot or bracket notation to update.

For example, let's look at `ourDog`:

```JavaScript
var ourDog = {
  "name": "Camper",
  "legs": 4,
  "tails": 1,
  "friends" : ["everything"]
};
```

Since he is a particulary happy dog, let's change his name to "Happy Camper". Here's how we update his object's name property:

`ourDog.name = "Happy Camper";` or <br/>

`ourDog["name"] = "Happy Camper";`

Now when we evaluate `ourDog.name`, instead of getting `Camper`, we'll get his new name, "Happy Camper".

### Add New Properties to a JavaScript Object

You can add new properties to existing JavaScript objects the same way you would modify them.

Here's how we would add a `"bark"` property to `ourDog`:

```JavaScript
ourDog.bark = "bow-wow";
```

or

```JavaScript
ourDog["bark"] = "bow-wow";
```

Now when we evaluate `ourDog.bark`, we'll get his bark, "bow-wow".

### Delete Properties from a JavaScript Object

We can also delete properties from objects like this:

```JavaScript
delete ourDog.bark;
```

Somtimes we assign the value of the property to `undefined` so whenever we access the property the value we get will be undefined.

```JavaScript
  var person = {
    'name': 'John',
    'age' : 23
  }
  person.age = undefined;
  console.log(person);
  // {name:'John', age: undefined}
```

In this case the property is not deleted. Only the value is set to undefined. So it is better to delete the property usign `delete`.

### Using Objects for Lookups

Objects can be thought of as key/value storage, like a dictionary. If you have tabular data, you can use an object to "lookup" values rather than a `switch` statement or an `if/else` chain. This is most useful when you know that your input data is limited to a certain range.

Here is an example of a simple reverse alphabet lookup:

```JavaScript
var alpha = {
  1: "Z",
  2: "Y",
  3: "X",
  ...
  24: "C",
  25: "B",
  26: "A"
};

alpha[2]; // "Y"
alpha[24]; // "C"

var value = 2;
alpha[value]; // "Y"
```

### Testing objects for Properties

Sometimes it is useful to check if the property of a given object exists or not. We can use the `.hasOwnProperty(propname)` method of objects to determine if that object has the given property name. `.hasOwnProperty()` return `true` or `false` if the property is found or not.

**Example**

```JavaScript
var myObj = {
  top: "hat",
  bottom: "pants"
}
myObj.hasOwnProperty("top"); // true
myObj.hasOwnProperty("middle"); // false
```

### Manipulating Complex Objects

Sometimes you may want to store data in a flexible Data Structure. A JavaScript object is one way to handle flexible data. They allow for arbitrary combinations of strings, numbers, booleans, arrays, functions, and objects.

Here's an example of complex data structure:

```JavaScript
var ourMusic =[
  {
    "artist": "Daft Punk",
    "title": "Homework",
    "release_year": 1997,
    "formats": [
      "CD",
      "Cassete",
      "LP"
    ],
    "gold":true
  }
]
```

This is an array which contains one object inside. The object has various pieces of metadata about an album. It also has a nested "formats" array. If you want to add more album records, you can do this by adding records to the top level array.

Objects hold data in a property, which has a key-value format. In example above, `"artist":"Daft Punk"` is a property that has a key of `"artist"` and a value of `"Daft Punk"`.

JavaScript Object Notation or `JSON` is a related data interchange format to store data.

```JavaScript
{
  "artist":"Daft Punk",
  "title": "Homework",
  "release_year": 1997,
  "formats":[
    "CD",
    "Cassette",
    "LP"
  ],
  "gold":true
}
```

**Note** <br/>
You will need to place a comma after every object in the array, unless it is the last object in the array.

### Accessing Nested Objects

The sub-properties of the objects can be accessed by chaining together the dot or bracket notation.

Here is a nested object:

```JavaScript
var ourStorage = {
  "desk": {
    "drawer": "stapler"
  },
  "cabinet": {
    "top drawer": {
      "folder1": "a file",
      "folder2": "secrets"
        }
  }
  "bottom drawer": "soda"
}
ourStorage.cabinet["top drawer"].folder2; // secrets
ourStorage.desk.drawer; // "stapler"
```

### Accessing Nested Arrays

As we have seen earlier examples, objects can contain both nested objects and nested arrays. Similar to accessing nested objects, Array bracket notation can be chained to access nested arrays.

Here is an example of how to access a nested array:

```JavaScript
var ourPets = [
  {
    "animalType": "cat",
    names: [
      "Meowzer",
      "Fluffy",
      "Kit-cat"
    ]
  },{
    animalType: "dog",
    names: [
      "spot",
      "bower",
      "Frankie"
    ]
  }
];
ourPets[0].names[1]; //"Fluffy"
ourPets[1].names[0]; //"spot"
```

### `===` for Objects

variables assigned to objects points to the location where object is stored rather than the value itself like primitive data types.

When we compare two object variables, it compares if they point to same object location or not rather than their properties and values.

```JavaScript
var myobj = {
  'one':1
}

var myObj1 = {
  'one':1
}

var myObj2 = myObj;

console.log( myObj === myObj1); //false
console.log( myObj === myObj2); //true
```

### Undefined v/s null

```JavaScript

var person = {
  'firstName': 'John'
  'lastName' : 'Doe'
  'middleName': null
}

```

If we try to access `person.age` then it will give us `undefined`. It tells us that the person object doesn't have property name `age`. But when we try to access `middleName` then we get back `null`. This tells us that person has a property named `middleName` but current object doesn't have any value associated with it.

### Wrapper Objects

```JavaScript
var foo = 'hello';
```

Is string a primitive ?

```JavaScript
console.log(foo); // 5
console.log(typeof foo); // 'string'
```

If `foo` variable is not an object but primtive type `string` then how does `foo.length` works?

The reason it works is because JavaScript has **equivalent objects** for each of the **Primtive Datatypes**. The object for `foo` is created when we try to access `foo.length`, when that is finished the temporary object is discarded.

### Types of Wrapper objects

- String
- Boolean
- Number
- Symbol
