### Logical Operations

### Understanding Boolean Values
Another data type is Boolean. ```Booleans``` may only be one of two values: ```true``` or ```false```. They are basically little on-off switches, where ```true``` is "on" and ```false``` is "off". These two states are mutually exclusive.

**Note** <br/>
```Boolean``` values are never written with quotes. The ```strings "true"``` and ```"false"``` are not ```Boolean``` and have no special meaning in JavaScript.

### Use Conditional Logic with If Statements
```If``` statements are used to make decisions in code. The keyword ```if``` tells JavaScript to execute the code in the curly braces under certain conditions, defined in the parentheses. These conditions are known as ```Boolean``` conditions and they may only be ```true``` or ```false```.

When the condition evaluates to ```true```, the program executes the statement inside the curly braces. When the Boolean condition evaluates to ```false```, the statement inside the curly braces will not execute.

**Pseducode**
```JavaScript
if (condition is true){
  statement is executed
}
```

**Example**
```JavaScript
function test(myCondition){
  if (myCondition){
    return "It was true";
  }
  return "It was false";
}
test(true); // returns "It was true"
test(false); // return "It was False"
```

When ```test``` is called with a value of true, the ```if``` statement  evaluates ```myCondition``` to see if it is ```true``` or not. Since it is ```true```, the function returns ```"It was true"```. When we call ```test``` with a value of ```false```, ```myCondition``` is not ```true``` and the statement in the curly braces is not executed and the function return ```"It was false"```.  

### Equality Operator
There are many  *Comparision Operators* in JavaScript. All of these operators return a boolean ```true``` or ```false``` value.

The most basic operator is the equality operator ```==```. The equality operator compares two values and return ```true``` if they're equivalent or ```false``` if they are not. Note that equality is different from assignment (```=```), which assigns the value at right of the operator to a variable  in the left.

```JavaScript
function equalityTest(myVal){
  if(myVal == 10){
    return "Equal";
  }
  return "Not Equal";
}
```
if ```myVal``` is equal to ```10```, the equality operator return ```true```, so the code in the curly braces will execute and the function will return ```"Equal"```. Otherwise, the function will return ```"Not Equal"```.

In order for JavaScript to compare two different ```data types``` (for example, ```numbers``` and ```strings``` ), it must convert one type to another. This is known as **"Type Coercion"**. Once it does, however, it can compare two terms as follows:

```JavaScript
1 == 1; //true
1 == 2 // false
1 == '3' // true
"3" == 3 // true
```

### Comparison with strict Equality
Strict equality (```===```) is the counterpart to the equality operator (```==```). However, unlike the equality operator, which attempts to convert both the values being compared to common type, **the strict equality doesn't perform a type coercion**.

If the values being compared have different types, they are considered unequal, and the strict equality operator will return false.

**Example**

```JavaScript
3 === 3 // true
3 === '3' // false
```
In the second example, ```3``` is a ```Number``` type and ```'3'``` is a ```String``` type.

In JavaScript, you can determine the type of variable or value with the ```typeof``` operator, as follows:

```JavaScript
typeof 3; // number
typeof '3'; //string
```

### Comparison with Inequality operator
The inequality operator (```!=```) is the opposite of the equality operator. It means "Not Equal" and returns ```false``` where equality would return ```true``` and vice versa. Like the equality operator, the inequality operator will convert data types of values while comparing.

**Examples**
```JavaScript
1 != 2 // true
1 != '1' // false
1 != "1" // false
1 != true // false
0 != false // false
```

### Comparison with strict inequality
The strict inequality operator (```!==```) is the logical opposite of the strict equality operator. It means "Strictly Not Equal" and returns ```false``` where strict equality would return ```true``` and vice versa. Strict inequality will not convert data type.

**Examples**
```JavaScript
3 !== 3 // false
3 !== '3' // true
4 !== 3 // true
```

### Comparison with the Greater than  operator

The greater than operator (```>```) compares the values of two numbers. If the numbers to the left is greater than the number to the right, it return ```true```. Otherwise, it returns ```false```.

Like the equality operator, greater than operator will convert data types of values while comparing.

**Examples**
```JavaScript
5 > 3 // true
7 > '3' // true
2 > 3 // false
`1` > 9 // false
```

### Comparison with the Greater Than or Equal To Operator

The ```greater than or equal to``` operator (```>=```) compares the values of the two numbers. If the numbers to the left is greater than or equal to the number to the right, it returns ```true```. Otherwise, it returns ```false```.

Like the equality operator, ```greater than or equal to``` operator will convert data types while comparing.

**Examples**
```JavaScript
6 >= 6 //true
7 >= '3' //true
2 >= 3 //false
'7' >= 9 //false
```
### Comparison with the Less than Operator

The *less* than operator (```<```) compares the values of the two numbers. If the numbers to the left is less than the number to the right, it returns ```true```. Otherwise, it returns ```false```. Like the equality operator, *less than* operator converts data types while comparing.

**Examples**
```JavaScript
2 < 5 //true
'3' < 7 //true
5 < 5 // false
3 < 2 //false
'8' < 4 // true
```

### Comparison with the Less Than or Equal to Operator

The ```less than or equal to``` operator (```<=```) compares the values of two numbers. If the numbers to the left is less than or equal to the number to the right, it returns ```true```. If the number on the left is greater than the number on the right, it return ```false```. Like the equality operator, ```less than or equal to``` converts the data types.

**Examples**

```JavaScript
4 <= 5 //true
'7' <=7 // true
5 <= 5 // true
3 <=2 //false
'8' <= 4 //false
```

