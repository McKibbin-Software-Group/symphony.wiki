## What the SYM parser produces

At a high level, parsing a SYM source file yields two main artifacts:

1) A symbol table of declared sets, parameters, and variables
- Source: built during parse-time via declare.c into symtable.c
- Shape: one entry per name with type, attributes, and declared domain/elements
- Used by: conformance checks, domain derivation, code generation

2) A linked list of equations, each with an AST
- Source: constructed in parse.y via `neweqn(...)` implemented in eqns.c
- Shape: Equation records (name/label/qualifiers/attributes/AST) + per-node context
- Used by: semantic checks (undeclared, domains, conformability), pretty-print, codegen

Below are the key C structures and how grammar productions map to them.

## Core data types

### Node (AST node) — nodes.h, nodes.c
- Enum Nodetype:
  - Literals/identifiers: `nam`, `num`
  - Lists/connectors: `lst` (subscript list holder), `dom` (the “#” domain extension)
  - Operators: `add`, `sub`, `mul`, `dvd`, `pow`, `neg`
  - Functions: `log`, `exp`
  - Time shifts: `lag`, `led` (lead)
  - Aggregators: `sum`, `prd`
  - Set ops used in declarations: `sad` (set-add union), `ssu` (set-sub subtract), `equ` (used only to make the node “lhs = rhs”)
- Struct Node:
  - str: operator/name/label text (char*)
  - type: Nodetype
  - l, r: left/right children
  - domain: List* (derived later; not part of raw parse)
  - undec: int flag set if this node or below contains undeclared identifiers
  - lhs: int flag set on nodes when traversed in LHS context
  - dt: int relative time offset (computed: 0 current, positive lead, negative lag)

Creation:
- `newnode(kind, "symbol-or-op", left, right)` allocates a Node and sets defaults.

Important: The AST uses a conventional binary tree. Lists in grammar are represented as right-chains of `nam/num` nodes, optionally wrapped by a single `lst` node when a variable has parenthesized subscripts.

### String lists — lists.h
- Item { str, next }, List { n, first, sort } with helpers: `newlist`, `addlist`, `catlist`, `duplist`, `intersect`, `slprint`, etc.
- Used for:
  - Symbol table values (elements for sets, declared domains for par/var, attributes)
  - Equation qualifiers and attributes
  - Derived domains (Node->domain)
  - Usage tracking (equation number lists)

Note: The “list” nonterminal in the grammar is not a `List*`; it produces a chain of `Node` values (`nam/num`) connected via the `r` pointer. Code later translates those to `List*` where needed.

### Symbols (declarations) — symtable.h, symtable.c
- Types: `set`, `par`, `var` (plus `und` internal state)
- Symbol fields:
  - str (name), type, desc (label), value (List*)
  - attr (List*)
  - size cache, used flag, lists of equation numbers for LHS/RHS use
- Creation:
  - `declare()` and `decset()` in declare.c call `symdeclare(...)`
  - For `var`, if target requires explicit time and no time/first/last is in its declared domain, `"time"` is auto-appended
- Value meaning:
  - For a set: `value` is the set’s ordered elements
  - For a par/var: `value` is the declared domain (list of set names in declared order)

### Equations — eqns.h, eqns.c
Each equation is an `Equation` struct (private in eqns.c), with:
- n: equation number
- name: optional equation name
- label: optional descriptive string
- qual: Node* for the raw qualifier list (from grammar)
- qsets: List* of qualifiers (strings) extracted from `qual`
- attr: List* of attributes
- eq: Node* root of AST for “lhs = rhs” (the `equ` node with left/right)
- lhs, rhs: Node* direct pointers to LHS and RHS for convenience
- domain: List* (derived overall equation domain)
- count: number of scalar equations generated (product of set sizes in domain)
- lvalue: bool-like
- min_dt, max_dt: relative time range from context (computed)
- timeok: whether compatible with target time handling (computed)
- next: linked list

Creation and traversal:
- Built via `neweqn(qual, lhs, rhs, attr, name, label)`
- Iterate via `firsteqn()` / `nexteqn(cur)`
- Accessors: `getnode`, `getlhs`, `getrhs`, `eqnlabel`, `eqncount`, `eqnumber`, `iseqnattr`, `islvalue`, `hasundec`, `istimeok`

## How grammar maps to nodes

Reference: parse.y

- Expressions build binary operator nodes with symbols in `str`:
  - `expr '+' expr` → `newnode(add, "+", l, r)`
  - `expr '^' expr` → `newnode(pow, "^", l, r)`
  - `'-' expr` → `newnode(neg, "-", 0, r)`
- Functions:
  - `LOG(expr)` → `newnode(log, "log", 0, expr)`
  - `EXP(expr)` → `newnode(exp, "exp", 0, expr)`
- Aggregators:
  - `SUM(NAME, expr)` → `newnode(sum, "sum", setNameNode, expr)`
  - `PROD(NAME, expr)` → `newnode(prd, "prod", setNameNode, expr)`
- Time shifting:
  - `LAG(var_or_lag)` → `newnode(lag, "lag", 0, inner)`
  - `LEAD/NEXT(var_or_lead)` → `newnode(led, "lead", 0, inner)`
- Variables and subscripts:
  - `NAME` alone → the identifier node (`nam`)
  - `NAME '(' list ')'` → the name node, with `name->r = newnode(lst, "lst", 0, listHead)`
  - `NAME '#' NAME` → `newnode(dom, "#", nameNode, setOrAliasNameNode)` (domain extension)
  - `NAME '(' list ')' '#' NAME` → both pieces combined: `dom` as above and attach `lst` to the `NAME` via `name->r = newnode(lst, "lst", 0, listHead)`
- Equation assembly:
  - All equation productions culminate in a call to `neweqn(...)`, which constructs an `equ` AST node “=” and stores `lhs` and `rhs` explicitly.

Notes:
- FIRST, LAST, TIME tokens become `nam` nodes with corresponding strings, e.g., `"first"`, `"last"`, `"time"`.
- Grammar “list” is a right-chained sequence of `nam`/`num` nodes. For variable parentheses, a single `lst` node wraps that chain on the variable’s `r` pointer.
- Grammar `attr` and `qual` are node chains; `neweqn` flattens them into `List*` of strings.

## When and how semantic info is attached

The parser builds the raw nodes; later passes annotate them:

1) Building per-node context — `build_context()` in eqns.c
- Walks each equation via `eqcontext(eq, eq->eq, lhs=0, dt=0)`, setting:
  - `node->lhs` to mark LHS context
  - `node->dt` to record relative time offsets (through nested `lag`/`led`)
