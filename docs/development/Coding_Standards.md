# Luno Coding Standards

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Set code quality rules for Rust compiler and supporting components.

## Rust

Use stable Rust unless an approved decision says otherwise. Run rustfmt and Clippy in CI.

## Safety

Avoid unnecessary unsafe Rust. Every unsafe block documents its safety invariants and required preconditions.

## Architecture

Keep frontend, semantics, IR, backend, runtime, and CLI responsibilities separated. Avoid cyclic dependencies and hidden global state.

## Errors and tests

Use structured errors for expected failures; do not panic on user input. Every bug fix includes a regression test.

## Dependencies

Minimize dependencies, review licenses and maintenance, and avoid unnecessary native dependencies.

## Security

Validate untrusted input, avoid shell injection, and do not execute project scripts without explicit policy.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
