# Luno Language Server Protocol Design

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Plan editor integration through the standard Language Server Protocol.

## Scope

LSP is a later tool and reuses the compiler frontend rather than implementing a second parser.

## Capabilities

Planned diagnostics, completion, hover, go-to-definition, references, rename, symbols, formatting, and semantic highlighting.

## Workspace

Understand project roots, `luno.toml`, dependencies, and multiple files. Handle incomplete buffers without crashing.

## Performance

Use incremental analysis and cancellation; interactive requests must not wait for full builds.

## Security

Opening a workspace must not automatically execute untrusted build scripts or dependencies.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
