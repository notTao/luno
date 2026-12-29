# Luno Memory Model Specification

**Document:** Luno Memory Model Specification  
**Version:** 0.1.0-draft  
**Language:** Luno  
**Status:** Initial Design

## 1. Introduction

The Luno Memory Model defines how programs allocate, access, share, and release memory.

Its primary objective is to provide predictable resource management while maintaining native performance and interoperability.

Luno adopts a hybrid memory management model combining:

- Ownership.
- References and borrowing.
- Deterministic resource cleanup.
- Automatic storage management.
- Explicit allocation when required.
- Controlled access to external memory.

The model must support both safe application development and low-level native programming.

## 2. Design Principles

The memory model follows these principles:

1. Memory ownership must be explicit and predictable.
2. Resources should be released deterministically.
3. References must not outlive the data they reference.
4. Mutable access must follow controlled rules.
5. External memory must have clearly defined ownership boundaries.
6. Manual memory management must remain available for advanced use cases.
7. Safe code must not require unnecessary manual allocation.
8. The compiler should detect memory violations before execution whenever possible.

## 3. Memory Regions

Luno distinguishes between different memory regions.

### 3.1 Stack

The stack stores local values and execution-related data.

Typical contents include:

- Local primitive variables.
- Function parameters.
- Return information.
- Temporary values.

Stack allocation is generally automatic.

Example:

```luno
lnf calculate() -> int
    llet value = 100
    lreturn value
lend
```

Local stack values are managed according to their scope and lifetime.

### 3.2 Heap

The heap provides dynamically allocated memory.

It is used for objects and data whose size or lifetime requires dynamic storage.

Examples include:

- Dynamic arrays.
- Strings.
- Complex structures.
- Dynamically allocated resources.

Heap allocation must follow ownership and resource management rules.

## 4. Ownership

Ownership determines which variable or value is responsible for managing a resource.

Each owned resource has one primary owner.

When ownership is transferred, the previous owner loses the right to use that resource unless it retains an independent valid reference.

Conceptual example:

```luno
llet first = String("Luno")
llet second = first
```

For non-Copy owned values, assigning `first` to `second` transfers ownership.

The compiler must prevent invalid access through the previous owner.

## 5. Copy Semantics

Certain types may implement Copy semantics.

Copyable values can be duplicated without transferring ownership.

Typical candidates include:

- Boolean values.
- Fixed-width integers.
- Floating-point values.
- Character values.
- Other explicitly Copy-compatible types.

Copy semantics must be defined by type properties rather than assumed for every structure.

Large or resource-owning values should not be copied implicitly unless their type explicitly supports such behavior.

## 6. References

References provide access to existing data without transferring ownership.

Luno distinguishes between:

- Immutable references.
- Mutable references.

### 6.1 Immutable References

Immutable references allow reading data without modifying it.

Conceptual syntax:

```luno
lnf display(value &int)
    lprint(value)
lend
```

### 6.2 Mutable References

Mutable references allow controlled modification.

Conceptual syntax:

```luno
lnf increment(value &mut int)
    *value = *value + 1
lend
```

A mutable reference requires exclusive mutable access during its active borrowing period.

## 7. Borrowing Rules

Borrowing allows functions and expressions to access data without taking ownership.

The initial borrowing rules are:

1. Multiple immutable references may coexist.
2. A mutable reference requires exclusive access.
3. Immutable and mutable references cannot conflict.
4. References cannot outlive their referenced values.
5. References must remain valid throughout their usage.

These rules are intended to prevent data races and invalid memory access in safe code.

The compiler will progressively implement static borrowing validation.

## 8. Lifetimes

A lifetime describes the period during which a value or reference remains valid.

Luno will use lifetime analysis to ensure that references do not outlive their referenced data.

The initial language design favors lifetime inference where possible.

Explicit lifetime annotations may be introduced when inference cannot determine a valid relationship.

The exact lifetime annotation syntax is reserved for a future specification revision.

## 9. Mutability

Mutability controls whether data can be modified.

Immutable binding:

```luno
llet value = 10
```

Mutable binding:

```luno
lmut value = 10
value = 20
```

Binding mutability and data mutability are separate concepts.

A mutable variable does not automatically make every referenced object mutable.

The compiler must enforce borrowing and aliasing restrictions.

## 10. Automatic Resource Cleanup

Luno uses deterministic cleanup for owned resources.

When an owned value reaches the end of its lifetime, its cleanup operation is executed.

This behavior applies to resources such as:

- Dynamically allocated objects.
- Files.
- Network connections.
- Operating system handles.
- Other managed resources.

Cleanup must occur in a predictable order.

The implementation must guarantee that cleanup is performed correctly during normal scope termination and supported error propagation paths.

## 11. RAII

