A `class` is a set of members that identify things of the same type.

All `members` must be included in exactly one `class`.

Examples:

- `r1` identifies region 1 and `r2` identifies region 2. Both identify regions so we can define a class, `regions`, that includes `r1` and `r2`.

- If the regions and sectors classes are defined as `regions = (r1,r2)` and `sectors = (s1,s2)`, then it is not valid to have class `things = (s1,r2) because all members of a class must not be members of any other classes.
