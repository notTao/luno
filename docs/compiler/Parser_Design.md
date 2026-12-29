# Luno Parser Design

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Specify AST construction, grammar enforcement, and syntax error recovery.

## Responsibilities

Validate formal grammar and construct an AST with source spans. Parsing does not replace semantic/type analysis.

## AST

Represent declarations, statements, expressions, types, patterns, and blocks. Preserve trivia as needed by formatting tools.

## Blocks

`lend` closes a block. Track expected block kind and nesting to diagnose missing or unexpected terminators. Parse `lelse lif` as an else-if branch.

## Expressions

Use Pratt parsing or precedence climbing. Precedence and associativity must match the formal grammar; assignment is right-associative.

## Recovery and tests

Recover at statement boundaries, block terminators, and declaration starters. Maintain valid/invalid fixtures and golden diagnostics.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
