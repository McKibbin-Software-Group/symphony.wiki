
## Lists of [[Dimensions]]

A list of dimensions *MUST NOT* be empty.

Each dimension in a list of dimensions must have a different name but they may have some or all of their members in common.

The order of the dimensions in a list of dimensions is strict. Two Dimensions that include the same [[Dimension]]s, but in a different order, are not equivalent.

Examples:

- `[all_regions, all_sectors]` is a valid Dimensions of consisting of a [[Dimension]] called `all_regions` followed by a [[Dimension]] called  `all_sectors`.

- `[all_regions, region_1]` is a valid Dimensions consisting of a [[Dimension]] called `all_regions` followed by a [[Dimension]] called  `region_1`.

A cartesian product is defined by a [[Dimensions]].

A `cartesian product` is an ordered list of tuples that is defined over a [[Dimensions]] such that:

1. every tuple in the cartesian product has exactly one member for each [[Dimension]] in the list over which the cartesian product is defined and where the ordering of the members in the tuple matches the ordering of the sets in the set list; 
2. Every possible tuple that can be formed from the [[Dimension]]s in the [[Dimensions]] is in the cartesian product; 
3. The order of the tuples is defined by the order of the [[Dimension]]s in the [[Dimensions]] and the order of the members in each [[Dimension]] so that as you step forward in the sequence of tuples in the cartesian product, the tuples are defined by the following pseudocode:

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
