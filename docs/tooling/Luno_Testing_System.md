# Luno Testing System Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define testing conventions and runner behavior.

## Categories

Support unit, integration, end-to-end, compile-fail, and documentation tests where feasible.

## Discovery and assertions

Test discovery must be deterministic. Assertions report source location and expected/actual values where available.

## Fixtures and parallelism

Fixtures use isolated temporary resources and reliable cleanup. Parallel execution is allowed only for isolated tests.

## Reporting

Report passed, failed, skipped, filtered counts, duration, and machine-readable output for CI.

## Compiler conformance

Maintain lexer, parser, semantic, IR, backend, runtime, and regression suites. Every fixed bug gets a regression test.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
