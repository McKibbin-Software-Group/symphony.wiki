`Exogenous variables` are a type of [variable](Variables) that has values determined outside of the model and that that*MAY* change through the projection years.

Exogenous variables *MAY* be used on the right-hand side of equations.

Exogenous variables *MUST NOT* be used on the left-hand side of equations.

Exogenous variables *MUST NOT* be time-shifted using lag or lead functions.

Examples:

If the exogenous variable `productivity` is defined over the domain {(r1),(r2)} then it will have a sequence of values for each tuple in its domain, `productivity(r1)` and `productivity(r2)`. These are determined outside of the model.
