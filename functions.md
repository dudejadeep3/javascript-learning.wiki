## Functions

In JavaScript, we can divide our code into reusable parts called *functions*.

Here is an example of function:

```JavaScript
function functionName(){
    console.log("Hello World");
}
```

You can call or invoke this function by using its name followed by parentheses, like this:

```functionName()```

Every time the function is called it will print out the message ```"Hello World"``` on the dev console. All of the code between the curly braces will be executed every time the function is called.

### Passing values to Functions with Arguments

*Parameters* are variables that act as placeholders for the values that are to be input to a function when it is called. When a function is defined, it is typically defined along with one or more parameters. The actual values that are input(or "passed") into a function when it is called are known as *arguments*.

Here is a function with two parameters, ```param1``` and ```param2```:

```JavaScript
function testFun(param1, param2){
  console.log(param1, param2);
}
```
Then we can call ```testFun```:

```testFun("Hello", "World");```

We have passed two arguments, ```"Hello"``` and ```"World"```. Inside the function, ```param1``` will equal ```"Hello"``` and ```param2``` will equal ```"World"```. Note that you could call ```testFun``` again with different arguments and the parameters would take on the value of the new arguments.

### Global Scope and Functions

In JavaScript, *scope* refers to the visibility of variables. Variables which are defined outside of a function block have the *Global Scope*. This means, they can be seen everywhere in your JavaScript code.

**Variables which are used without the ```var``` keyword are automatically created in the ```global``` scope.** This can create unintended consequences elsewhere in your code or when running again. You should always declare your variables with ```var```.
```JavaScript
var myGlobal = 10; // global Scope

function functionName(){
  globalVariable = 10; // global Scope
  var localVariable = 10; // local Scope
}
```


### Local Scope and functions
Variables which are declared within function, as well as the function parameters have *local* scope. That means, they are only visible within that function.

Here is a function ```myTest``` with a local variable called ```loc```.

```JavaScript
function myTest(){
  var loc = "foo";
  console.log(loc);
}
myTest(); // logs foo
console.log(loc); // loc is not defined
```

```loc``` is not defined outside of the function.

### Global vs. Local Scope in Functions
It is possible to have both *local* and *global* variables with the same name. When you do this, the ```local``` variables takes precedence over the ```global``` variable.

**Example** <br/>
```JavaScript
var someVar = "Hat";
function myFun(){
  var someVar = "Head";
  return someVar;
}
```
The function ```myFun``` will return ```"Head"``` because the ```local``` version of the variable is present which take precedence over the global variable.

### Return a Value from a Function
We can pass values into function with *arguments*. You can use a ```return``` statement to send a value back out of a function.

**Example**
```JavaScript
function plusThree(num){
  return num + 3;
}
var answer = plusThree(5); // 8
```

### Understanding undefined value returned from a Function
A function can include the ```return``` statement but it doesn't have to. In that case that the function doesn't have a ```return``` statement, when you call it, the function processes the inner code but the returned value is ```undefined```.

```JavaScript
var sum = 0;
function addSum(num){
  sum = sum + num ;
}
var returnedValue = addSum(3); // sum will be modifed but returned value is undefined
```

```addSum``` is a function without a ```return``` statement. The function will change the global ```sum``` variable but the returned value of the function is ```undefined```.

### Assignment with a Returned Value
If you'll recall from our discussion of Storing Values with the Assignment Operator, everything to the right of the equal sign is resolved before the value is assigned. This means we can take the return value of a function and assign it to a variable.

Assume we have pre-defined a function ```sum``` which adds two numbers together, then:

```JavaScript
ourSum = sum(5, 12);
```

will call ```sum``` function which returns a value of ```17``` and assign it to  ```ourSum``` variable.

### Return early Pattern for Functions
When a ```return``` statement is reached, the execution of the current function stops and controls return to the calling function.

**Example**
```JavaScript
function myFun(){
  console.log("Hello");
  return "World";
  console.log("byebye");
}
myFun();
```
The above outputs "Hello" to the console, returns "World", but ```"byebye"``` in never output, because the function exits at the ```return``` statement.
