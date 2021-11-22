# Syntax and Semantics
## keyword 'define'
In Racket, we use the keyword `define` to declare variables and functions.
```racket
(define num 10) ;to define a number variable
(define num1 "ten") ;to define a string variable
(define num2 '(1,2,3)) ;to define a list
(define (add num1 num2) ;to define a function
 ;do something
 )
```
Racket is somewhat similar to Python in terms of the simplicity when declaring a variable because we don't need to be specific about what type of variable it is so it can be a string, a number, or even a list (a.k.a an array in Python). I do think it is very handy for the new learners but for experienced programmers, it might be a setback because it can be unclear and ambiguous.

## keyword 'cond'
The keyword 'cond' is used to create a condition in Racket. 
```racket
(define (equalOrNot num1 num2)
 (cond
  [(= num1 num2) #t]
  [else #f]
  )
 )
```
In this above example code, the condition is compared between num1 and num2 and check whether they are equalled, if true, it will return true, else, return false. Only talk about the idea, it is similar to any other language. Lastly about cond, there is no keyword `if` in Racket so to add more "if statements" in Racket, you just write another [] and fill codes inside it.

## keyword 'cons'
This keyword is used to add values to a list or it can be used to append to join two lists together
```racket
(cons 1 '(2,3)) ; '(1,2,3)
;or 
(cons '(1,2) '(3,4)) ; '(1,2,3,4)
```
## No looping. Only recursion.
In Racket, looping can only be achieved by doing recursion. When looping, the function is basically calling itself over and over again until meeting a certain condition.
```racket
(define (sum lst)
  (cond
    [(empty? lst) 0]
    [else (+ (first lst) (find-sum (rest lst)))]
    )
  )

(find-sum '(1 2 3))
;Output: 6
```
In the above code, the code is calling itself again and again until it meets the condition that is when the list is empty then returns 0. And a chain of returns will add together and the function will automatically print out the result.

