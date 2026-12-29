# Luno Foreign Function Interface Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define safe and explicit interoperability across native ABI boundaries, beginning with C ABI.

## Scope

The first native interoperability target is the platform C ABI. C++ and Rust should use C-compatible wrappers unless another ABI is explicitly supported. Python and JavaScript require bridges or runtimes; they are not direct C ABI calls.

## Declarations and ABI

`lextern` declares external symbols and identifies ABI and library/link target. External calling conventions must be explicit or inherit a documented platform rule. Luno's internal ABI is not assumed C-compatible.

## Primitive mappings

Fixed-width integer and floating types map to ABI-compatible values. Boolean, character, string, and aggregate mappings require explicit rules. A Luno `string` is not automatically a C `char*`.

## Strings and buffers

String boundaries define encoding, length, mutability, retention, and ownership. Prefer pointer-plus-length or an explicitly specified null-terminated representation.

## Struct layout

Only explicitly FFI-compatible types may cross an ABI boundary by value. Field order, alignment, padding, and representation follow a target ABI contract.

## Pointers and ownership

Every pointer contract defines nullability, alignment, valid extent, lifetime, aliasing, and who releases it. Raw pointers are unsafe unless wrapped by a verified safe abstraction.

## Callbacks

Callbacks require ABI-compatible function pointers and stable context. Capturing closures need an explicit trampoline/context contract and lifetime management.

## Errors and linking

Errors cannot unwind across foreign frames. Translate status codes or foreign exceptions at the boundary. Linking supports documented static/dynamic libraries and target-specific search paths.

## Adapters and security

C ABI is first. C++ uses `extern "C"` wrappers where necessary; Rust exports C ABI; Python/JS use bridge layers; WebAssembly uses imports/exports and linear memory. FFI declarations are trust boundaries and require tests.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
