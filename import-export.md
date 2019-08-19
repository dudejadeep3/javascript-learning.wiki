### Understanding the difference between import and require

In the past, the function ```require()``` would be used to import the functions and code in external files and modules. While handy, this presents a problem: some files and modules are rather large, and you may only need certain code from those external resources.

ES6 gives us a very handy tool known as *import*. With it, we can choose which parts of a module or file to load into a given file, saving time and memory.

Consider the following example, imagine the ```math_array_functions``` has about 20 functions, but we only need one, ```countItems```, in my current file. The old ```require()``` approach would force me to bring in all 20 functions. With this new ```import``` syntax, I can bring in just the desired function, like so:

```JavaScript
import { countItems } from "math_array_functions";
```
A description of the above code:

```JavaScript
import {function} from "file_path_goes_here"
// we can also import the variables the same way
```
There are a few ways to write an ```import``` statement, but the above is a very common use-case.

**Note** <br/>
The whitespace surrounding the function inside the curly braces is a best practice. It makes it easier to read the ```import``` statement.

**Note** <br/>
```import``` statement won't work on the browser directly. However, we can use various tools to create code out of this to make it work in browser.

**Note**
In most cases, the file path requires a ```./``` before it, otherwise, node will look in the ```node_modules``` directory first trying to load it as a dependency.


### Use export to Reuse a Code Block
In order for ```import``` to work, we must utilize one of the statements that goes with ```import```, known as *export*. When we want some code- a function, or a variable- to be used in another file, you must export it in order to import it into another file. Like ```import```, ```export``` is a non-browser feature.

The following is what we refer to as a named export. With this, we can import any code we export into another file with the ```import``` syntax.

```JavaScript
const capitalizedString = (string)=>{
  return string.charAt(0).toUpperCase() + string.slice(1);
}

export {capitalizedString} // How to export functions
export const foo = "bar"; // How to export variables.
```
Alternatively, if you would like to compact all your ```export```
statements into one line, you can take this approach:

```JavaScript
const capitalizedString = (string)=>{
  return string.charAt(0).toUpperCase() + string.slice(1);
}

const foo = "bar";

export {capitalizedString, foo}
```

### Using * to import Everything from the file
Suppose you have a file that you wish to import all its contents into the current file. This can be done with the import * syntax.

Here's an example where contents of a file name ```math_functions``` are imported into a file in the same directory.

```JavaScript
import * as myMathModule from "math_functions";
myMathModule.add(2,3);
myMathModule.subtract(5,3);
```

And breaking down that code:

```JavaScript
import * as object_with_name_of_your_choice from "file_path_goes_here"
object_with_name_of_your_choice.imported_function
```

You may use any name following the ```import * as ``` portion of the statement. In order to utilize this method, it requires an object that receives an object that receives the imported values. From here, you will use the dot notation to call your imported values.

### Create an Export fallback with export default
There is another ```export``` syntax we need to know, known as *export default*. Usually, you will use this syntax if only one value is being exported from the file. It is also used to create a fallback value for a file or module.

```JavaScript
export default function add(x,y){
  return x + y;
}
```
**Note**<br/>
Since ```export default``` is used to declare a fallback value for a module or file, you can only have one value be a default export in each module or file. Additionally, you cannot use ```export default``` with ```var, let or const```.

### Import a Default Export
It is important to note that, to import a default export, you need to use a different ```import``` syntax.

In the following example, we have a function, ```add```, that is the default export for a file, ```math_functions```. Here is how to import it.

```JavaScript
import add from "math_functions";
add(5,4); // gives 9
```
The syntax differs in one key place - the imported value, ```add```, is not surrounded by curly braces, ```{}```. Unlike the exported values, the primary method of importing a default export is to simply write the values name after ```import```.
