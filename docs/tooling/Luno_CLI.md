# Luno Command Line Interface

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Specify commands and configuration.

## Commands

`luno new` creates a project; `init` initializes one; `build` compiles; `run` builds and executes; `check` validates without final linking; `test` runs tests; `fmt` formats; `doc` generates API docs.

## Options

`--target` selects a target, `--profile` selects debug/release, and `--verbose` reports tool invocations. CLI options override project configuration.

## Dependencies

`add`, `remove`, `update`, `tree`, and `audit` manage and inspect dependencies.

## Exit codes

Zero means success. Nonzero codes distinguish usage, compilation, test, and toolchain failures where practical.

## Configuration

Defaults come from `luno.toml`. Environment variables must be documented and must not silently override explicit CLI options.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
