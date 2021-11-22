Racket was designed for programming language design, but can also be used for scripting.

## Debugger:
Racket uses its own IDE which implements metaprogramming. There is a debugging window and a source programming window. This keeps the two safe from each other and allows the user to interact with the debugging tab.
## Memory
Racket uses a conservative "garbage collector" system which provides malloc and allocation functions. It will only recognize pointers to the beginning of allocated objects. The user can access the memory witch functions like: scheme_malloc or setting a stack with scheme_set_stack_base.

## Foreign Interfaceing
Racket has access to "The Racket Foreign Interface" which enables use of C-based APIs.