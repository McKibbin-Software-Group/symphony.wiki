Tuples are used to infer scalar [parameter](Parameters) and [variable](Variables) from parameter and variable declarations and in the context of [equation](Equations) declarations.

A tuple is a list of [members](Members). 

Each member in a tuple has a position. That position is, by definition, associated a [category](Categories). That category is, by definition, the category of the member.

Tuples *MUST NOT* be empty.

Members *MAY* be repeated in a tuple. 

The members in a tuple *MAY* be from different categories.

For example:

- `(AUS, Mining)` is a tuple with two members. Assuming that the first member is a country, included in the "Countries" category, then the first position in the tuple is associated with the "Countries" category. The second member is "Mining", included in the "Industries" category, implying that the second position in the tuple is associated with the "Industries" category.

## Cartesian products

A cartesian product is defined by an ordered list of dimensions.

A cartesian product is an ordered list of tuples that is defined over a list of dimensions such that:

* Every tuple in the cartesian product has exactly one member for each dimension in the list of dimensions.
* The ordering of the members in the tuple matches the ordering of the dimensions in the list.
* The cartesian product includes every possible tuple that can be formed from the members of the dimensions in the dimension list. 
3. The order of the tuples in the cartesian product is defined by the order of the dimensions in the dimension list and the order of the members in each dimension so that as you step forward in the sequence of tuples in the cartesian product, the tuples are defined as follows.

Let $\(D_1, D_2, \dots, D_n\)$ be an ordered list of finite dimensions.  
Define the cartesian product of those dimensions as:

$$
\[
D_1 \times D_2 \times \dots \times D_n
= \{ (m_1, m_2, \dots, m_n) \mid m_i \in D_i \}.
\]
$$

In pseudocode:

```text
define dimension D1 = (m1_1,m1_2,...)
define dimension D2 = (m2_1,m2_2,...)
...
define dimension Sn = (mn_1,mn_2,...)
for m1 in D1:
    for m2 in D2:
        ...
            for mn in Dn:
                yield (m1, m2, ..., mn)
```

This ordering is equivalent to **nested iteration** where the rightmost sequence varies fastest.

Examples:

- The list of dimensions: `[[r1,r2] , [s1,s2]` defines the following cartesian product of tuples:

```text
(r1,s1)
(r1,s2)
(r2,s1)
(r2,s2)
```

- The list of dimensions: `[[r1,r2] , [r1,r2]` defines the following cartesian product of tuples:

```text
(r1,r1)
(r1,r2)
(r2,r1)
(r2,r2)
```
