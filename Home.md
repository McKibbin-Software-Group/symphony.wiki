This Wiki is a specification that governs design of the Symphony language and the associated interpreter.

Symphony is intended to replace [the Sym language and software](https://github.com/pjwilcoxen/sym).

Symphony will be used to define the variables, parameters and equations in [a G-Cubed model](https://documentation.gcubed.com).

The equations in a G-Cubed model, and how they are used to generate projections for all variables in the model, are explained in the technical paper, [Solving G-Cubed without policy optimisation.pdf](https://github.com/user-attachments/files/22419851/Solving.G-Cubed.without.policy.optimisation.pdf).

**[Project tracking issue](https://github.com/McKibbin-Software-Group/symphony/issues/1)**

## Language purpose

G-Cubed models are typically defined in terms of equations for a number of countries and in terms of a number of economic agents and sectors in each of those countries. These sets of countries and agents and sectors etc, are combined in different ways to define all of the variables in a G-Cubed model. The Symphony language supports definition of these sets and how they are combined and related to the variables, parameters and equations.

## Implementation requirements

The Symphony interpreter must run natively on Python 3.+

