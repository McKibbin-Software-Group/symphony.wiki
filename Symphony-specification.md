## Overview

This Wiki will become a full specification that governs design of the Symphony language and the associated interpreter.

Symphony is intended to replace [the Sym language and software](https://github.com/pjwilcoxen/sym).

## Language requirements

The Symphony interpreter must run on Python 3.+

Given a model definition, expressed in Symphony, the interpreter must be able to convert that definition into a Python object model that can be fully interrogated. See the kind of functionality in the SymData object in the Python G-Cubed implementation for a start on this using the Sym interpreter. This needs to be useable to drive things like live documentation and results presentation/generation.

## Entities

As a definition, an `entity` is any one of:

* a `member` is a unique identifier that follows the syntax of a variable name (starts with a letter etc.)
* a `class` is a set of members that are unique within and to that class.
* a `set` is a list of unique of members from a single class. Note that it is an ordered set.
* a `set list` is list of `sets`. 
* a `tuple` is a list of `members`.
* a `cartesian product` is an ordered list of tuples defined by a `set list`. Each tuple in the cartesian product has one member for each set in the set list. The member at position `i` in the tuple is a member of set `i` in the set list that defines the cartesian product. The order of the tuples in the cartesian product is defined by the order of the members in each set in the set list and by the order of the sets in the set list.
* a `domain` is an ordered subset of tuples in a `cartesian product`.
* a `variable` is defined over a domain.
* a `parameter` is defined over a domain and has a constant value that is associated with each tuple in that domain.
* an `equation` that relates a `variable` on the left-hand side to `variables` and `parameters` on the righthand side.

### Properties of entities

Entities may have properties.

Some properties are only used for entities of a given type.

All entities may have the following properties:

1. A globally unique identifier. No two entities may have the same identifier.
2. A short label.
3. lengthy documentation.

### Members

A `member` is a unique identifier that follows the syntax of a variable name (starts with a letter etc.)

Examples:

- `r1` is the identifier for the member that identifies region 1.
- `sector_2` is the identifier for the member that identifies sector 2.

Set `regions` has ordered members (`r1`,`r2`).

Set `sectors` has ordered members (`s1`,`s2`).

### Classes

A `class` is a set of members that identify things of the same type.

All `members` must be included in exactly one `class`.

Examples:

- `r1` identifies region 1 and `r2` identifies region 2. Both identify regions so we can define a class, `regions`, that includes `r1` and `r2`.

- If the regions and sectors classes are defined as `regions = (r1,r2)` and `sectors = (s1,s2)`, then it is not valid to have class `things = (s1,r2) because all members of a class must not be members of any other classes.

### Sets

Sets must only contains members that are members of the same class.

Sets are always ordered. This is not the case for classes.

Sets must not be empty.

Examples:

- Set `region_1` could be defined to contain the single member `r1`.

- Set `all_regions` could be defined to contain members `r1` and `r2` if `r1` and `r2` are both in the `regions` class.

- Set `all_sectors` could be defined to contain members `s1` and `s2` if `s1` and `s2` are both in the `sectors` class.

- Set `stuff` would be an error if it contained members `r1` and `s2` if `r1` is in the `regions` class and `s2` is in the `sectors` class.

### Set list

A set list must not be empty.

The sets in a set list may be repeated.

A set list has a strict ordering. Two set lists that include the same sets but in a different order are different set lists.

Examples:

- `[]` is an invalid set list because it is empty.

- `[all_regions, all_sectors]` is a valid list of the two sets, all_regions, and all_sectors.

- `[all_regions, region_1]` is a valid list of the two sets, `all_regions`, and `region_1`.

### Tuples

Tuples are lists of members. The members may be repeated. The members may be from different classes.

Tuples must not be empty.

Examples:

- `{r1}` is a valid tuple with the `r1` member on its own.

- `{r1,r1}` is a valid tuple with the `r1` member repeated twice.

- `{r1,r2}` is a valid tuple with two members of the `regions` class.

- `{s1,r1}` is a valid tuple with the first member being in the `regions` class and the second member being in the `sectors` class.

- `{}` is empty so it is invalid.

### Cartesian product

A `cartesian product` is a non-empty ordered list of tuples that is defined over a set list such that:

1. every tuple in the cartesian product has exactly one member for each set in the list over which the cartesian product is defined and where the ordering of the members in the tuple matches the ordering of the sets in the set list; 
2. Every possible tuple that can be formed from the sets in the set list is in the cartesian product; 
3. The order of the tuples is defined by the order of the sets in the set list and the order of the members in each set so that as you step forward in the sequence of tuples in the cartesian product, the tuples are defined by the following pseudocode:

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

# Cartesian Product and Enumeration Order

## Definition

Let \(S_1, S_2, \dots, S_n\) be ordered finite sequences.  
Define the **Cartesian product**:

\[
S_1 \times S_2 \times \dots \times S_n
= \{ (x_1, x_2, \dots, x_n) \mid x_i \in S_i \}.
\]

## Enumeration Order

The tuples of the Cartesian product are enumerated in **lexicographic order** with respect to the ordering of the sequences \(S_1, \dots, S_n\), where \(S_1\) is the most significant component and \(S_n\) is the least significant component.

Formally, for two tuples \(a = (a_1, \dots, a_n)\) and \(b = (b_1, \dots, b_n)\):

\[
a \prec b \;\;\text{iff}\;\;
\exists k \in \{1,\dots,n\} \;\text{such that}\;
a_i = b_i \;\forall i < k,\; a_k \prec_{S_k} b_k.
\]

Where \(\prec_{S_k}\) denotes the ordering relation of \(S_k\).

This ordering is equivalent to **nested iteration** where the rightmost sequence varies fastest:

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

### Domains

A `domain` is an ordered subset of tuples in a `cartesian product` where the ordering of the tuples in the domain is the same as the ordering of the tuples in the cartesian product. A domain can be, and often is, all of the tuples in the cartesian product.

Examples:

With set list `[(r1,r2) , (s1,s2)]`:

- the following are domains are valid:
    - `{(r1,s1) (r1,s2) (r2,s1) (r2,s2)}`
    - `{(r1,s1) (r2,s1)}`

- the following domains are invalid:
    - `{(r2,s2) (r1,s1)}` - the tuple ordering does not match that in the cartesian product.
    - `{}` - it is empty.
    - `{(r2,s2,z2)}` - the tuple includes a third member when the cartesian product is defined over a set list with just 2 sets.
    - `{(r2,s3)}` - the tuple includes a second member that is not in the second set in the set list.
    - `{(s2,s1)}` - the first member is not a member of the first set in the set list.
    - `{(r2,s2) (r2,s2)}` - not every tuple in the domain is unique.

### Variables

A `variable` is defined over a domain.

Variables must have a `units` attribute.

Variables must have a `type` attribute.



#### Parameters (variables with parameter type)

`Parameters` are a special type of variable with a value that must be constant for each tuple in its domain.

Examples:

If the parameter `population` is defined over the domain {(r1),(r2)} then it will have two constant values, `population(r1)` and `population(r2)`.

If the parameter `output` is defined over the domain {(r1,s1),(r1,s2), (r2,s1), (r2,s2)} then it will have four constant values, `output(r1,s1)`, `output(r1,s2)`, `output(r2,s1)` and `output(r2,s2)`.

#### Types of variables

##### Exogenous variables

##### State variables

##### Costate variables

##### Expected next period state variables

##### Other endogenous variables

### Equations

Equations can be defined using various mathematical operations and functions. Specific operations that can be used include:

* addition/subtraction (+ -)
* multiplication/division (* /
* power functions e.g. (^)
* log and exponential functions (log() and exp())
* summation across one of the dimensions in a domain, sum(position identifier, what is summed)

## Attributes

All entities must be documentable using attributes. These attributes must be expressed as key=value pairs. 

Note: In Sym, this is not the case. We just get a list of attribute values.

## Equation overrides

Provide finer-grained control over the set of tuples that each entity is defined over. Currently that set of tuples is just cartesian products of sets to produce those tuples that are part of the final domain over which a variable/parameter/equation is defined.

Note: This is a preferred alternative to how we use Python to directly override specific equations defined in the SYM model (e.g. zeroing out some sectors for regions that do not have those sectors (Australian Nuclear Power Generation for example).

### Units attributes

- Parameters
- Variables
- Unit-accounting in equations

## Documentation

We need to be able to provide text descriptions of entities. There needs to be a short label for each that can be used as its name, relevant for report generation etc. and there needs to be the capacity to include a longer markdown description of entities.

We need to be able to cross reference between entities in the documentation, perhaps using unique automatically defined IDs of entities and perhaps allowing those IDs to be overridden by manually defined IDs.

## Difference analysis

The symphony processor needs to support semantic difference analysis across two SYM models.

* Which sets are dropped or are new and which ones have the same name but different members or documentation?
* Which parameters are dropped or are new and which ones have the same name but different documentation or other attributes?
* Which variables are dropped or are new and which ones have the same name but different documentation or other attributes or domains?
* While equations are dropped or new and which ones have changed on the RHS in some way?
