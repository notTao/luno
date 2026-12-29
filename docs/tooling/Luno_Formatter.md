# Luno Formatter Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define canonical formatting and `luno fmt` behavior.

## Canonical form

Compact keywords are canonical; extended aliases format to compact forms. Indentation is stylistic, not semantic.

## Whitespace

Default to four spaces, no tabs, one statement per line, and safe expression wrapping. Preferred line width is 100 columns.

## Blocks and comments

Indent block contents one level and align `lend` with its opener. Preserve comment text and attachment.

## Configuration

Optional project settings may live in `luno.toml`; default output must be stable across platforms.

## Correctness

Formatting must be idempotent and preserve semantics. Test comments, multiline expressions, and malformed source behavior.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