### Comparison with the Logical And Operator
Sometimes you will need to test more than one thing at a time. The *logical* and operator (```&&```) return ```true``` if and only if the operand to the left and right of it are true.

The same effect could be achieved by nesting an if statement inside another if:

```JavaScript
if (num > 5){
  if(num < 10){
    return "Yes";
  }
}
return "No"
```
will only return "Yes" if ```num``` is greater than ```5``` and less than ```10```. The same logic can be written as:

```JavaScript
if (num > 5 && num < 10){
  return "Yes";
}
return "No";
```
### Comparison with the Logical or Operator

The *logical* or opeartor (```||```) returns ```true``` if either of the operand is ```true```. Otherwise, it will return ```false```.

The *logical* or operator is composed of two pipe symbols (```|```). This can be typically be found between your Backspace and Enter keys.

The pattern below should look familiar from prior waypoints:

```JavaScript
if ( num > 10 ){
  return "No";
}

if (num < 5){
  return "No";
}
return "Yes";
```
will return "Yes" only if ```num``` is between ```5``` and ```10``` (5 and 10 included). The same logic can be written as:

```JavaScript
if (num > 10 || num < 5){
  return "No";
}
return "Yes";
```
### Introducing Else Statement
When a condition for an ```if``` statement is true, the block of code following it is executed. What about when the condition is false ? Normally nothing would happen. With an ```else``` statement, an alternate block of code is executed.


```JavaScript
if ( num > 10 ){
  return "Bigger than 10";
}else {
  return "10 or Less";
}
```

### Introducing Else If Statements
If you have multiple conditions that need to be addressed, you can chain ```if``` statements together with ```else if``` statements.

**Example**
```JavaScript
if ( num > 15 ){
  return "Bigger than 15";
}else if ( num < 5){
  return "Smaller than 5";
}else {
  return "Between 5 and 15";
}
```

### Logical order in If Else statements

Order is important in ```if```, ```else if``` statements.

The function is executed from top to bottom so you will want to be careful of what statement comes first.

Take these two functions as example:

```JavaScript
function foo(x){
  if( x < 1){
    return "Less than one";
  }else if ( x < 2 ){
    return "Less than two";
  }else {
    return "Greater than or equal to two";
  }
}
```

And the second just switches the order of the statements:
```JavaScript
function foo(bar){
  if ( x < 2 ){
    return "Less than two";
  }else if( x < 1){
    return "Less than one";
  }else {
    return "Greater than or equal to two";
  }
}
```
While the two functions look nearly identical but if we pass a number to both we get different outputs.

```JavaScript
foo(0); // "Less than one"
bar(0); // "Less than two"
```
### Chaining If Else Statements

```if/else``` statements can be chained together for complex logic. Here is pseudocode of multiple chained ```if/ else if``` statements:

```JavaScript
if ( condition1){
  statement1;
}else if( condition2 ){
  staetement2;
}else if( condition3 ){
  statement3;
}
....
else {
  statementN;
}
```
### Switch Statements

If you have many options to choose from, use a ```switch``` statement. A ```switch``` statements tests a value and can have many ```case``` statements which define various possible values. **Statements are executed from the first matched ```case``` value until a ```break``` is encountered.**

Here is *pseudocode* example:
```JavaScript
switch(num){
  case value1:
    statement1;
    break;
  case value2:
    statement2;
    break;
  ....
  case valueN:
    staementN;
    break;
}
```

```case``` values are tested with strict equality (```===```). The ```break``` tells JavaScript to stop executing statements. If the ```break``` is ommitted, the next statement will be executed.

### Adding default option in Switch Statements

In a ```switch``` statement you may not be able to specify possible values as ```case``` statements. Instead, you can add the ```default``` statement which will be executed if no matching ```case``` statements are found. Think of it like ```else``` statement in an ```if/else``` chain.

A ```default``` statement should be the last case.

```JavaScript
switch(num){
  case value1:
    statement1;
    break;
  case value2:
    statement2;
    beak;
  ....
  default:
    defaultStatement;
    break;
}
```

### Multiple Identical Options in Switch Statements

If the ```break``` statement is omitted from a ```switch``` statement's ```case``` statements(s) are executed until a ```break``` statement is encountered. If you have multiple inputs with the same outputs, you can represent them in a ```switch``` statement like this:

```JavaScript
switch(val){
  case 1:
  case 2:
  case 3:
    result = "1, 2 or 3";
    break;
  case 4:
    result = "4 alone";
    break;
}
```
case 1, 2 and 3 will all produce the same result.

### Replacing If Else Chains with Switch
If you have many options to choose from , a ```switch``` statement can be easier to write than many chained ```if/else``` statements.
The following:

```JavaScript
if ( val === 1){
  answer = "a";
}else if( val === 2){
  answer = "b";
}else {
  answer = "c";
}
```
can be replace with:

```JavaScript
switch(val){
  case 1:
    answer = "a";
    break;
  case 2:
    answer = "b";
    break;
  default:
    answer = "c";
    break;
}
```

### Returning Boolean values from functions
You may recall from Comparison with Equality operator that all comparison operators return a  boolean ```true``` or ```false``` value.

Sometimes people use an if/else statement to do a comparison, like this:

```JavaScript
function isEqual(a,b){
  if (a===b){
    return true;
  }else{
    return false;
  }
}
```
But there's a better way to do this. Since ```===``` return ```true``` or ```false```, we can return the result of the comparison.

```JavaScript
function isEqual(a,b){
  return a===b;
}
```
