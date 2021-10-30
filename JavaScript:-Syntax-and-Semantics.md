JavaScript uses two types of values: fixed values (literals), and variable values (variables).

## Literals
Representing numbers with or without decimals:<br/>
`987.421`<br/>
`12345`<br/><br/>
And Strings:<br/>
`"Hello World"`<br/>
`'Hello World'`<br/>

## Variable Typing

Variables can be untyped or typed. 
There are three types:
```javascript
let string = 'Hello world';
const car = ["Toyota", 2010];
var count = 0;
```
### let:
Variables defined with let cannot be Redeclared, they must be declared before being used, and have Block scope
<br/>
### const:
Variables defined with const cannot be Redeclared, be Reassigned, and have Block Scope
<br/>
### var:
Variables are meant to store data values. They can be redeclared at any time. <br/>
Javascript is also case sensitive:
```javascript
var newCar = "toyota";
var newcar = "Mazda";
```
## Operators:
Javascript uses the arithmetic operators: <br/>
"+ - * / ="
## Comments:
To create a comment in Javascript, the scripter must use "//" or may also use "/*" with "*/" to close the comment. For Example:
```javascript
//This comment works on one line.
var count = 0;

/* this comment works over multiple lines

var count = 0;
*/
```