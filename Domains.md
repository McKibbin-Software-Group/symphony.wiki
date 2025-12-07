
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

### Cartesian product domain definitions

A common way to define a domain is as a Cartesian product of a list of dimensions. In this case, the domain is all of the tuples in the Cartesian product. 

Building on the [dimension](Dimensions) examples:

```symphony
domain regions_domain: "All regions" 
   (regions)

domain sectors_regions_domain: "All sectors for all regions"
    (sectors, regions)

dimension countries: "regions that are a single country" 
    [USA, AUS]

dimension energy_and_mining: "Energy and mining sectors" 
    [energy, mining]

domain energy_and_mining_for_all_countries: "Energy and mining sectors in all single country regions"
    product(energy_and_mining, countries)

domain sectors_by_region: "Each sector for each region" 
    (sectors, regions)

```

`regions_domain ` is the list of tuples `[(USA), (AUS), (ROW)]`, where each tuples contains just one member. Note that the tuples are in the same order as the members of the `regions` dimension.

`sectors_regions_domain` is the same list of tuples shown for the maximal domain of `[regions, sectors]`.

`energy_and_mining_for_all_countries`is the list of tuples `[(energy, USA), (energy, AUS), (mining, USA), (mining, AUS)]`. Note that the tuples are in the same order as those in the maximal domain defined by the [sectors, regions] list of categories (dimensions)

### Restricting domains

Domains can also be restricted in useful ways to exclude subsets of the tuples in the cartesian product.

For example, a bilateral trade variable, defined over the domain of goods imported by destination regions from origin regions, the domain is an ordered set of tuples that include the good, the destination region and the origin region. However regions do not import from themselves. We can eliminate all tuples from the domain that is the Cartesian product of the `goods` dimension, the `destination` regions and the `origin` regions where the member from the destination region dimension matches the member from the origin region dimension.

Likewise, we might restrict a bilateral trade domain to exclude all tuples where the good is "nuclear" if the exporting region does not have a nuclear industry.

Restrictions are imposed on a domain by specifying constraints on the members in the tuples in that domain.

Restrictions are expressed in terms of the position of the member in the tuple and the relationship of it to one of the other members in the tuple. 

For example, in a 3 member tuple, `1 = 2` imposes the restriction on the domain that all tuples must have the same value for the member in the first position and the member in the second position. Position counting starts at 1.

To exclude all tuples where the members are the same in positions 1 and 3, the restriction would be `1 != 3`.

Example domain definitions that involve restrictions:

```symphony
dimension origins: "Origin regions"
    regions 

dimension destinations: "Destination regions"
    regions

domain bilateral_trade: "Bilateral trade flows" 
    (origins, destinations | 1 != 2) 
    """Bilateral trade flows"""

domain bilateral_trade_by_sector: "Bilateral trade flows by sector" 
    (sectors, origins, destinations | 2 != 3) 
    """Bilateral trade flows by sector"""
```

## Domain definition using unions and exclusion

Domains can be defined by using unions of two domains or exclusion of one domain from another.

Both domains involved in a union or an exclusion *MUST* contain tuples of the same length.

Both domains involved in a union or an exclusion *MUST* contain tuples with members from the same category at the same position in the tuple.

#### Domain exclusions

If `A` and `B` are two domains, then defining domain `C=A-B` implies that C is all of the tuples in `A` that are not in `B`. 

Note that `B` *MAY* include tuples that are not in `A`. These have no effect on the exclusion.

The ordering of the tuples in `C` matches the ordering of the tuples in their maximal domain, by definition.

#### Domain unions

If `A` and `B` are two domains, then defining domain `C=A+B` implies that C is all of the tuples in `A` and all of the tuples in `B`. 

The ordering of the tuples in `C` matches the ordering of the tuples in their maximal domain, by definition.

## Domain syntax options

Domain expressions are used to define a domain in domain declarations, parameter declarations, variable declarations and equation declarations.

They are made up of one or more domain terms, combined with union and/or exclusion operators.

Domain terms can be:

* A single domain reference
* A list of dimensions, defining a domain as a cartesian product of those dimensions
* A list of members, all from the same category, in which case the domain is the ordered set of single-member tuples that are formed from that list of members that are deemed to be an implicit dimension declaration.


