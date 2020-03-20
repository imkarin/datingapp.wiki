# Code conventions & linters agreements

## Combining code styles
Before working on this team project, every member had already set up their own list of code standards when creating their individual feature. In order to combine our codes and make sure we all follow the same coding style, we've shared these lists with each other, and came to an agreement in the middle.

The conventions we handle during this project will be listed down below. We will be using ESLint, with a shared config-file to make sure these conventions will be applied to our code.

### **Quotation marks**

All team members agreed on using double quotation marks (") for assigning strings to variables. This will make it easier for us to use single quotation marks (') when needed. For example:

`let sentence = "Kayla's favourite movie is Inception.";`

### **Variable names**

In Javascript, variable names start with a lowercase letter. Variables that consist of multiple words are written in camelcase, and the words are connected (no spaces). 

```
let age = 21;
let firstName = "Max";
```

### **Spaces around operators**

Always put spaces after operators (+ - * / =) and after commas.

```
var a = b + c;
let names = ["Max", "Nick", "Joe"];
```

### **Identation**

For identation of code blocks and nesting, we will use tabs.

```
function square(value) {
  return value * value;
}
```

### **Statement rules**

We will be ending simple statements with a semicolon.

`const firstName = "Max";`

For complexer statements:
* Put the opening bracket at the end of the first line.
* Use one space before the opening bracket.
* Put the closing bracket on a new line, without leading spaces.
* Don't end a complex statement with a semicolon.

```
if (kilos < 20) {
  category = "lightweight";
}
```

### **Objects**

* Use a space before the opening bracket.
* Use a comma after each property-value pair, except the last one.
* It's stylistic to start each property-value pair on a new line.
* Put the closing bracket on a new line, with no leading spaces, followed by a semicolon.

```
const person = {
  name: "Max",
  age: 21
};
```

Short objects can also be written on one line.

### **Line length**

For readability, we avoid lines with more than 80 characters.

## Sources
* https://www.w3schools.com/js/js_conventions.asp
* https://github.com/airbnb/javascript/blob/master/README.md#arrow-functions
