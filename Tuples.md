Tuples are used to infer scalar parameters and variables from [parameter](Parameters) and [variable](Variables) declarations and in the context of [equation](Equations) declarations.

A `tuple` is a list of [members](Members). 

Each member in a tuple has a position. That position is, by definition, associated with the [category](Categories) that the member is in.

Tuples *MUST NOT* be empty.

Members *MAY* be repeated in a tuple. 

The members in a tuple *MAY* be from different categories.


For example:

- `["Australia", "Mining"] is a tuple with two members. The first member is a country, included in the "Countries" category. Thus the first position in the tuple is associated with the "Countries" category. The second member is "Mining", included in the "Industries" category. Thus the second position in the tuple is associated with the "Industries" category.

Examples:

- `{r1}` is a valid tuple with the `r1` member on its own.

- `{r1,r1}` is a valid tuple with the `r1` member repeated twice.

- `{r1,r2}` is a valid tuple with two members of the `regions` class.

- `{s1,r1}` is a valid tuple with the first member being in the `regions` class and the second member being in the `sectors` class.

- `{}` is empty so it is invalid.

## The maximal domain of a tuple

All tuples define a "maximal domain". The maximal domain associated with a tuple is the domain defined as the Cartesian Product of the [[Dimensions]] that are the categories associated with each position in the tuple, in the same ordering as the tuple itself.

For example:

- `["Australia", "Mining"] is a tuple with two members. The first member is a country, included in the "Countries" category. The second member is "Mining", included in the "Industries" category. Thus the maximal domain for this tuple is defined by the cartesian product for the dimensions that includes the "Countries" category followed by the "Industries" category. 

A maximal domain defines the ordering of tuples in other domains. Specifically, tuples in any domain must have the same ordering as they have in their maximal domain.
