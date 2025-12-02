A dimension is an ordered subset of the [members](Members) in a [category](Categories). 

All members in a dimension *MUST* be unique.

All members in a dimension *MUST* be in the same [category](Categories).

The members in a dimension are strictly ordered. Their ordering is, by definition, the same as the ordering of the members in their category.

A dimension *MUST NOT* be empty.

Dimensions *MAY* be declared using:

* lists of members, or
* dimension expressions involving implicit dimensions (represented by lists of members) and references to other dimensions.

## Dimension expressions

Dimension expressions allow dimensions to be defined using operations involving other dimensions. The two operations are defined:

* union (represented by the `+` operator)
* exclusion (represented by the `-` operator)

The following valid dimension declarations assume the existence of the declarations in the [Category examples](Categories).

```symphony
    dimension destinations: "All destination regions" regions 
    dimension only_USA: "USA" [USA]
    dimension not_USA: "All regions except the USA created using the exclusion operator" regions - [USA]
    dimension origins: "All regions created using the union operator" not_USA + only_USA
```

Note that a category is also a dimension and can be used in dimension declarations.

## Dimension lists

[Dimension](Dimensions) lists *MUST NOT* be empty.

Each dimension in a dimension list *MUST* have a different name.

Dimensions in a dimension list *MAY* have members in common.

The ordering of a dimension list is strict.

Examples:

- `[all_regions, all_sectors]` is a valid dimension list consisting of a dimension called `all_regions` followed by a dimension called  `all_sectors`.

- `[all_regions, region_1]` is a valid dimension list consisting of a dimension called `all_regions` followed by a dimension called  `region_1`.

