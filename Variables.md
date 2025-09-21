A `variable` is defined over a domain.

Variables must have a `units` property to support units accounting in equations.

Variables must have a `type` property.

The type of a variable restricts how it can be used in the left-hand and right-hand sides of equations. **These restrictions need to be precisely articulated**.

The following variable types are defined:

## Variables with values defined outside of the model

- [[Parameters]] - $P$ in all periods 
- [[Exogenous variables]] - $X_t$ in period $t$

## Variables with values defined by model equations

Variables with values defined by model equations are referred to collectively as `endogenous variables`. There are four sub-types of endogenous variables.

- [[State variables]] - $S_t$ in period $t$
- [[Costate variables]] - $J_t$ in period $t$
- [[Expected next-period state variables]] - $R_t$ and $E_t(R_{t+1})$ in period $t$
- [[Other endogenous variables]] - $Z_t$ in period $t$

## Variable summary table

| ---       |  --- |  ---       |  ---         |  ---         |
| Type      | SYM  | LHS vector | RHS vector 1 | RHS vector 2 |
|:---       | :--- | :---       | :---         | :---         |
| Parameter | par  |            |              |              |
| ---       |  --- |  ---       |  ---         |  ---         |



When populating variable values from a database the following rules apply:

```python
        match vector_name:

            case "x1r":
                (data, indices) = self.get_data_and_varmap_indices(
                    vector_name=vector_name, year=(year + 1)
                )
                vector_value[indices] = data
                for variable_prefix in gcubed.CONSTANTS.STATE_LEAD_VARIABLES:
                    (
                        sequence,
                        data,
                    ) = self.get_data_and_varmap_indices_for_matching_variables(
                        variable_prefix=variable_prefix,
                        vector_name=vector_name,
                        year=year,
                    )
                    vector_value[sequence] = data

            case "yxr":
                (data, indices) = self.get_data_and_varmap_indices(
                    vector_name=vector_name, year=year
                )
                vector_value[indices] = data
                for variable_prefix in gcubed.CONSTANTS.STATE_LEAD_VARIABLES:
                    (
                        sequence,
                        data,
                    ) = self.get_data_and_varmap_indices_for_matching_variables(
                        variable_prefix=variable_prefix,
                        vector_name=vector_name,
                        year=(year - 1),
                    )
                    vector_value[sequence] = data

            case "j1r":
                (data, indices) = self.get_data_and_varmap_indices(
                    vector_name=vector_name, year=(year + 1)
                )
                vector_value[indices] = data

            case "yjr":
                (data, indices) = self.get_data_and_varmap_indices(
                    vector_name=vector_name, year=year
                )
                vector_value[indices] = data

            case "zer":
                (data, indices) = self.get_data_and_varmap_indices(
                    vector_name=vector_name, year=year
                )
                vector_value[indices] = data

            case "exz":
                (data, indices) = self.get_data_and_varmap_indices(
                    vector_name=vector_name, year=(year + 1)
                )
                vector_value[indices] = data

            case "z1r":
                (data, indices) = self.get_data_and_varmap_indices(
                    vector_name=vector_name, year=year
                )
                vector_value[indices] = data

            case "_":
                raise Exception(f"Invalid RHS vector name {vector_name}.")
```


```python
            case "x1r" | "x1l":
                return "x1l"
            case "yxr":
                return "x1l"
            case "j1r" | "j1l":
                return "j1l"
            case "yjr":
                return "j1l"
            case "zer" | "zel":
                return "zel"
            case "exz":
                return "zel"
            case "z1r" | "z1l":
                return "z1l"
            case "exo":
                return "exo"
            case _:  # LHS vector names.
                raise Exception(
                    f"Requested varmap variable type for a vector {vector_name} that is not defined by the SYM processor."
                )
```

The variable types recognised by the SYM software and their mappings to vectors in the G-Cubed software are set out in the following code snippet.

```C
   {
   { "end",   0, Z1L,   0,   0, Z1R,   0 },
   { "ets",   0, ZEL,   0,   0, ZER, EXZ },
   { "cos",   0,   0, J1L,   0, YJR,   0 },
   { "sta",   0,   0, X1L,   0, YXR,   0 },
   { "stl",   0, X1L,   0, YXR, X1R,   0 },
   { "exo",   0,   0,   0,   0, EXO,   0 },
   { "par",   0,   0,   0,   0, PAR,   0 },
   };
```