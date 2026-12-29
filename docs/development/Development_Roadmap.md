# Luno Development Roadmap

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Track milestones from specification to stable releases.

## Phase 1 — Design

Complete and reconcile language, grammar, type, memory, function, runtime/error, FFI, module, concurrency, and standard-library specifications. Mark experimental features clearly.

## Phase 2 — Compiler foundation

Create Rust workspace, source manager, diagnostics, lexer, parser, AST, and CLI. Acceptance: fixture tests pass in CI.

## Phase 3 — Semantics

Implement scopes, resolution, primitive typing, inference, calls, control flow, and a conservative ownership subset.

## Phase 4 — IR and C backend

Lower verified programs to IR, verify it, emit C, invoke Clang, and produce tested Windows x64 executables.

## Phase 5 — Runtime and library

Add Result/Option, strings, collections, I/O, deterministic cleanup, and runtime diagnostics.

## Phase 6/7 — Tools and targets

Add formatter, tests, package foundations, documentation, LSP, then Linux and later WebAssembly.

## Release gates

A milestone is complete only when acceptance tests, documentation, and known limitations are recorded.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
