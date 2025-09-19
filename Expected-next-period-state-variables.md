Expected next-period state variables are associated with equations of the form:

$$
R_t = \Phi_R (S_{t+1}, E_t(J_{t+1}), R_t, Z_t, E_t(R_{t+1}), S_t, J_t, X_t, P)
$$

### Rules for identification

1. Their equations specify their period $t$ values.
3. They enter the RHS of at least one equation as their expected next period value (Wrapped in a $lead()$ function).

### LHS rules

- The equation is determining the value in period $t$ of the variable (so populate with the value in period $t$).

### RHS rules

- Can be contemporaneous (the value in period $t$) or it can be the expected next period value (value in period $t+1$). In this case the variable occurs on the RHS inside a lead() function.

Examples: prices and output

In all cases, we need to use the expected next period value in an equation to calculate expected inflation or growth.


