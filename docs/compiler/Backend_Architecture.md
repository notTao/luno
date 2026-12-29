# Luno Backend Architecture

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Describe backend contracts and target-specific code generation.

## Contract

A backend consumes verified Luno IR and target configuration and emits a defined artifact while preserving language semantics.

## C backend

Initial backend emits C and invokes Clang. Keep generated code deterministic where practical and use a small runtime support layer.

## LLVM and native

LLVM is a planned backend. A custom native backend is a long-term option, not a 0.1 requirement.

## Targets and linking

Target descriptions include architecture, OS, ABI, data layout, object format, and linker behavior. Support static/dynamic linking only where tested.

## Validation

Each backend needs semantic conformance, ABI, regression, and end-to-end tests.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
