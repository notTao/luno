# Luno Type System Specification

**Document:** Luno Type System Specification  
**Version:** 0.1.0-draft  
**Language:** Luno  
**Status:** Initial Design

---

## 1. Introduction

The Luno Type System defines how values are represented, validated, stored, and manipulated throughout a program.

Luno uses a statically typed system with optional type inference.

The primary objectives are:

- Compile-time type safety.
- Predictable behavior.
- Efficient native representations.
- Explicit conversions.
- Generic programming.
- Interoperability with external systems.
- Extensibility without compromising the core type system.

The compiler must validate type compatibility before generating executable output.

## 2. Type System Philosophy

Luno follows these principles:

1. Types are checked at compile time whenever possible.
2. Type inference reduces unnecessary annotations.
3. Implicit conversions must not silently lose information.
4. Mutable and immutable bindings are treated separately from the underlying type.
5. External data and unsafe operations must respect explicit interoperability boundaries.
6. Generic types must preserve type information.
7. Optional values and recoverable errors must have explicit representations.

## 3. Primitive Types

### 3.1 Boolean

The `bool` type represents logical values.

Values:

```luno
llet enabled bool = ltrue
llet disabled bool = lfalse
```

Boolean values cannot be implicitly converted to numeric types.

### 3.2 Signed Integers

| Type | Size | Range |
|---|---:|---|
| `i8` | 8 bits | -128 to 127 |
| `i16` | 16 bits | -32,768 to 32,767 |
| `i32` | 32 bits | -2³¹ to 2³¹-1 |
| `i64` | 64 bits | -2⁶³ to 2⁶³-1 |

### 3.3 Unsigned Integers

| Type | Size | Range |
|---|---:|---|
| `u8` | 8 bits | 0 to 255 |
| `u16` | 16 bits | 0 to 65,535 |
| `u32` | 32 bits | 0 to 2³²-1 |
| `u64` | 64 bits | 0 to 2⁶⁴-1 |

Unsigned types cannot represent negative values.

### 3.4 Standard Integer Types

The following aliases are provided:

- `int` = `i64`
- `uint` = `u64`

These aliases have fixed widths in Luno 0.1 to ensure consistent behavior across supported platforms.

### 3.5 Floating-Point Types

| Type | Size | Description |
|---|---:|---|
| `f32` | 32 bits | Single precision |
| `f64` | 64 bits | Double precision |

The `float` alias represents `f64`.

Floating-point behavior follows the IEEE 754 standard where applicable.

### 3.6 Character

The `char` type represents one Unicode scalar value.

```luno
llet initial char = 'L'
```

A character is not equivalent to a single UTF-8 byte.

### 3.7 String

The `string` type represents UTF-8 encoded text.

```luno
llet language string = "Luno"
```

Strings are valid UTF-8 sequences.

String indexing and slicing must account for Unicode character boundaries. Direct byte access must be explicitly distinguished from character access.

### 3.8 Void

The `void` type represents the absence of a return value.

```luno
lnf display() -> void
    lprint("Hello")
lend
```

### 3.9 Never

The `never` type represents expressions that cannot complete normally.

It is used for operations such as unconditional termination or functions that never return.

```luno
lnf terminate() -> never
    lpanic("Fatal error")
lend
```

The `never` type is compatible with expected return types in diverging control-flow branches.

## 4. Type Inference

The compiler may infer a variable's type from its initializer.

```luno
llet age = 22
llet name = "Luno"
llet enabled = ltrue
```

Equivalent explicit declarations:

```luno
llet age int = 22
llet name string = "Luno"
llet enabled bool = ltrue
```

Inference must produce one unambiguous type.

If the compiler cannot determine a valid type, it must request an explicit annotation or report a diagnostic.

## 5. Numeric Literal Inference

Integer literals use `i64` as their default type when no contextual type is available.

Floating-point literals use `f64` by default.

Contextual typing may determine a different valid numeric type.

```luno
llet small i8 = 100
llet large i64 = 500000
llet decimal f32 = 3.14
```

A literal that cannot fit in its explicitly requested type must produce a compile-time diagnostic.

## 6. Type Compatibility and Conversions

### 6.1 Implicit Conversions

Implicit conversions are permitted only when they are guaranteed to preserve the represented value.

Examples include:

- `i8` to `i16`.
- `i16` to `i32`.
- `i32` to `i64`.
- `u8` to `u16`.
- `u16` to `u32`.
- `u32` to `u64`.
- `f32` to `f64`.

Conversions between signed and unsigned integers require range-aware rules.

A conversion must not be considered safe merely because the destination type has a larger bit width.

### 6.2 Explicit Conversions

Potentially lossy conversions require explicit syntax.

```luno
llet number i64 = 100
llet smaller i8 = number as i8
```

The `as` operator requests an explicit conversion.

The compiler must define the behavior of invalid or out-of-range conversions. They must never silently produce an unspecified result.

### 6.3 Boolean Conversions

Boolean values cannot be used as integers.

Numbers cannot automatically become booleans.

Conditions must evaluate to `bool`.

## 7. Compound Types

### 7.1 Arrays

Luno supports fixed-size and dynamic arrays.

Fixed-size arrays:

```luno
llet values [int; 5]
```

Dynamic arrays:

```luno
llet values Array<int>
```

Arrays contain elements of a consistent type.

Indexing must validate access according to the language's memory safety rules.

### 7.2 Tuples

Tuples group multiple values with potentially different types.

