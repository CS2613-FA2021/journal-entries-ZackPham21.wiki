# What is JavaScipt?
JavaScript is a scripting or programming language that allows you to implement complex features on web pages. It creates dynamically updating content, controls multimedia, animate images, and pretty much everything else. JavaScript is a dynamically typed language. This means you don't have to specify the data type of a variable when you declare it. It also means that data types are automatically converted as needed during script execution.

# Syntax and semantics
## Variable type
In Javascript, there are only 3 primary primitive data types. These data types are string, boolean, and number. String and boolean are similar data types to other programs but numbers will all kind of numbers so like integers, floating-point numbers, or double numbers and we don't need to declare different variable types for different types of numbers. When writing a string, a double quotation mark (") is the same as a single quotation mark (').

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
Const is somewhat similar to final in Java in which the variable won't be able to reassign or modify. It is a type of variable that once assigned, cannot be redeclared. It has a Block Scope.
```javascript 
const turtle = "turtle";
```
## Use // to comment
Similar to Java, you can use // to comment.
```javascript
// a comment

/* Do this if you
 * want to comment
 * multiple lines
 */

```

## Array
In JavaScript, if you accidentally have two commas in between each element, the program will just assign an undefined value to it.
```javascript 
let drink = ["Pepsi", "Coca-cola", , "Sprite"];

/* the output would be
 * drink[0] = Pepsi
 * drink[1] = Coca-cola
 *drink[2] = undefined
 *drink[3] = Sprite
 */
```

## Semi-colon usage
In JavaScript, you can use semi-colon just like when you use Java but they are optional. It is there just for simpler and easier readability. It serves no purpose but I think I will still use it since I am very used to including in Java.

## Function
Javascript allows programmers to define blocks of code, known as functions, that can be called multiple times within a program.
``` javascript
function add(sum, num) {
    return total = sum + num;
    console.log("The total is " + total);
}

add (10, 5);
```

## Other similarities
JavaScript and Java have many things alike. For instance, we still use curly braces for code blocks, boolean methods and loops are indicated the same (if, else, while, for). The switch-case statement can also be used and is similar to Java.

```javascript
//use if-else statement
let dog = "dog";
if (dog != "dog") {
     console.log("This is not a dog.");
}
else {
     console.log("This is a dog.");
}

//use while-loop
let cont = 1;
let repeat = 0;
while (cont == 1 && repeat <= 5) {
     console.log("Repeat: " + repeat);
     repeat ++;
}

//use switch-case statement
switch (choice):
{
	case 1:
		console.log("Good Morning!");
		break;
	
	case 2:
		console.log("Good Night!");
		break;
		
	...
	
	default:
		console.log("Have a great day!");
}
```
# Data Structures and Libraries
## String
Strings are a series of characters and are written with quotes. A single or double quotation mark can be used unlike Java where double quotation marks are for string and single quotation marks are for a letter.
```JavaScript
let person1 = "Adam Smith";
let person2 = 'Jane Doe'
```
## Number
JavaScript has only one type of number and can be written with or without decimals. Therefore, it is more similar to Python than to Java.
```JavaScript
let a = 3.14;
let b = 10;
let c = 4e6 //4000000
let d = 4e-6 //0.00004
```
Boolean 
Similar to Java, JavaScript also only has two values: True or False
```JavaScript
let x = 1;
let y = 3;
let z = 4;
(x+y == z); //true
(x-y == z); //false
let a = true;
if (a) {
  console.log("JavaScript!!!");
}
```

## Object
Objects, unlike arrays, are written with curly braces and are written as name:value pairs separated by commas. This is similar to the dictionary that we have used in Python.
```Javascript
const person1= {fn:"Tony", ls:"Bright", age:56};
```
## Class
The keyword class is used to create a class in JavaScript and the keyword constructor is used to declare the class constructor. Class functions can be created in the same way as normal functions are created in JavaScript.
```javascript
class Person{
    constructor(name,age){
        this.name = name;
        this.age = age;
    }
    displayDetails(){
       return this.name + " " + this.name;
    }
}


let person1 = new person("Jake",27);
let person2 = new person("Jacob",29);

```
## Hashtable
Hashtables are very similar to dictionaries in Python. Their structure consists of Key:Value pairs in each element of the array. One of the main advantages to hash tables is the use of Keys. Keys are like a more useful index as they can be whatever the programmer wants them to be. In the hash table, the insertion and search operations are very fast irrespective of the size of the data. Hash tables are built using arrays.
```javascript
let personAndPhone = {
   Ben: "5061234567",
   Grace: "5062345678"
}
```

