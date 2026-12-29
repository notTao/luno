# Luno Standard Library Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define standard-library organization, core APIs, portability, and stability.

## Goals and layers

Provide essential typed and portable facilities without bloating the language core. Separate core support, portable modules, and platform-specific modules.

## Core types

Expected core facilities include `Option`, `Result`, common errors, strings, collections, ranges, iterators, and formatting. Internal representation is not ABI-stable unless explicitly declared.

## I/O

File, console, and stream APIs report expected failures through `Result`. Resource-owning values use deterministic cleanup. Blocking behavior is documented.

## Collections

Initial candidates include dynamic arrays, maps, sets, slices/views, and iterators. Mutation follows ownership and invalidation rules.

## Text

Strings use UTF-8. APIs distinguish bytes, Unicode scalar values, and grapheme clusters where relevant. Normalization is not implicit.

## Math, time, randomness

Math follows documented numeric semantics. Time distinguishes monotonic durations from wall-clock timestamps. Cryptographic randomness is separate from ordinary pseudo-random generation.

## Networking and system

Networking, process, environment, and filesystem modules expose typed errors and platform differences. Cryptography uses vetted implementations, never custom primitives.

## Stability and tests

Public APIs require tests and documentation. Experimental, preview, and stable status must be visible. Breaking changes follow the versioning policy.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
