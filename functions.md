## Functions

In JavaScript, we can divide our code into reusable parts called **functions**.

Here is an example of function:

```JavaScript
function functionName(){
    console.log("Hello World");
}
```

You can call or invoke this function by using its name followed by parentheses, like this:

`functionName()`

Every time the function is called it will print out the message `"Hello World"` on the dev console. All of the code between the curly braces will be executed every time the function is called.

### Passing values to Functions with Arguments

_Parameters_ are variables that act as placeholders for the values that are to be input to a function when it is called. When a function is defined, it is typically defined along with one or more parameters. The actual values that are input(or "passed") into a function when it is called are known as _arguments_.

Here is a function with two parameters, `param1` and `param2`:

```JavaScript
function testFun(param1, param2){
  console.log(param1, param2);
}
```

Then we can call `testFun`:

`testFun("Hello", "World");`

We have passed two arguments, `"Hello"` and `"World"`. Inside the function, `param1` will equal `"Hello"` and `param2` will equal `"World"`. Note that you could call `testFun` again with different arguments and the parameters would take on the value of the new arguments.

### Flexible arguments counts

JavaScript is flexible when it comes to argument matching based on count for `function` execution.

- If the number of arguments that you send to a function is less than what it expects than the remaining arguments are going to be assigned as `undefined` values.
- If the number of arguments that you send to a function are more that what it expects than the extra arguments are ignored.

**Note:** This also has other implication that overloaded functions are not possible in JavaScript. The last function definition will be considered for execution for subsequent calls.

```JavaScript
function sayHello(name,timeOfDay){
  console.log('Hello ' + name + ' Time of day is ' + timeOfDay);
}
sayHello('John','afternoon'); // Hello John Time of day is afternoon
sayHello('John') // Hello John Time of day is undefined
sayHello('John','afternoon',1); // // Hello John Time of day is afternoon
```

### Function Expression

Functions in JavaScript are first class values which means functions are actually value in JavaScript similar to string, number etc.

```JavaScript
var f = function foo(){
  console.log('Hello');
}
f(); // Hello
foo(); // foo is not defined
```

The above function declaration is function expression.
We don't required the naming `foo` in the function expression. Following expression will also work.

```JavaScript
var f = function(){
  console.log('Hello');
}
f(); // Hello
```

This way of creating function (without name) is known as `anonymous` function expression. If we assign `f` to any other value, we will loose the `anonymous` function.

### Functions as arguments

Function is a value in JavaScript. So just like we pass `string` to another `function`, we can pass a `function` as value to another `function` where it will be executed.

```JavaScript
var f = function(){
  console.log('Hello');
}

function executor(fn){
  fn();
}

executor(f);
```

### Global Scope and Functions

In JavaScript, _scope_ refers to the visibility of variables. Variables which are defined outside of a function block have the _Global Scope_. This means, they can be seen everywhere in your JavaScript code.

**Variables which are used without the `var` keyword are automatically created in the `global` scope.** This can create unintended consequences elsewhere in your code or when running again. You should always declare your variables with `var`.

```JavaScript
var myGlobal = 10; // global Scope

function functionName(){
  globalVariable = 10; // global Scope
  var localVariable = 10; // local Scope
}
```

### Local Scope and functions

Variables which are declared within function, as well as the function parameters have _local_ scope. That means, they are only visible within that function.

Here is a function `myTest` with a local variable called `loc`.

```JavaScript
function myTest(){
  var loc = "foo";
  console.log(loc);
}
myTest(); // logs foo
console.log(loc); // loc is not defined
```

`loc` is not defined outside of the function.

### Global vs. Local Scope in Functions

It is possible to have both _local_ and _global_ variables with the same name. When you do this, the `local` variables takes precedence over the `global` variable.

**Example** <br/>

```JavaScript
var someVar = "Hat";
function myFun(){
  var someVar = "Head";
  return someVar;
}
```

The function `myFun` will return `"Head"` because the `local` version of the variable is present which take precedence over the global variable.

### Return a Value from a Function

We can pass values into function with _arguments_. You can use a `return` statement to send a value back out of a function.

**Example**

