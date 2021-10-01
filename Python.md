# Introduction
Python is an object-oriented, high-level language that is simple to use but also very powerful.

**## Syntax and semantics**
Unlike other popular computer languages, Python does not use curly brackets but instead requires programmers to use proper indentation. Moreover, the language does not use semicolons but uses a new line as its indication of where the line of codes ends. As a result of these syntaxes, some might find it hard because the code might not function properly just because of faulty indentation of a line of codes. From my experience, I prefer Python's syntax more because I can worry less about remembering to put semicolons and curly brackets in proper places.

### Variable Types

Another interesting fact about Python is that it does not require coders to declare variable types. As the result, it is a lot easier to declare a variable since you don't need to remember which type of data type the variable is. 

Example in Python:
```python
cat = "I'm a cat"
dog = 1
cow = True
```
Compare the above code with this example in Java 
```Java
String cat = "I'm a cat";
int dog = 1;
bool cow = true;
```

### Colon usage
Python uses colon at the end of the class declaration, methods, and more. It is totally different from other languages like Java where they will use curly brackets to indicate an indented block of code. 

Example in Python:
```Python
class BigDog(Dog.Dog):
    def __init__(self,name,weight,days,age):

    def costBig(self):
```
Compare the above code with this example in Java 
```Java
public class Main {
  public static void main(String[] args) {
  	System.out.println("Hello, World!"); 
  }
  public String toString() {
    return "Hello, World"
  }
}
```
# **Data Structures and Libraries**

### Inheritance
Inheritance allows a child class to have all methods and properties from the parent class(es). [Source](https://www.w3schools.com/python/python_inheritance.asp).

Example in Python:
```Python
#welcome.py
class welcome:
    def ___init___ (self, phrase):
        self.phrase = phrase;
```
```Python
#childClass.py
import welcome
class childClass(welcome.welcome):
    def __init__(self,phrase):
        super().__init__(phrase)
```
From the above example, to be able to use any method from welcome.py, childClass.py needs to import welcome class. childClass also need to write welcome.welcome in its class parameter. Only then, it will be able to use welcome's constructor to construct itself.

### Array
Array is not supported in Python but an array in Python is actually a list because it does have Python Lists function. Also, we do not need to declare a maximum size of the array because they are dynamic arrays so technically it can be infinite. [Source](https://www.w3schools.com/python/python_arrays.asp)

Example in Python:
```python
dogList = []
#or
dogList = [10]
```



## Supported Paradigms


## Under the Hood

## Reference pages

https://www.w3schools.com/python/python_inheritance.asp

https://stackoverflow.com/questions/60208/replacements-for-switch-statement-in-python

https://www.geeksforgeeks.org/taking-input-in-python/

https://realpython.com/python3-object-oriented-programming/#dog-park-example

https://www.w3schools.com/python/ref_string_split.asp

https://www.w3schools.com/python/python_regex.asp

https://www.w3schools.com/python/python_arrays.asp

https://www.w3schools.com/python/python_inheritance.asp

https://stackoverflow.com/questions/26588327/how-do-you-split-string-into-words-and-special-characters-in-python

https://www.w3schools.com/python/ref_func_isinstance.asp
