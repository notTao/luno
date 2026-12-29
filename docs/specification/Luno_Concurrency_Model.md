# Luno Concurrency Model Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Set the safety and portability foundation for threads, tasks, synchronization, and async operations.

## Goals

Concurrency is explicit and compatible with ownership. Safe code must prevent data races without requiring asynchronous execution in ordinary programs.

## Execution model

Distinguish OS threads, lightweight tasks, and asynchronous operations. Library APIs should precede dedicated language syntax.

## Transfer and sharing

Types need defined capabilities for moving across threads and sharing safely. Compiler enforcement is required before claiming safe cross-thread transfer.

## Synchronization

Planned primitives include mutexes, read-write locks, condition variables, channels, and atomics. Lock behavior, poisoning, cancellation, and memory ordering must be documented.

## Async model

Async functions and `await` are planned, not required for 0.1. Define executor ownership, task lifetime, cancellation, errors, and blocking interactions before freezing syntax.

## Channels

Channels transfer owned messages or explicitly share safe values. Specify ordering, capacity, backpressure, and closure behavior.

## FFI and portability

Foreign threads/callbacks need explicit lifetime and synchronization contracts. Windows and Linux may differ internally but must preserve language-level guarantees.

## Staging

Initial release makes no advanced async promise. Later releases add tested thread wrappers, task runtime, async/await, cancellation, and concurrency traits.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
