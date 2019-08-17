### Use of Rest Operator with Function Parameters

In order to help us create more flexible functions, ES6 introduces the *rest operator* for function parameters. With the rest operator, you can create functions that can take variable number of arguments. These arguments are stored in an array that can be accessed later from inside the function.

For example:
```JavaScript
function howMany(...args){
  return "you have passed " + args.length + " arguments";
}
console.log(howMany(0, 1, 2)); // you have passed 3 arguments
console.log(howMay("string", null, [1, 2, 3], {})); // you have passed 4 arguments.
```
The rest operator eliminates the need to check the ```args``` array and allows us to apply ```map(), filter()``` and ```reduce()``` on the parameters array.

### Use of Spread operator to Evaluate Arrays In-Place

ES6 introduces the *spread* operator, which allows us to expand arrays and other expressions in places where multiple parameters or elements are expected.

The ES5 code below use ```apply()``` to compute the maximum value in an array.

```JavaScript
var arr = [6, 89, 3, 45];
var maximus = Math.max.apply(null, arr);
```
We had to use ```Math.max.apply(null, arr)``` because ```Math.max(arr)``` returns ```NaN```. ```Math.max()``` expects comma-separated values, but not an array.

The spread operator makes this syntax much better to read and maintain.

```JavaScript
const arr = [6, 89, 3, 45];
const maximus = Math.max(...arr); //returns 89
```

```...arr``` returns an unpacked array. In other words, it spread the array.

However, **the spread operator only works in-place, like an arguments to a function or in array literal.**
The following code will not work:

```JavaScript
const spreaded = ...arr; // will throw syntax error
```
Copy one array into another:
```JavaScript
var arr1 = [1, 2, 3, 4];
var arr2 = [...arr1]; // [1, 2, 3, 4]
```
