Variables, including parameters, *MAY* have units of measurement.

Variables, that are not parameters, *MAY* also have units of measurement to use when representing them as deviations from some baseline value.

If the units of measurement is not specified, then the parameters or variables are pure numbers.

Units of measurement *MUST* be declared as part of the model. A unit of measurement declaration *MUST* include an identifier and it *MUST* include a text label. It *MAY* also include documentation.

**Note that G-Cubed software will likely only support a specific set of units of measurement.**

Example units of measurement declarations follow.

```symphony
unit percent: "percent"

unit percentage_points: "percentage points"

unit gdp: "gdp" """percent of GDP in the first projection year"""

unit percent_of_gdp: "percent of GDP" """percent of GDP"""
```

Units are referenced from within variable declaration using their identifier.
