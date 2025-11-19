## Difference analysis

The Symphony processor needs to support semantic difference analysis across two models.

* Which sets are dropped or are new and which ones have the same name but different members or documentation?
* Which parameters are dropped or are new and which ones have the same name but different documentation or other attributes?
* Which variables are dropped or are new and which ones have the same name but different documentation or other attributes or domains?
* While equations are dropped or new and which ones have changed on the RHS in some way?

## Units accounting

The Symphony processor needs to be able to detect situations where the units for the variable on the RHS do not match the units implied by the LHS of the equation.

## validation

The Symphony processor must provide good support for traceability conformability problems.

The Symphony processor must provide detailed information about how the model fits together, connecting variables, parameters and equations with domains and linking those domains to dimensions, categories and members.

The Symphony processor must provide warnings about “unused parameters”, “undefined variables” and other elements of the model definition that are redundant.

## subset usage on RHS in equations

See, for example, out sigma_e(std_sectors) on RHS of equations for EN and PRE in 20 sector models.