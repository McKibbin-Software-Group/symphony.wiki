Each state variable is associated with equations of the form:

$$
S_{t+1} = \Phi_S (S_{t+1}, E_t(J_{t+1}), R_t, Z_t, E_t(R_{t+1}), S_t, J_t, X_t, P)
$$

Lagged state variables are also useable. They need to be identified as such using a sub-type of the `state variable`, being `lagged state variable`.

## State variables

### LHS rules

- Must be in a lead() function so the equation is determining the lead of the variable (the value in period t+1).

### RHS rules

- Must be contemporaneous.

## Lagged state variables (typically only used for exchange rates and nominal interest rates)

### LHS rules

- Must be contemporaneous.

### RHS rules

- Must be contemporaneous or in a lag() function. **Check if allowing a lag() function on the RHS with a lagged state variable is actually OK in G-Cubed models).**

When a state variable is marked as a lagged state variable, then its value for time $t$ is actually the time $t-1$ value.

