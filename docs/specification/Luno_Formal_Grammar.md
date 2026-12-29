# Luno Native Syntax (LNS)
## Formal Grammar Specification

**Document:** Luno Formal Grammar Specification  
**Version:** 0.1.0-draft  
**Language:** Luno  
**Syntax System:** LNS — Luno Native Syntax  
**Status:** Initial Design

---

## 1. Introduction

Luno Native Syntax (LNS) is the official syntax system of the Luno programming language.

It is designed to provide readable, structured, and expressive source code without relying on traditional brace-delimited blocks or mandatory semicolons.

The syntax uses dedicated keywords to identify declarations, statements, and control-flow structures.

The `lend` keyword terminates block structures.

## 2. General Syntax Rules

The following rules apply to Luno source files:

- Curly braces are not required to delimit blocks.
- Semicolons are not used as statement terminators.
- Newlines separate statements.
- Indentation is recommended but is not semantically required.
- Parentheses may group expressions across multiple lines.
- Every block must be terminated by its corresponding closing keyword.
- Whitespace outside literals is generally insignificant.

Example:

```luno
lnf main()
    llet name = "Luno"
    lprint(name)
lend
```

## 3. Comments

Luno supports two comment styles.

### 3.1 Single-line comments

The `#` symbol begins a single-line comment.

```luno
# This is a Luno comment
llet version = 1
```

### 3.2 Multiline comments

The `/*` and `*/` delimiters define multiline comments.

```luno
/*
    This comment
    spans multiple lines.
*/
llet active = true
```

Comments are ignored by the compiler during normal compilation.

## 4. Identifiers

Identifiers represent variables, functions, modules, types, and other named declarations.

Rules:

- Identifiers must begin with a letter or underscore.
- Subsequent characters may contain letters, digits, or underscores.
- Identifiers are case-sensitive.
- Reserved keywords cannot be used as identifiers unless a future escaping mechanism explicitly permits it.

Examples:

Valid:

```luno
name
user_name
_private
value2
calculate_total
```

Invalid:

```luno
2value
user-name
my variable
```

## 5. Reserved Keywords

The initial reserved keyword set is:

| Keyword | Purpose |
|---|---|
| `lnf` | Function declaration |
| `llet` | Immutable variable |
| `lmut` | Mutable variable |
| `lconst` | Constant declaration |
| `lreturn` | Return from function |
| `lif` | Conditional |
| `lelse` | Alternative conditional branch |
| `lwhile` | While loop |
| `lfor` | For loop |
| `lin` | Iteration separator |
| `lbreak` | Exit loop |
| `lcontinue` | Continue loop |
| `luse` | Import module |
| `lextern` | External declaration |
| `lstruct` | Structure declaration |
| `lenum` | Enumeration declaration |
| `ltype` | Type alias |
| `lmatch` | Pattern matching |
| `lcase` | Match branch |
| `lprint` | Standard output |
| `lend` | End block |
| `las` | Import or type alias modifier |
| `ltrue` | Boolean true |
| `lfalse` | Boolean false |
| `lnull` | Null value |

The keyword `luno` is reserved as an extended syntax prefix only when followed by a recognized extended keyword.

## 6. Extended Keyword Aliases

Luno supports extended keyword forms as aliases for compact syntax.

Examples:

| Compact syntax | Extended syntax |
|---|---|
| `lnf` | `luno function` |
| `llet` | `luno let` |
| `lmut` | `luno mutable` |
| `lconst` | `luno constant` |
| `lreturn` | `luno return` |
| `lif` | `luno if` |
| `lelse` | `luno else` |
| `lwhile` | `luno while` |
| `lfor` | `luno for` |
| `luse` | `luno use` |
| `lextern` | `luno extern` |
| `lstruct` | `luno struct` |
| `lenum` | `luno enum` |
| `lend` | `luno end` |

Both forms produce identical compiler tokens and semantics.

Compact syntax is the official formatting convention.

## 7. Literals

### 7.1 Integer literals

```luno
llet decimal = 100
llet negative = -25
llet hexadecimal = 0xFF
llet binary = 0b1010
llet octal = 0o17
```

### 7.2 Floating-point literals

```luno
llet price = 19.99
llet scientific = 1.5e6
```

### 7.3 Boolean literals

```luno
llet enabled = ltrue
llet disabled = lfalse
```

### 7.4 String literals

Strings use double quotation marks.

```luno
llet name = "Luno"
```

Escape sequences include:

- `\n`
- `\t`
- `\r`
- `\\`
- `\"`
- `\0`

String interpolation uses `{expression}`:

```luno
llet name = "Luno"
lprint("Welcome to {name}")
```

### 7.5 Character literals

Character literals use single quotation marks.

```luno
llet letter = 'A'
```

A character represents one Unicode scalar value.

