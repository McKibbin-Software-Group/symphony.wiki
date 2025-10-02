This Wiki is a specification that governs design of the Symphony language and the associated interpreter.

Symphony is intended to replace [the Sym language and software](https://github.com/pjwilcoxen/sym).

The equations in the model and how they are used to solve the model is explained in the technical paper:

[Solving G-Cubed without policy optimisation.pdf](https://github.com/user-attachments/files/22419851/Solving.G-Cubed.without.policy.optimisation.pdf)

[[The SYM parser]] is also documented in some detail.

**[Project tracking issue](https://github.com/McKibbin-Software-Group/symphony/issues/1)**

## Language requirements

The Symphony interpreter must run on Python 3.+

Given a model definition, expressed in Symphony, the interpreter must be able to convert that definition into a Python object model that can be fully interrogated. See the kind of functionality in the SymData object in the Python G-Cubed implementation for a start on this using the Sym interpreter. This needs to be useable to drive things like live documentation and results presentation/generation.

## Formal specification and definitions

- [[Entities]]
    - [[Members]]
    - [[Categories]]
    - [[Dimension]]
    - [[Dimensions]]
    - [[Tuples]]
    - [[Cartesian products]]
    - [[Domains]]
    - [[Variables]]
    - [[Equations]]

## Symphony output

After processing a model expressed in Symphony, we must have a complete representation of each equation in the model. The representation needs to relate each variable to its definition and to its tuple 