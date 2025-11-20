
Like Sym, Symphony makes extensive use of sets etc to ensure that model definitions are simple, intuitive and easy to maintain. Like Sym and quoting from the Sym Github page:, Symphony is:

> a set-driven matrix language for expressing large-scale general equilibrium models in algebraic form. It is designed to be nearly as concise as standard matrix notation. However, it also imposes rigorous conformability rules on all expressions, allowing it to catch a broad range of potential errors that could otherwise arise in matrix-driven languages. As a result, subscripts are unnecessary in many expressions, improving the clarity of a model's code and facilitating documentation and maintenance.

Setting Symphony apart from Sym, it also provides fine control over how the variable, parameter and equation definitions can be restricted, for example, to avoid defining equations for imports from a country to itself or to avoid defining equations for a sector that simply does not exist in a specific country.

Like Sym, Symphony must support modular structures for model declarations, enabling them to be split across different files and combined using `include` statements. These should be resolvable in a pre-processing phase that pulls together the content that conforms to the language grammar.

## Multi-pass, order-independent design with explicit dependency resolution

Use a  **multi-pass, order-independent design with explicit dependency resolution** to ensure scaleable handling of all the dependencies between entities that are declared using Symphony.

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

Note that you *never* “evaluate” equations in the compiler, you just:

     * ensure referenced symbols exist,
     * have compatible domains,
     * and record the Abstract Syntax Tree for the solver.

That’s almost exactly a compiler pipeline.

### Pass 1: parse → generate the raw Abstract Syntax Tree (AST) (no semantic checks)

Pythons `Lark` transformer:

* Should just turn the model expressed in Symphony syntax into AST nodes -- e.g.:

  * `DimensionDecl(name, expr_ast, pos=...)`
  * `DomainDecl(name, expr_ast, pos=...)`
  * `VariableDecl(name, domain_name, ...)`
  * `EquationDecl(name, lhs_ast, rhs_ast, ...)`

Note the absence of validation:

  * No “is this dimension defined yet?” questions here.
  * No evaluation of dimension or domain expressions here.

This guarantees that the *syntax* layer is independent of the symbol-resolution layer. Declarations can be provided in any order without causing validation failures.

### Pass 2: collect all declarations into symbol tables

Do a single walk over the AST, building the following symbol tables:

  * `member: set[str]`
  * `category: dict[str, CategoryDecl]`
  * `dimension: dict[str, DimensionDecl]` (including categories)
  * `dimensions`: dict[str, DimensionsDecl ]
  * `domains: dict[str, DomainDecl]`
  * `parameters: dict[str, ParameterDecl]`
  * `variables: dict[str, VariableDecl]`
  * `equations: dict[str, EquationDecl]`

At this stage check for:

* duplicate names,
* illegal reuse of a name as a different kind of entity.

Crucially there is **no dependence on order**; everything is “seen” once this pass finishes.

### Pass 3: resolve and evaluate dependency graphs per layer

#### 3a. Resolve categories against members

* Check all members referenced in a category exist.
* Ensure that all members are in exactly one category.

There is no graph needed for this stage: categories only depend on members, not on other categories.

#### 3b. Resolve dimensions via a dependency graph

* Each `DimensionDecl` has an expression `DimExpr`.
* From the AST of the expression, extract the **set of dimension names** it refers to.
* Build a graph: node = dimension name, edges from `A → B` if dimension A uses dimension B.
* Topologically sort; detect cycles; evaluate in that order.

This gives you a mapping:

```python
dimension_members: dict[str, list[str]]
```

No ordering constraint in the source file; the order comes from the graph.

#### 3c. Resolve domains via another dependency graph

Domains are structurally the same problem as dimensions:

* Each `DomainDecl` has a `DomainExpr` that may refer to:

  * dimensions,
  * other domains.

You can treat this as a **separate graph layer**:

* while building the dependency set for each domain expression, you record:

  * dimension dependencies (must already be resolved),
  * domain dependencies (need graph).

Then:

* check that all referenced dimensions exist (using `dimension_members` from 3b),
* build a graph over domain names,
* topologically sort and evaluate each domain expression into a concrete domain object
  (e.g. a set / tuple of index tuples, or whatever representation you want).

Result:

```python
resolved_domains: dict[str, DomainObject]
```

Again: no order constraint in the Symphony file; it’s purely determined by the dependency graph.

#### 3d. Resolve parameters and variables against domains

* For each `ParameterDecl` / `VariableDecl`:

  * check that its declared domain names exist in `resolved_domains`,
  * attach the resolved `DomainObject` to the symbol, so later passes can use it.

These do **not** need a graph unless you add more complex mutual dependencies (e.g. default values depending on other parameters). Right now, “name must exist” suffices.

#### 3e. Resolve equations

* For each `EquationDecl`:

  * walk the equation AST,
  * ensure all referenced parameter/variable names exist,
  * check domain compatibility if your language enforces that here.

Again, we don’t evaluate equations, we just *bind* names.

---

## Why this is strictly “better” than order-dependent resolution

### 1. It matches the semantics you want

Your planned language semantics are inherently:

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

### 2. It scales as you add new kinds

You explicitly said:

> Domains that depend on dimensions and domains; variables, parameters and equations that depend on domains.

With the layered, multi-pass design you just:

* add a new node type,
* define how to extract its dependencies,
* plug it into:

  * the collection pass,
  * and either:

    * a graph resolver (if it’s a “computed” thing like dimensions/domains), or
    * a simple name resolver (if it just needs existing things, like variables/equations).

You *don’t* touch the Lark grammar or transformer logic beyond adding the new syntactic form.

### 3. It keeps Lark “small” in your architecture

Staying with Lark is fine, but you want to avoid:

* semantic rules hiding inside transformer callbacks,
* Lark-specific data types leaking into your model layer.

With the proposed design:

* `grammar.lark` + `symphony_toast.py` = **syntax front-end**
  (only responsible for turning tokens into AST nodes).
* `symphony_model.py` (or a new `symphony_resolver.py`) = **semantic front-end**
  (all symbol tables and dependency graphs live here).

That separation is the main thing that makes compilers maintainable.

---

## One caveat: when cycles are *semantic*, not errors

There is one subtle point to keep in mind:

* For **dimensions/domains**, cycles are almost always an error, so the graph/topo approach is perfect.
* For **equations**, cycles are normally allowed and expected (you solve them simultaneously), so you **don’t** want to treat those as dependency cycles that must be broken in the compiler.

So:

* use the graph/topo logic for “computed declarations” whose right-hand side is intended to be evaluated *by the compiler* (dimensions, domains, maybe constant parameters),
* but for equations, keep it to name binding and domain checking only.

---

## Bottom line

Given:

* dimensions that can depend on other dimensions,
* domains that can depend on dimensions and other domains,
* objects that depend on domains,
* and equations tying it all together,

the multi-pass, graph-based design isn’t just a nice refactor; it’s **the right abstraction**.

It:

* removes arbitrary ordering constraints on the modeller,
* gives you much better error messages,
* cleanly separates parsing (Lark) from semantic resolution,
* and generalises as you add more language features.
