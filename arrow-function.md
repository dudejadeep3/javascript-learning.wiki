## Arrow Function

### Use Arrow Function to write Concise Anonymous Function

In JavaScript, we often don't need to name our functions, especially when passing as an argument to another function. Instead, we create an inline functions. We don't need to name these functions because we do not reuse them anywhere else.

```JavaScript
const myFunc = function(){
  const myVar = "value"; 
  return myVar;
}
```

ES6 provides us with the syntactic sugar to not to have to write anonymous function this way. Instead, you can use **arrow function syntax**.

```JavaScript
const myFunc = () =>{
  const myVar = "value";
  return myVar;
}
```
When there is no function body, and only a return value, arrow function syntax allows you to omit the keyword ```return``` as well as the brackets surrounding the code. This helps simplify smaller functions into one-line statements:

```JavaScript
const myFunc = () => "value";
```

This code will still return ```value``` by default.

### Arrow Function with Parameters

Just like a normal function, you can pass arguments into arrow functions.

```JavaScript
//double input value and return it
const doubler = (item)=> item*2;
```
You can pass more than one argument into the arrow function as well.

### Write Higher order Arrow Functions

Arrow function works really well with higher order functions, such as ```map()```, ```filter()```, and ```reduce()```, that take other functions as arguments for processing collections of data.

Read the following code:

```JavaScript
FBPosts.filter(function(post){
  return post.thumnail != null && post.shares > 100 && post.likes > 500;
});
```

We have written this with ```filter()``` to at least make it somewhat readable. Now compare it to the following code which uses arrow function syntax instead.

```JavaScript
FBPosts.filter( (post)=>post.thumbnail != null && post.shares > 100 && post.likes > 100 );
```

This code is more succinct and accomplishes the same task with fewer lines of code.

### Set Default parameters for you Functions

In order to create more flexible functions, ES6 introduces default parameters for functions.

Check out his code:
```JavaScript
function greeting( name = "Anonymous"){
  return "Hello " + name;
}
console.log(greeting("John"));// return "Hello John"
console.log(greeting()); // return "Hello Anonymous"
```
The default parameter kicks in when the argument is not specified ( it is undefined). As you can see in the example above, the parameter ```name``` will receive its default value ```"Anonymous"``` when you do not provide a value for the parameter. You can add default values for as many parameters as you want.
