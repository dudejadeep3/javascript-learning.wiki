## Miscellaneous

### Generate Random Fraction with JavaScript

Random numbers are useful for creating random behavior.

JavaScript has a ```Math.random()``` function that generates a random decimal number between ```0```(inclusive) and not quite up to ```1```(exclusive). Thus ```Math.random()``` can return ```0``` but never quite return a ```1```.

### Generate Random Whole Numbers with JavaScript

It's great that we can generate random decimal numbers, but it's even more useful if we use it to generate whole numbers.

* Use ```Math.random``` to generate a random decimal.
* Multiply that random  decimal by 20.
* Use another function, ```Math.floor()``` to round the number down to it's nearest whole number.

Remember that ```Math.random()``` can never quite return ```1``` and, because we're rounding down, it's impossible to actually get ```20```. This technique will give us a whole number between ```0``` and ```19```.

Putting everything together, this is what our code looks like:

```JavaScript
Math.floor(Math.random() * 20);
```

### Generate Random whole numbers within a Range

Instead of generating a random number between zero and a given number like we did before, we can generate a random numbers that falls within a range of two specific numbers.

To do this, we'll define a minimum number ```min``` and a maximum number ```max```.

Here's the formula we'll use.
```JavaScript
Math.floor( Math.random() * (max - min +1)) + min;
```

### Use the parseInt function

The ```parseInt()``` function parses a string and returns as integer. Here's an example:
```JavaScript
var a = parseInt("007");
```
The above function converts the string "007" to an integer 7. If the first character in the string can't be converted into a number, then it returns ```NaN```.

### Use the parseInt Function with Radix
The ```parseInt()``` function parses a string and returns an integer. It takes a second argument for the radix, which specifices the base of the number in the string. The radix can be an integer between 2 and 36.  

The function call looks like:

```JavaScript
parseInt(string, radix);
```
And here's an example:

```JavaScript
var a = parseInt("11",2);
```

The radix variable says that "11" is in the binary system, or base 2. This example converts the string "11" to an integer 3.

### Use the conditional (Ternary) Operator

The *conditional operator*, also called the ternary operator, can be used as one line if-else expression.

The syntax is:

```JavaScript
condition ? statement-if-true: statement-if-false;
```
The following functions uses an if-else statement to check a condition:

```JavaScript
function findGreater(a, b) {
  if( a > b){
    return "a is greater";
  }else{
    return "b is greater";
  }
}
```

This can be re-written using the ```conditional opeartor```:

```JavaScript
function findGreater(a, b){
  return a > b ? "a is greater": "b is greater";
}
```

### Use Multiple Conditional (Ternary) Operators

You can also chain Ternary operators together to check multiple conditions.

The following function uses, if, else if and else statements to check multiple conditions:

```JavaScript
function findGreaterOrEqual(a,b){
  if(a==b){
    return "a and b are equal";
  }else if(a > b){
    return "a is greater";
  }else {
    return "b is greater";
  }
}
```

The above function can be re-written using multiple ```conditonal operators```:

```function findGreaterOrEqual(a,b){
  return (a==b)? " a and b are equal": (a > b) ? "a is greater": "b is greater";
}
