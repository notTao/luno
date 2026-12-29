# Luno Semantic Analysis Design

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define scopes, name resolution, type checking, ownership validation, and diagnostics.

## Responsibilities

Determine whether parsed programs are meaningful: resolve names, validate declarations, types, control flow, and ownership constraints.

## Scopes and resolution

Create scopes for modules, functions, and blocks. Resolve locals, enclosing scopes, explicit imports, and qualified names. Ambiguity and inaccessible names are errors.

## Type checking

Validate assignments, calls, returns, operators, generic arguments, and field access. Inference is deterministic and rejects unresolved ambiguity.

## Control flow

Check return paths, loop-only statements, unreachable code, and match coverage where supported.

## Ownership and constants

Integrate move/borrow checks with the memory model. Compile-time evaluation must be deterministic, bounded, and side-effect-free.

## Diagnostics

Emit stable codes, severity, source span, message, labels, and notes. Test both successful and failing semantic cases.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
