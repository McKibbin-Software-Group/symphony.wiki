## Overview

This Wiki will become a full specification that governs design of the Symphony language and the associated interpreter.

Symphony is intended to replace [the Sym language and software](https://github.com/pjwilcoxen/sym).

## Language requirements

The Symphony interpreter must run on Python 3.+

Given a model definition, expressed in Symphony, the interpreter must be able to convert that definition into a Python object model that can be fully interrogated. See the kind of functionality in the SymData object in the Python G-Cubed implementation for a start on this using the Sym interpreter. This needs to be useable to drive things like live documentation and results presentation/generation.

## Entities

As a definition, an `entity` is any one of:

* a member (of a set)
* a set (actually an ordered set) of members
* a domain (a set of tuples) where each position in the tuple is associated with the same set across all tuples in the domain
* a tuple (an ordered list of members where each member is in the set associated with its position in the tuple)
* a `parameter` used in equations and defined over a domain
* a `variable` used in equations and defined over a domain
* an equation that relates a variable on the left-hand side to variables and parameters on the righthand side.

### Members

### Sets

### Domains

### Parameters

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
