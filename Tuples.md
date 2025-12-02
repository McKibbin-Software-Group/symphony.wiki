Tuples are used to infer scalar [parameter](Parameters) and [variable](Variables) from parameter and variable declarations and in the context of [equation](Equations) declarations.

A `tuple` is a list of [members](Members). 

Each member in a tuple has a position. That position is, by definition, associated a [category](Categories). That category is, by definition, the category of the member.

Tuples *MUST NOT* be empty.

Members *MAY* be repeated in a tuple. 

The members in a tuple *MAY* be from different categories.

For example:

- `(AUS, Mining)` is a tuple with two members. Assuming that the first member is a country, included in the "Countries" category, then the first position in the tuple is associated with the "Countries" category. The second member is "Mining", included in the "Industries" category, implying that the second position in the tuple is associated with the "Industries" category.

## The maximal domain of a tuple

All tuples define a "maximal domain". The maximal domain associated with a tuple is the [domain](Domains) defined as [the Cartesian Product](Cartesian products) of the [[Dimensions]] that are the categories associated with each position in the tuple, in the same ordering as the tuple itself.

For example:

- `["Australia", "Mining"] is a tuple with two members. The first member is a country, included in the "Countries" category. The second member is "Mining", included in the "Industries" category. Thus the maximal domain for this tuple is defined by the cartesian product for the dimensions that includes the "Countries" category followed by the "Industries" category. 

A maximal domain defines the ordering of tuples in other domains. Specifically, tuples in any domain must have the same ordering as they have in their maximal domain.
