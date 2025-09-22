Each state variable is associated with equations of the form:

$$
S_{t+1} = \Phi_S (E_t(J_{t+1}), R_t, Z_t, E_t(R_{t+1}), S_t, J_t, X_t, P)
$$

Example using the marginal value of capital:

```sym
lead(LAM) = (1+INTR+RISE+delta)*LAM + ...
```

`Lagged state variables` are a sub-type of state variables. They need to be identified as such. They are lagged by 1 period relative to normal state variables. These are typically only nominal exchange rates and nominal interest rates.

**Note that in the SYM file output, the varmap includes `yxr` values for lagged state variables like INTN and EXCH. However, these are not used in any equations in the python script that implements the model equations. Is that just coincidence or is that something we should enforce in the SYM processor?**

** Note that on the RHS, the lagged state variables can appear as $S_t$. This makes these lagged state variables a lot like endogenous variables that appear on the LHS and RHS as $Z_t$.**

#### case study for `EXCH` and `EXCL`

```sym
variable EXCH(regions)   'exch rate as US$ per unit of region currency'          stl,idx,logged ;
variable EXCL(regions)   'exch rate as US$ per unit of region currency - lagged' sta,idx,logged,lagged ;
```

The SYM declarations of EXCH and the lag of EXCH are a bit odd with EXCL being the lagged version of EXCH but then making it a `sta` variable means we are picking up the EXCL values as $EXCL_{t+1}=EXCH{t}$ and $EXCL_{t}=EXCH_{t-1}$. On the RHS of the equation determining monetary policy, we have `mrule_ex*(EXCH - EXCL - EXCX)`. In that expression EXCH is a stl variable and so it is part of the `x1r` vector, so it is the nominal exchange rate in period `t`.  `EXCL` as a `sta` type variable, is part of the `yxr` vector and so it is the lagged nominal exchange rate in period `t`. That makes it the nominal exchange rate from period `t-1`.

We also have the definition of `EXCL`:

```sym
lead(EXCL) = EXCH;
```

Here EXCH is part of the x1r vector so it is the nominal exchange rate in period `t`.

The equation then defines EXCL in the previous period (`t-1`) to be the nominal exchange rate in period `t`.

## State variables

### LHS rules

- Must be in a lead() function so the equation is determining the lead of the variable (the value in period t+1).

### RHS rules

- Must be contemporaneous (the value in period t) - as per the example above.

## Lagged state variables 

### LHS rules

- Must be contemporaneous (the value in period t) instead of the usual next period value (value in period t+1).

```sym
EXCH(notUSA) = REXN(notUSA) - PRID(notUSA) + PRID(USA) ;
```

### RHS rules

- Must be the the current value (period t). For example, in calculating period t interest payments, the period t value of nominal interest rates is used on the RHS of the equation.

**Is there a way to identify this need for special treatment from the expression of the equation itself?**
