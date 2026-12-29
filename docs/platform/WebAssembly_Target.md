# Luno WebAssembly Target

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Describe the future WebAssembly target and host boundary.

## Scope

WebAssembly is a planned sandboxed target, not identical to native desktop compilation.

## Host profiles

Choose and document WASI, browser WebAssembly, or another host profile; each has different capabilities.

## Memory and ABI

Lower to linear memory with explicit pointer, bounds, encoding, and ownership rules. Native pointer assumptions do not transfer automatically.

## Imports and exports

Declare host functions and exported interfaces explicitly. Define data lifetime and resource limits.

## Security and status

Use capability-oriented host access. The profile and runtime remain undecided; no support claim until tested.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
