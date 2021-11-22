Racket is mostly a functional programming language, therefore, defining methods/functions/variables uses define:
```racket
;declares a list of colors
(define colors (list "red" "blue" "green"))

;a simple function which takes input "num" and adds 1 to it
(define (foo num)
  (+ num 1)

;a function with two inputs, if the integers equal then it displays a message
(define (foo num num2)
  (cond
   [(eq? num num2) "number 1 equals number 2"]
   [else #f]))
```
