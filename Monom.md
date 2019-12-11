## This class represents a simple Monomial

The class supports the following methods:

* ### Constructor(String): 
     This constructor gets a string of the format “ax^b” and extracts the
     coefficient and the exponent, throws exception when input is invalid

* ###  add(Monom)/multiply(Monom): 
     These two methods perform addition and multiplication of
     Monoms, respectively

* ### derivative(): 
     returns the derivative of the monomial function

***


* ### equals(Monom): 
     returns true if for both Monoms the f(x) value is the same, for any x. When
     the coefficients deviate by less than 0.000001 they are evaluated as equal.

***


* ### copy():
     returns a deep copy of the monomial

 