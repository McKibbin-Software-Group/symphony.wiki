An `entity` is anything that can be declared in a Symphony model.

## Properties of entities

Entities may have properties.

Some properties are only associated with entities of a given type.

All entities *MAY* have the following properties:

1. An identifier. All entity identifiers *MUST* be unique.
2. A short label.
3. lengthy documentation.

## Identifier

Symphony model declarations involve some entities that are defined in terms of other entities. Those references to other entities are achieved by referencing the identifier of the other entity.

## Labels

The short label is intended to be used as its name, relevant for report generation etc.

## Documentation

Documentation is expressed as [Markdown](https://en.wikipedia.org/wiki/Markdown) and is intended to provide a comprehensive description of the entity.

Documentation content may include references to entity identifiers. These should support cross-linking between related entities.

We need to be able to cross reference between entities in the documentation, perhaps using unique automatically defined IDs of entities and perhaps allowing those IDs to be overridden by manually defined IDs.

