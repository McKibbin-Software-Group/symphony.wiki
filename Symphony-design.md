Here’s a concrete “data-structure centric” walkthrough of the whole pipeline from `model.sym` through Lark, `ToAST`, symbol tables, and finally “values for each declared entity”, using your current `ToAST.py` as the reference. 

I’ll break it into stages; for each one I’ll say:

* What the **input** is
* What **data structures** are produced
* Where that happens in your current code
* What the **next** stage will use it for

---

## Stage 0: Files on disk

**Inputs**

* `grammar.lark` – your Lark grammar (terminal and rule definitions)
* `model.sym` – the declarations file using that grammar (members, categories, dimensions, etc.)
* `ToAST.py` – wiring (AST dataclasses, transformer, CLI)

**No in-memory structures yet**; you just have three files.

---

## Stage 1: Build the Lark parser

This is where you turn the text of the grammar into a parser object.

```python
def build_parser(grammar_file: pathlib.Path) -> Lark:
    return Lark.open(grammar_file, parser="lalr")
```

**Input**

* File path for `grammar.lark`

**Output data structure**

* A **`Lark` parser object**. Conceptually:

  ```python
  parser: Lark
  ```

This object knows:

* The set of terminals and non-terminals
* How to produce a **parse tree** (a tree of `Tree` and `Token`) for any valid `model.sym`.

This parser is *syntax-only* – no semantics, no symbol tables yet.

---

## Stage 2: Parse `model.sym` into a Lark parse tree

You now feed the `model.sym` text into the parser.

```python
def parse_decls(parser: Lark, text: str) -> Program:
    tree: Tree = parser.parse(text)
    return ToAST().transform(tree)
```

**Input**

* `parser: Lark`
* `text: str` containing the content of `model.sym`

**Intermediate data structure**

* A **Lark parse tree**:

  ```python
  tree: Tree
  ```

  This is a tree of:

  * `Tree("some_rule", children=[...])`
  * `Token("NAME", "my_member")`
  * etc.

Rule names in your grammar (`member_decl`, `category_decl`, `dimension_expression`, `label`, etc.) match methods in `ToAST`.

At this point you still have:

* No `Decl` objects
* No symbol tables
* No evaluated dimension lists

Just a syntactic tree.

---

## Stage 3: Transformer: parse tree → AST + symbol tables

Now `ToAST().transform(tree)` walks that parse tree and produces typed dataclasses and updates internal symbol tables as it goes.

### 3.1 AST node types

You’ve already defined concrete node dataclasses:

* Core types:

  ```python
  @dataclass(frozen=True)
  class SourcePosition:
      line: int
      column: int

  class DeclType(str, Enum):
      member = "member"
      dimension = "dimension"
      dimensions = "dimensions"
      domain = "domain"
      parameter = "parameter"
      variable = "variable"
      equation = "equation"
      category = "category"
  ```

* Base declaration:

  ```python
  @dataclass(frozen=True)
  class Decl:
      decl_type: DeclType
      type_pos: SourcePosition
      name: str
      name_pos: SourcePosition
      label: str
      label_pos: SourcePosition
      doc: Optional[str]
      doc_pos: Optional[SourcePosition]
  ```

* Per-kind subtypes (`MemberDecl`, `DimensionDecl`, `CategoryDecl`, etc.). Critical extras:

  ```python
  @dataclass(frozen=True)
  class DimensionDecl(Decl):
      dimension_values: List[str]

  @dataclass(frozen=True)
  class CategoryDecl(Decl):
      category_members: List[str]
  ```

* Program root:

  ```python
  @dataclass(frozen=True)
  class Program:
      decls: List[DeclNode]
  ```

So your AST shape is:

```python
DeclNode = Union[
    MemberDecl,
    CategoryDecl,
    DimensionDecl,
    DimensionsDecl,
    DomainDecl,
    ParameterDecl,
    VariableDecl,
    EquationDecl,
]
```

and the final AST is a `Program(decls=[...])`.

### 3.2 Transformer internal working structures

Inside `ToAST`, you maintain **semantic side tables** while building the AST:

```python
self._declared_members: set[str] = set()
self._member_category: Dict[str, str] = {}
self._declared_dimensions: Dict[str, List[str]] = {}
```

Interpretation:

* `_declared_members` – the set of all `member` names that have been declared
* `_member_category` – mapping `member_name -> category_name` (enforcing “in exactly one category”)
* `_declared_dimensions` – mapping `dimension_name -> list_of_member_names` (the evaluated dimension values)

These are *not* part of the AST itself – they’re analysis metadata built in the same pass.

### 3.3 Low-level leaf rules

Rules like `label` and `doc` convert raw tokens into simple tuples:

