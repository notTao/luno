# Luno Windows x64 Target

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define the initial Windows target requirements.

## Target

Windows x64 is the first planned target. Specify architecture, Windows ABI, pointer width, object format, and linker conventions.

## Toolchain

Initial backend emits C and uses Clang. Document a supported toolchain distribution and linker configuration only after testing.

## System integration

Use platform modules and FFI bindings for Windows APIs. Handles require explicit ownership and cleanup.

## Filesystem and profiles

Account for Unicode paths, permissions, and native path semantics. Define debug/release profiles and test behavior.

## Acceptance

CI must validate compilation, execution, I/O, process behavior, and FFI on supported Windows versions before support is claimed.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
