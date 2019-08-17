## Create String using Template Literals

A new template feature of ES6 is the template literal. This is a special type of string that makes creating complex strings easier.

The template literals allow you to create multi-line strings and to use string interpolation features to create strings.

consider the code below:

```JavaScript
const person = {
  name: "Zodiac Hasbro",
  age: 56
}

// Template Literal with multi-line and string interpolation

const greeting = `Helo, my name is ${person.name}!
I am ${person.age} years old.`;
console.log(greeting);
// Hello, my name is Zodiac Hasbro!
// I am 56 years old.
```

A lot of things happened here.
Firstly, the example uses backticks(`), not quotes(```'``` or ```"```), to wrap the string.

Secondly, notice that the string multi-line, both in the code and the output, This saves inserting ```\n``` withing strings.

The ```${variable}``` syntax used above is a placeholder. Basically, you won't have to use concatenation with the ```+``` operator anymore. To add variables to strings, you just drop the variable in a template strings and wrap it with ```${``` and ```}```. Similarly, you can include other expression in your string literal, for example ```${a + b}```.

This new way of creating string gives you more flexibility to create robust strings.

To escape backticks inside string literal, we have escape sequence(```\```).
