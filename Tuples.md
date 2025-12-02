Tuples are used to infer scalar [parameter](Parameters) and [variable](Variables) from parameter and variable declarations and in the context of [equation](Equations) declarations.

A `tuple` is a list of [members](Members). 

Each member in a tuple has a position. That position is, by definition, associated a [category](Categories). That category is, by definition, the category of the member.

Tuples *MUST NOT* be empty.

Members *MAY* be repeated in a tuple. 

The members in a tuple *MAY* be from different categories.

For example:

- `(AUS, Mining)` is a tuple with two members. Assuming that the first member is a country, included in the "Countries" category, then the first position in the tuple is associated with the "Countries" category. The second member is "Mining", included in the "Industries" category, implying that the second position in the tuple is associated with the "Industries" category.


## Cartesian products

A cartesian product is defined by a dimension list.

A `cartesian product` is an ordered list of tuples that is defined over a dimension list such that:

1. every tuple in the cartesian product has exactly one member for each dimension in the list over which the cartesian product is defined and where the ordering of the members in the tuple matches the ordering of the sets in the set list; 
2. Every possible tuple that can be formed from the dimensions in the dimension list is in the cartesian product; 
3. The order of the tuples is defined by the order of the dimensions in the dimension list and the order of the members in each dimension so that as you step forward in the sequence of tuples in the cartesian product, the tuples are defined by the following pseudocode:

```text
define set S1 = (x1_1,x1_2,...)
define set S2 = (x2_1,x2_2,...)
...
define set Sn = (xn_1,xn_2,...)
for x1 in S1:
    for x2 in S2:
        ...
            for xn in Sn:
                yield (x1, x2, ..., xn)
```

Formally, let $\(S_1, S_2, \dots, S_n\)$ be ordered finite sequences.  
Define the **Cartesian product**:

$$
\[
S_1 \times S_2 \times \dots \times S_n
= \{ (x_1, x_2, \dots, x_n) \mid x_i \in S_i \}.
\]
$$

The tuples of the cartesian product are enumerated in **lexicographic order** with respect to the ordering of the sequences $\(S_1, \dots, S_n\)$, where $\(S_1\)$ is the most significant component and $\(S_n\)$ is the least significant component.

Formally, for two tuples $\(a = (a_1, \dots, a_n)\)$ and $\(b = (b_1, \dots, b_n)\)$:

$$
a \prec b \;\;\text{iff}\;\;
\exists k \in \{1,\dots,n\} \;\text{such that}\;
a_i = b_i \;\forall i < k,\; a_k \prec_{S_k} b_k.
$$

Where $\(\prec_{S_k}\)$ denotes the ordering relation of $\(S_k\)$.

This ordering is equivalent to **nested iteration** where the rightmost sequence varies fastest.

Examples:

- Set list `[(r1,r2) , (s1,s2)]` has the following cartesian product defined over it:

```text
(r1,s1)
(r1,s2)
(r2,s1)
(r2,s2)
```

- Set list `[(r1,r2) , (r1,r2)]` has the following cartesian product defined over it:

```text
(r1,r1)
(r1,r2)
(r2,r1)
(r2,r2)
```

## The maximal domain of a tuple

All tuples define a "maximal domain". The maximal domain associated with a tuple is the [domain](Domains) defined as [the Cartesian Product](Cartesian products) of the [[Dimensions]] that are the categories associated with each position in the tuple, in the same ordering as the tuple itself.

For example:

- `["Australia", "Mining"] is a tuple with two members. The first member is a country, included in the "Countries" category. The second member is "Mining", included in the "Industries" category. Thus the maximal domain for this tuple is defined by the cartesian product for the dimensions that includes the "Countries" category followed by the "Industries" category. 

A maximal domain defines the ordering of tuples in other domains. Specifically, tuples in any domain must have the same ordering as they have in their maximal domain.
