
A dimension must only contains members that are members of the same category.

The members in a dimension are always ordered. This is not the case for category.

A dimension must not be empty.

Examples:

- Dimension `region_1` could be defined to contain the single member `r1`.

- Dimension `all_regions` could be defined to contain members `r1` and `r2` if `r1` and `r2` are both in the `regions` class.

- Dimension `all_sectors` could be defined to contain members `s1` and `s2` if `s1` and `s2` are both in the `sectors` class.

- Dimension `stuff` would be an error if it contained members `r1` and `s2` if `r1` is in the `regions` class and `s2` is in the `sectors` class.

## SYM set operations 

Note that a dimension in Symphony is approximately equivalent to a set in SYM.

SYM allows for the following set operations to define new sets using previously defined sets or collections of set members.

```text
    SET name (elements)              ['description'] 
    SET name = prevset               ['description'] 
    SET name = prevset(elements)     ['description'] // Used to define a subset of prevset that is the specified list of elements.
    SET name = prevset + (elements)  ['description'] 
    SET name = prevset - (elements)  ['description'] 
    SET name = prevset + otherset    ['description']
    SET name = prevset - otherset    ['description']
    SET name = UNION(setlist)        ['description']
```
SYM complains if I define a set to contain exactly the same members as some other set, unless I use the SET name = prevset syntax, e.g. for regions and dest and origin sets. This seems to be because the sets are ordered sets and so it is a problem for generating all the implied equations if various sets have the same members but in different orders. **Perhaps sets should not be ordered.**