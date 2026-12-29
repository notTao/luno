# Luno Definitions (LDEF) Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define machine-readable contracts for external libraries.

## Purpose

`.ldef` describes external symbols, ABI, data layout, ownership, and safety contracts.

## Contents

Metadata may include library identity, target conditions, calling convention, symbols, parameter/result types, struct layout, pointer validity, ownership, and error mapping.

## Trust

An LDEF file is a declaration, not proof of foreign behavior. Bindings require review and tests; unsafe declarations remain explicit.

## Versioning and generation

Definitions identify compatible library versions and targets. Tools may generate bindings from metadata or headers, but generated output must be reviewable.

## Status

LDEF is planned; serialization and grammar are not finalized.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
