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
* a `cartesian product` is an ordered list of tuples defined by a `set list`. Each tuple in the cartesian product has one member for each set in the set list. The member at position `i` in the tuple is a member of set `i` in the set list that defines the cartesian product. The order of the tuples in the cartesian product is defined by the order of the members in each set in the set list and by the order of the sets in the set list. (TODO: this ordering needs to be explicitly defined)
* a `domain` is an ordered set tuples from a `cartesian product`.
* a `parameter` is defined over a domain and has a constant value that is associated with each tuple in that domain.
* a `variable` is defined over a domain.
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

A set list may be empty.

The sets in a set list may be repeated.

A set list has a strict ordering. Two set lists that include the same sets but in a different order are different set lists.

Examples:

- `[]` is a valid empty set list

- `[all_regions, all_sectors]` is a valid list of the two sets, all_regions, and all_sectors.

- `[all_regions, region_1]` is a valid list of the two sets, `all_regions`, and `region_1`.

### Tuples

Tuples are lists of members. The members may be repeated. The members may be from different classes.

Tuples must not be empty.

Examples:

- `{r1,r1}` is a valid tuple with the `r1` member repeated twice.

- `{s1,r1}` is a valid tuple with the first member being in the `regions` class and the second member being in the `sectors` class.

- `{}` is empty so it is invalid.

### Domains




### Parameters

Constants that are defined over domains.


### Variables 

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

## Documentation

We need to be able to provide text descriptions of entities. There needs to be a short label for each that can be used as its name, relevant for report generation etc. and there needs to be the capacity to include a longer markdown description of entities.

We need to be able to cross reference between entities in the documentation, perhaps using unique automatically defined IDs of entities and perhaps allowing those IDs to be overridden by manually defined IDs.

## Difference analysis

The symphony processor needs to support semantic difference analysis across two SYM models.

* Which sets are dropped or are new and which ones have the same name but different members or documentation?
* Which parameters are dropped or are new and which ones have the same name but different documentation or other attributes?
* Which variables are dropped or are new and which ones have the same name but different documentation or other attributes or domains?
* While equations are dropped or new and which ones have changed on the RHS in some way?
