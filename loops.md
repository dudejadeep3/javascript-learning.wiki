## Loops

### Iterate with JavaScript While Loops
You can run the same code multiple times by using a loop.

The first type of a loop we will learn is called a ```"while"``` loop because it runs **"while"** a **specified condition is true** and **stops once that condition is no longer true**.

```JavaScript
var ourArray = [];
var i = 0;
while (i<5) {
  ourArray.push(i);
  i++;
}
```

### Iterate with JavaScript For Loops
The most common type of JavaScript loop is called a ```"for loop"``` because it runs **"for"** a specific number of times.

For loops are declared with three optional expression separated by semicolons:

```JavaScript
for([initialization];[condition];[final-expression])
```

The ```initialization``` statement is executed one time only before the loop starts. It is typically used to define and setup your loop variable.

The ```condition``` statement is evaluated at the beginning of every loop iteration and will continue as long as it evaluates to ```true```. When ```condition``` is ```false``` at the start of the iteration, the loop will stop executing. This means if ```condition``` starts as ```false```, your loop will never execute.

The ```final-expression``` is executed at the end of each loop iteration, prior to the next ```condition``` check and is usually used to increment or decrement you loop counter.

In the following example we initialize with ```i=0``` and interate while our condition ```i<5``` is true. We'll increment ```i``` by ```1``` in each loop iteration  with ```i++``` as our ```final-expression```.

```JavaScript
var ourArray = [];
for ( var i = 0; i < 5; i++){
  ourArray.push(i);
}
```
### Iterate Odd Numbers with a For Loop

For Loops don't have to iterate one at a time. By changing ```final-expression```, we can count by even numbers.

We'll start at ```i=1``` and loop while ```i<10```. We'll increment ```i``` by 2 each loop with ```i +=2```.

```JavaScript
var ourArray = [];
for( var i =1; i < 10; i +=2){
  ourArray.push(i);
}
```
```ourArray``` will now contain ```[1, 3, 5, 7, 9]```.

### Count backwards with a For Loop
A for loop can also count backwards, so long as we can define the right conditions.

In order to count backwards by twos, we'll need to change our ```initialization```, ```condition```, and ```final-expression```.

We'll start at ```i = 10``` and loop while ```i > 0```. We'll decrement ```i``` by 2 each loop with ```i -= 2```.

```JavaScript
var ourArray = [];
for( var i = 10; i > 0; i -= 2){
  ourArray.push(i);
}
```
```ourArray``` will now contain ```[10, 8 , 6, 4, 2]```.

### Iterate through an Array with for Loop

A common task in JavaScript is to iterate through the contents of an array. One way to do that is with a ```for``` loop. This code will output each element of the array ```arr``` to the console:

```JavaScript
var arr = [10, 9 , 8 ,7 , 6];
for ( var i = 0; i < arr.length; i++){
  console.log(arr[i]);
}
```

Remember that Arrays have zero-based indexing, which means the last index of the array is length -1. Ou condition for this loop is ```i < arr.length```, which stops when i is at length -1.

### Nesting For Loops
