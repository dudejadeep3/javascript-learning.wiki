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
