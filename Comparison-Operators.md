# Overview

_**This has not been implemented. It is a design note that represents the best thinking about how class comparison could be implemented.**_

Parasol supports comparison operators for all of the scalar types, but also allows a programmer to create custom comparators for classes.

In general, a Parasol class can define three alternative custom comparators, depending on the distinctions the comparator can make. In each case, the comparator method must be named **compare** and must take a single argument of the same class type. The category of comparator is determiend by the return type. The options are:

1. Equality (both the **==** and **!=** operators). If the comparator method returns a boolean type, then a true value of the comparator will produce a true result for the **==** operator and false for **!=**.
1. Fully-ordered (all comparison operators except identity -- **===** and **!==**). If the comparator method returns a signed **int** type, then a negative return value yield a true result for the less-than operator (**<**), a zero value matches equality (**==**) and a positive result yields true for greater-than ("">"").
1. Partially-ordered (all comparison operators except identity -- **===** and **!==**). If the comparator method returns the CompareResult enum type, then comparisons will treat the UNORDERED return value as true for all operators the not operators (they include a **!** character) and false for all positive comparison operators. This allows you to create a class the mimics the behavior of floating-point comparisons.