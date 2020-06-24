### Type Coercion

Type Coercion is where you have a variable assigned a particular type of value and you are operating on those variables. There are certain points of time where interpreter or the compiler will have to do automatic type conversion for you in order to make that operation work.

**Example:** Concatinating number with string values.

```JavaScript
123 + '1'; // will give 1231
```

### The == operator

A single equals (`=`) is usually taken up for assignment operation. The double equals (`==`) is used to compare two values.

```JavaScript
var a = 10;
var b = 10;
var c = '10';

if(a == b){
    console.log('values are equal');
}
if(a == c){
    console.log('values are equal');
}
//output
// values are equal
// values are equal
```

The above case of `a==c` happens due to type coercion. The value of `a` is converted to string and then equated to `c` which gives us `true`.

### The === operator

Due to issue of type coercion with `==`, JavaScript introduced triple equals operator (`===`). In this type coercion doesn't happen which mean two variables will be equal if they have same value and type.

```JavaScript
var a = 10;
var b = '10';

if(a === b){
    console.log('Values are equal');
}else{
    console.log('Values are not equal');
}
// output
// Values are not equal
```

So `===` is the right way of comparing values. Always use `===` for precise checks (both value and type).

### Passing variables in if condition

We can pass values to `if` condition. Every value in JavaScript has a boolean value. Like `0` corresponds to `false` and non-zero numbers corresponds to `true`.

```JavaScript

var a = 'hello';

if(a){
    console.log('a is true');
}

// output
// a is true
```

**Note** if string is **empty** (""), then it will be false.

True Values: `non-zero number, true` <br/>
False Values: `undefined`, `null`, `0`, `empty-string`
