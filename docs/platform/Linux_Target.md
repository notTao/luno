# Luno Linux x64 Target

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define the planned Linux x64 target.

## Target

Specify architecture, ABI, object format, C library assumptions, and linker behavior.

## Toolchain

Use Clang initially; document tested distributions and minimum runtime environment.

## System integration

Expose filesystem, process, networking, and system APIs through platform modules; do not leak POSIX assumptions into portable semantics.

## Packaging

Report dynamic runtime dependencies and document static-linking limitations.

## Acceptance

Test supported distributions or container environments before claiming Linux support.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
