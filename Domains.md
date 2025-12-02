
A domain is an ordered set of tuples. 

All tuples in a domain *MUST* be unique.

A domain *MAY* be empty.

## Maximal domains

All tuples are members of a "maximal domain". The maximal domain for a tuple is the cartesian product of the categories associated with each position in the tuple, in the same ordering as the tuple members themselves.

For example:

- `[AUS, mining]` is a tuple with two members. The first member is a country, included in the `regions` category. The second member is `mining`, included in the `sectors` category. Thus the maximal domain for this tuple is defined by the cartesian product of the `Countries` category followed by the `Industries` category.

All tuples in a domain, by definition, have the same maximal domain. Thus, we can say that every domain has a maximal domain. Moreover, we define the ordering of tuples in a domain to be the same as the ordering of the tuples in that domain's maximal domain.

For example, the maximal domain for `[regions, sectors]` is:

```text
[
    [USA, energy],[USA, mining],[USA, agriculture],[USA, manufacturing],[USA, services],
    [AUS, energy],[AUS, mining],[AUS, agriculture],[AUS, manufacturing],[AUS, services],
    [ROW, energy],[ROW, mining],[ROW, agriculture],[ROW, manufacturing],[ROW, services]
]
```

The domain of the list of dimensions, `[[USA] , [Mining, Other]]`, has a domain with the following tuples:

```text
[
    [USA, Mining],
    [USA, Other],
]
```

Its maximal domain is defined by the categories, `regions` and `sectors`,  associated with the first and second positions of each tuple in the domain. This maximal domain determines the ordering of the tuples in the domain defined by the underlying list of dimensions.

## Domain declarations

Domains can be declared in various ways.

### Declaration of an empty domain

An empty domain is declaring by specifying its name and label and optional documentation while omitting any other information.

```symphony
domain empty_domain: "Empty domain"
```

### Domain definitions using cartesian products from dimension lists

A common way to define a domain is as a cartesian product of a list of dimensions. In this case, the domain is all of the tuples in the cartesian product. 

Drawing on the [dimension](Dimensions) examples:

```symphony
domain regions_domain: "All regions" 
    product(regions)

domain sectors_regions_domain: "All sectors for all regions"
    product(sectors, regions)

dimension countries: "regions that are a single country" 
    [USA, AUS]

dimension energy_and_mining: "Energy and mining sectors" 
    [energy, mining]

domain energy_and_mining_for_all_countries: "Energy and mining sectors in all single country regions"
    product(energy_and_mining, countries)
```

`regions_domain ` is the list of tuples `[(USA), (AUS), (ROW)]`, where each tuples contains just one member. Note that the tuples are in the same order as the members of the `regions` dimension.

`sectors_regions_domain` is the same list of tuples shown for the maximal domain of `[regions, sectors]`.

`energy_and_mining_for_all_countries`is the list of tuples `[(energy, USA), (energy, AUS), (mining, USA), (mining, AUS)]`. Note that the tuples are in the same order as those in the maximal domain defined by the [sectors, regions] list of categories (dimensions)

### Restricting domains

However, domains can also be restricted in useful ways to exclude a subset of the tuples in the cartesian product.

For example, in a bilateral trade variable IMP(good,dest,orig) defined over the domain of goods imported by destination regions from origin regions, we might restrict the domain to exclude tuples where the destination region and the origin region are the same because countries do not have international trade with themselves. 

Likewise, we might restrict a bilateral trade domain to exclude all tuples where the good is "nuclear" if the exporting region does not have a nuclear industry.

Examples:

With the list of dimensions being `[r1,r2]` followed by `[s1,s2]`:

- the following domains are valid:
    - `{(r1,s1) (r1,s2) (r2,s1) (r2,s2)}`
    - `{(r1,s1) (r2,s1)}`

- the following domains are invalid:
    - `{(r2,s2) (r1,s1)}` - the tuple ordering does not match that in the cartesian product.
    - `{(r2,s2,z2)}` - the tuple includes a third member when the cartesian product is defined over a set list with just 2 sets.
    - `{(r2,s3)}` - the tuple includes a second member that is not in the second set in the set list.
    - `{(s2,s1)}` - the first member is not a member of the first set in the set list.
    - `{(r2,s2) (r2,s2)}` - not every tuple in the domain is unique.

This domain is typically used for global [[Variables]] and [[Parameters]].

## Domain definition using constraints within dimensions


## Domain definition using subtraction

Domains can be defined by using subtraction of one domain from another.

Both domains involved in a subtraction must contain identically structured [[Tuples]].

Domain derivation is via subtraction. If `A` and `B` are two domains, then defining domain `C=A-B` implies that C is all of the tuples in `A` that are not in `B`. 

The ordering of the tuples in `C` must match the ordering of the tuples in their maximal domain.

## Domain definition using addition

Domains can be defined by using addition of one domain to another.

Both domains involved in an addition must contain identically structured [[Tuples]].

Domain derivation is via union. If `A` and `B` are two domains, then defining domain `C=A+B` implies that C is all of the tuples in `A` and all of the tuples in `B`. 

The ordering of the tuples in `C` must match the ordering of the tuples in their maximal domain.




