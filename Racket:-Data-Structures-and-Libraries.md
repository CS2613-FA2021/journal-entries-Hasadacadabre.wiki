## Structures:
* pair - not mutable
* list - not mutable
* hash table - optionally
* association list - not mutable
* vector - optionally
* structure types - optionally
## Lists
lists are one of the most common data structures used in Racket. Construction lists can be done by using "cons" to add elements at the end, or manually constructing one:
```racket
(define apple (list "sweet" "rotting" "red"))
```
Functions such as (map, findf, list-ref) are ways to iterate, search, or reference an element in a list. Although since lists are immutable it is difficult to insert, update, delete, or append elements in lists.
