# Luno Project Architecture

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Describe repository layout and component boundaries.

## Repository layout

`compiler/` holds Rust compiler code; `runtime/` runtime support; `std/` standard library; `examples/` sample programs; `tests/` conformance and regression tests; `docs/` documentation; `assets/` branding.

## Boundaries

Frontend is independent of backends. IR is the explicit boundary for code generation. Runtime contains minimal generated-program support; higher-level APIs belong in the standard library.

## Build and authority

Builds should be reproducible. Language specifications define user-visible behavior; compiler documents describe implementation. Conflicts require an explicit specification decision.

## Growth

Add targets and ecosystem components behind stable interfaces. Split repositories only when independent release and maintenance needs justify it.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
