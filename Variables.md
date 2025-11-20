## Variable domains

A `variable` is defined over a domain. There is a scalar variable defined for each tuple in that domain. 

Variables defined over the empty domain imply a single **global** scalar variable. These **global variables** are typically used as aggregates of a variable defined over some non-empty domain. Variables defined over the empty domain omit the domain from their declaration.

The scalar variables are ordered, with the same order as the tuples in the domain.

Variables must have a `units` property to support units accounting in equations.

Variables must have a `type` that is inferable from the use of the variable in the equations of the model. It should not need to be an explicit part of the variable declaration. Validation must flag variables that are used in ways that do not fit with the allowed variable types.

The type of a variable restricts how it can be used in the left-hand and right-hand sides of equations. **These restrictions need to be precisely articulated**.

The following variable types are defined:

## Variables with values defined outside of the model

- [[Parameters]] - $P$ in all periods 
- [[Exogenous variables]] - $X_t$ in period $t$

## Variables with values defined by model equations

Variables with values defined by model equations are referred to collectively as `endogenous variables`. There are four sub-types of endogenous variables.

- [[State variables]]
- [[Costate variables]]
- [[Expected next-period state variables]]
- [[Other endogenous variables]]

## Variable summary table

| Type         | SYM  | LHS vector               | RHS vector 1           | RHS vector 2          | How to identify/validate |
|:---          | :--- | :---                     | :---                   | :---                  | :--- |
| Parameter    | par  |                          |                        |                       | Declaration |
| Exogenous    | exo  |                          | `exo` = $X_t$          |                       | No equation |
| State        | sta  | `x1l` = $S_{t+1}$        |                        | `yxr` = $S_t$         | `lead()` on LHS |
| Lagged state | stl  | `x1l` = $S_{t}$          | `x1r` = $S_{t}$        | `yxr` = $S_{t-1}$ (never used though)    | |
| Costate      | cos  | `j1l` = $E_t(J_{t+1})$   |                        | `yjr` = $J_t$         | Like state but declaration required due to expectatation on LHS. |
| Endogenous   | end  | `z1l` = $Z_t$            | `z1r` = $Z_t$          |                       | No lead() on LHS or RHS |
| E(Endogenous)| ets  | `zel` = $R_t$            | `zer` = $R_t$          | `exz` = $E_t(R_{t+1})$| `lead()` on RHS |

