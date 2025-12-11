
Like Sym, Symphony makes extensive use of sets etc to ensure that model definitions are simple, intuitive and easy to maintain. Like Sym and quoting from the Sym Github page:, Symphony is:

> a set-driven matrix language for expressing large-scale general equilibrium models in algebraic form. It is designed to be nearly as concise as standard matrix notation. However, it also imposes rigorous conformability rules on all expressions, allowing it to catch a broad range of potential errors that could otherwise arise in matrix-driven languages. As a result, subscripts are unnecessary in many expressions, improving the clarity of a model's code and facilitating documentation and maintenance.

Setting Symphony apart from Sym, it also provides fine control over how the variable, parameter and equation definitions can be restricted, for example, to avoid defining equations for imports from a country to itself or to avoid defining equations for a sector that simply does not exist in a specific country.

Like Sym, Symphony must support modular structures for model declarations, enabling them to be split across different files and combined using `include` statements. These should be resolvable in a pre-processing phase that pulls together the content that conforms to the language grammar.

## Multi-pass, order-independent design with explicit dependency resolution

Use a  **multi-pass, order-independent design with explicit dependency resolution** to ensure scaleable handling of all the dependencies between entities that are declared using Symphony. This approach:

* removes arbitrary constraints on the declarations used by the modeller,
* supports much better error messages,
* cleanly separates parsing (Lark) from semantic resolution, and
* and generalises as new language features are introduced.
 
### Pass 1: Discover files and generate parse trees

Recursive loading of each file that is included, to produce the parse tree for each file.

The parse trees and associated file paths support all following transformation passes along with precise error reporting.

Grammar errors are reported in this pass but semantic checking is not performed. Processing stops when grammar errors are identified.

### Pass 2. Generate the raw Abstract Syntax Trees (AST) for each file

A customised AST Transformer converts the parse tress from pass 1 into AST nodes e.g.:

  * `DimensionDeclaration(name, expr_ast, pos=...)`
  * `DomainDeclaration(name, expr_ast, pos=...)`
  * `VariableDeclaration(name, domain_name, ...)`
  * `EquationDeclaration(name, lhs_ast, rhs_ast, ...)`
  * etc.

Note the absence of validation in this pass:

  * No “is this dimension defined yet?” questions here.
  * No evaluation of dimension or domain expressions here.

This guarantees that the *syntax* layer is independent of the symbol-resolution layer. Declarations can be provided in any order without causing validation failures.

### Pass 3: Build symbol tables

Do a single walk over the ASTs for all of the files, building the following symbol tables:

  * `member: Dict[str, MemberDeclaration]`
  * `category: Dict[str, CategoryDeclaration]`
  * `dimension: Dict[str, DimensionDeclaration]` (including categories)
  * `domains: Dict[str, DomainDeclaration]`
  * `unit: Dict[str, UnitDeclaration]`
  * `parameters: Dict[str, ParameterDeclaration]`
  * `variables: Dict[str, VariableDeclaration]`
  * `equations: Dict[str, EquationDeclaration]`

At this stage check for:

* duplicate names,
* illegal reuse of a name as a different kind of entity,
* use of reserved words as names.

Ensure that all declaration objects include file and line position details about where the declarations occur in the Symphony model declaration.

Note that there is **no dependence on order**; everything is "seen" once this pass finishes.

### Pass 3: resolve and evaluate dependency graphs

#### 3a. Resolve categories against members

  * Check that all members in a category exist.
  * Ensure that all members are in exactly one category.

There is no graph needed for this stage: categories only depend on members, not on other categories.

#### 3b. Resolve dimensions via a `dimension dependency graph`

* Each `DimensionDeclaration` has an expression `DimensionExpression`.
* From the AST of the expression, extract the **set of dimension names** it refers to and the members that are referred to directly.
* Build a graph with nodes being the dimension or member names and edges from `A → B` if dimension A has a dimension expression that references dimension or member B.
* Topologically sort; detect cycles; evaluate in that order.

This will result in a mapping from each dimension to its members:

```python
dimension_members: Dict[str, List[str]]
```

#### 3c. Resolve domains via a `domain dependency graph`

Domains are structurally the same problem as dimensions:

* Each `DomainDeclaration` has a `DomainExpression` that may refer to:

  * `Dimensions` (lists of one or more dimensions),
  * other `Domains`.

* while building the dependencies for each domain expression, record:

  * dimension dependencies (each dimension must already be resolved via the dimensions dependency graph),
  * domain dependencies (need graph).

Then:

* check that all referenced dimensions exist (using `dimension_members` from 3b),
* build a graph over domains,
* topologically sort and evaluate each domain expression into a concrete domain object (e.g. a list of tuples).

This gives a mapping from domains to their tuples:

```python
resolved_domains: Dict[str, DomainObject]
```

Again, there is no order constraint in the Symphony file; it’s purely determined by the dependency graphs.

#### 3d. Resolve parameters and variables against domains

* For each `ParameterDeclaration` / `VariableDeclaration`:

  * check that its declared domain name exists in `resolved_domains`,
  * attach the resolved `DomainObject` to the symbol, so later passes can use it.

These declarations do **not** need a graph. Just check that the domain exists.

#### 3e. Resolve equations

* For each `EquationDeclaration`:

  * walk the equation AST,
  * ensure all referenced parameter/variable names exist,
  * check domain compatibility.
  * check unit compatibility for the LHS and RHS of the equations

Again, we don’t evaluate equations. Just *bind* names.