- Accumulates equation-level `min_dt`, `max_dt`, figures explicit/implicit time subset qualifiers, and sets `eq->timeok`.

2) Checking and marking undeclared names — `check_equations()` → `findundeclared(...)`
- Recursively traverses AST, looks up symbols
- Marks `node->undec=1` up the tree if a name is undeclared
- Records symbol usage (equation numbers in `leqns` for LHS and `reqns` for RHS)

3) Building domains (conformability) — `build_domain(qualSets, node)` in eqns.c
- For `nam`:
  - Fetch declared domain from the symbol table (ordered!)
  - Refine by equation qualifiers and any explicit subscripts `name(sets)`
  - Set `node->domain` to the refined ordered list
- For `dom` (name#aliasSet): extend left’s domain with the qualifier alias
- For `sum/prd(set, expr)`:
  - Compute domain of inner `expr`, detect which dimension matches the `set`:
    - Exact match: remove that set from inner domain
    - Unique subset match: add set to qualifiers, rerun build for inner, then remove
    - Ambiguity or no match: error
  - Resulting domain attached to the `sum/prd` node
- For unary ops (`neg`, `log`, `exp`, `lag`, `led`): copy right’s domain
- For binary ops (`add`, `sub`, `mul`, `dvd`, `pow`, and `equ`):
  - Compute both domains then call `conform(node)` to:
    - Apply set alias rules (e.g., `regions` vs `from`/`to`)
    - Separate singletons (size-1) and time dimensions
    - Validate identical net domains or unambiguous promotion; produce result domain
    - For `equ`, domains must match exactly
- Equation overall:
  - After `build_domain(eq->qsets, eq->eq)`, `eq->domain` is set to the AST root’s domain
  - `eq->count` is the product of sizes across `eq->lhs->domain` if valid

## Putting it together: The “program state” after parsing

- Symbol table:
  - sets: name → elements (List of strings), attributes, description
  - parameters: name → declared domain sets (List of set names), attrs, description
  - variables: name → declared domain sets (+ possibly "time"), attrs, description
  - usage: per-symbol LHS/RHS equation number lists
- Equations (linked list):
  - For each equation: number, name, label, qualifier set names, attributes
  - AST (`equ` node, with `lhs` and `rhs`)
  - Derived fields: min/max dt, timeok, domain, count
  - Each AST node has flags: `lhs`, `dt`, `undec`, and a computed `domain`

This is the data structure you want to reproduce in Python.

## Suggested Python mirror (dataclasses)

This mirrors the C shape without backend/output-specific code:

```python
from dataclasses import dataclass, field
from enum import Enum, auto
from typing import Optional, List as TList, Dict

class NodeType(Enum):
    NUL = auto()
    NAM = auto()
    NUM = auto()
    LST = auto()
    DOM = auto()
    ADD = auto()
    SUB = auto()
    MUL = auto()
    DVD = auto()
    POW = auto()
    LOG = auto()
    EXP = auto()
    NEG = auto()
    LAG = auto()
    LED = auto()
    SUM = auto()
    PRD = auto()
    SAD = auto()
    SSU = auto()
    EQU = auto()

@dataclass
class AstNode:
    type: NodeType
    text: str
    l: Optional["AstNode"] = None
    r: Optional["AstNode"] = None
    # annotations filled post-parse:
    domain: TList[str] = field(default_factory=list)  # derived conformability domain
    undec: bool = False
    lhs: bool = False
    dt: int = 0  # relative time offset

@dataclass
class Equation:
    number: int
    name: Optional[str] = None
    label: Optional[str] = None
    qualifiers: TList[str] = field(default_factory=list)  # qsets
    attributes: TList[str] = field(default_factory=list)
    root: AstNode = None                     # 'equ' node with l=lhs, r=rhs
    lhs: AstNode = None
    rhs: AstNode = None
    domain: TList[str] = field(default_factory=list)      # eq-level domain
    count: int = 0
    min_dt: int = 0
    max_dt: int = 0
    timeok: bool = True

class SymbolType(Enum):
    SET = "set"
    PAR = "par"
    VAR = "var"

@dataclass
class Symbol:
    name: str
    type: SymbolType
    desc: str = ""
    value: TList[str] = field(default_factory=list)       # SET: elements; PAR/VAR: declared domain sets
    attributes: TList[str] = field(default_factory=list)
    size: Optional[int] = None
    used: bool = False
    lhs_eqns: TList[int] = field(default_factory=list)
    rhs_eqns: TList[int] = field(default_factory=list)

@dataclass
class Program:
    symbols: Dict[str, Symbol] = field(default_factory=dict)
    equations: TList[Equation] = field(default_factory=list)
    # optional: set relations (subset/aliases) if you port sets.c
```

Key conventions to follow:
- Variable subscript lists: mirror the C AST convention. If you keep it identical, a variable reference with parentheses is a `NAM` node whose `.r` is a `LST` node whose `.r` is a right-chained list of `NAM`/`NUM` nodes. Domain extension `#` is a `DOM` node with left=variable node and right=set name node.
- Qualifiers/attributes from equation headers are flattened to string lists, not AST nodes.
- After parsing, run semantic passes to fill `undec`, `lhs`, `dt`, and `domain` like `build_context` and `build_domain`.

## Small example

Input:
- Declarations
  - SET regions (US,EU)
  - PARAMETER a(regions)
  - VARIABLE x(regions)
- Equation
  - x = a + 1;

AST for equation:
- root: EQU("=")
  - l: NAM("x")
  - r: ADD("+")
    - l: NAM("a")
    - r: NUM("1")

After domain build:
- x.domain = ["regions"]
- a.domain = ["regions"]
- (1).domain = []
- (a + 1).domain = ["regions"]
- (x = (a + 1)).domain = ["regions"]
- count = |regions|

## Traversal patterns you’ll replicate

- Enumerate equations: in C it’s `for (e = firsteqn(); e; e = nexteqn(e))`. In Python, iterate `program.equations`.
- For pretty printing (spprint): do a precedence-aware AST print or reuse the same simple rules; or build string from the `AstNode`.
- For conformance: port `build_domain` and `conform` logic verbatim (ordering matters; symbols’ declared domains are ordered).
- For time handling: port `build_context` (to set `lhs`, `dt`, `min_dt`, `max_dt`, `timeok`) and the time-qualifier adjustments.

## Subtleties to keep in mind

- The “list” in grammar is a chain of AST nodes (not a `List*`). It’s converted to string lists in `declare()` and `neweqn()`, and for variable subscripts it’s wrapped by a `lst` node on the variable’s `.r`.
- For `sum`/`prod`, the left child is the index set name as a `nam` node; you’ll need set/subset logic (from `sets.c`) to resolve exact vs subset matches.
- Set aliases (e.g., `from`, `to` as aliases of `regions`) are used in `conform` to match dimensions unambiguously. You’ll want to port alias/subset registries to preserve this behavior.
- Variable domains are ordered per declaration; keep this order when computing `nam` domains for symbol references.

## Quick mapping checklist (C → Python)

- Node.type: `Nodetype` → `NodeType`
- Node.str: operator/name string → `AstNode.text`
- Node.l/r: same
- Node.domain: `List*` of strings → `List[str]`
- Node.flags: undec/lhs/dt → same
- Equation list: linked list → Python list
- Symbol table: linked list keyed by name → dict keyed by name
- Lists: `List*` → Python `List[str]` (use Python list ops instead of custom)

If you’d like, I can scaffold the Python dataclasses in your repo and port the domain/conformability pass next, or generate a tiny parser harness to produce the AST shape from a simplified tokenizer.