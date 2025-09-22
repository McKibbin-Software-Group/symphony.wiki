`Equations` are defined using variables, various mathematical operations and functions. Specific operations that can be used include:

* addition/subtraction (`+ -`)
* multiplication/division (`* /`)
* exponentiation function e.g. (`^` or `**`)
* log and exponential functions (`log()` and `exp()`)
* time shift `lead()` function (note that the `lag()` function is not used in G-Cubed models but perhaps it should be).
* It might be useful to include an E() `expectations at time t` function for use on the LHS and RHS of equations as an alternative to declaring variable type for costate variables. This would also make the economics clearer.
* `summation` across the used members of a set in a set list associated with a domain, sum(set identifier, what is being summed)
* `product` across the used members of a set in a set list associated with a domain, sum(set identifier, what is being multiplied)
* constants real numeric values (e.g. `1000.0`) that can be expressed as decimals (maybe also allow scientific notation).
* equality (`=`)

Equations must include exactly one equality operator.

Equations must have exactly one variable on their left-hand side.

Equations are defined for a variable (the variable with a value that is determined by the equation) and a [domain](Domains). The domain for an equation must be a subset of the domain over which the left-hand side variable is defined.

For each tuple in the domain over which an endogenous variable is defined there must be exactly one equation defined for that endogenous variable that includes the tuple in its own domain. This ensures that there is exactly one equation defined for each tuple in the domain of each endogenous variable.


