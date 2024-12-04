#  Functions and Preconditions/Postconditions
##  __init__(self, num=0, den=1)
* PRE: den != 0
* POST: Initializes the fraction in its reduced form, ensuring the denominator is positive.
* RAISE: ValueError if den == 0.
##  numerator(self)
* PRE: None
* POST: Returns the numerator of the fraction.
##  denominator(self)
* PRE: None
* POST: Returns the denominator of the fraction.
##  __str__(self)
* PRE: None
* POST: Returns a string representation of the fraction in reduced form. If the denominator is 1, it returns only the numerator.
##  as_mixed_number(self)
* PRE: None
* POST: Returns a string representation of the fraction as a mixed number (e.g., 2 1/3 for improper fractions).
##  __add__(self, other)
* PRE: other is a Fraction instance.
* POST: Returns a new Fraction representing the sum of the two fractions.
##  __sub__(self, other)
* PRE: other is a Fraction instance.
* POST: Returns a new Fraction representing the difference of the two fractions.
##  __mul__(self, other)
* PRE: other is a Fraction instance.
* POST: Returns a new Fraction representing the product of the two fractions.
##  __truediv__(self, other)
* PRE: other is a Fraction instance, and other.numerator != 0.
* POST: Returns a new Fraction representing the division of the two fractions.
##  __pow__(self, other)
* PRE: other is an integer.
* POST: Returns a new Fraction representing the fraction raised to the given power. For negative powers, the fraction is inverted.
* RAISE: ZeroDivisionError if other.numerator == 0.""" 
##  __eq__(self, other)
* PRE: other is a Fraction instance.
* POST: Returns True if the two fractions are equal, False otherwise.
##  __float__(self)
* PRE: None
* POST: Returns the decimal (floating-point) value of the fraction.
##  is_zero(self)
* PRE: None
* POST: Returns True if the fraction's value is 0, False otherwise.
##  is_integer(self)
* PRE: None
* POST: Returns True if the fraction represents an integer, False otherwise.
##  is_proper(self)
* PRE: None
* POST: Returns True if the absolute value of the fraction is less than 1, False otherwise.
##  is_unit(self)
* PRE: None
* POST: Returns True if the fraction is a unit fraction (numerator = 1 in reduced form), False otherwise.
##  is_adjacent_to(self, other)
* PRE: other is a Fraction instance.
* POST: Returns True if the two fractions differ by a unit fraction, False otherwise.
