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

# SYM Variable Types Summary

This document summarises the variable **types** that can be declared in a SYM file, explains where each type can appear in equations, and whether it must be referenced using `lead()` or `lag()`. Short examples are provided for each type.

---

## Summary Table

| **Type** | **Meaning / Role** | **Where It Can Appear** | **Lead/Lag Requirement** |
|---------|------------------|------------------------|-------------------------|
| **end** | Ordinary endogenous variable (solved contemporaneously) | Can appear on **LHS** (as the equation’s target variable) and on **RHS** of other equations. | **No lead/lag required** – can be referenced directly (`X`) but may also appear with `lead()`/`lag()` if modeler wants expectations or lags. |
| **exo** | Exogenous variable (given/shock) | Can appear on **RHS only** (not solved for). Cannot be used as the LHS target variable in an equation. | No lead/lag required; typically used directly (`X`) as input values or shocks. |
| **sta** | State (predetermined) variable, usually capital stocks, bonds, etc. | Appears on **RHS** in current-period equations (predetermined). Its **law of motion** equation has its **lead** on the **LHS**. | Must appear as `lead(X)` on LHS of its own update equation: `lead(CAP) = …`. Current value (`CAP`) appears directly on RHS. |
| **stl** | “State-with-lead target” – a state variable that is also the **target of a lead() operator** in some other period’s equation (used for forward-looking targets such as exchange rates or nominal interest rates). | Same as `sta`: appears on RHS as current value, but its **lead** can also be on LHS of targeting equations. | LHS occurrences must be `lead(X)` (or occasionally `lag(X)` in backward-looking targeting). |
| **ets** | Endogenous variable that is explicitly flagged as allowed to have both leads and lags (e.g. price indexes in sticky-price models). | Can appear on **LHS** and RHS. | Explicitly allowed in `lead()` and `lag()` forms in any equation. |
| **cos** | Costate (jump) variable — shadow prices from optimality conditions (Lagrange multipliers). | Can appear on **LHS** of first-order condition equations (solved contemporaneously) and on RHS of other equations. | No lead required — but may appear with `lead()` if the FOCs involve expectations of future costate values. |

---

## Examples by Type

### end — Ordinary Endogenous
**Allowed:**
```sym
GDPN = CNPO + INV + GCE + EXQ - IMQ ;
```
(`GDPN` is solved for on the LHS.)

**Also allowed with leads/lags:**
```sym
PRCT = 0.5 * lead(PRCT) + 0.5 * lag(PRCT) ;
```

### exo — Exogenous
**Allowed:**
```sym
INV = IBASE * SHKI ;
```
(`SHKI` is a shock and only appears on RHS.)

**Not allowed:**
```sym
SHKI = ... ;   # ❌ cannot appear on LHS
```

### sta — State (Predetermined)
**Allowed:**
```sym
lead(CAP) = (1 - DEPR) * CAP + INV ;
```
(Current `CAP` can also appear on RHS of production functions.)

**Not allowed:**
```sym
CAP = ... ;   # ❌ cannot solve directly for current CAP
```

### stl — State-with-Lead Target
**Allowed:**
```sym
lead(EXCH) = EXCH * (1 + INTN - INTROW) ;
```
(Current `EXCH` can appear on RHS in trade equations.)

**Not allowed:**
```sym
EXCH = ... ;   # ❌ current EXCH not directly solved
```

### ets — Endogenous with Leads and Lags
**Allowed:**
```sym
PRCT = 0.5 * lead(PRCT) + 0.5 * lag(PRCT) ;
```
(Explicitly safe for both `lead()` and `lag()`.)

### cos — Costate (Jump)
**Allowed:**
```sym
LAM = BETA * lead(LAM) * (1 + R) ;
```
(Costate solved contemporaneously in first-order condition.)

**Not allowed:**
```sym
LAM = exogenous_value ;  # ❌ not exogenously set
```

---

## Key Takeaways

- **Only `end`, `cos`, `ets` can appear directly on LHS** of contemporaneous equations.
- **`sta` and `stl` must use `lead()` when appearing on LHS** in state-transition or targeting equations.
- **`exo` variables are RHS-only** and are never solved for.
- **`ets` variables are the most flexible** (allowed with both leads and lags).
- **`cos` variables pair naturally with `sta` variables**: states evolve via `lead()`, costates jump to satisfy first-order conditions.


