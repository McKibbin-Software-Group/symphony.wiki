`Parameters` are values that are, determined outside of the model. They are defined over a [domain](Domains) and have a value for each tuple in that domain. Those values *MAY* differ across tuples in the domain.

Like [variables](Variables), parameters can be defined over the empty domain. Such parameters have a fixed scalar value.

Parameters *MAY* be used on the right-hand side of [equations](Equations)

The following examples, build on the example domains:

```symphony
parameter rho: "Depreciation rate" 
    domain=regions 
    unit=percent 
"""Depreciation rate for capital stock in all sectors"""

parameter sigma_df: "Elasticity of substitution between domestic and foreign versions of the same good"
    domain=sectors_by_region
```

Note that `sigma_df` has not unit because it is a pure number.

The declaration of `rho` implies a scalar value of the `rho` parameter for each region in the specified domain `USA`, `AUS`, and `ROW`.

The declaration of `sigma_df` implies a scalar value of the `sigma_df` parameter for each combination of a sector with a region.


