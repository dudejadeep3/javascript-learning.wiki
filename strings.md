## String

#### Declaring the string variables

```JavaScript
var myName = "your name";
```

Here ```"your name"``` is called the string literal. It is string because it is a series of zero or more characters enclosed in single or double quotes.

#### Escaping Literal quotes
When you are defining a string you must start and end with a single or double quote. What happens when you need a literal quote: ```"``` or ```'``` inside of your string ?

In JavaScript, you can *escape* a quote from considering it as an end of string quote by a *backlash*  ```(\)``` in front of the quote.

```JavaScript
var sampleStr = "Alan said, \"Peter is leaning JavaScript";
```
This signals to JavaScript that the following quote is not the end of the of the string, but should instead appear inside the string. So if you were to print this to the console, you would get:

```
Alan said, "Peter is learning JavaScript"
```

### Quoting Strings with Single quotes

*String* values in JavaScript may be written with single or double quotes as long as you start and end with the same type of quote. Unlike some other programming languages, single and double quotes work the same in JavaScript.

```JavaScript
doubleQuoteString = "This is a string";
singleQuoteString = 'This is also a string';
```
The reason why you might want to use one type over the other is if you want to use both in a string. This might happen if you want to save conversation in a string and have the conversation in quotes. Another use for it would be saving an ```<a>``` tag with various attributes in quotes, all within a string.

```JavaScript
conversation = 'Finn exclaims to Java, "Algebraic!"';
```

However, this becomes a problem if you need to use the outermost quotes within it. Remember, a string has the same kind of quote at the beginning and end. But if you have that same quote somewhere in the middle, the string will stop early and throw an error.

```JavaScript
goodStr = 'Jake asks Finn, "Hey, let\'s go on an adventure?"';
// badStr = 'Finn responds, "Let's go"''; // Throws an error
```

In the *gooStr* above, you can use both quotes safely by using the backslash ```\``` as an escape character.

 **Note**<br/>
 The backslash ```\``` should not be confused with the forward slash ```/```. They do not do the same thing.

 ### Escape Sequences in Strings
Quotes are not the only characters that can be escaped inside a string. There are two reasons to use escaping characters: First is to allow you to use characters you might not otherwise be able to type out, such as backspace. Second is to allow you to represent multiple quotes in a string without JavaScript misinterpreting what you mean.

Code | Output
-----|-------
```\'``` | single quote
```\"```| double quote
```\\```| backslash
```\n``` | newline
```\r``` | carraige return
```\t``` | tab
```\b``` | backspace
```\f``` | form feed

### Concatenating String with Plus Operator
In JavaScript, when + operator is used with a ```String``` value, it is called the concatenation  operator. You  can build a new String out of other strings by *concatenating* them together.

**Example**
```JavaScript
'My name is Alan,' + ' I concatenate.'
```

**Note**
Watch out for spaces. Concatenation doesn't add spaces between concatenated strings, so you'll need to add them yourself.

We can also use the ```+=``` operator to concatenate a string onto the end of existing string variable. This can be very helpful to break a long string over several lines.

**Example**
```JavaScript
var myString = "This is the first sentence.";
myString += " This is the second sentence.";
```
By using the concatenation operator (```+```), you can insert one or more variables into a string you're building.

**Example**
```JavaScript
var myName = "Name";
var string = "My name is " + myName + " and I am well";
```
Just as we can build string over multiple lines out of string literals, we can also append  variables to a string using the plus equals (```+=```)  operator.

**Example**
```JavaScript
var someAdjective = "awsome";
var string = "Learning to code is ";
string += someAdjective;
```

### Finding the length of a Strings
You can find the length of a ```String``` value by writing ```.length``` after the string variable or string literal.

```JavaScript
"Alan Peter".length; // 10
```
For example, if we created a varaible ```var firstName = "Charles"```, we could find out how long the string ```"Charles"``` is by using the ```firstName.length``` property.

### Using bracket notation in string
```Bracket Notation``` is a way to get a character at specific ```index``` at a string.

Most modern programming languages like JavaScript, don't start counting at 1 like humans do. They start at 0. This is referred to as Zero-based indexing.

For example, the character at index 0 in the word "Charles" is "C". So if ```var firstName = "Charles";```, you can get the value of first letter of the string by using ```firstName[0]```.

### Understanding String Immutability
In JavaScript, ```String``` values are immutable, which means that they cannot be altered once created.

For example, the following code:
```JavaScript
var myStr = "Bob";
myStr[0] = "J";
```

cannot change the value of ```myStr``` to ```Job```, because the content of ```myStr``` cannot be altered. Note that this doesn't mean that myStr cannot be changed, just that the **individual characters of a string literal cannot be changed.** The only way to change ```myStr``` would be to assign it with new string, like this:

```JavaScript
var myStr = "Bob";
myStr = "Job";
```

### Using Bracket Notation to Find the Nth Character in a Strings
You can also use *bracket notation* to get the character at other position with string.

Remember that computers start counting at ```0```, so the first character is the zeroth character.

In order to get the last letter of a string, you can subtract one from the string's length.

**Example**
```JavaScript
var firtName = "Charles";
var lastLetter = firstName[fistName.length -1]; // s
```
You can use the same principle we just used to retrieve the last character in a string to retrieve the Nth-to-last character.

**Example**
```JavaScript
var fistName = "Charles";
var thirdFromLast = firstName[firstName-3];
```