## 8. Type Annotations

Types may be explicitly declared.

```luno
llet age int = 22
llet price float = 19.99
llet active bool = ltrue
```

Type inference is supported:

```luno
llet age = 22
llet name = "Luno"
```

Generic and compound types use angle brackets and brackets where appropriate.

Examples:

```luno
llet values Array<int>
llet result Result<int, Error>
llet names [string]
```

Exact type semantics are defined in the Type System Specification.

## 9. Variable Declarations

### 9.1 Immutable variables

```luno
llet name = "Luno"
```

An immutable variable cannot be reassigned after initialization.

### 9.2 Mutable variables

```luno
lmut counter = 0
counter = counter + 1
```

Mutable variables permit reassignment.

### 9.3 Constants

```luno
lconst MAX_USERS int = 100
```

Constants represent compile-time constant values.

## 10. Functions

Functions are declared using `lnf`.

```luno
lnf add(a int, b int) -> int
    lreturn a + b
lend
```

Functions may omit an explicit return type when the compiler can infer it unambiguously.

```luno
lnf multiply(a int, b int)
    lreturn a * b
lend
```

Functions without return values use `void`.

```luno
lnf greet(name string) -> void
    lprint("Hello {name}")
lend
```

## 11. Conditional Statements

```luno
lif age >= 18
    lprint("Adult")
lelse
    lprint("Minor")
lend
```

Multiple branches are supported:

```luno
lif score >= 90
    lprint("Excellent")
lelse lif score >= 70
    lprint("Good")
lelse
    lprint("Needs improvement")
lend
```

## 12. Loops

### 12.1 While

```luno
lmut counter = 0

lwhile counter < 5
    lprint(counter)
    counter = counter + 1
lend
```

### 12.2 For

```luno
lfor value lin values
    lprint(value)
lend
```

### 12.3 Loop control

```luno
lbreak
lcontinue
```

These statements are only valid inside appropriate loop contexts.

## 13. Structures

```luno
lstruct User
    name string
    age int
lend
```

Instances:

```luno
llet user = User(
    name = "David",
    age = 22
)
```

## 14. Enumerations

```luno
lenum Status
    Pending
    Active
    Completed
lend
```

Enumeration variants may be used as typed values.

## 15. Pattern Matching

```luno
lmatch status
    lcase Pending
        lprint("Waiting")
    lcase Active
        lprint("Running")
    lcase Completed
        lprint("Finished")
lend
```

The compiler will validate pattern coverage according to the type system.

## 16. Modules and Imports

Modules are imported using `luse`.

```luno
luse math
luse graphics
```

Aliases:

```luno
luse graphics las gfx
```

The module system will define visibility, resolution, and dependency rules in a later specification.

## 17. External Declarations

External libraries are declared using `lextern`.

Proposed syntax:

```luno
lextern c "raylib"
    lfn InitWindow(width int, height int, title string)
lend
```

External declarations describe symbols provided by another library.

ABI compatibility, pointers, callbacks, ownership, and external data layouts are defined in the FFI Specification.

## 18. Operators

### Arithmetic

`+`, `-`, `*`, `/`, `%`

### Comparison

`==`, `!=`, `<`, `>`, `<=`, `>=`

### Logical

`land`, `lor`, `lnot`

### Assignment

`=`, `+=`, `-=`, `*=`, `/=`

### Bitwise

`&`, `|`, `^`, `~`, `<<`, `>>`

### Other

- `->` — Return type declaration.
- `.` — Member access.
- `?` — Error propagation.
- `..` — Range construction.
- `..=` — Inclusive range construction.
- `&` — Reference operator in type and expression contexts.

## 19. Operator Precedence

From highest to lowest:

| Level | Operators |
|---|---|
| 1 | Function calls, member access, indexing |
| 2 | Unary `-`, `+`, `lnot`, `~`, `&` |
| 3 | `*`, `/`, `%` |
| 4 | `+`, `-` |
| 5 | `<<`, `>>` |
| 6 | `..`, `..=` |
| 7 | `<`, `>`, `<=`, `>=` |
| 8 | `==`, `!=` |
| 9 | `&` |
| 10 | `^` |
| 11 | `|` |
| 12 | `land` |
| 13 | `lor` |
| 14 | `?` |
| 15 | `=`, `+=`, `-=`, `*=`, `/=` |

Assignment operators are right-associative. Other binary operators are left-associative unless specified otherwise.

## 20. Formal Grammar (EBNF)

The following grammar defines the initial structural syntax.

