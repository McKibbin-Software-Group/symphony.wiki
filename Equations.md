`Equations` are defined using variables, various mathematical operations and functions. Specific operations that can be used include:

* addition/subtraction (`+ -`)
* multiplication/division (`* /`)
* exponentiation function e.g. (`^` or `**`)
* log and exponential functions (`log()` and `exp()`)
* time shift `lead()` function (note that the `lag()` function is not used in G-Cubed models but perhaps it should be).
* An `E()` function to represent the `expectations at time t`. This is to be used on the LHS and RHS of equations to identify costate and expected next-period endogenous variable types.
* `sum` across the used members at a specified position in the tuples that make up the domain of a parameter or variable
* `product` across the used members at a specified position in the tuples that make up the domain of a parameter or variable
* constants real numeric values (e.g. `1000.0`) that can be expressed using flexible notation (decimals or scientific notation etc.).
* equals (`=`) to separate the LHS and RHS of equations.

Equations *MUST* include exactly one equality operator.

Equations *MUST* have exactly one variable on their left-hand side.

Equations *MAY* indicate that they apply for a part of the domain of the LHS variable. Otherwise equations apply for the entirety of the domain of the LHS variable.

Equations are defined for a variable (the variable with a value that is determined by the equation) and a [domain](Domains). The domain for an equation must be a (possibly weak) subset of the domain over which the left-hand side variable is defined.

If you sum a variable across all values of a dimension that is part of its domain definition, then that dimension's tuple position is removed from the domain of the result. When summing across a dimension in a domain with tuples of length 1, then the result has a domain that is the empty set and it is thus defined as a global variable.

## Example equations

```symphony
equation:
    INVP = sum(sectors|INV(1))

equation:
    INVT = INVP + INVY + INVZ
```
