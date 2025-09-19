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
* a `domain` is a set tuples from a `cartesian product`.
* a `parameter` is defined over a domain and has a constant value that is associated with each tuple in that domain.
* a `variable` is defined over a domain.
* an `equation` that relates a `variable` on the left-hand side to `variables` and `parameters` on the righthand side.

### Properties of entities

Entities have properties. Some of these are required and some are optional.

Some properties are only used for entities of a given type.

All entities must have the following properties:

1. A globally identifier. No two entities may have the same identifier.
2. A short label.

All entities may have the following properties:

3. lengthy documentation.


### Members

A `member` is a unique identifier that follows the syntax of a variable name (starts with a letter etc.)

Examples:

- `r1` is the identifier for the member that identifies region 1.
- `sector_2` is the identifier for the member that identifies sector 2.

Set `regions` has ordered members (`r1`,`r2`).

Set `sectors` has ordered members (`s1`,`s2`).

### Classes

A class is a set of members that identify things of the same type.

Examples:

- `r1` identifies region 1 and `r2` identifies region 2. Both identify regions so we can define a class, `regions`, that includes `r1` and `r2`.

- If the regions and sectors classes are defined as `regions = (r1,r2)` and `sectors = (s1,s2)`, then it is not valid to have class `things = (s1,r2) because all members of a class must not be members of any other classes.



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