```python
def label(self, meta: Any, items: List[Token]) -> Tuple[str, SourcePosition]:
    token = items[0]
    return self._parse_escaped_string(token), self._position(token)
```

So when a declaration rule gets a `label`, it actually receives:

```python
("Some label text", SourcePosition(line=?, column=?))
```

`doc` is similar but strips the triple quotes.

### 3.4 Dimension expression intermediate representation

Rather than directly building member lists, you first create **dimension expression structures**:

* Terms:

  ```python
  DimTerm = Tuple[str, Any]
  # intended tags e.g. ("list", List[Token]) or ("ref", (name, SourcePosition))
  ```

* Whole expression:

  ```python
  DimExpr = Tuple[str, Any, List[Tuple[str, Any]]]
  # ("dimension_expression", first_term, [(op, term), ...])
  ```

The `dimension_expression` rule collects things like:

```text
A + B - C
```

into something like:

```python
(
  "dimension_expression",
  first_term,                    # A
  [("+", term_for_B), ("-", term_for_C)],
)
```

The transformation is done in:

```python
def dimension_expression(self, meta: Any, items: List[Any]) -> DimExpr:
    ...
    return ("dimension_expression", first, operator_tokens)
```

Later `_evaluate_dimension_expression` takes this structure and returns a **final list of member names**.

### 3.5 Declaration rules → AST nodes

Each top-level declaration rule returns a `DeclNode`.

* `category_decl` builds a `CategoryDecl` via `_build_category`, using `_pick_doc_and_list` to find:

  * The list of members (as a `DimTerm`),
  * Optional doc.

  `_build_category` then:

  * Checks each referenced member is in `_declared_members`
  * Ensures each member is in **at most one category**
  * Populates `_member_category[member] = category_name`
  * Creates:

    ```python
    CategoryDecl(
        decl_type=DeclType.category,
        category_members=list_of_member_names,
        ...
    )
    ```

* `dimension_decl` builds a `DimensionDecl` via `_build_dimension`:

  * Uses `_pick_doc_and_expr` to extract:

    * Optional `DimExpr`
    * Optional doc
  * Calls `_evaluate_dimension_expression(expr)` to get a **`List[str]` of members**
  * Checks:

    * All members are assigned to some category (`_member_category`)
    * All members are from the **same category**
  * Populates `_declared_dimensions[name] = values_list`
  * Returns `DimensionDecl(..., dimension_values=values_list)`

* All “simple” declaration types (`member`, `dimensions`, `domain`, `parameter`, `variable`, `equation`) route through `_build_other`:

  ```python
  def _build_other(...):
      # validates decl_type
      # for member:
      self._declared_members.add(name_str)
      return MemberDecl(...)
      # etc.
  ```

  ⚠️ Right now `member_decl` calls `self.other_decl("variable", ...)` – so members never hit the `DeclType.member` case. You’ll want that to be `"member"` so `_declared_members` actually gets populated.

### 3.6 `start` rule → Program

Finally, the `start` rule:

```python
def start(self, meta: Any, items: List[DeclNode]) -> Program:
    # Final constraint: all declared members must be assigned to a category
    unassigned = [...]
    if unassigned:
        raise ValueError(...)
    return Program(decls=items)
```

So the **data structure at the end of the transformation** is:

* `Program` (your AST root)
* Plus the side symbol tables living *inside the transformer* during the run.

After `parse_decls`, you get just the `Program` back; the internal tables are thrown away unless you expose them.

---

## Stage 4: AST in memory – the “static model description”

After `program: Program = parse_decls(parser, text)`, the main in-memory representation of the model syntax is:

```python
program: Program
# where
program.decls: List[DeclNode]
```

Typical next thing is to build **explicit symbol tables from the AST**, separate from any transformer internals:

### 4.1 Global symbol table

You might want a structure like:

```python
from typing import TypedDict

class SymbolEntry(TypedDict):
    decl: DeclNode     # the AST node
    kind: DeclType     # redundant but convenient
    # plus any derived info you compute later

SymbolTable = Dict[str, SymbolEntry]
```

Then build:

```python
symbols: SymbolTable = {}
for decl in program.decls:
    if decl.name in symbols:
        # duplicate name error
    symbols[decl.name] = {"decl": decl, "kind": decl.decl_type}
```

Now, for any name (`"AGE"`, `"COUNTRY"`, `"GDP"`, …) you can jump straight to its declaration node.

### 4.2 Per-kind collections

You might also want to keep handy:

```python
members_by_category: Dict[str, List[str]]  # from CategoryDecls
dimensions: Dict[str, List[str]]          # from DimensionDecl.dimension_values
parameters: Dict[str, ParameterDecl]
variables: Dict[str, VariableDecl]
equations: Dict[str, EquationDecl]
domains: Dict[str, DomainDecl]
```

