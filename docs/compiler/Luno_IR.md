# Luno Intermediate Representation

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define a backend-independent typed representation for code generation.

## Purpose

Separate language semantics from target code generation. IR is an internal compiler contract and may evolve with explicit invariants.

## Structure

Use typed values, explicit basic blocks, control-flow terminators, calls, memory operations, and cleanup. SSA is recommended where practical.

## Types and control flow

Represent fixed-width scalars, pointers/references, aggregates, function signatures, and void results. Every basic block ends in a valid terminator.

## Ownership and debug info

Preserve required moves, borrows, allocations, and cleanup. Retain source locations for diagnostics and debug information.

## Optimization and verification

Start with constant folding, dead-code elimination, and CFG simplification. Run an IR verifier after lowering and transformations.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
