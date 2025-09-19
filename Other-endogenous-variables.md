The other endogenous variables are associated with equations of the form:

$$
Z_t = \Phi_Z (S_{t+1}, E_t(J_{t+1}), R_t, Z_t, E_t(R_{t+1}), S_t, J_t, X_t, P)
$$

### LHS rules

- The equation is determining the value in period $t$ of the variable (so populate with the value in period $t$).

### RHS rules

- Can be contemporaneous (the value in period $t$) or it can be the expected next period value (value in period $t+1$). In this case the variable occurs on the RHS inside a lead() function.
