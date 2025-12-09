`Equations` are defined using variables, various mathematical operations and functions. Specific operations that can be used include:

* addition/subtraction (`+ -`)
* multiplication/division (`* /`)
* exponentiation function e.g. (`^` or `**`)
* log and exponential functions (`log()` and `exp()`)
* time shift `lead()` function (note that the `lag()` function is not used in G-Cubed models but perhaps it should be).
* An `E()` function to represent the `expectations at time t`. This is to be used on the LHS and RHS of equations to identify costate and expected next-period endogenous variable types.
* `sum` across the used members at a specified position in the tuples that make up the domain of a parameter or variable
* `product` across the used members at a specified position in the tuples that make up the domain of a parameter or variable
* constants real numeric values (e.g. `1000.0`) that can be expressed using flexible notation (decimals or scientific notation etc.).
* equals (`=`) to separate the LHS and RHS of equations.

Equations *MUST* include exactly one equality operator.

Equations *MUST* have exactly one variable on their left-hand side.

Equations *MAY* indicate that they apply for a part of the domain of the LHS variable. Otherwise equations apply for the entirety of the domain of the LHS variable.

Equations are defined for a variable (the variable with a value that is determined by the equation) and a [domain](Domains). The domain for an equation must be a (possibly weak) subset of the domain over which the left-hand side variable is defined.

If you sum a variable across all values of a dimension that is part of its domain definition, then that dimension's tuple position is removed from the domain of the result. When summing across a dimension in a domain with tuples of length 1, then the result has a domain that is the empty set and it is thus defined as a global variable.

```symphony
equation:
    INVT = INVP + INVY + INVZ
```

## Aggregations (sum and product)

The syntax for an aggregation involves three elements:

1. indicating "sum" vs "product" via the `sum(dimension | expression)` vs `prod(dimension | expression)` notation.
2. indicating the dimension that aggregation is to occur over via the first argument inside the brackets.
3. indicating the mathematical expression being aggregated.

Within the mathematical expression, there are typically references to variables. These variables are defined over domains. The aggregation is over at most one of the dimensions used in the definition of these domains. Any variable that is aggregated across the specified aggregation dimension *MUST* include an indication of its tuple position that is involved in the aggregation.

For example consider the following equation.

```symphony
variable INV: "sector investment"
    domain=(sectors, regions)
    unit=gdp
    deviation_unit=percent_of_gdp
    """
    Investment by those sectors that are not household or raw capital producing sectors.
    """

variable INVP: "Total sector investment"
    domain=(regions)
    unit=gdp
    deviation_unit=percent_of_gdp

equation:
    INVP = sum(sectors|INV[sectors=1])
```

The aggregation involves summation.

The aggregation is across sectors.

The mathematical expression indicates that it is sector-level investment being aggregated.

Sector-level investment has a domain with two dimensions: in tuple position 1 is the sector dimension and in tuple position 2 is the region dimension. The [sectors=1] suffix on the RHS variable reference `INV` indicates that aggregation is over the sectors dimension that is in tuple position 1. This could be inferred, in this example, but in other cases, there can be ambiguity about what is required. Including the tuple-position suffix that links the aggregation to the relevant dimension to aggregate over for each variable eliminates the ambiguity.

Aggregations can nest other aggregations. Nested aggregations *MUST NOT* 

```symphony
variable INV: "sector investment"
    domain=(sectors, regions)
    unit=gdp
    deviation_unit=percent_of_gdp
    """
    Investment by those sectors that are not household or raw capital producing sectors.
    """

variable INVP: "Total sector investment"
    domain=(regions)
    unit=gdp
    deviation_unit=percent_of_gdp

variable INVPW: "Global total sector investment"
    unit: usgdp
    deviation_unit="percent"

equation:
    INVPW = sum(regions, sum(sectors|INV[sectors=1,regions=2]))
```