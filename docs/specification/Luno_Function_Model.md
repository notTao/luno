# Luno Function Model Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define function declarations, parameters, calls, return behavior, generics, closures, and ABI boundaries.

## Declarations

Functions use `lnf`, a name, parameters, optional return type, body, and `lend`. Module-level functions are the initial baseline. Public functions should state return types explicitly; inference is allowed only when unambiguous.

## Parameters and calls

Parameters are immutable by default. Mutation requires an explicit mutable access form. Calls are positional in 0.1 and arguments evaluate left-to-right. Arity and type compatibility are compile-time checked.

## Returns

`lreturn` exits the current function. Returned values follow move or Copy semantics. Every reachable path must satisfy the declared result type. A `void` function may return without an expression.

## Methods

Methods are functions associated with a type and have an explicit receiver model. Receiver access must follow ownership and borrowing rules. Exact method syntax is deferred until the core function rules are stable.

## Generics

Generic functions declare type parameters and constraints. The initial implementation may use monomorphization. Failed instantiations must identify the concrete type arguments and violated constraint.

## Closures

Closures are callable values that may capture surrounding bindings by immutable borrow, mutable borrow, or move. Captures cannot outlive borrowed data. A closure with captured state is distinct from a plain function pointer.

## Function types

Function types describe parameter and result types. They may be stored, passed, and returned. ABI-compatible function pointers are distinct from closures requiring an environment.

## Overloads and defaults

Overloading and default arguments are excluded from the initial 0.1 core to keep resolution deterministic. They may be reconsidered after generics and modules are implemented.

## Recursion and diagnostics

Recursion is permitted subject to runtime limits. The compiler diagnoses invalid returns, wrong arity, incompatible arguments, unresolved functions, invalid captures, and generic constraint failures.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
