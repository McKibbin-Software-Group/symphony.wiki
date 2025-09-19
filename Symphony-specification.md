## Overview

This Wiki will become a full specification that governs design of the Symphony language and the associated interpreter.

Symphony is intended to replace [the Sym language and software](https://github.com/pjwilcoxen/sym).

## Language requirements

The Symphony interpreter must run on Python 3.+

Given a model definition, expressed in Symphony, the interpreter must be able to convert that definition into a Python object model that can be fully interrogated. See the kind of functionality in the SymData object in the Python G-Cubed implementation for a start on this using the Sym interpreter. This needs to be useable to drive things like live documentation and results presentation/generation.

Symphony has a set of [[Capability requirements]].

## Formal specification and definitions

- [[Entities]]

- [[Members]]

- [[Classes]]

- [[Sets]]

- [[Set lists]]

- [[Tuples]]

- [[Cartesian products]]

- [[Domains]]

- [[Variables]]

- [[Equations]]


## Attributes

All entities must be documentable using attributes. These attributes must be expressed as key=value pairs. 

Note: In Sym, this is not the case. We just get a list of attribute values.


### Units attributes

- Parameters
- Variables
- Unit-accounting in equations

## Documentation

We need to be able to provide text descriptions of entities. There needs to be a short label for each that can be used as its name, relevant for report generation etc. and there needs to be the capacity to include a longer markdown description of entities.

We need to be able to cross reference between entities in the documentation, perhaps using unique automatically defined IDs of entities and perhaps allowing those IDs to be overridden by manually defined IDs.

