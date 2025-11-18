A `category` is an ordered set of [[Members]] that identify things of the same type.

A category must not be empty.

All [[Members]] must be included in exactly one `category`.

A category is also a [[Dimension]].

Examples:

- `r1` identifies region 1 and `r2` identifies region 2. Both identify regions so we can define a category, `regions`, that includes `r1` and `r2`.

- If the `regions` and `sectors` categories are defined as `regions = (r1,r2)` and `sectors = (s1,s2)`, then it is not valid to have category `things = (s1,r2) because all members of a category must not be members of any other categories.
