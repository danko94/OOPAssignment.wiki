## This class represents a simple Monomial of the form (ax^b)

The class supports the following methods:

* ### Constructor(String): 
     This constructor gets a string of the format “ax^b” and extracts the
     coefficient and the exponent, throws exception when input is invalid

* ###  void add(Monom)/multiply(Monom): 
     These two methods perform addition and multiplication of
     Monoms, respectively

* ### |Monom derivative(): 
     returns the derivative of the monomial function

* ### boolean equals(Monom): 
     returns true if for both Monoms the f(x) value is the same, for any x. When
     the coefficients deviate by less than 0.000001 they are evaluated as equal.

* ### boolean equals(Object): 
    1.  when comparing monomials:
        returns true if for both monomials the f(x) value is the same, for any x*
    2.  when comparing to a polynomial:
        returns true if the polynomial is in fact a monomial and the exact same as it is compared to
    3. when comparing to a complex function:
        returns true if the f(x) value is the same for both functions in the range [-50,50] (This solution is further
        explained on the complex function wiki page.) 

* ### function copy():
     returns a deep copy of the monomial

 