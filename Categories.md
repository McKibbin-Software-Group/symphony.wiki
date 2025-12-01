A `category` is an ordered set of [[members]] that identify things of the same type.

A category *MUST NOT* be empty.

All [[members]] *MUST* be included in exactly one `category`.

A category is type of [[Dimension]].

Examples:

```symphony
member red: "Red colour"
member green: "Green colour"
member blue: "Blue colour"

category colours: "All colours" [red, green, blue] """All the available colours"""

member USA: "USA"
member AUS: "Australia"
member ROW: "Rest of World"

category regions: "All regions in the model" [
    USA,
    AUS,
    ROW
]
```


- `r1` identifies region 1 and `r2` identifies region 2. Both identify regions so we can define a category, `regions`, that includes `r1` and `r2`.

- If the `regions` and `sectors` categories are defined as `regions = (r1,r2)` and `sectors = (s1,s2)`, then it is not valid to have category `things = (s1,r2) because all members of a category must not be members of any other categories.
