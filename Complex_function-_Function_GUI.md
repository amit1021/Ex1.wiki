### Complex Function:  
this class implements complex_function class.     
### **constructors:** 
* ComplexFunction(): empty constructor
*  ComplexFunction(Operation op, function left, function right): Initializes the object with the value. 
*  ComplexFunction(String op, function left, function right):  Initializes the object with the value (operation accepted as String).
* ComplexFunction(function left): Operation is None, function right is null.

### **mathods:** 
* function initFromString(String s): Initializing complex function from String. works recursvly, cut the String in the middle. send the function left with the left side to the function(initFromString) ,send the function right with the right side to the function, and creat a new complex function (Operation, function left, function right).
* double f(double x): calculat the value of complex function with x.
* String toString(): print the function as the shape Operation(function left, function right).
* function copy(): clone this complex function to a new cumplex function.
* equals(Object obj): we can't comper  two complex function, so we take some value of X  (x value =  -3, -1, 0, 1, 2, 4.2, 3.2, 7, 4, 10, 1.4) and check if this two complex function are equals in all the value. if they are --> return true.
* void plus(function f1): add to this complex function, the f1 function.
* void mul(function f1): multiply this complex function,with the f1 function.
* void div(function f1): divide this complex function,with the f1 function.
* void max(function f1): calculat the maximum between this complex function to f1 function.
* void min(function f1): calculat the minimum between this complex function to f1 function.
* void comp(function f1): composition this complex function on f1 function. this.f(f1(x))


### Function GUI:  
this class implements functions class.  
### **constructors:** 
* Functions_GUI():  Initializes the object with empty arraylist.
* Functions_GUI(Collection<? extends function> c): Initializes the object with the c collection.
 
### **mathods:** 
* void initFromFile(String file): Initializes the arraylist with function from the file.
* void saveToFile(String file): save in the file the collection of the function from the arraylist
* void drawFunctions(int width, int height, Range rx, Range ry, int resolution): Draw the function from the collection with given parameters.  
*  void drawFunctions(String json_file): Draw the function from the collection with paramerets from json file.




