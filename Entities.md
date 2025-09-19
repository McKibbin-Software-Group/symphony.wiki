An `entity` is any one of:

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

## Properties of entities

Entities may have properties.

Some properties are only used for entities of a given type.

All entities may have the following properties:

1. A globally unique identifier. No two entities may have the same identifier.
2. A short label.
3. lengthy documentation.

## Labels

There needs to be an ability to define a short label for each entity that can be used as its name, relevant for report generation etc. 

## Documentation

We need to be able to provide [Markdown](https://en.wikipedia.org/wiki/Markdown) descriptions of all entities. and there needs to be the capacity to include a longer markdown description of entities.

We need to be able to cross reference between entities in the documentation, perhaps using unique automatically defined IDs of entities and perhaps allowing those IDs to be overridden by manually defined IDs.

