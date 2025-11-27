# Variables with different types depending on their domains.

In SYM we require:

```sym
variable REMIT(notUSA)       'USD remittances received from USA'                        exo,gdp ;
variable REMITU(region_USA)  'USD remittances paid from USA'                            end,gdp ;

REMITU = -sum(notUSA,REMIT#notUSA) ;
```

It would be useful to be able to express this as something like:

```symphony
variable REMIT(notUSA)      'USD remittances'         exo,gdp ;
variable REMIT(region_USA)  'USD remittances'         end,gdp ;
region_USA: REMIT = -sum(notUSA,REMIT#notUSA) ;
```

Note the same variable name with different domains, one exogenous, and the other endogenous.