```JavaScript
function plusThree(num){
  return num + 3;
}
var answer = plusThree(5); // 8
```

### Understanding undefined value returned from a Function

A function can include the `return` statement but it doesn't have to. In that case that the function doesn't have a `return` statement, when you call it, the function processes the inner code but the returned value is `undefined`.

```JavaScript
var sum = 0;
function addSum(num){
  sum = sum + num ;
}
var returnedValue = addSum(3); // sum will be modifed but returned value is undefined
```

`addSum` is a function without a `return` statement. The function will change the global `sum` variable but the returned value of the function is `undefined`.

### Assignment with a Returned Value

If you'll recall from our discussion of Storing Values with the Assignment Operator, everything to the right of the equal sign is resolved before the value is assigned. This means we can take the return value of a function and assign it to a variable.

Assume we have pre-defined a function `sum` which adds two numbers together, then:

```JavaScript
ourSum = sum(5, 12);
```

will call `sum` function which returns a value of `17` and assign it to `ourSum` variable.

### Return early Pattern for Functions

When a `return` statement is reached, the execution of the current function stops and controls return to the calling function.

**Example**

```JavaScript
function myFun(){
  console.log("Hello");
  return "World";
  console.log("byebye");
}
myFun();
```

The above outputs "Hello" to the console, returns "World", but `"byebye"` in never output, because the function exits at the `return` statement.

### Functions on Objects

We can add `function` as a `Object` property. That's how we have `Objects` with methods in JavaScript.

```JavaScript
var myObj = {
  'testProp':true
}

myObj.myMethod = function(){
  console.log('Function inside object')
};

myObj.myMethod();// Function inside object
```

### Understanding the this keyword

```JavaScript
var person = {
  'firstName':'John',
  'lastName':'Doe',
  'getFullName':function(){
    return person.firstName + ' ' + person.lastName
  }
}

var fullName = person.getFullName();

console.log(fullName); // John Doe

var person2 = person;
person = {};
console.log(person2.getFullName()); // undefined undefined
```

The problem with current code is that in `getFullName` function we have used `person` variable to access the properties of the `Object`. When we assign the same object to different variable, it will work untill the `person` variable also point to the same object.

If the `person` variable is changed as shown in the above case, the `function` will not work properly. To avoid the current situration, we can use `this` keyword which points to the current object properties.

```JavaScript
var person = {
  'firstName':'John',
  'lastName':'Doe',
  'getFullName':function(){
    return this.firstName + ' ' + this.lastName
  }
}

var fullName = person.getFullName();

console.log(fullName); // John Doe

var person2 = person;
person = {};
console.log(person2.getFullName()); // John Doe
```

In this case the `function` `getFullName` works properly.

```JavaScript
var person = {
  'firstName':'John',
  'lastName':'Doe',
  'getFullName':function(){
    return person.firstName + ' ' + person.lastName
  },
  'address':{
    'street':'123 JS Street',
    'city':'JS',
    'state':'CA'
  },
  'isFromState':function(state){
    if(this.address.state === state){
      return true;
    }
    return false;
  }
}
console.log(person.isFromState('CA1'));// false
```

### Default Function Arguments

Following are the arguments which are passed by JavaScript implicity in function call:

- arguments
- this

- argument: It holds the value of the arguments passed to the function. In case more number of arguments are passed to the function than required then we can access them using `argument`. It is an object holding these values in addition to some other properties like `length`.

```JavaScript
function add(a,b){
  console.log(argumetnts); // Arguments { 0: 1, 1: 2, 2: 3, 3: 4, 4: 5, … }
  return a + b;
}
console.log(add(1,2,3,4,5)); // 3
```

Modified code to add all passed arguments

```JavaScript
function add(){
  var i;
  var sum = 0;
  for( i = 0; i < arguments.length; i++){
    sum = sum + arguments[i];
  }
  return sum;
}
console.log(add(1,2,3,4,5));
```

### Summary

- Functions can be written in literal form
- A function is a 'value' that can be assigned to a variable.
- Can be called by passing in arguments.
- Functions are Objects!.
- Flexible argument count.
- No Function Overloading
- Default Arguments
- The `arguments` argument.
