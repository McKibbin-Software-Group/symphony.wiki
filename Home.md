This Wiki is a specification that governs design of the Symphony language and the associated interpreter.

Symphony is intended to replace [the Sym language and software](https://github.com/pjwilcoxen/sym).

Symphony will be used to define the variables, parameters and equations in [a G-Cubed model](https://documentation.gcubed.com).

The equations in a G-Cubed model, and how they are used to generate projections for all variables in the model, are explained in the technical paper, [Solving G-Cubed without policy optimisation.pdf](https://github.com/user-attachments/files/22419851/Solving.G-Cubed.without.policy.optimisation.pdf).

**[Project tracking issue](https://github.com/McKibbin-Software-Group/symphony/issues/1)**

## Implementation requirements

The Symphony interpreter must run on Python 3.+

Given a model definition, expressed in Symphony, the interpreter must be able to convert that definition into a Python object model that can be fully interrogated. See the kind of functionality in the SymData object in the Python G-Cubed implementation for a start on this using the Sym interpreter. This needs to be useable to drive things like live documentation and results presentation/generation.

## Output overview

After processing a model expressed in Symphony, we must have a complete representation of each equation in the model sufficient to be able to execute those equations as part of solving a G-Cubed model. This representation does not need to be serialised in text (CSV or Python scripts) as happens with `SYM`.

We must know what variables and parameters are in the model and the type of each variable in the model. We must have a Python executable representation of each equation. We must have sufficient information to be able to generate and label projections produced by a G-Cubed model. We must have sufficient information to document the model in detail. Typically this information will be represented in various data structures, all derived from an Abstract Syntax Tree representing the G-Cubed model.