```ebnf
program          = { declaration | statement } ;

declaration      = function_decl
                 | struct_decl
                 | enum_decl
                 | type_decl
                 | external_decl ;

function_decl    = "lnf", identifier, parameters,
                   [ "->", type ], block ;

parameters       = "(", [ parameter, { ",", parameter } ], ")" ;

parameter        = identifier, type_annotation ;

type_annotation  = identifier, type ;

struct_decl      = "lstruct", identifier, block ;

enum_decl        = "lenum", identifier, block ;

type_decl        = "ltype", identifier, "=", type ;

external_decl    = "lextern", identifier, string, block ;

block            = { declaration | statement }, "lend" ;

statement        = variable_decl
                 | constant_decl
                 | return_stmt
                 | conditional
                 | while_loop
                 | for_loop
                 | match_stmt
                 | import_stmt
                 | expression ;

variable_decl    = ( "llet" | "lmut" ),
                   identifier, [ type_annotation ],
                   "=", expression ;

constant_decl    = "lconst", identifier,
                   [ type_annotation ], "=", expression ;

return_stmt      = "lreturn", [ expression ] ;

conditional      = "lif", expression, block,
                   [ "lelse", ( conditional | block ) ] ;

while_loop       = "lwhile", expression, block ;

for_loop         = "lfor", identifier, "lin",
                   expression, block ;

match_stmt       = "lmatch", expression,
                   { match_case }, "lend" ;

match_case       = "lcase", pattern, block ;

import_stmt      = "luse", identifier,
                   [ "las", identifier ] ;

expression       = assignment ;

assignment       = logical_expression,
                   [ assignment_operator, assignment ] ;

logical_expression = comparison,
                     { logical_operator, comparison } ;

comparison       = additive,
                   { comparison_operator, additive } ;

additive         = multiplicative,
                   { ( "+" | "-" ), multiplicative } ;

multiplicative   = unary,
                   { ( "*" | "/" | "%" ), unary } ;

unary            = [ "-" | "+" | "lnot" | "~" | "&" ], primary ;

primary          = literal
                 | identifier
                 | function_call
                 | member_access
                 | parenthesized_expression ;

function_call    = identifier, arguments ;

arguments        = "(", [ expression, { ",", expression } ], ")" ;

member_access    = primary, ".", identifier ;

parenthesized_expression = "(", expression, ")" ;

type             = identifier
                 | identifier, "<", type,
                   { ",", type }, ">"
                 | "[", type, "]"
                 | "&", type ;

literal          = integer
                 | float
                 | string
                 | character
                 | "ltrue"
                 | "lfalse"
                 | "lnull" ;
```

This grammar is an initial structural definition. The lexer, parser, semantic analyzer, and type checker will progressively refine it.

## 21. Newline and Expression Continuation Rules

Newlines terminate ordinary statements.

Expressions may continue across lines when enclosed in parentheses.

Valid:

```luno
llet total = calculate(
    price,
    quantity,
    discount
)
```

A newline does not automatically terminate an expression inside an open parenthesized construct.

## 22. Nested Blocks

Nested control-flow blocks are supported.

```luno
lif active
    lwhile counter < 10
        counter = counter + 1
    lend
lelse
    lprint("Inactive")
lend
```

Each block must be terminated explicitly.

## 23. Invalid Syntax Examples

Missing block termination:

```luno
lnf main()
    lprint("Hello")
```

Invalid identifier:

```luno
llet 2name = "Luno"
```

Missing expression:

```luno
llet value =
```

Invalid function declaration:

```luno
lnf calculate(a int
    lreturn a
lend
```

These examples must produce compiler diagnostics rather than silently accepting malformed syntax.

## 24. Compiler Responsibilities

The lexer must:

- Recognize identifiers, literals, operators, and keywords.
- Recognize comments.
- Normalize extended keyword aliases.
- Preserve source locations for diagnostics.

The parser must:

- Validate grammar.
- Construct the Abstract Syntax Tree (AST).
- Detect malformed block structures.
- Report syntax errors.

The semantic analyzer must:

- Validate declarations.
- Check scopes.
- Validate types.
- Detect invalid control-flow operations.

## 25. Specification Status

| Feature | Status |
|---|---|
| Basic syntax | Designed |
| Comments | Designed |
| Identifiers | Designed |
| Keyword aliases | Designed |
| Variables | Designed |
| Functions | Designed |
| Control flow | Designed |
| Structures and enums | Designed |
| Pattern matching | Designed |
| Operators | Designed |
| Formal grammar | Initial draft |
| Lexer implementation | Not implemented |
| Parser implementation | Not implemented |
| Semantic validation | Not implemented |

## 26. Future Considerations

The following features are reserved for future specification work:

- Lambdas and closures.
- Advanced generic constraints.
- Destructuring.
- Attributes and annotations.
- Compile-time evaluation.
- Macros or metaprogramming.
- Async and concurrency syntax.
- Advanced pattern matching.

These features must be introduced without compromising the core language design.

---

**End of Luno Formal Grammar Specification — Draft 0.1.0**
