Each state variable is associated with equations of the form:

$$
S_{t+1} = \Phi_S (S_{t+1}, E_t(J_{t+1}), R_t, Z_t, E_t(R_{t+1}), S_t, J_t, X_t, P)
$$

`Lagged state variables` are a sub-type of state variables. They need to be identified as such.

## State variables

### LHS rules

- Must be in a lead() function so the equation is determining the lead of the variable (the value in period t+1).

### RHS rules

- Must be contemporaneous (the value in period t)

## Lagged state variables (typically only used for exchange rates and nominal interest rates)

### LHS rules

- Must be contemporaneous (the value in period t) instead of the usual next period value (value in period t+1).

### RHS rules

- Must be the the current value (period t). For example, in calculating period t interest payments, the period t value of nominal interest rates is used on the RHS of the equation.

**Note that in the SYM file output, the varmap includes yxr values for lead state variables like INTN and EXCH. However, these are not used in any equations. Is that just coincidence?**

**Why do we treat nominal interest rates and exchange rates in this special way?**

**Is there a way to identify this need for special treatment from the expression of the equation itself?**