All these can be built by iterating once over `program.decls`.

This is where you move from “AST” to a more **semantic model description**.

---

## Stage 5: Evaluating dimension expressions into values

In your current script, the **value of a dimension** (“what members are in this dimension?”) is computed inside the transformer, in `_evaluate_dimension_expression`.

Conceptually, you might imagine a **pure function**:

```python
def eval_dimension_expression(
    expr: DimExpr,
    members: set[str],
    dimensions: Dict[str, List[str]],
) -> List[str]:
    ...
```

which:

1. Takes the `DimExpr` you created in `dimension_expression`
2. Uses:

   * `members` to check that bare names refer to valid members
   * `dimensions` to resolve references to previously declared dimensions
3. Applies the `+` and `-` operations to produce a **final list of member names**, with union and subtraction semantics.

Your current `_evaluate_dimension_expression` is already laid out that way, with helpers:

* `_eval_term` – handle either a member list or a dimension reference
* `_union_preserving` and `_subtract` – implement the semantics of `+` and `-`

At the end of this stage, you have:

* For each `DimensionDecl`: `dimension_values: List[str]`
* And a consistent `_declared_dimensions` map (during transformation)

That is exactly the “value” of a dimension in this stage of the language.

---

## Stage 6: Attaching values / semantics to other entities

Right now, your script stops at:

* Members: declared, categorised
* Categories: list of member names
* Dimensions: list of member names
* Other entities: have names, labels, docs, but not much more

The next layers – which you’ll likely build in another module – are:

### 6.1 Domains and dimensions on parameters/variables

You’ll eventually want each parameter/variable to know:

* Which **domain** it lives on (e.g. `domain: age × country`)
* Which **dimension(s)** index it

That suggests adding fields later (or in a future version) like:

```python
@dataclass(frozen=True)
class ParameterDecl(Decl):
    domain: Optional[str] = None
    index_dimensions: List[str] = field(default_factory=list)
```

And then having a **semantic analysis pass** that:

* Reads any domain/dimension information from the AST (once you add syntax for that)
* Fills in these extra fields or creates separate metadata mappings

**Data structure at this stage**: a richer model object, e.g.

```python
@dataclass
class Model:
    program: Program
    symbols: SymbolTable
    members_by_category: Dict[str, List[str]]
    dimensions: Dict[str, List[str]]
    # later: domains, parameter shapes, variable shapes, equation graph…
```

### 6.2 Equation graph / dependencies

For `equation` declarations, once you add an expression language, you’ll probably want:

* A parsed expression tree for the equation right hand side
* A dependency graph between variables/parameters

Data-structure wise, that’s:

```python
@dataclass(frozen=True)
class Expr:
    # expression AST for equations, not yet defined in your code
    ...

@dataclass(frozen=True)
class EquationDecl(Decl):
    expr: Expr   # rather than just a doc
```

and a dependency graph:

```python
DependencyGraph = Dict[str, set[str]]  # equation_name -> set of names it depends on
```

---

## Stage 7: “Determining values” at runtime

Finally, if by “determine the values for each entity declared” you also mean **evaluating parameters and variables**, then you’re into **runtime** data structures, separate from the declaration structures:

* For discrete entities like members/categories/dimensions, the “value” *is* discrete (the list of names).
* For numeric parameters/variables, their value will live in some numeric container:

  ```python
  ParameterValues = Dict[str, float]       # simple scalars
  ArrayValues = Dict[str, np.ndarray]      # or whatever tensor type you use
  ```

At that point your engine would use:

* `Model` (the structural information)
* Data sources (CSV, NetCDF, whatever)
* A solver or evaluator

to populate those maps.

---

## How to think about your `ToAST.py` in this picture

Very roughly:

* **Stage 1–2** – `build_parser` and `parse_decls` handle the raw Lark machinery. 
* **Stage 3–5** – `ToAST` is doing **both**:

  * AST construction (`Program`, `*Decl`)
  * First-pass **semantic checks** (members must exist, belong to exactly one category, dimensions must be from a single category, etc.) and computing **dimension values**.

The next steps you’ll want to write are:

1. A **post-transform pass** that takes `Program` and builds explicit symbol-table objects (rather than relying on `_declared_*` inside the transformer).
2. Additional semantic passes:

   * Attach dimensions/domains to parameters/variables
   * Build any equation expression ASTs
   * Build dependency graphs
3. A runtime layer that uses those structures to load data and compute numeric values.

If you’d like, next step I can sketch:

* A small `Model` class with type-hinted Python code that takes a `Program` and builds the symbol tables, completely separate from the transformer.
* Or, a modified `ToAST` that exposes the internal symbol tables so you can introspect them alongside the AST.
