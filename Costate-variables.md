Costate variables are jump variables with values that are based upon expectations of the future paths of all variables in the system.

In the SYM language, their type indicator is `cos`.

Each costate variable is associated with equations of the form:

$$
E_t(J_{t+1}) = \Phi_J (S_{t+1}, E_t(J_{t+1}), R_t, Z_t, E_t(R_{t+1}), S_t, J_t, X_t, P)
$$

### Rules for identification

1. Their equations specify their expected period $t+1$ values so they enter the LHS of the equation in a $lead()$ function.
2. **What distinguishes their equations from those for variables like TPA?**

Note that other [[State variables]] like `TPA` also satisfy criteria 1 above.

### LHS rules

- The equation is determining the expectation in period $t$ of the variable value in period $t+1$ (so populate with the value in period $t+1$).

### RHS rules

- Must be contemporaneous (the value in period t)

**Note that the documentation of how the model solves includes $E_t(J_{t+1})$ on the RHS so why is this not supported by `j1r` vectors in the Python and Ox code used to solve the G-Cubed model?**

### Examples

- The marginal value of a unit of capital (LAM)
- The real exchange rate (REXC)
- Human wealth (WELH)

