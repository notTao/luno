# Luno Platform Abstraction

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Separate portable APIs from operating-system-specific implementation.

## Layers

Separate language semantics, portable standard-library APIs, platform interfaces, and low-level backend/runtime implementations.

## Capabilities

Where possible, APIs express required capabilities such as filesystem, process, clock, or network access.

## Conditional compilation

Target-specific compilation must use explicit, testable conditions and must not silently alter type semantics.

## Errors and tests

Map platform errors to portable typed errors while preserving native codes. Shared conformance tests validate portable behavior; platform suites validate integrations.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
