# What is JavaScipt?
JavaScript is a scripting or programming language that allows you to implement complex features on web pages. It creates dynamically updating content, controls multimedia, animate images, and pretty much everything else. JavaScript is a dynamically typed language. This means you don't have to specify the data type of a variable when you declare it. It also means that data types are automatically converted as needed during script execution.

# Syntax and semantics
## Variable type
### var 
Var is a variable that is like a temporary variable in which it can stay as a temporary variable and can be redeclared later. It also doesn't have a Block Scope. This means that the variable can be accessed anywhere and it is very much similar to a public variable in java.
```javascript 
var cat = "cat";
```
### let 
Let is a type of variable that once assigned, cannot be redeclared. It has a Block Scope; this means that it can only access within the curly bracket of a block of code.
```javascript 
let dog = "dog";
```
### const 
Const is somewhat similar to final in Java in which the variable won't be able to reassign or modified. It is a type of variable that once assigned, cannot be redeclared. It has a Block Scope.
```javascript 
const turtle = "turtle";
```
# Use // to comment
Similar to Java, you can use // to comment.
```javascript
// a comment

/* Do this if you
 * want to comment
 * multiple lines
 */

```

## Array
In JavaScript, if you accidentally have two commas in between each element, the program will just assign an undefined value into it.
```javascript 
let drink = ["Pepsi", "Coca-cola", , "Sprite"];

/* the output would be
 * drink[0] = Pepsi
 * drink[1] = Coca-cola
 *drink[2] = undefined
 *drink[3] = Sprite
 */
```
