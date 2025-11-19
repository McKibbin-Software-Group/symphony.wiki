
A dimension must only contains members that are members of the same category.

The members in a dimension are always ordered in the same order as the members in the associated category.

A dimension must not be empty.

Examples:

- Dimension `region_1` could be defined to contain the single member `r1`.

- Dimension `all_regions` could be defined to contain members `r1` and `r2` if `r1` and `r2` are both in the `regions` class.

- Dimension `all_sectors` could be defined to contain members `s1` and `s2` if `s1` and `s2` are both in the `sectors` class.

- Dimension `stuff` would be an error if it contained members `r1` and `s2` if `r1` is in the `regions` class and `s2` is in the `sectors` class.

## Definition dimensions in terms of other dimensions 

Examples of dimension declarations include

```text
    dimension this_dimension = [member list]
    dimension this_dimension = other_dimension

    dimension this_dimension = other_dimension + [member list]
    dimension this_dimension = other_dimension - [member list]

    dimension this_dimension = [member list] + other_dimension
    dimension this_dimension = [member list] - other_dimension

    dimension this_dimension = other_dimension + another_dimension
    dimension this_dimension = other_dimension - another_dimension
```

Note that a category is also a dimension and can be used in these dimension definitions.
