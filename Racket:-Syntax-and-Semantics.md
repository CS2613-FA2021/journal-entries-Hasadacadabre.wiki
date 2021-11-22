Racket is mostly a functional programming language, therefore, defining methods/functions/variables uses define:
```racket
;declares a list of colors
(define colors (list "red" "blue" "green"))

;a simple function which takes input "num" and adds 1 to it
(define (foo num)
  (+ num 1) 

;a function with two inputs, if the integers equal then it displays a message
(define (doo num num2)
  (cond
   [(eq? num num2) "number 1 equals number 2"]
   [else #f]))

(foo 2)

(doo 2 3)
```
These examples demonstrate how to make define a function, how to declare a list, how mathematical operations are structured, an example of a condition, and how to call functions. 
<br/><br/>
Racket also uses loops such as for loops, for/list, for/vector, etc. 
<br/> 
Uses the basic typings: 
* String
* Char
* Integer
* Boolean <br/><br/>
Racket also uses more specific and complex typings as well as being able to draw shapes.
## Higher order function
Map, call, sort, filter, foldl, are a few higher order functions as well as lambda (x).
A lambda expression creates a function with form:
```racket
(lambda(arg-id ...)
  body  ...)
```