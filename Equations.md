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

Because variable types are determined by their equations, it is possible to have variables with the same identifier (e.g. `INTN`) that are different types. For example, remittances for the USA could be the sum of exogenous remittances for all other regions. Then the remittances variable defined over the domain that is (USA) would be endogenous while the remittances variables associated with tuples that are other non-USA regions, would be exogenous. This is a significant differentiator to the SYM language.

## Example equations

```symphony
equation:
    INVP = sum(sectors,1|INV)

equation:
    INVT = INVP + INVY + INVZ


```
