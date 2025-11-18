`Parameters` are a special type of [variable](Variables) with a value, determined outside of the model, that must be constant for each tuple in its domain.

Like variables, parameters can be defined over the empty domain imply a single **global** scalar parameter.


Parameters may be used on the right-hand side of equations and is shown in this documentation of those generic functions using the symbol `P`.

Examples:

If the parameter `population` is defined over the domain `{(r1),(r2)}` then it will have two constant values, `population(r1)` and `population(r2)`.

If the parameter `output` is defined over the domain `{(r1,s1),(r1,s2), (r2,s1), (r2,s2)}` then it will have four constant values, `output(r1,s1)`, `output(r1,s2)`, `output(r2,s1)` and `output(r2,s2)`.
