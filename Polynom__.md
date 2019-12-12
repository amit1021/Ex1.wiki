### polynom class  
the mathod in this class:  
* Polynom- use getNextMonom function and add the monom to the LinkedList and cut the string.  
* organizePolynom- Initialize the array to false, run in the first loop on the array and check if arr[i] = false . If it's true, arr[i]= true. then creates a new monom equals to this.polynomList[i], enter the second loop and run from arr[j] (j = i+1), if the arr(j)= false. then creates a new monom equals to this.polynomList[j], if their power are equals, then add two monoms. continue to run in the inner loop until the end of the array ' and then add the monom to the new newPolynomList.   
* getNextMonom - Help function to create a new polynom. get a string and runs it in the loop and stops when the string[i] = +/- , returning the string until the +/-. 
* f(x) - Runing in the loop on the Polynom list, and use the function from the Monom class f(x),to calculate monom by monom in the Polynom. 
* add(Polynom able) - Create a new polynom that is equal to the polynom able, running on the polynom and each monom add to this.polynom. 
* add - Adds the monom to the polynom and call the organize function.
* substract - Multiply the monom by monom -1 and call the add function. 
* substract(Polynom able) - Create a new polynom that is equal to the polynom able, running on the polynom and each monom substract from this.polynom. 
* multiply - Running on the polynom and use the function multiply from Monom class to multiply this.polynom[i] with Monom. 
* multiply -  Copy this.polynom to a new polynom. Run in the loop and create another polynom equal to the new          polynom. With it multiply the monom from polynom able in the new polynom and at the end of the loop add to this.polynom all the result. 
* equals - Copy this.polynom to a new polynom. Call the subtract function and subtracts the polynom able from the new polynom. If the answer equals 0, by the range of Epsilon returns true (isZero function). 
* isZero- running on the polynom and check each monom if equals to zero(use the isZero function from Monom class).
* root -running on the polynom and check each monom if equals to zero(use the isZero function from Monom class) 13) 
Check whether fx0 fx1 > 0. (Because otherwise there is no point that fx equals 0).
Creating a result variable that takes the average of x0 and x1 Run in the loop while the absolute value of x0-x1 is greater than Epsilon. 
The function returns the root after reducing the section at the range of epsilon. 
* copy - create a new polynom and running in for on this.polynom and add the monom to the new polynom. 
* derivative - Run in the loop and call the derivative function from the monom class, and run on each monom 
* area - Runners in loop from x0 to x1 and each time add to i epsilon, and according to Riemann integral.
* toString - take a Polynom and covert it to String
 