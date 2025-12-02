`Parameters` are values that are, determined outside of the model. They are defined over a [domain](Domains) and have a value for each tuple in that domain. Those values *MAY* differ across tuples in the domain.

Like [variables](Variables), parameters can be defined over the empty domain. Such parameters have a fixed scalar value.

Parameters *MAY* be used on the right-hand side of [equations](Equations)

Examples, building on the example domains:

```symphony

```

If the parameter `population` is defined over the domain `{(r1),(r2)}` then it will have two constant values, `population(r1)` and `population(r2)`.

If the parameter `output` is defined over the domain `{(r1,s1),(r1,s2), (r2,s1), (r2,s2)}` then it will have four constant values, `output(r1,s1)`, `output(r1,s2)`, `output(r2,s1)` and `output(r2,s2)`.
