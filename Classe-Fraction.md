# Classe Fraction

```
"""import necessary to use the Fraction class"""
import math


class Fraction:
    """
    Class representing a fraction and operations on it

    Author : H. Troonbeeckx
    Date : November 2023
    This class allows fraction manipulations through several operations.
    """

    def __init__(self, numerator: int = 0, denominator: int = 1):
        """
        This builds a fraction based on some numerator and denominator.

        :pre:
        - numerator is an integer
        - denominator is an integer
        :post:
        - initialize the reduced numerator
        - initialize the reduced denominator
        :raises:
        - ZeroDivisionError if the denominator is 0
        """

        if denominator == 0:
            raise ZeroDivisionError("Error : the denominator of a fraction can't be 0")

        abs_numerator = abs(numerator)
        abs_denominator = abs(denominator)

        if numerator / denominator < 0:
            numerator = -abs_numerator
        else:
            numerator = abs_numerator

        gcd = math.gcd(numerator, denominator)

        self.__numerator = numerator // gcd
        self.__denominator = abs_denominator // gcd

    @property
    def numerator(self):
        """
        This gets the numerator of the fraction

        :post: returns the numerator of the fraction
        """
        return self.__numerator

    @property
    def denominator(self):
        """
        This gets the denominator of the fraction

        :post: returns the denominator of the fraction
        """
        return self.__denominator

    # ------------------ Static methods ------------------

    @staticmethod
    def set_other_fraction(other):
        """
        This checks if the other value is an integer or a fraction and transforms it into a fraction if it is an integer

        :pre: other is an integer or a fraction
        :post: returns other as a fraction
        :raises: ValueError if other is not an integer or a fraction
        """
        if isinstance(other, int):
            other = Fraction(other)

        if not isinstance(other, Fraction):
            raise ValueError("This is not an integer or a fraction")

        return other

    # ------------------ Textual representations ------------------

    def __str__(self):
        """
        This returns a textual representation of the reduced form of the fraction

        :post: returns a string with the reduced form of the fraction
        """
        return f"{self.numerator}/{self.denominator}"

    def as_mixed_number(self):
        """
        This returns a textual representation of the reduced form of the fraction as a mixed number

        A mixed number is the sum of an integer and a proper fraction

        :post: returns a string with the fractions as a mixed number
        """
        integer = self.numerator // self.denominator
        rest = self.numerator % self.denominator
        proper_fraction = Fraction(rest, self.denominator)

        return f"{integer} + {proper_fraction}"

    # ------------------ Operators overloading ------------------

    def __add__(self, other):
        """
        This is the overloading of the + operator for fractions

        :pre: other is an integer or a fraction
        :post: a fraction which is the sum of the current fraction and the other fraction
        :raises: ValueError if other is not an integer or a fraction
        """
        other_fraction = self.set_other_fraction(other)

        numerator = self.numerator * other_fraction.denominator + other_fraction.numerator * self.denominator
        denominator = self.denominator * other_fraction.denominator

        return Fraction(numerator, denominator)

    def __sub__(self, other):
        """
        This is the overloading of the - operator for fractions

        :pre: other is an integer or a fraction
        :post: a fraction which is the subtraction of the current fraction and the other fraction
        :raises: ValueError if other is not an integer or a fraction
        """
        other_fraction = self.set_other_fraction(other)

        numerator = self.numerator * other_fraction.denominator - other_fraction.numerator * self.denominator
        denominator = self.denominator * other_fraction.denominator

        return Fraction(numerator, denominator)

    def __mul__(self, other):
        """
        This is the overloading of the * operator for fractions

        :pre: other is an integer or a fraction
        :post: a fraction which is the multiplication of the current fraction and the other fraction
        :raises: ValueError if other is not an integer or a fraction
        """
        other_fraction = self.set_other_fraction(other)

        numerator = self.numerator * other_fraction.numerator
        denominator = self.denominator * other_fraction.denominator

        return Fraction(numerator, denominator)

    def __truediv__(self, other):
        """
        This is the overloading of the / operator for fractions

        :pre: other is an integer or a fraction
        :post: a fraction which is the division of the current fraction and the other fraction
        :raises: ValueError if other is not an integer or a fraction
        """
        other_fraction = self.set_other_fraction(other)

        numerator = self.numerator * other_fraction.denominator
        denominator = self.denominator * other_fraction.numerator

        return Fraction(numerator, denominator)

    def __pow__(self, other: int):
        """
        This is the overloading of the ** operator for fractions

        :pre: other is an integer
        :post: a fraction which is the current fraction powered by the other integer
        """
        numerator = self.numerator ** other
        denominator = self.denominator ** other

        return Fraction(numerator, denominator)

    def __eq__(self, other):
        """
        This is the overloading of the == operator for fractions

        :pre: other is another fraction that is an integer, a float or a fraction
        :post: returns if the other value is equal or not to the current fraction
        """
        return float(self) == float(other)

    def __float__(self):
        """
        This returns the decimal value of the fraction

        :post: returns the decimal value of the fraction
        """
        return self.numerator / self.denominator

    # ------------------ Properties checking  ------------------

    def is_zero(self):
        """
        This checks if a fraction's value is 0

        :post: returns if the fraction's value is 0 or not
        """
        return self.numerator == 0

    def is_integer(self):
        """
        This checks if a fraction is integer (ex : 8/4, 3, 2/2, ...)

        :post: returns if the fraction's is an integer or not
        """
        return self.denominator == 1

    def is_proper(self):
        """
        This checks if the absolute value of the fraction is < 1

        :post: returns if the fraction's absolute value is lower than 1 or not
        """
        return abs(float(self)) < 1

    def is_unit(self):
        """
        This checks if a fraction's numerator is 1 in its reduced form

        :post: returns if the reduced fraction's numerator is 1 or not
        """
        return self.numerator == 1

    def is_adjacent_to(self, other):
        """
        This checks if two fractions differ by a unit fraction

        Two fractions are adjacent if the absolute value of the difference them is a unit fraction

        :pre: other is a fraction
        :post: returns if the current fraction and the other fractions are adjacent or not
        """
        sub = self - other

        return abs(sub.numerator) == 1
```

# Code de test

```
if __name__ == "__main__":
    h1 = Fraction(3, 2)

    print(f"Reduced form of the fraction : {h1}")
    print(f"Reduced form of the fraction as a mixed number : {h1.as_mixed_number()}")
    print(f"Float : {h1.__float__()}")
    print(f"Equal :  {h1.__eq__(Fraction(1, 2))}")
    print(f"Addition : {h1.__add__(Fraction(1, 2))}")
    print(f"Subtraction : {h1.__sub__(Fraction(1, 2))}")
    print(f"Multiplication : {h1.__mul__(Fraction(1, 2))}")
    print(f"Division : {h1.__truediv__(Fraction(1, 2))}")
    print(f"Pow : {h1.__pow__(2)}")
    print(f"Is zero : {h1.is_zero()}")
    print(f"Is integer : {h1.is_integer()}")
    print(f"Is proper : {h1.is_proper()}")
    print(f"Is unit : {h1.is_unit()}")
    print(f"Is adjacent : {h1.is_adjacent_to(Fraction(1, 2))}")
```