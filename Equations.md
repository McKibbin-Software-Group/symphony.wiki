`Equations` are defined using variables, various mathematical operations and functions. Specific operations that can be used include:

* addition/subtraction (`+ -`)
* multiplication/division (`* /`)
* power functions e.g. (`^`)
* log and exponential functions (`log()` and `exp()`)
* time shift `lead()` and `lag()` functions.
* summation across one of the dimensions in a domain, sum(position identifier, what is summed)
* constants real numeric values (e.g. `1000.0`) that can be expressed as decimals (maybe also allow scientific notation).
* equality (`=`)

Equations must include exactly one equality operator.

Equations must have exactly one variable on their left-hand side.

## Relationship between variables and equations

An equation must be defined for each tuple in the domain over which an endogenous variable is defined.

## Equation overrides

Provide finer-grained control over the set of tuples that each entity is defined over. Currently that set of tuples is just cartesian products of sets to produce those tuples that are part of the final domain over which a variable/parameter/equation is defined.

Note: This is a preferred alternative to how we use Python to directly override specific equations defined in the SYM model (e.g. zeroing out some sectors for regions that do not have those sectors (Australian Nuclear Power Generation for example).



