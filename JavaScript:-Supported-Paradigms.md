JavaScript is a multi-paradigm programming language.

## _JavaScript's programming paradigms:_


### Functional programming paradigm:
Javascript supports functional programming with the ability to define functions with closures and lambdas. Closures give you access to outer functions in the inner current function.
```javascript
function Foo(){
   let num = 1;
   function Doo(){
      num +=1;
   }
   return Doo;
}
```
-This simple function, when called, performs 1+1.<br/><br/>
With Javascripts functions, it is imperative to use immutable data structures as well as pure functions.   

### Object-oriented programming paradigm:
JavaScript also supports object-oriented programming. Object-oriented programming consists of classes that contain attributes, data, and code. OOP allows for structured code, readability, and data hiding. Classes also allow the declaration of methods to perform certain tasks.

### Procedural programming paradigm:
JavaScript can implement both procedural and object-oriented programming. This allows for the program to be broken down into functions and subroutines to be executed step by step, reducing the need to repeat code.

<br/>

Javascript can be both declarative and imperative. Functional programming is a declarative paradigm and procedural programming is an imperative paradigm. Imperative programming can be easily understood and is the preferred style for beginners. Declarative programming requires the user to know exactly what they want to do first. It allows for readable code with good use of variable names.

## _Inheritance and data passing:_


### Parameter passing
Javascript always passes function arguments by value, therefore, any changes made to the arguments in the function don't affect outside the function.

### Pythons typing
Javascript is a dynamic typing language. Variables do not need to be declared with a typing and can be changed later in the program.
 
### Inheritance
With object-oriented programming, Javascript supports polymorphism and inheritance seeing as they are core concepts of OOP.
