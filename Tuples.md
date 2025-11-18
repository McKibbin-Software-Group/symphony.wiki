A tuple is a list of [[Members]]. 

Tuples must not be empty.

The members may be repeated in a tuple. 

The members may be from different categories.

Each member in a tuple has a position. That position is associated with the Category that the member is in.

For example:

- `["Australia", "Mining"] is a tuple with two members. The first member is a country, included in the "Countries" category. Thus the first position in the tuple is associated with the "Countries" category. The second member is "Mining", included in the "Industries" category. Thus the second position in the tuple is associated with the "Industries" category.

Examples:

- `{r1}` is a valid tuple with the `r1` member on its own.

- `{r1,r1}` is a valid tuple with the `r1` member repeated twice.

- `{r1,r2}` is a valid tuple with two members of the `regions` class.

- `{s1,r1}` is a valid tuple with the first member being in the `regions` class and the second member being in the `sectors` class.

- `{}` is empty so it is invalid.

## All tuples have Maximal [[Domains]]

All tuples define a "maximal domain". The maximal domain associated with a tuple is the domain defined as the [[Cartesian Product]] of the [[Dimensions]] that are the categories associated with each position in the tuple, in the same ordering as the tuple itself.

For example:

- `["Australia", "Mining"] is a tuple with two members. The first member is a country, included in the "Countries" category. The second member is "Mining", included in the "Industries" category. Thus the maximal domain for this tuple is defined by the cartesian product for the dimensions that includes the "Countries" category followed by the "Industries" category. 

A maximal domain defines the ordering of tuples in other domains. Specifically, tuples in any domain must have the same ordering as they have in their maximal domain.
