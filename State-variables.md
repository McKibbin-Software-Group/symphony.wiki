Each state variable is associated with equations of the form:

$$
S_{t+1} = \Phi_S (E_t(J_{t+1}), R_t, Z_t, E_t(R_{t+1}), S_t, J_t, X_t, P)
$$

`Lagged state variables` are a sub-type of state variables. They need to be identified as such. They are lagged by 1 period relative to normal state variables. These are typically only nominal exchange rates and nominal interest rates.

**Note that in the SYM file output, the varmap includes `yxr` values for lagged state variables like INTN and EXCH. However, these are not used in any equations in the python script that implements the model equations. Is that just coincidence or is that something we should enforce in the SYM processor?**

** Note that on the RHS, the lagged state variables can appear as $S_t$. This makes these lagged state variables a lot like endogenous variables that appear on the LHS and RHS as $Z_t$.**

## State variables

### LHS rules

- Must be in a lead() function so the equation is determining the lead of the variable (the value in period t+1).

### RHS rules

- Must be contemporaneous (the value in period t)

## Lagged state variables 

### LHS rules

- Must be contemporaneous (the value in period t) instead of the usual next period value (value in period t+1).

### RHS rules

- Must be the the current value (period t). For example, in calculating period t interest payments, the period t value of nominal interest rates is used on the RHS of the equation.



**Why do we treat nominal interest rates and exchange rates in this special way?**

**Is there a way to identify this need for special treatment from the expression of the equation itself?**
