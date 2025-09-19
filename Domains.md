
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