```luno
llet user = ("David", 22, ltrue)
```

Tuple members have positional types.

### 7.3 Structures

Structures define named collections of fields.

```luno
lstruct User
    name string
    age int
lend
```

Each field has a declared type.

Structure initialization must satisfy field requirements.

### 7.4 Enumerations

Enumerations define a finite collection of named variants.

```luno
lenum Status
    Pending
    Active
    Completed
lend
```

Enumeration values are distinct typed variants.

### 7.5 Type Aliases

Aliases provide alternative names for existing types.

```luno
ltype UserId = u64
```

A type alias does not create a new independent type identity.

Nominal newtypes may be introduced separately.

## 8. Generic Types

Generics allow reusable definitions that work with multiple types.

Example:

```luno
lstruct Container<T>
    value T
lend
```

Generic functions:

```luno
lnf identity<T>(value T) -> T
    lreturn value
lend
```

The compiler must validate generic arguments and constraints.

The initial implementation may use compile-time monomorphization, generating specialized implementations for concrete type arguments.

## 9. Optional Types

Optional types represent values that may or may not exist.

The generic type `Option<T>` is used for this purpose.

Conceptual example:

```luno
lnf find_user(id int) -> Option<User>
    # Implementation
lend
```

An optional value must be explicitly checked or unwrapped before being used as a concrete value.

The language will provide pattern matching and dedicated optional-value operations.

`lnull` represents the absence of an optional value where context permits it.

## 10. Result Types

`Result<T, E>` represents an operation that may succeed or fail.

- `T` represents the successful value.
- `E` represents the error value.

Example:

```luno
lnf divide(a float, b float) -> Result<float, MathError>
    lif b == 0.0
        lreturn Error(MathError.DivisionByZero)
    lend

    lreturn Ok(a / b)
lend
```

The exact construction and pattern-matching syntax for result variants will be standardized in the runtime and error specification.

## 11. Function Types

Functions have parameter and return types.

Conceptual function type:

```luno
fn(int, int) -> int
```

Functions may be passed as values when their types are compatible.

Function pointers, closures, and captured environments will be defined in the function and memory specifications.

## 12. Mutability and Types

Mutability is a property of a binding or access path, not a separate primitive type.

Immutable binding:

```luno
llet score = 100
```

Mutable binding:

```luno
lmut score = 100
score = 150
```

The compiler must distinguish reassignment permissions from mutation of referenced data.

The exact rules for references and mutable borrowing belong to the Memory Model Specification.

## 13. Type Equality

Type compatibility and equality must be defined consistently.

Primitive types have well-defined identities.

Structures and enumerations use nominal type identity: two separately declared structures are not automatically interchangeable merely because they have identical fields.

Type aliases refer to the identity of their underlying types.

## 14. Operator Type Rules

Operators must validate their operand types.

Examples:

- Arithmetic operators require compatible numeric operands.
- Logical operators require boolean operands.
- Comparison operators require compatible comparable operands.
- Bitwise operators require supported integer operands.
- Assignment requires a compatible destination type.

Operator overloading is not part of the initial core specification.

## 15. Generic Constraints

Generic parameters may declare constraints to restrict valid type arguments.

The exact constraint syntax will be introduced in a later specification revision.

The type system must support future capabilities such as:

- Numeric constraints.
- Equality constraints.
- Ordering constraints.
- Trait or interface constraints.
- Associated types.

## 16. Refinement and Constrained Types

Luno is intended to explore constrained types that express additional requirements over an existing type.

Proposed concept:

```luno
ltype UserAge = int where value >= 0 and value <= 150
```

This feature is experimental and is not part of the mandatory Luno 0.1 implementation.

Its future design must consider validation, runtime cost, compile-time evaluation, and interoperability.

## 17. Type Inference and Ambiguity

The compiler must reject ambiguous expressions when no valid type can be inferred.

It must not arbitrarily choose a type when doing so could change program behavior.

Explicit annotations provide a deterministic way to resolve ambiguity.

## 18. Runtime Representation

Primitive types must have predictable representations.

The compiler must preserve defined widths and alignment requirements.

Compound types may include padding according to their target ABI and layout rules.

External representations must be explicitly controlled through the FFI system.

## 19. Diagnostics

The compiler must provide useful type diagnostics.

Examples:

- Incompatible types.
- Invalid conversion.
- Numeric overflow in compile-time expressions.
- Invalid generic arguments.
- Missing type information.
- Invalid field access.
- Invalid operator operands.
- Invalid optional-value access.

Diagnostics should identify the source location and, when possible, suggest a correction.

## 20. Specification Status

| Feature | Status |
|---|---|
| Static typing | Designed |
| Type inference | Designed |
| Primitive types | Designed |
| Integer widths | Designed |
| Floating-point types | Designed |
| String representation | Designed |
| Explicit conversions | Designed |
| Arrays | Designed |
| Tuples | Designed |
| Structs and enums | Designed |
| Generics | Designed |
| Optional types | Designed |
| Result types | Designed |
| Function types | Initial design |
| Refinement types | Experimental |
| Type checker | Not implemented |

## 21. Future Development

Future revisions may introduce:

- Traits and interfaces.
- Associated types.
- Advanced generic constraints.
- Compile-time type evaluation.
- Newtype declarations.
- Refinement type validation.
- More expressive function types.
- Improved inference algorithms.

These additions must preserve predictable type behavior and compatibility with the language's native compilation model.

---

**End of Luno Type System Specification — Draft 0.1.0**
