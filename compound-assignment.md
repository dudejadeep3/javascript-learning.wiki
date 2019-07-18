## Compound Statements

In programming it is common to use assignments to modify the contents of a variable. Remember that everything to the right of the equal sign is evaluated first, so we can say:

```JavaScript
myVar = myVar + 5;
```
to add ```5``` to ```myVar```. Since this is a common pattern, there are operators which do both a mathematical operation and assignment in one step.

### Addition
One such operator is the ```+=``` operator.

```JavaScript
var myVar = 1;
myVar += 5;
console.log(myVar); // Returns 6
```
### Subtraction
Like the ```+=``` operator, ```-=``` subtracts a number from a variable.

```JavaScript
myVar = myVar - 5;
```

will subtract ```5``` from ```myVar```. This can be written as:

```JavaScript
myVar -= 5;
```

### Multiplication
The ```*=``` operator multiplies a variable by a number or variable.

```JavaScript
myVar = myVar * 5;
```

will multiply ```myVar``` by ```5```. This can be rewritten as:
```JavaScript
myVar *= 5;
```

### Division
The ```/=``` operator divides a variable by another variable.

```JavaScript
myVar = myVar / 5;
```

Will divide ```myVar``` by ```5```. This can be rewritten as:

```JavaScript
myVar /= 5;
```
