A `variable` is defined over a domain.

Variables must have a `units` property to support units accounting in equations.

Variables must have a `type` property.

The type of a variable restricts how it can be used in the left-hand and right-hand sides of equations. **These restrictions need to be precisely articulated**.

The following variable types are defined:

## Variables with values defined outside of the model

- [[Parameters]] - $P$ in all periods 
- [[Exogenous variables]] - $X_t$ in period $t$

## Variables with values defined by model equations

Variables with values defined by model equations are referred to collectively as `endogenous variables`. There are four sub-types of endogenous variables.

- [[State variables]] - $S_t$ in period $t$
- [[Costate variables]] - $J_t$ in period $t$
- [[Expected next-period state variables]] - $R_t$ and $E_t(R_{t+1})$ in period $t$
- [[Other endogenous variables]] - $Z_t$ in period $t$


