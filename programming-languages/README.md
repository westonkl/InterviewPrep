# Programming Languages :scroll:

[← Back to main Interview Prep guide](../README.md)

## Table of Contents
- [Python :snake:](#python)
- [JavaScript](#javascript)
- [Java :coffee:](#java)
- [C](#c)
- [C++](#c-1)
- [Scala](#scala)
- [Go](#go)
- [Rust](#rust)
- [Bash](#bash)

-----------------

## Python: 
<img align="right" width="50" height="50" src="https://media2.giphy.com/media/KAq5w47R9rmTuvWOWa/200.webp?cid=ecf05e47hdcr00jhebditkzbcaqzdz21zscu1k45jdhirjvg&rid=200.webp&ct=g">  

> :snake: **Python** is a high-level, interpreted, dynamically typed, general-purpose programming language.  

:spiral_notepad: [Python](https://www.w3schools.com/python/) is my go to technical interview language as it is beatiful, pythonic, and relatively easy. I highly recommend you learn it and use it in your interviews. 

**Python** has the following [**data types**](https://docs.python.org/3/library/stdtypes.html) built-in by default, in these categories:  
Text Type:	```str```  
Numeric Types:	```int, float, complex```  
Sequence Types:	```list, tuple, range```  
Mapping Type:	```dict```  
Set Types:	```set, frozenset```  
Boolean Type:	```bool```  
Binary Types:	```bytes, bytearray, memoryview```  

What are **lists** and **tuples** and what are their differences?:  
- Both sequence data types (can hold multiple types)
- **Lists** are mutable (changeable)
- **Tuples** are immutable

Understanding [list comprehensions](https://www.w3schools.com/python/python_lists_comprehension.asp) and [slicing](https://www.w3schools.com/python/python_strings_slicing.asp) will make your life a lot easier. As well as https://docs.python.org/3/library/itertools.html

**Lambda** is an anonymous function in Python that can accept any number of arguments, but can only have a single expression. It is generally used in situations requiring an anonymous function for a short time period.

**\_\_init\_\_** is the initializer method in Python, automatically called after `__new__` creates and allocates memory for a new instance. It initializes the object's attributes and is an example of a dunder (double underscore) method used to customize built-in behavior.  

**`self`** is a naming convention (not a reserved keyword) in Python for the first parameter of an instance method, representing the instance of the class. Unlike Java's implicit `this`, it is explicitly passed as the first parameter and distinguishes instance attributes and methods from local variables.

**Decorators** in Python are essentially functions that add functionality to an existing function in Python without changing the structure of the function itself. They are represented by the @decorator_name in Python and are called in bottom-up fashion.  
Here are some: https://docs.python.org/3/library/functools.html
  
**\*args** can be used to pass multiple positional arguments (tuple)  
**\*\*kwargs** can be used to pass multiple keyword/named arguments (dict)  

**Functions** are first-class objects. This means that they can be assigned to variables, returned from other functions and passed into functions. Classes are also first class objects. Note that arguments are passed by object reference (pass-by-assignment). **Read these** [builtin functions](https://docs.python.org/3/library/functions.html)  

Understand [**namespaces**](https://realpython.com/python-namespaces-scope/) and **scope**.  

**PEP8:** Python Enhancement Proposal. It is a set of rules that specify how to format Python code for maximum readability.  

<img align="right" width="310" src="https://s3.ap-south-1.amazonaws.com/myinterviewtrainer-domestic/public_assets/assets/000/000/925/original/Memory_Management_in_Python.jpg?1629977519">

**How is memory managed in Python?**  
Memory in Python is handled by the Python Memory Manager. All Python objects are stored in a private heapspace dedicated to Python, which is mostly inaccessible to the programmer. Python has built-in garbage collection to recycle unused memory.  

```python
class Greeter:
    def hello_world(self):
        print("Hello World!")

Greeter().hello_world()
```

[Python Interview Questions](https://www.interviewbit.com/python-interview-questions/)  
[All hail Stefan Pochmann](https://leetcode.com/StefanPochmann/) :point_left: the king of pythonic code  
[Google python style guide](https://google.github.io/styleguide/pyguide.html)  

---------------------

## JavaScript:

<img align="right" width="50" height="50" src="https://c.tenor.com/TReUojNlZ6wAAAAi/js-javascript.gif">

> [JavaScript](https://www.javascript.com/) is a high level dynamically typed interpreted oop language that is single threaded. Multiparadigm language supports: event-driven, functional, and imperative programming styles.  
> *JavaScript sets the behavior of web pages.*

What is the difference between *let* and *var*?
- The *let* statement declares a block scope local variable. Hence the variables defined with let keyword are limited in scope to the block, statement, or expression on which it is used. Whereas variables declared with the *var* keyword used to define a variable globally, or locally to an entire function regardless of block scope.

Events are "things" that happen to HTML elements. When JavaScript is used in HTML pages, JavaScript can react to these events.

What is a **prototype** in javascript?
- All javascript objects inherit properties and methods from a prototype.

What is the meaning of the keyword ***this*** in javascript?
- ***This*** is a reference to the object it belongs to

What is a **promise** and what is a **callback?**
- A **promise** is an object that may produce a single value some time in the future with either a resolved value or a reason that it’s not resolved(for example, network error). It will be in one of the 3 possible states: fulfilled, rejected, or pending.
- A **callback** function is a function passed into another function as an argument. This function is invoked inside the outer function to complete an action.

What is a first class function?
  
What does === do in JavaScript?
- checks strict equality: if two operands are different types returns false
```javascript
console.log('1' ===  1);
// expected output: false
```

JavaScript embedded in HTML:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>JavaScript Hello World Example</title>
    <script>
        alert('Hello, World!');
    </script>
</head>
<body>
</body>
</html>
```

[JavaScript Interview Questions](https://www.interviewbit.com/javascript-interview-questions/)  
[JavaScript Interview Questions and Answers](https://github.com/sudheerj/javascript-interview-questions/)  
[5 Must Know Interview Questions for Javascript (video)](https://www.youtube.com/watch?v=6Wzj7kxfRdI)  
[30 Seconds of Code](https://www.30secondsofcode.org/)
[Awesome Interview Questions](https://github.com/DopplerHQ/awesome-interview-questions)

----------------

## Java 

<img align="right" width="50" height="50" src="https://i.sstatic.net/8NkOQ.gif">

> :coffee: [**Java**](https://en.wikipedia.org/wiki/Java_(programming_language)) is a high-level, class-based, object-oriented programming language that is designed to have as few implementation dependencies as possible. It is a general-purpose programming language intended to let application developers write once, run anywhere (WORA)

Unlike C++, Java does not support operator overloading or multiple inheritance for classes, though multiple inheritance is supported for interfaces.

The keyword **public** denotes that a method can be called from code in other classes, or that a class may be used by classes outside the class hierarchy. The class hierarchy is related to the name of the directory in which the .java file is located. This is called an access level modifier. Other access level modifiers include the keywords **private** (a method that can only be accessed in the same class) and **protected** (which allows code from the same package to access). If a piece of code attempts to access private methods or protected methods, the JVM will throw a SecurityException

The keyword **static** in front of a method indicates a static method, which is associated only with the class and not with any specific instance of that class. Only static methods can be invoked without a reference to an object. Static methods cannot access any class members that are not also static. Methods that are not designated static are instance methods and require a specific instance of a class to operate.

The keyword **void** indicates that the main method does not return any value to the caller. If a Java program is to exit with an error code, it must call System.exit() explicitly.

The method name **main** is not a keyword in the Java language. It is simply the name of the method the Java launcher calls to pass control to the program. A Java program may contain multiple classes that have main methods, which means that the VM needs to be explicitly told which class to launch from.

What is a **singleton class** in java?
- A **singleton class** is a class that can have only one object (an instance of the class) at a time. After the first time, if we try to instantiate the Singleton class, the new variable also points to the first instance created.

<img align="center" width="400" src="https://www.scientecheasy.com/wp-content/uploads/2021/03/java-jvm-architecture.png">

```java
public class HelloWorldApp {
    public static void main(String[] args) {
        System.out.println("Hello World!"); // Prints the string to the console.
    }
}
```

[Java guides by Baeldung](https://www.baeldung.com/)  
[Java interview quesitons](https://www.interviewbit.com/java-interview-questions/)  

> 📓 Companies are looking for java developers with knowledge on Springboot, Maven, and Gradle

-----------
## C
<img align="right" width="50" src="https://media1.giphy.com/media/PiWfijeEeJEI0uB7j6/giphy.gif">  

> [C](https://en.wikipedia.org/wiki/C_(programming_language)) is a statically and weakly typed, general-purpose, procedural computer programming language supporting structured programming, lexical variable scope, and recursion. It is an imperative procedural language designed to be compiled to provide low-level access to memeory and language constructs and thus machine instructions.

C uses [pointers](https://en.wikipedia.org/wiki/Pointer_(computer_programming)) to 'point' toward an address or location of an object/function in memory.
  
**Memory management**  
One of the most important functions of a programming language is to provide facilities for managing memory and the objects that are stored in memory. 
  
C provides three distinct ways to allocate memory for objects:
- [Static memory allocation:](https://en.wikipedia.org/wiki/Static_memory_allocation) space for the object is provided in the binary at compile-time; these objects have an extent (or lifetime) as long as the binary which contains them is loaded into memory.
- [Automatic memory allocation:](https://en.wikipedia.org/wiki/Automatic_memory_allocation) temporary objects can be stored on the [stack](https://en.wikipedia.org/wiki/Call_stack), and this space is automatically freed and reusable after the block in which they are declared is exited.
- [Dynamic memory allocation:](https://en.wikipedia.org/wiki/Dynamic_memory_allocation) blocks of memory of arbitrary size can be requested at run-time using library functions such as malloc from a region of memory called the [heap](https://en.wikipedia.org/wiki/Dynamic_memory_allocation); these blocks persist until subsequently freed for reuse by calling the library function realloc or free

```c
# include <stdio.h>

int main(void)
{
    printf("hello, world\n");
}
```

[C tutorial](https://www.tutorialspoint.com/cprogramming/index.htm)

note [Cython exists](https://cython.org/) and is v cool

-----------
## C++
<img align="right" width="70" src="https://upload.wikimedia.org/wikipedia/commons/1/18/ISO_C%2B%2B_Logo.svg">

> [C\+\+](https://en.wikipedia.org/wiki/C%2B%2B) is a general-purpose language with OOP, generic and functional features. I has access to low-level memory manipulation and is an extension of C ("C with classes").  
> C++ has two main components: a direct mapping of hardware features provided primarily by the C subset, and zero-overhead abstractions based on those mappings.   
> Stroustrup describes C++ as "a light-weight abstraction programming language designed for building and using efficient and elegant abstractions"; and "offering both hardware access and abstraction is the basis of C++. Doing it efficiently is what distinguishes it from other languages."
  
As in C, C++ supports four types of memory management: static storage duration objects, thread storage duration objects, automatic storage duration objects, and dynamic storage duration objects.  

```c++
#include <iostream>

int main()
{
    std::cout << "Hello, world!\n";
}
```
----------
## Scala
<img align="right" width="70" src="https://upload.wikimedia.org/wikipedia/commons/3/39/Scala-full-color.svg">

> [Scala](https://en.wikipedia.org/wiki/Scala_(programming_language)) is a strong statically typed general-purpose programming language which supports both object-oriented programming and functional programming. Designed to be concise, many of Scala's design decisions are aimed to address criticisms of Java

imo its shorter but more complicated Java code. It can perform faster than Java with tail recursion.
``` scala
 object HelloWorld extends App {
   println("Hello, World!")
 }
```

----------

## Go
<img align="right" width="70" src="https://upload.wikimedia.org/wikipedia/commons/0/05/Go_Logo_Blue.svg">

> [Go](https://go.dev/) is a statically typed, compiled, garbage-collected language designed at Google for simplicity, fast compilation, and built-in concurrency.

Key concepts to know:
- **Goroutines & Channels:** Lightweight concurrent execution (`go fn()`) coordinated by passing messages over typed channels (`chan T`).
- **Interfaces & Composition:** Implicitly satisfied interfaces (no `implements` keyword) and struct embedding instead of class inheritance.
- **Explicit Error Handling:** Functions return `error` values directly rather than throwing exceptions.

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

[A Tour of Go](https://go.dev/tour/welcome/1)  
[Effective Go](https://go.dev/doc/effective_go)

----------

## Rust
<img align="right" width="60" src="https://upload.wikimedia.org/wikipedia/commons/d/d5/Rust_programming_language_black_logo.svg">

> [Rust](https://www.rust-lang.org/) is a statically typed, compiled systems programming language focused on memory safety, concurrency, and zero-cost abstractions without a garbage collector.

Key concepts to know:
- **Ownership, Borrowing & Lifetimes:** Every value has a single owner; references (`&T` immutable, `&mut T` exclusive mutable) are checked at compile time by the borrow checker to prevent data races and use-after-free bugs.
- **Traits & Pattern Matching:** Polymorphism via traits and exhaustive `match` expressions over enums.
- **Error Handling:** Uses `Option<T>` for nullable values and `Result<T, E>` (with `?`) instead of nulls or exceptions.

```rust
fn main() {
    println!("Hello, World!");
}
```

[The Rust Programming Language ("The Book")](https://doc.rust-lang.org/book/)

----------

## Bash

<img align="right" width="50" height="50" src="https://styles.redditmedia.com/t5_2qh2d/styles/communityIcon_xagsn9nsaih61.png?width=256&s=1e4cf3a17c94aecf9c127cef47bb259162283a38">

> The Bourne Again SHell [(Bash)](https://www.gnu.org/software/bash/manual/bash.html#What-is-Bash_003f) is a Unix shell and command language.  

It offers functional improvements over sh for both programming and interactive use. In addition, most sh scripts can be run by Bash without modification.
The improvements offered by Bash include:
- command-line editing,
- unlimited size command history,
- job control,
- shell functions and aliases,
- indexed arrays of unlimited size,
- integer arithmetic in any base from two to sixty-four.  

	
**Name:** 
A word consisting solely of letters, numbers, and underscores, and beginning with a letter or underscore. Names are used as shell variables and function names. Also referred to as an identifier.

Create `hello.sh`:
```bash
#!/bin/bash
echo "Hello World"
```
Make it executable and run it:
```bash
chmod +x hello.sh
./hello.sh
```

[Bash Reference Manual](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html)  
[BashGuide (Wooledge)](https://mywiki.wooledge.org/BashGuide)

-----------------

[Link to top](#table-of-contents) | [← Back to main guide](../README.md)
