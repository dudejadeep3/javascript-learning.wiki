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
