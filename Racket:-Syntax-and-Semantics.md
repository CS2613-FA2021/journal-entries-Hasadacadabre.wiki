Racket is mostly a functional programming language, therefore, defining methods/functions/variables uses define:
```racket
(define colors (list "red" "blue" "green"))

(define (foo num)
  (+ num 1)

(define (foo num num2)
  (cond
   [(eq? num num2) "number 1 equals number 2"]))
```
