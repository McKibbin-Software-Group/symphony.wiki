
Like Sym, Symphony makes extensive use of sets etc to ensure that model definitions are simple, intuitive and easy to maintain. Like Sym and quoting from the Sym Github page:, Symphony is:

> a set-driven matrix language for expressing large-scale general equilibrium models in algebraic form. It is designed to be nearly as concise as standard matrix notation. However, it also imposes rigorous conformability rules on all expressions, allowing it to catch a broad range of potential errors that could otherwise arise in matrix-driven languages. As a result, subscripts are unnecessary in many expressions, improving the clarity of a model's code and facilitating documentation and maintenance.

Setting Symphony apart from Sym, it also provides fine control over how the variable, parameter and equation definitions can be restricted, for example, to avoid defining equations for imports from a country to itself or to avoid defining equations for a sector that simply does not exist in a specific country.

Like Sym, Symphony must support modular structures for model declarations, enabling them to be split across different files and combined using `include` statements. These should be resolvable in a pre-processing phase that pulls together the content that conforms to the language grammar.

## Multi-pass, order-independent design with explicit dependency resolution

Use a  **multi-pass, order-independent design with explicit dependency resolution** to ensure scaleable handling of all the dependencies between entities that are declared using Symphony. It:

* removes arbitrary constraints on the declarations used by the modeller,
* supports much better error messages,
* cleanly separates parsing (Lark) from semantic resolution, and
* and generalises as new language features are introduced.

---

## How this generalises with dimensions, domains, variables, equations

Think in terms of *semantic strata*:

1. **Base sets (no or minimal dependencies)**

   * `member` declarations
   * `category` declarations referencing `member`s

2. **Index sets**

   * `dimension` declarations and lists of dimensions depend on members/categories *and other dimensions* via dimension expressions

   * `dimensions` are lists of dimensions that define cartesian products with each point being associated with a tuple of members, one for each dimension in the list.

3. **Domains**

   * `domain` declarations that depend on lists of dimensions and other domains via domain expressions

4. **Objects that are defined over domains**

   * `parameter` declarations
   * `variable` declarations
   * `equation` declarations

### Pass 1: parse → generate the raw Abstract Syntax Tree (AST) (no semantic checks)

Python's `Lark` transformer turns the model expressed in Symphony syntax into AST nodes e.g.:

  * `DimensionDeclaration(name, expr_ast, pos=...)`
  * `DomainDeclaration(name, expr_ast, pos=...)`
  * `VariableDeclaration(name, domain_name, ...)`
  * `EquationDeclaration(name, lhs_ast, rhs_ast, ...)`
  * etc.

Note the absence of validation:

  * No “is this dimension defined yet?” questions here.
  * No evaluation of dimension or domain expressions here.

This guarantees that the *syntax* layer is independent of the symbol-resolution layer. Declarations can be provided in any order without causing validation failures.

### Pass 2: collect all declarations into symbol tables

Do a single walk over the AST, building the following symbol tables:

  * `member: Set[str]`
  * `category: Dict[str, CategoryDeclaration]`
  * `dimension: Dict[str, DimensionDeclaration]` (including categories)
  * `dimensions`: Dict[str, DimensionsDeclaration]
  * `domains: Dict[str, DomainDeclaration]`
  * `parameters: Dict[str, ParameterDeclaration]`
  * `variables: Dict[str, VariableDeclaration]`
  * `equations: Dict[str, EquationDeclaration]`

At this stage check for:

* duplicate names,
* illegal reuse of a name as a different kind of entity.

Ensure that all declaration objects include file and line position details about where the declarations occur in the Symphony model declaration.

Crucially there is **no dependence on order**; everything is “seen” once this pass finishes.

### Pass 3: resolve and evaluate dependency graphs per layer

#### 3a. Resolve categories against members

  * Check that all members in a category exist.
  * Ensure that all members are in exactly one category.

There is no graph needed for this stage: categories only depend on members, not on other categories.

#### 3b. Resolve dimensions via a `dimension dependency graph`

* Each `DimensionDeclaration` has an expression `DimensionExpression`.
* From the AST of the expression, extract the **set of dimension names** it refers to and the members that are referred to directly.
* Build a graph with nodes being the dimension or member names and edges from `A → B` if dimension A has a dimension expression that references dimension or member B.
* Topologically sort; detect cycles; evaluate in that order.

This gives a mapping from dimensions to their members:

```python
dimension_members: Dict[str, List[str]]
```

Note that there is no ordering constraint in the source files; the required processing order is embodied in the dependency graph.

#### 3c. Resolve domains via a `domain dependency graph`

Domains are structurally the same problem as dimensions:

* Each `DomainDeclaration` has a `DomainExpression` that may refer to:

  * `Dimensions` (lists of one or more dimensions),
  * other `Domains`.

* while building the dependencies for each domain expression, you record:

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

  * check that its declared domain name exist in `resolved_domains`,
  * attach the resolved `DomainObject` to the symbol, so later passes can use it.

These do **not** need a graph unless you add more complex mutual dependencies (e.g. default values depending on other parameters). Right now, “name must exist” suffices.

#### 3e. Resolve equations

* For each `EquationDeclaration`:

  * walk the equation AST,
  * ensure all referenced parameter/variable names exist,
  * check domain compatibility.
  * check unit compatibility for the LHS and RHS of the equations

Again, we don’t evaluate equations, we just *bind* names.

## Design rationale

### 1. The architecture matches the required semantics that are:

  * **order independent** (the meaning of a model shouldn’t change because you shuffled declarations),
  * **graph structured** (dimensions ← dimensions; domains ← domains; variables/equations ← domains).

A single-pass “declare before use” design is putting an arbitrary *linear* constraint (file order) on a problem that is naturally a *graph*. That:

  * makes the language more annoying to use,
  * hides real errors (like cycles) behind confusing “must be declared earlier” messages.

The graph-based, multi-pass resolver:

  * mirrors the true semantics,
  * lets you give precise errors:

    * “cyclic dependency between domains A, B, C”
    * “domain D references undefined dimension X”
    * “variable v’s domain U uses unknown domain T”.

### 2. The architecture scales as you add new features

With a layered, multi-pass design just:

* add a new node type,
* define how to extract its dependencies,
* plug it into:

  * the collection pass,
  * and either:

    * a graph resolver (if it’s a “computed” thing like dimensions/domains), or
    * a simple name resolver (if it just needs existing things, like variables/equations).

You *don’t* touch the Lark grammar or transformer logic beyond adding the new syntactic form.

### 3. The architecture keeps Lark "small"

Using Lark is fine, but avoid having:

  * semantic rules hiding inside transformer callbacks,
  * Lark-specific data types leaking into your model layer.

With the proposed design:

* `grammar.lark` + `symphony_toast.py` = **syntax front-end**
  (only responsible for turning tokens into AST nodes).
* `symphony_model.py` (or a new `symphony_resolver.py`) = **semantic front-end**
  (all symbol tables and dependency graphs live here).

a separation is achieved that makes the model processor maintainable.


