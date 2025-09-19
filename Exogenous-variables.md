`Exogenous variables` are a special type of [variable](Variables) that has values determined outside of the model and that that may change through time.

Exogenous variables may be used on the right-hand side of equations.

Exogenous variables must not be used on the left-hand side of equations.

- Exogenous variables are only ever populated with data for the contemporaneous period (period $t$).

- State variables on the LHS and RHS are populated with data for year $t+1$.

- Lead state variables on the LHS and RHS are populated with data for year $t$.



Examples:

If the exogenous variable `productivity` is defined over the domain {(r1),(r2)} then it will have a sequence of values for each tuple in its domain, `productivity(r1)` and `productivity(r2)`.
