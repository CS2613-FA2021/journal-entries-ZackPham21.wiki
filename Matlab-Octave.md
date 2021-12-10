# Syntax and Semantics
## To comment
In Matlab, we use the percentage symbol (%) to comment
```matlab
%we can comment a single line like this
```
To comment a block of codes, we do %{ and %}
```
%{
We can comment
a block of codes
like this way
%}
```
## To print
In Matlab, it is pretty simple to print anything just like python and the code is very short. It is a lot easier to remember, unlike Java where the printing code is long and I find it hard to remember at first.
```matlab
disp("Hello World!");
a = 5;
disp(a);
disp(10);

Output:
%Hello World!
%5
%10
```

## Basic Math
In Matlab, when doing boolean expression, 1 represents for true and 0 represents for false.
```matlab
disp(1 + 1);
disp(4 - 3);
disp(1 >= 2);
disp(3 <= 3);


Output:
%{
2
1
0
1
%}
```
## Arrays / Matrices
In Matlab, one dimensional array is called a cell array and a two-dimensional array is called a matrix. One thing that I find it at bit unpleasant is that array will start at 1 not 0. I was so used to array starting from 0 so I sometimes get confused.
```matlab
A = [1,2,3]; %an array
B = [1 2 3 4; 5 6 7 8; 9 10 11 12; 13 14 15 16] %a matrix

disp (A);
disp (B);

Output:
%{
1 2 3

1 2 3 4
5 6 7 8
9 10 11 12
13 14 15 16
%}
```
## Conditional Statements
### if-else statements
```matlab
weight = 10

if weight > 0 && weight < 20
    disp('Small dog')
elseif weight > 20
    disp('Big dog')
else
    disp('Invalid weight')
end

Output: 
%Small dog
```
### for loop statements
The syntax of for loop statement is not the same as other language like Java or Python. In my opinion, it is a lot more simple than other language because it is short and easy to read. We will start by declaring the iterator and set it to a number. Then colon (:) and the ending value.
```matlab
for i = 1 : 5
    disp (i);
end

Output
%{
1
2
3
4
5
%}
```
### while loop statements
```matlab
n = 10;
f = n;
while n > 1
    n = n-1;
    f = f*n;
end
disp(['n! = ' num2str(f)])

Output:
%n! = 3628800
```
## Functions
Function in Matlab is a bit different when declaring the function. We will have to start the keyword `function` then the return value and then the function name. We can state the required parameter after the name. Here is an example code.
```matlab
disp(addTen(10));

function newValue = addTen(x)
    newValue= x + 10; 
end

Output: 
%20
```
## Read file/matrix
There are multiple ways to read in a file or a matrix. For instance, in Q1, I have used `readmatrix` to read in the .csv file. In short, it creates an array by reading column-oriented data from a file. [Source](https://www.mathworks.com/help/matlab/ref/readmatrix.html)
```matlab
F1= readmatrix("file1.csv");
F2= readmatrix("file2.csv");

Example Output:
%{
160.7453   14.4023
-162.4254  -73.1270
-17.5745  -87.0436
-154.6771    9.9170
%}
```
Another way that I have use to read/import a data file is by using `importdata`. Below is an example code.
```matlab
data = importdata('file1.data');
```

# Data Structures and Libraries

By default, MATLAB stores all numeric variables as double-precision floating-point values. Text data is stored in character arrays and string arrays. Tables is a data structure suitable for column-oriented or tabular data that is often stored as columns in a text file or in a spreadsheet. Each variable in a table can have a different data types! Structures in Matlab is similar to a dictionary in Python or Java
```matlab
dog.name = 'Candy';
dog.weight = 21;
dog.owner= 'Mr. Ted';
disp(dog);

%{
Output:
name: Candy
weight: 21
owner: Mr. Ted
%}
```
MATLAB has a standard library that contains all the useful default functions. It varies from commands for managing a session like `clc` to clears command window or `quit` to stop Matlab to commands for working with the system like `dir` to list all files in current directory. [Source](https://www.tutorialspoint.com/matlab/matlab_commands.htm)

### Custom Libraries

Matlab does offers users to download custom libraries to allow more functionalities. For example, in this assignment, we have downloaded the Curve Fitting Toolbox. The toolbox lets you perform exploratory data analysis, preprocess and post-process data, compare candidate models, and remove outliers. Another useful library is the Financial Instruments Toolbox. It provides functionality for pricing, modeling, hedging, and managing an instruments portfolioIn my opinion, it is a great functionalities because it extends the coding capabilities of users and helps users in various problem solving.

# Supported Paradigm
MATLAB is a proprietary multi-paradigm programming language and numeric computing environment. It supports object-oriented, functional, logical, and procedural programming. MATLAB can be imperative, and it passes both by value and by pointer/reference. We can use dynamic typing in MATLAB, and it supports polymorphism, inheritance, and multiple inheritances.

### Object-Oriented Programming (OOP)
MATLAB supports object-oriented programming including classes, inheritance, pass-by-value semantics, and pass-by-reference semantics.
```matlab
classdef Introduction
    methods
        function aboutMyself(obj)
            disp('My name is Zack Pham and I love CS2613!')
        end
    end
end

>> intro = Introduction();
>> intro.aboutMyself();

Output:
%My name is Zack Pham and I love CS2613!
```
In this example, I am basically created a class and I also create an object named intro. The intro object will call a function aboutMyself and it will display a message about me.

### Pass-by-value
Usually, MATLAB uses pass-by-value semantics when passing arguments to functions and returning values from functions. Pass-by-Value semantics may cause unnecessary copies of data, but MATLAB has various techniques to avoid this. The advantage of pass-by-value is that we can avoid the possibility of corrupting workspace variables when an error occurs in a function passed a variable by reference.

### Imperative (or Procedural) language
MATLAB is an imperative language. Since MATLAB is optimized for procedural and imperative, MATLAB focuses on how a program operates. A MATLAB program is built from one or more procedures.

### Dynamic Typing
Since MATLAB is dynamic typing, we do not need to declare the types of variables we use. Therefore, we can do things faster because the number of lines of code required to declare values, functions, and classes is reduced. I do really like this feature because it is a lot easier and cleaner to read. But the downside is that it will be a but harder to debug.

# Under-the-Hood
MATLAB is a scripting language. It is beneficial for prototyping and working with graphs and visualization. MATLAB uses an interpreter to run the code, however there are MATLAB toolkits that can be used to compile and distribute MATLAB code. MATLAB's memory allocation for arrays are composed of contiguous blocks of memory that contains the data in the array and data about the array. However, when an item is added to an array that exceeds it's current memory size MATLAB then needs to search for a new larger block of memory, copy the original array to the new block, add the new element, and then free up the original block of memory. As I have mentioned before, MATLAB uses a version of pass-by-value when passing arrays to functions. When an array is passed to a function, it's data isn't immediately copied to another block of memory, but instead MATLAB waits for the array inside the function to be updated, and then it creates a copy. 

# Opinion
I, personally, do find that Matlab is a very interesting language to learn. From the assignment, I find that it requires a good knowledge of math and good management as well as well-tracing ability. I would say that the language is a bit hard to write not because the syntax is hard but there are not that many helpful resources out there to help me compared to other languages. Moreover, I do not think I will continue learning this language because of various reasons. First of all, the price is a bit pricey for my own use as an amateur. Secondly, there are many alternative languages out there that can perform just as well as Matlab (maybe not in graphing) but they are free and have plenty of resources. Lastly, I do not think that I will have to work on Matlab in my future job. 

Pros:
- The graphical user interface provided by the software is really good.
- The code that a person writes allows options for debugging.
- Has a workspace that allow users to check the contents of every variables with ease.
- There is no need to compile the code.
- Very convenient when declaring a new variable.
- Extremely useful when working with graphs.

Cons:
- Too expensive for personal use.
- Not enough resources
- Can be confusing for amateurs (like me) at first
- MATLAB uses a lot of computer memory 
# References
https://www.mathworks.com/help/matlab/ref/readmatrix.html

https://www.mathworks.com/help/matlab/ref/while.html

mathworks.com/products/curvefitting.html

https://www.tutorialspoint.com/matlab/matlab_commands.htm

https://www.mathworks.com/help/matlab/creating_plots/using-high-level-plotting-functions.html

https://www.mathworks.com/matlabcentral/answers/327208-how-to-plot-and-graph

https://en.wikipedia.org/wiki/MATLAB#Classes_and_object-oriented_programming

https://www.mathworks.com/matlabcentral/answers/100921-how-do-i-extract-data-points-from-a-plot

https://archive.ics.uci.edu/ml/datasets/Iris

https://www.youtube.com/watch?v=HVXime0nQeI
