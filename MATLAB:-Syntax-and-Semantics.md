### Operators 
MATLAB uses the basic operators as well as element-wise operations for matrices:
".*" = element-wise multiplication <br/>
"./" = element-wise right division <br/>
".\" = element-wise left division <br/>
".^" = element-wise power <br/>
".'" = transpose <br/>
### Arrays
MATLAB is able to initialize an array of values or to fill the array with zeros or ones.
```MATLAB
arr = zeros(3,3)

arr2 = ones(3,3)

arr3 = [1 2 3; 4 5 6; 7 8 9]
```
It is possible to index a range of elements with the colon character:
```MATLAB
m = [1 2 3; 4 5 6; 7 8 9]

m(1,1:2) % = 1 2
```

### loops and if statements
All loops, statements, and functions must contain a matching "End" line to signify the end of the method.
```MATLAB
if(1==2)
   disp(4);
end
```
### Plots
A great tool with Matlab is the ability to easily plot functions. Most plot functions take an 'x' and 'y' and plot the points/line/graph accordingly.
Plots may also be combined with the use of 'hold on' and 'hold off'.