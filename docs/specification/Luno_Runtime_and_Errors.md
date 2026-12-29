# Luno Runtime and Error Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Specify startup, runtime responsibilities, recoverable errors, panic behavior, and cleanup.

## Runtime scope

The runtime is the minimal support layer needed by generated programs. Higher-level facilities belong in the standard library. Runtime services must be documented and portable where possible.

## Entry point

A generated platform entry point initializes required runtime state and invokes the Luno entry function. The accepted `main` signatures and process exit behavior must be enforced consistently by the compiler.

## Recoverable errors

Expected failures are values. `Result<T, E>` represents success or failure; `Option<T>` represents presence or absence. `?` propagates an error when the enclosing return type can represent it.

## Error types

Errors should be typed and inspectable. Applications may define error types. Error conversion must be explicit or follow a declared conversion contract.

## Panic and abort

A panic represents a violated invariant or unrecoverable condition, not an ordinary I/O failure. The runtime reports context and terminates safely where possible. Abort is permitted where unwinding is unavailable or unsafe.

## Cleanup

Supported early returns and error propagation execute deterministic cleanup. Destructors should be non-throwing. Cleanup failure must not silently replace the original error.

## Unwinding and FFI

Cross-language unwinding is prohibited unless a future ABI explicitly supports it. Foreign exceptions must be caught or translated on the foreign side.

## Runtime services and tests

Potential services include allocation, process arguments, environment, I/O, and panic reporting. Tests cover startup, exit codes, error propagation, cleanup order, panic reporting, and FFI boundaries.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
