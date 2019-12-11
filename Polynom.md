### This class represents a Polynomial of the form (a1x^b1 + a2x^b2 + ... + anx^bn)

***


This class supports the following methods:

* ### Constructor(String): 
     This constructor gets a string of the format “a1x^b1 + a2x^b2 + … +
     anx^bn” and builds a LinkedList of Monoms, throws exception when input is invalid.
* ### void add(Monom)/multiply(Monom): 
     These two methods perform addition and multiplication of
     Polynoms with Monoms, respectively
* ### void add(Polynom_able)/multiply(Polynom_able)/substract(Polynom_able): 
     These methods perform addition, multiplication and subtraction of Polynoms with Polynoms, respectively
* ### double area(x0, x1, eps): 
      computes the area under the graph, above the x-axis (area below x-axis is
      ignored), while x0 is the starting point, 
     x1 the end point and eps the step size(RiemannIntegral)
* ### double root(x0, x1, eps): 
     returns the x-value of the real root, in the range bounded by x0 and x1, of
     the polynomial function in the, where eps is the range of the solution
* ### polynom_able copy(): 
     returns a deep copy of the Polynom
* ### boolean isZero(): 
     returns true is Polynom equals 0, false otherwise
* ### boolean equals(polynom_able): 
     returns true if for both Polynoms the f(x) value is the same, for any x* 
* ### boolean equals(Object): 
    1.  when comparing polynomials:
        returns true if for both Polynoms the f(x) value is the same, for any x*
    2.  when comparing to a monomial:
        returns true if the polynomial is in fact a monomial and the exact same as it is compared to
    3. when comparing to a complex function:
        returns true if the f(x) value is the same for both functions in the range [-50,50] (This solution is further
        explained on the complex function wiki page. 
* ### polynom_able derivative(): 
     returns the derivative of the polynomial function