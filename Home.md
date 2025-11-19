This Wiki is a specification that governs design of the Symphony language and the associated interpreter.

Symphony is intended to replace [the Sym language and software](https://github.com/pjwilcoxen/sym).

Symphony will be used to define the variables, parameters and equations in [a G-Cubed model](https://documentation.gcubed.com).

The equations in a G-Cubed model, and how they are used to generate projections for all variables in the model, are explained in the technical paper, [Solving G-Cubed without policy optimisation.pdf](https://github.com/user-attachments/files/22419851/Solving.G-Cubed.without.policy.optimisation.pdf).

**[Project tracking issue](https://github.com/McKibbin-Software-Group/symphony/issues/1)**

## Language purpose

G-Cubed models are typically defined in terms of equations for a number of countries and in terms of a number of economic agents and sectors in each of those countries. These sets of countries and agents and sectors etc, are combined in different ways to define all of the variables in a G-Cubed model. The Symphony language supports definition of these sets and how they are combined and related to the variables, parameters and equations.

## Design overview

[[Symphony design]]

Like Sym, Symphony makes extensive use of sets etc to ensure that model definitions are simple, intuitive and easy to maintain. Like Sym and quoting from the Sym Github page:, Symphony is:

> a set-driven matrix language for expressing large-scale general equilibrium models in algebraic form. It is designed to be nearly as concise as standard matrix notation. However, it also imposes rigorous conformability rules on all expressions, allowing it to catch a broad range of potential errors that could otherwise arise in matrix-driven languages. As a result, subscripts are unnecessary in many expressions, improving the clarity of a model's code and facilitating documentation and maintenance.

Setting Symphony apart from Sym, it also provides fine control over how the variable, parameter and equation definitions can be restricted, for example, to avoid defining equations for imports from a country to itself or to avoid defining equations for a sector that simply does not exist in a specific country.

Like Sym, Symphony must support modular structures for model declarations, enabling them to be split across different files and combined using `include` statements. These should be resolvable in a pre-processing phase that pulls together the content that conforms to the language grammar.

## Implementation requirements

The Symphony interpreter must run on Python 3.+

Given a model definition, expressed in Symphony, the interpreter must be able to convert that definition into a Python object model that can be fully interrogated. See the kind of functionality in the SymData object in the Python G-Cubed implementation for a start on this using the Sym interpreter. This needs to be useable to drive things like live documentation and results presentation/generation.

## Output overview

After processing a model expressed in Symphony, we must have a complete representation of each equation in the model sufficient to be able to execute those equations as part of solving a G-Cubed model. This representation does not need to be serialised in text (CSV or Python scripts) as happens with `SYM`.

We must know what variables and parameters are in the model and the type of each variable in the model. We must have a Python executable representation of each equation. We must have sufficient information to be able to generate and label projections produced by a G-Cubed model. We must have sufficient information to document the model in detail. Typically this information will be represented in various data structures, all derived from an Abstract Syntax Tree representing the G-Cubed model.