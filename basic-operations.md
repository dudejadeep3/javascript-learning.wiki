## Arithmetic Operations

### Add numbers

```Number``` is a data type in JavaScript which represents numeric data.

``` JavaScript
myVar = 5 + 10; // assigned 15
```
### Subtract numbers

``` JavaScript
myVar = 12 - 6; // assigned 6;
```

### Multiplication Of numbers

JavaScript uses the symbol ```*``` for multiplication of two numbers.

```JavaScript
myVar = 13 * 13 ;
```

### Divison of two numbers

We can also divide one number by another. JavaScript uses the ```/``` symbol for division.

```JavaScript
myVar = 16 / 2; // assigned 8
```

### Increment a number

You can easily increment or add one to a variable with the ```++``` operator.

```i++``` <br/>

is equivalent of <br/>

```i = i + 1```

**Note** <br/>
The entire line becomes ```i++;``` eliminating the need for the equal sign.

### Decrement a number
You can easily decrement or decrease a variable by one with the ```--``` operator.

```i--;``` <br/>

is the equivalent of  

```i = i -1;```

**Note**
The entire line becomes ```i--;``` eliminating the need for the equal sign.

### Decimal Numbers in JavaScript

We can store decimal numbers in variables too. Decimal numbers are sometimes referred as *floating point numbers* or *floats*.

```JavaScript
var ourDecimal = 5.7;
```

**Note**
Not all real numbers can accurately be represented in *floating point*. This can lead to rounding errors.  

### Multiply two decimal with JavaScript
In JavaScript, you can also perform calculations with decimal numbers, just like whole numbers;

```JavaScript
var product = 2.0 * 2.2;
```

### Dividing one decimal number by another decimal number
```JavaScript
var quotient = 4.4 / 2.0;
```

### Finding remainder
The remainder operator ```%``` gives the remainder of the division of the two numbers.

**Example**

```JavaScript
5 % 2 = 1 because
Math.floor(5 / 2) = 2 (Quotient)
2 * 2 = 4
5 - 4 = 1 (Remainder)
```

**Usage** <br/>
In mathematics, a number can be checked to be even or odd by checking the remainder of the division of the number by 2.

```JavaScript
17 % 2 = 1 (17 is odd)
48 % 2 = 0 (48 is even)
```
**Note** <br/>
The remainder operator is sometimes incorrectly referred to as the **modulus**. It is very similar to **modulus**, but doesn't work properly with negative numbers.
