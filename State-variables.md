## State variables

The state variables on the LHS of equations *MUST* be in a lead() function so the equation is determining the value of the variable in period t+1.

State variables on the RHS *MUST* be contemporaneous (the value in period t).

## Lagged state variables 

Lagged state variables on the LHS *MUST* be contemporaneous (the value in period t).

Lagged state variables on the RHS *MUST* be contemporaneous (the value in period t).

Lagged state variables must have an associated variable that is defined as their lag. If `S` is the lagged state variable then `L` is the required associated state variable that is its lag.
