# Luno Module System Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define modules, imports, visibility, name resolution, dependency cycles, and package boundaries.

## Module model

A module is a named source unit; a package may contain multiple modules. Imports are explicit and name resolution deterministic.

## Files and names

The initial convention maps module paths to files and directories. Case behavior must be consistent across Windows and Linux. Exact root/submodule syntax is finalized with compiler implementation.

## Imports

`luse` imports a module or public item. `las` assigns a local alias. Wildcard imports are excluded from the initial core to avoid hidden name collisions.

## Visibility

Declarations are private by default. Public exposure requires an explicit visibility marker; exact keyword syntax must be settled before parser implementation.

## Resolution

Resolve local scope, enclosing scope, explicit imports, then qualified paths. Ambiguous and inaccessible names are errors; no arbitrary selection is permitted.

## Cycles and initialization

The compiler detects dependency cycles. Type/declaration cycles may be supported if resolvable; runtime initialization cycles must not create order-dependent behavior. Arbitrary executable module initialization is excluded initially.

## Packages and diagnostics

Dependencies are resolved by the package manager and lockfile. Diagnostics cover missing modules, duplicate declarations, ambiguity, visibility violations, and cycles.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