## JavaScript Library
There are at least 24 JS frameworks, around 83 libraries with over 1.3 million various node package. 
Some popular JS Libraries: 
* Node.js
* jQuery
* React.js
* D3.js 
* Underscore 
* Lodash 
* Algolia Places 
* Anime.js 
* Animate On Scroll 

# Supported Paradigms
JavaScript is a multi-paradigm programming language. It supports Functional, Object-Oriented programming with Prototypical Inheritance and Procedural programming.

## Object-oriented programming
JavaScript is a prototype-based object-oriented language, which means it doesn’t have classes rather it define behaviours using constructor function and then reuses them using the prototype. [Mozilla Developer Network](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) has said that "JavaScript classes, introduced in ECMAScript 2015, are primarily syntactical sugar over JavaScript’s existing prototype-based inheritance. The class syntax is not introducing a new object-oriented inheritance model to JavaScript. JavaScript classes provide a much simpler and clearer syntax to create objects and deal with inheritance. "

## Functional Programming
From [JavaScript Scene](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0), functional programming "is the process of building software by composing pure functions, avoiding shared state, mutable data, and side-effects. Functional programming is declarative rather than imperative, and application state flows through pure functions."

```javascript
function g(x) {
  return x * 10;
}

//or it can be written as

x => x * 10;
```
## Procedural Programming
JavaScript is a procedural programming language because it is the use of code in a step-wise procedure to develop applications. In another word, the program will execute your code in order. 

# Under the Hood
As the name suggested, JavaScript is a scripting language. This means that the language isn't compiled but rather it is interpreted. There is an interpreter in the browser that reads the JavaScript code, interprets each line, and runs the code.


JavaScript can be used for both scripting and programming. Javascript is single-threaded, which means it can execute one thing at a time.


We do not have direct access to memory because it automatically allocates memory when we create objects and frees them when we finish using them. Similarly, every time you assign or change a variable, and every time you create a function, your JavaScript engine will handle assigning memory for you. Once you finish, it will free the memory.


JavaScript works well with most other programming languages, making it possible to integrate into a host of different applications. JavaScript can control hardware through host-client, embedded, JavaScript, and Node.js on single-board computers and within a browser. 


# Insight
JavaScript is a language that every programmer should learn at least once in their life. It is very powerful and useful. It is very crucial and below are the pros and cons of the language. 
## Pros
* Speed
  * It is an interpreted language and therefore, it does not need to be compiled, unlike Java.
* Simplicity
  * JavaScript is easy to understand and learn. The structure is simple for the users as well as the developers.
* Popularity
  * Almost all modern servers use and support JavaScript and so it is seen almost everywhere.
* Rich Interfaces
  * JavaScript provides various interfaces to developers for creating catchy web pages.
* Versatility
  * JavaScript has libraries for both front-end as well as back-end development. Back-end development uses NodeJS while many libraries help in front-end development like AngularJS, ReactJS, etc.

## Cons
* Single Inheritance
  * JavaScript only supports single inheritance and not multiple inheritances.
* Lack of Debugging Facility
  * The browser doesn’t show any error, it is difficult for the developer to detect the problem.
* Client-side Security
  * JavaScript can easily be used for malicious purposes. Also, it is very easy to place some code into the site that compromises the security of data over the website.


**From my experience, JavaScript is very easy to learn since I have learned Java before because the syntax is almost identical. But overall, I would say JavaScript should be the second or third language to learn after Java and Python.**

# References:
https://www.educative.io/edpresso/what-is-a-constructor-in-javascript

https://www.w3schools.com/jsref/jsref_push.asp

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/splice

https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing

https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest

https://www.w3schools.com/js/js_arrow_function.asp

https://www.w3schools.com/jsref/jsref_reduce.asp

https://www.youtube.com/watch?v=PoRJizFvM7s

https://www.youtube.com/watch?v=V_Kr9OSfDeU

https://www.w3schools.com/js/js_json_objects.asp

https://zetcode.com/javascript/jest/

https://www.freecodecamp.org/news/javascript-hash-table-associative-array-hashing-in-js/