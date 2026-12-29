# Luno Compiler Architecture

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Describe the compiler pipeline and frontend/backend boundaries.

## Pipeline

Source loading → lexer → parser → AST → name resolution → semantic/type analysis → Luno IR → optimization → backend → linker. Each phase has explicit inputs, outputs, and diagnostics.

## Implementation

The compiler is written in Rust. Keep source management, diagnostics, frontend, semantic analysis, IR, backend, and CLI separated into modules/crates with narrow interfaces.

## Initial backend

Generate C and invoke Clang. Generated C is an internal artifact, not a required user-editing step. Control flags, includes, target selection, and diagnostic translation.

## Future backends

LLVM is planned. A native machine-code backend is long-term and requires instruction selection, register allocation, ABI lowering, object emission, and linking.

## Testing

Use unit, parser fixture, semantic, IR verifier, backend integration, and end-to-end tests. Add regression tests for every fixed bug.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