## Operation
In Racket, the operator goes first and then the operands.
```racket
(+ 1 2) ; ==> 1+2=3
(- 3 2) ; ==> 3-2=1
(and #t #t) ;true and true = true
(or #t #f) ; true or false = true
```
The syntax is pretty straightforward and easy to understand but longer operations can be a bit tricky and hard to keep track of because the operator is so far away. For example:
```racket
(-(+(-(+ 10 1)2)3)4) ; ==> ((((10 + 1) - 2) + 3) - 4) = 10 + 1 -2 + 3 - 4 = 8
```
## lambda
A lambda expression creates a function and it is also known for creating anonymous functions. [Source](https://docs.racket-lang.org/guide/lambda.html)
```racket
((lambda (x y) (+ x y))
   1 2)
;output: 3

(map (lambda (n)
         (+ n 6))
       '(1 2 3))
- (Listof Number)

;Output: '(7 8 9)
```
I personally do not like the lambda function a.k.a. anonymous function because I am not quite familiar with it. I am still uncomfortable when using it. It makes the code a bit harder to read and I prefer not to use it.

## use semicolon (;) to comment
Unlike any other language like Python or Java, Racket uses a semicolon to comment.
```racket
;use a single semicolon to comment out a single line

#|
use this format to
comment out
a block of codes
|#
```

## Read XML file
Below is an example code to read an XML file.
```racket
(require xml)
(require xml/path)
(require rackunit)

;Loads the data and converts it to an X-expr
(define (load-xexpr path)
 (define cleaner (eliminate-whitespace '(property) not))
 (xml->xexpr (cleaner (document-element (read-xml/document (open-input-file path))))))

;Binds test1 to the X-expr.
;reading an XML file named test1
(define test1 (load-xexpr "test1.xml"))
```
In the above code, I import various packages like XML, xml/path, and rackunit. It then read the XML document and then calls the cleaner function. It then converts document content into an X-expression, using permissive-xexprs to determine if foreign objects are allowed. [Source](https://docs.racket-lang.org/xml/index.html#%28def._%28%28lib._xml%2Fmain..rkt%29._xml-~3exexpr%29%29)

## Use 'se-path*/list'
To extract information from the file, we can use 'se-path*/list'
```racket
;return all entries from a playlist in test1.xml
(se-path*/list '(playlist) test1)  
;Terminal: '((entry ((in "6") (out "152") (producer "1"))))
```
In the above code, we extract all of the resources from a playlist and put them into a list.

# Data Structures and Libraries
## List
A list can be constructed by chaining together the cons expression or by defining them as a single quote ' followed by the elements in parentheses. 
```racket
(define list1 '(1 2 3 4 5))
;or
(cons 1 (cons 2 (cons 3 (cons 4 (cons 5 null)))))
; Both will result in the same list '(1,2,3,4,5)
```
## Libraries
Racket uses a combination of language variations and module support to allow users to access different parts of the language and take advantage of other people's code and tools. Every Racket source file begins with a #lang line. The #lang line spec­i­fies what language should be used to inter­pret the source code in the file. There can be only one #lang line per source file. It’s always the first line of code. [Source](https://beautifulracket.com/explainer/lang-line.html)

## #lang slideshow
Slideshow is a library for creating images. We will have to import the slideshow library by writing '#lang slideshow' at the beginning of the code. Here is an example:
```racket
#lang slideshow
(colorize (filled-ellipse 50 50) "red")
```
<img src="https://www.logolynx.com/images/logolynx/a3/a326af1e274d32ab8346f3dd71e5b4c5.jpeg" width="150" height="100">

In my opinion, drawing in Racket is a lot easier than Python and Java. The code is simple, short, easy to understand which overall makes Racket one of the easiest languages to draw. Unlike, Racket, JavaFx or Swing is way more complicated.

## #lang racket
We write this at the beginning of the code to be able to use the racket language.


# Supported Paradigms
Racket is a multi-paradigm language. It is mainly functional, but it supports imperative, logic, meta, modular, object-oriented and reflective programming. It is a dynamically typed language so you do not declare the type.

### Functional
Racket supports functions or definitions that allow us to automate the repetitious parts of our program by standardizing inputs, outputs, and how to get from one to the other.

### Procedural
Racket is a procedural language because it executes a code line by line and we must specify how the code should do it.

### Object-Oriented
Racket supports objects and all the higher-level object extensibility that most modern programming languages have: inheritance, polymorphism, and abstraction.

# Under-the-hood
Racket is a dialect of Lisp and it is descended from Scheme. Although Racket can be compiled, it is considered a scripting language. Racket can be run interactively, where it's compiled automatically and on the fly, or it can be compiled beforehand, using tools like raco with the make command. When Racket is compiled, it generates a .zo file where the bytecode of the program is stored. Racket, with raco, also has the ability to be compiled into executable code using the command raco exe. It embeds the code and the libraries that it requires into an executable that can be run on Windows, Mac OS and Unix machines. Racket is good at interfacing with other machines. There is also added functionality in Racket to create and expand on the language, as well as work with other languages, like compiling and running them. Racket uses both malloc and allocation functions provided by a garbage collector.

# Opinion
I, personally, do not find Racket is any more helpful than other languages like Python or Java just because the syntax is so different. But don't get me wrong, it is a very interesting language to learn. I don't think I will use this language much in the future because other languages can do similar things but the syntax is a lot more simple and more visually appealing. 

# Reference 
https://docs.racket-lang.org/plait/lambda-tutorial.html

https://docs.racket-lang.org/guide/Pairs__Lists__and_Racket_Syntax.html

https://docs.racket-lang.org/slideshow/

https://beautifulracket.com/explainer/lang-line.html

https://docs.racket-lang.org/xml/index.html#%28def._%28%28lib._xml%2Fmain..rkt%29._xml-~3exexpr%29%29