Resource Acquisition Is Initialization (RAII) connects resource ownership to object lifetime.

Resources are acquired when their owning objects are initialized and released when those objects are destroyed.

Conceptual example:

```luno
lnf process_file(path string) -> Result<void, Error>
    llet file = File.open(path)?

    file.write("Luno")

    lreturn Ok(())
lend
```

The file resource must be released when its owning value leaves scope.

RAII is part of the intended resource management model.

## 12. Manual Memory Management

Advanced applications may require explicit control over memory allocation.

Luno will provide controlled low-level allocation mechanisms.

These operations may include:

- Allocation.
- Reallocation.
- Deallocation.
- Custom allocator usage.
- Raw pointer manipulation.

Manual memory operations will be restricted to explicitly designated unsafe contexts.

Conceptual example:

```luno
lunsafe
    llet pointer = memory.allocate(1024)
    memory.release(pointer)
lend
```

The exact syntax and APIs will be defined in the low-level memory and standard library specifications.

## 13. Unsafe Operations

Unsafe operations permit functionality that cannot be fully verified by the compiler.

Examples include:

- Dereferencing raw pointers.
- Calling functions with unverified memory contracts.
- Accessing externally managed memory.
- Performing manual allocation and deallocation.
- Accessing hardware or low-level system interfaces.

Unsafe code must be explicitly identified.

The existence of unsafe operations does not remove the responsibility to document their requirements and guarantees.

## 14. Raw Pointers

Raw pointers provide low-level access to memory addresses.

They may be necessary for:

- C interoperability.
- Operating system APIs.
- Hardware interfaces.
- Native libraries.
- Custom memory management.

Raw pointers must not be treated as automatically safe references.

Their validity, alignment, lifetime, and ownership must be verified by the programmer or a trusted abstraction.

## 15. Custom Allocators

Luno will support custom memory allocators.

Potential allocator categories include:

- General-purpose allocators.
- Arena allocators.
- Pool allocators.
- Stack allocators.
- Region-based allocators.

Custom allocators will allow applications to optimize memory behavior for specific workloads.

Allocator interfaces must define allocation, alignment, and deallocation contracts.

## 16. Memory and Concurrency

Shared mutable memory introduces synchronization requirements.

The memory model must work with the concurrency system.

Safe concurrent access must prevent data races.

Potential mechanisms include:

- Immutable shared references.
- Exclusive mutable access.
- Synchronization primitives.
- Atomic operations.
- Ownership transfer between tasks.

Detailed concurrency rules will be defined in the Concurrency Model Specification.

## 17. Foreign Memory and FFI

External libraries may allocate and manage memory independently of Luno.

Every external memory interface must define:

- Allocation responsibility.
- Deallocation responsibility.
- Pointer validity.
- Data layout.
- Ownership transfer.
- Reference lifetime.
- Thread-safety requirements where applicable.

A Luno value must not automatically free memory owned by an external library unless an explicit compatible ownership contract exists.

## 18. Memory Safety Guarantees

Safe Luno code is intended to prevent:

- Use-after-free.
- Double-free.
- Invalid ownership transfers.
- Dangling references.
- Conflicting mutable access.
- Invalid reference lifetimes.

These guarantees depend on the correctness and completeness of the compiler's ownership and borrowing implementation.

Unsafe operations may bypass some compiler guarantees.

The initial Luno implementation will introduce these checks progressively. Full memory safety must not be claimed until the relevant implementation and testing are complete.

## 19. Compiler Responsibilities

The compiler must progressively implement:

- Ownership tracking.
- Move analysis.
- Copy semantics.
- Borrow checking.
- Lifetime validation.
- Mutable access validation.
- Resource cleanup insertion.
- Unsafe operation validation.

Diagnostics must identify invalid ownership or borrowing operations and provide useful explanations.

## 20. Specification Status

| Feature | Status |
|---|---|
| Stack and heap model | Designed |
| Ownership | Designed |
| Copy semantics | Designed |
| Immutable references | Designed |
| Mutable references | Designed |
| Borrowing rules | Designed |
| Lifetime analysis | Initial design |
| Automatic cleanup | Designed |
| RAII | Designed |
| Manual allocation | Planned |
| Custom allocators | Planned |
| Unsafe operations | Initial design |
| Raw pointers | Initial design |
| Concurrent memory safety | Planned |
| Ownership checker | Not implemented |

## 21. Future Development

Future revisions may introduce:

- Advanced lifetime annotations.
- Region-based memory management.
- Improved ownership inference.
- Custom allocator interfaces.
- Advanced smart pointer abstractions.
- Pinning and address stability.
- Memory profiling tools.
- Compile-time memory validation.

All additions must preserve predictable behavior and interoperability.

---

**End of Luno Memory Model Specification — Draft 0.1.0**
