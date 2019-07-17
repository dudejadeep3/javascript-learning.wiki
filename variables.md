### JavaScript Variables

Variables allow computers to store and manipulate data in dynamic fashion. They do this by using a "label" to point to the data rather than using the data itself. Any of the following seven data types may be stored in a variable.

Data types
* undefined
* null
* boolean
* string
* symbol
* number
* object

We tell Javascript to create or declare a variable by putting the keyword **var** in front of it.

```JavaScript
var ourName;
````
It creates a variable ourName. In JavaScript we end the statement with semicolons.

#### Rules while naming variables
Variable names can be made up of ```numbers```, ```letters```, and ```$``` or ```_```, but may not contain spaces or start with a number.

#### Assigning value to Variables

In JavaScript, you can store a value in a variable with the assignment operator.

```JavaScript
myVariable = 5;
```

This assigns the ```number``` value ```5``` to ```myVariable```.

Assignment always goes from right to left. Everything to the right of ```=``` operator is resolved before the value is assigned to the variable to the left of the operator.

```JavaScript
myVariable = 5;
myNum = myVariable;
```
This assigns ```5``` to ```myVariable``` and then resolves ```myVariable``` to ```5``` and assigns it to ```myNum```.


### Inializing variables with assignment operator
It is common to initialize  a variable to an initial value in the same line as it is declared.

```JavaScript
var myVar = 0;
```

### Understanding Unitialized variables
When JavaScript variables are declared, they have an initial values of <span style="color:orange">undefined</span>. If you do mathematical operation on <span style="color:orange">undefined</span> variable your result will be <span style="color:orange">NAN</span> which mean **\"Not a Number\"**. If you concatenate a string with an <span style="color:orange">undefined</span> variable, you will get a literal string of <span style="color:orange">"undefined"</span>.

### Case Sensitivity in Javascript
In JavaScript all variables and function names are case sensitive. This means that capitalization matters.

```MyVar``` is not same as ```MYVAR``` not ```myvar```. It is possible to have multiple distinct varialbles with the same name but different casing. It is strongly recommended that for sake of clarity, you don't use this language feature.

#### Best Practice
Write variable names in JavaScript in camelCase. In **camelCase**, multi-word varialbe names have the first word in lowercase and the first letter of each subsequent word is capitalized.

```JavaScript
var someVariable;
var anotherVariableName;
var thisVariableName;
```  
