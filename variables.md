### JavaScript Variables

Variables allow computers to store and manipulate data in dynamic fashion. They do this by using a "label" to point to the data rather than using the data itself. Any of the following seven data types may be stored in a variable.

Data types

- undefined
- null
- boolean
- string
- symbol
- number
- object

We tell Javascript to create or declare a variable by putting the keyword **var** in front of it.

```JavaScript
var ourName;
```

It creates a variable ourName. In JavaScript we end the statement with semicolons. JavaScript is not strongly typed language so we don't have to specify the type of the variable while defining or declaring it.

#### Rules while naming variables

Variable names can be made up of `numbers`, `letters`, and `$` or `_`, but may not contain spaces or start with a number.

#### Assigning value to Variables

In JavaScript, you can store a value in a variable with the assignment operator.

```JavaScript
myVariable = 5;
```

This assigns the `number` value `5` to `myVariable`.

Assignment always goes from right to left. Everything to the right of `=` operator is resolved before the value is assigned to the variable to the left of the operator.

```JavaScript
myVariable = 5;
myNum = myVariable;
```

This assigns `5` to `myVariable` and then resolves `myVariable` to `5` and assigns it to `myNum`.

### Inializing variables with assignment operator

It is common to initialize a variable to an initial value in the same line as it is declared.

```JavaScript
var myVar = 0;
```

### Understanding Unitialized variables

When JavaScript variables are declared, they have an initial values of <span style="color:orange">undefined</span>. If you do mathematical operation on <span style="color:orange">undefined</span> variable your result will be <span style="color:orange">NAN</span> which mean **\"Not a Number\"**. If you concatenate a string with an <span style="color:orange">undefined</span> variable, you will get a literal string of <span style="color:orange">"undefined"</span>.

### Case Sensitivity in Javascript

In JavaScript all variables and function names are case sensitive. This means that capitalization matters.

`MyVar` is not same as `MYVAR` not `myvar`. It is possible to have multiple distinct varialbles with the same name but different casing. It is strongly recommended that for sake of clarity, you don't use this language feature.

#### Best Practice

Write variable names in JavaScript in camelCase. In **camelCase**, multi-word varialbe names have the first word in lowercase and the first letter of each subsequent word is capitalized.

```JavaScript
var someVariable;
var anotherVariableName;
var thisVariableName;
```

### Number

Numbers in JavaScript are "double-precision 64-bit format IEEE 754 values". We don't have integers as such, all are floating point double precision 64 bit numbers.

### String

These are sequences of Unicode Character (16 bit). There is no `character` type if JavaScript. A `character` is just a string of lenght 1.

### undefined

Declaration is when you ask the compiler or interpreter to create a variable and give it a name.

```JavaScript
    var foo;
    //value here is 'undefined'
```

Definition is the when you assign a value to the variable.

```JavaScript
    foo = 'Hello World';
```

In JavaScript when we declare a variable a value is assinged to it automatically and value is **undefined**. <br/>

**Note** <br/>
JavaScript has created a type **undefined** which has only one value **undefined**.

### null

**null** is another type in JavaScript with one value which is **null**.

```JavaScript
var foo = null;
```

In this case we are not leaving the variable to be untouched or undefined. We are assiging it a value which is null which indicates absence of value rather than not defining at all.

```JavaScript
var middleName;
var middleName = null;
```

In the first case value of `middleName` is `undefined` which could be left as it is by mistake.
In second case value of `middleName` is `null` which tells us the person doesn't have a middle name.

### Symbol

This type was introduced in ES6.

### Summary

- No need to declare variable type.
- The same variable can be assigned values of different types.
- No Scoping information in variable declaration. (No private or public scopes like in Java)
- Variables and values can be 'interrogated'. We can get the type of variables dynamically.

```JavaScript
typeof 1;// number
typeof a; // undefined
var a = null;
typeof a; // Object
// this is a bug in JavaScript which exists till date. This has not been rectified as it can potentially break the older code.
a = true;
typeof a; // boolean
```
