A `category` is an ordered set of [[members]] that identify things of the same type. Categories are an important determinant of the way that equation declarations are used to infer collections of scalar equations from the domains of the variables used in those equations.

A category *MUST NOT* be empty.

All [[members]] *MUST* be included in exactly one `category`.

A category is special type of [[Dimension]] and *MAY* be referenced in any place that a dimension is referenced.

The following examples assume the existence of the declarations in [the Members examples](Members).

```symphony
member red: "Red colour"
member green: "Green colour"
member blue: "Blue colour"

category colours: "All colours" [red, green, blue] """All the available colours"""

member USA: "USA"
member AUS: "Australia"
member ROW: "Rest of World"

category regions: "All regions" [
    USA,
    AUS,
    ROW
]
```
