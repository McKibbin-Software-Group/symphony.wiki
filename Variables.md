## Variable domains

A `variable` is defined over a domain and implies an ordered set of scalar variables, one for each tuple in the variable's domain. 

There is a special case for variables defined over the empty domain. Those variables imply a single global scalar variable. These global variables are typically aggregates of a variable defined over some non-empty domain. Variables defined over the empty domain omit the domain from their declaration.

The ordered set of scalar variables implied by a variable declaration have the same ordering as the tuples in the variable's domain.

Variables *MAY* have a unit of measurement. Variables without a unit of measurement have values that are interpreted as pure numbers.

Variables *MAY* also have a unit of measurement for their representation as deviations from some baseline.

All variables defined by the same declaration (and thus with the same identifier), *MUST* be of the same type.

Example variable declarations

```symphony
variable real_gdp: "Real Gross Domestic Product"
    domain=(regions)
    unit=gdp
    deviation_unit=percent_of_gdp
    logged=False

variable INTN: "Nominal interest rate"
    domain=(regions)
    unit=percent
    deviation_unit=percentage_points
    """One-year government interest rate"""

variable bilateral_imports: "Bilateral imports" 
    domain=bilateral_by_sector 
    unit=gdp
    deviation_unit=percent_of_gdp
    logged=True
    """Bilateral imports from origin to destination region, by sector"""
```

## Variable types

Variables have a `type` that indicates how it can be used in the left-hand and right-hand sides of equations. Thus, variable type is inferable from the use of the variable in the equations of the model. Model validation *MUST* indicate variables that enter equations in ways that leave the variable type ambiguous.

[[Exogenous variables]] are variables with values that are determined outside of the model. They *MUST* only be used on the right-hand side of equations

Variables with values defined by model equations are referred to collectively as `endogenous variables`. There are four sub-types of endogenous variables:

- [[State variables]]
- [[Costate variables]]
- [[Expected next-period state variables]]
- [[Other endogenous variables]]

The following table sets out the rules for determining the type for each variable

| Type         | SYM  | LHS vector               | RHS vector 1           | RHS vector 2          | How to identify/validate |
|:---          | :--- | :---                     | :---                   | :---                  | :--- |
| Exogenous    | exo  |                          | `exo` = $X_t$          |                       | Not on the LHS of any equation |
| State        | sta  | `x1l` = $S_{t+1}$        |                        | `yxr` = $S_t$         | `lead(S)` on LHS of equation |
| Lagged state | stl  | `x1l` = $S_{t}$          | `x1r` = $S_t$          | `yxr` = $S_{t-1}$ (never used though)    | S on LHS of equation and the model includes a lagged version of the same variable that is also used on the RHS of equations |
| Costate      | cos  | `j1l` = $E_t(J_{t+1})$   |                        | `yjr` = $J_t$         | E(lead(J)) on LHS of equation |
| Endogenous   | end  | `z1l` = $Z_t$            | `z1r` = $Z_t$          |                       | Z on LHS and RHS of equations |
| E(Endogenous)| ets  | `zel` = $R_t$            | `zer` = $R_t$          | `exz` = $E_t(R_{t+1})$| `E(lead(R))` on RHS of equations |

### stl variables in SYM representations of G-Cubed models:

`stl` variables are the most complex variable types to identify. The following `stl` variables are used in typical G-Cubed models.

- `EXCH` paired with `EXCL`
- `INTN` paired with `INTL`
- `REXB` paired with `REXL`

In the SYM language, their usage is as follows.

```sym
variable EXCH(regions) 'nominal exchange rate as US$ per LCU' stl,idx,logged ;
EXCH(USA) = 0 ;
EXCH(notUSA) = REXN(notUSA) - PRID(notUSA) + PRID(USA) ;

variable EXCL(regions) 'exch rate as US$ per LCU - lagged' sta,idx,logged,lagged ;
lead(EXCL) = EXCH;

variable PIM(goods_o,dest,orig) 'landed price of imports' end,idx,logged ;
PIM = EXCH(orig) + PRX(orig)#dest - EXCH(dest);

variable NEER(regions)) 'trade-weighted exchange rate, FC/domestic' end,idx,logged ;
NEER(dest) = - sum(orig, eer_weight*(EXCH(orig)#dest-EXCH(dest)) ) ;

variable INTN(regions) 'interest rate, short (policy), nominal' stl,pct ;
INTN =    mrule_r*INTL
        + mrule_ex*(EXCH - EXCL - EXCX)
        + mrule_1*(INFL - INFX)
        + mrule_8*((ln(OUTP)-ln(OUTL)) - ROGY)
         ;

variable INTL(regions) 'interest rate, short-run, nominal - lagged' sta,pct,lagged ;
lead(INTL) = INTN ;

variable INAS(regions) 'nominal USD net interest payments on foreign assets' end,gdp ;
INAS = sum( currency, INTN(currency)*exp(REXN(currency))*ASSE ) ;

variable INTF(regions) 'risk free interest rate, short-run, real' end,pct ;
INTF = INTN - lead(PRID) + PRID ;

variable DEFN(regions) 'fiscal deficit (nominal interest rates)' end,gdp ;
DEFN = DEFI + (INTN - INTR)*BOND ;

variable REXB(region_CHN) 'real exchange rate with capital controls' stl,idx,logged ;
region_CHN: REXB = (1/(1+alph_rex))*REXL + (alph_rex/(1+alph_rex))*REXC ;

variable REXL(region_CHN) 'real exchange rate with capital controls - lagged' sta,idx,logged,lagged ;
region_CHN: lead(REXL) = REXB ;

variable REXN(regions) 'real exchange rate with capital controls' end,idx,logged ;
region_CHN: REXN = REXB ;

```

The key identifier for `stl` variables, differentiating them from `end` variables is that they are paired with `sta` variables that are defined to be their lagged value and those sta variables are used on the RHS of the model. This is not the case for `end` variables.
