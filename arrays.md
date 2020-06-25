## Arrays

With JavaScript `array` variables, we can store several pieces of data in one place. It is a sequence of value which can be accessed using indexes.

You can start an array declaration with one opening square bracket, end it with a closing bracket, and put a comma between each entry like this:

```JavaScript
// inline definition of arrays
var sandwich = ["peanut butter", "jelly", "bread"];
var sampleArray = ["something", 24]; // can mix variables of different types
```

### Nested Arrays

You can also nest arrays within other arrays, like this: `[["Bulls",23],["White Sox", 45]]`. This is called _Multi-dimensional_ array.

### Accessing data in array

We can access the data inside the arrays using `indexes`.

Arrays indexes are written in the same bracket notation that strings use, except that instead of specifying a character, they are specifying an entry in the array. Like strings, arrays use zero-based indexing, so the first element in an array is element `0`.

**Example**

```JavaScript
var array = [50, 60, 70];
array[0]; // equals to 50
var data = array[1]; // equals to 60
```

**Note** <br/>
There shouldn't be any spaces between the array name and the square brackets, like `array [0]`. Although JavaScript is able to process this correctly, this may confuse other programmers reading your code.

### Modifying array using indexes

Unlike string, the entries of arrays are mutable and can be changed freely.

**Example**

```JavaScript
var ourArray = [50, 40, 30];
ourArray[0] = 15; // equals [15, 40, 30]
```

### Accessing multi dimensional array with indexes

One way to think of a multi-dimensional array, is an array of arrays. When you use brackets to access your array, the first set of brackets refers to the entries of the outer-most (the fist level) array, and each additional pair of brackets refers to the next level of entries inside.

**Example**

```JavaScript
var arr = [
  [1, 2, 2],
  [4, 5, 6],
  [[10, 11, 12],13, 14]
];

arr[3]; // equals [[10, 11, 12], 13,14]
arr[3][0]; // equals [10,11,12]
arr[3][0][1]; // equals 11
```

### Array Methods

- `push()`
- `pop()`
- `shift()`
- `unshift()`
- `forEach()`

### Manipulate Arrays with push()

An easy way to append data to the end of the array is via the `push()` function.

`.push()` takes one or more parameters and "pushes" them onto the end of the array.

```JavaScript
var arr = [1,2,3];
var returnedValue = arr.push(4); // 4
// arr is now [1,2,3,4]
```

`push` returns the updated length of the `array` which in this case is 4.

other way is to directly assign the value to the next location of the array.

```JavaScript
arr[5] = 5;
// [1,2,3,4,5]
```

### Manipulate Arrays with pop()

Another way to change the data in an array is with the `.pop()` function.

`.pop()` is used to "pop" a value off of the end of an array. We can store this "popped off" value by assigning it to a variable. In other words, `.pop()` removes the last element from an array and returns that element.

Any type of entry can be "popped" off of an array- numbers, strings, even nested arrays.

```JavaScript
var threeArr = [1, 4, 6];
var oneDown = threeArr.pop();
console.log(oneDown); // Returns 6
console.log(threeArr); // Returns [1,4]
```

### Manipulate arrays with shift()

`pop()` always removes the last element of an array. What if you want to remove the first ?

That's where `.shift()` comes in. It works just like `.pop()`, except it removes the first element instead of last.

### Manipulate arrays with unshift()

Not only can you `shift` element off the beginning of an array, you can also `unshift` elements to the beginning of an array i.e. add elements in front of the array.

`.unshift()` works exactly like `.push()`, but instead of adding the element at the end of the array `unshift()` adds the element at the beginning of the array.

### forEach Method

It is used to loop over an `Array` and takes a `function` as an argument.

```JavaScript
var myArray = [10,20,30,40];

var myFunction = function(item, index, array){
  console.log('For an element ' + item);
}
myArray.forEach(myFunction);
```

### Structure of Array

Arrays in JavaScript is an Object. It has some special properties to it like `length` but underneath it is just an object.

```JavaScript
var myArray = [1,2,3,4];
console.log(myArray);
```

It will give us the following output.

```JavaScript
{
  "0":1,
  "1":2,
  "2":3,
  "3":4,
  "length":4
}
```

This is how arrays are represented as Objects. Array indexes are actually properties of the object.

```JavaScript
myArray['0']; // gives 1
myArray.0; // not valid syntax as 0 is not a valid identifier
```

When we are accessing `myArray[0]` it gives us the correct result even thought we have not passed `0` as string. This works because of type coercion. JavaScript converts it to string and gives us the result.

Since array is an object, we can assign a key which may not be the next value of the last value.

```JavaScript
var ar = [1,2,3];
ar[400] = 9;
ar[300] = 10;
ar['foo']='foo'
console.log(ar.length);//401
```

In this case we get length as `401` instead of 4. It just takes the index of last key and increment it by `1` since it is zero-indexed structure. Hence `401`.

We can add value with keys which are not numbers but it won't be counted in the length of the array.
