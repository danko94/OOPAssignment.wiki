## This class represents a complex function.
This class supports the following methods:

* ### Constructor()
Creates an empty complex function.

* ### Constructor(String)
     Given any string represents a complex function type, it creates the complex function using initFromString function.
     In any case of input invalidity, the function throws an exception.

* ### Constructor(function)
     Given any type of function, it creates the complex function.

* ### Constructor(Operation, function, function)
     Given any operation and 2 functions, it creates the complex function.

* ### Constructor(String, function, function)
     Given any string represents an operation and 2 functions, it creates the complex function.

* ### fouble f(double)
     Given any number, calculate the complex function value at the given point.

* ### function initFromString(String)
     this function initializes the complex function from a given string.

* ### function copy()
     this function returns a deep copy of any given function type.

* ### void plus(function)
     this function adds 2 functions and represents the result.

* ### void mul(function)
     this function multiplies 2 functions and represents the result.

* ### void div(function)
     this function divides 2 functions and represents the result.

* ### void max(function)
     this function represents a maximum operation between any 2 given functions.

* ### void min(function)
     this function represents a minimum operation between any 2 given functions.

* ### void comp(function)
     this function represents the composition between any 2 given functions.

* ### function left(function)
     in case of a complex function – it returns the left argument between the operator parenthesis, otherwise – it returns 
     null.

* ### function right(function)
     in case of a complex function – it returns the right argument between the operator parenthesis, otherwise – it 
     returns null.

* ### String toString()
     returns a string representing the complex function.

* ### public boolean equals(Object)
     In order to assure two functions equivalency, an equivalency must be obtained calculating the value at any value of 
     x, unfortunately, this is impossible, since there are א real numbers.
     Therefore, 100 functions values have been checked between [-50,50].
     returns true if a given object equals to the complex function, and false in any other case.