A `category` is an ordered set of [[members]] that identify things of the same type. Categories are an important determinant of the way that equation declarations are used to infer collections of scalar equations from the domains of the variables used in those equations.

A category *MUST NOT* be empty.

All [[members]] *MUST* be included in exactly one `category`.

A category is special type of [dimension](Dimensions) and *MAY* be referenced in any place that a dimension is referenced.

The following examples assume the existence of the declarations in [the Members examples](Members).

```symphony

category regions: "All regions" 
[
    USA,
    AUS,
    ROW
]

category sectors: "All sectors" 
[
    energy,
    mining,
    agriculture,
    manufacturing,
    services
]

category colours: "All colours" 
    [red, green, blue] 
"""
All the available colours
"""
```

The following are examples of illegal categories, given the existence of the `regions` and `colours` category declarations:

```symphony
category empty: "A category with no members is illegal" []

member cat: "cat" "Animals in the felix genus"
category multiple_memberships: "A member (USA) is also in the regions category so this is illegal" [cat, USA]
```