# Luno Package Manager Design

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Specify dependency resolution and reproducible package management.

## Manifest and lockfile

`luno.toml` declares package metadata, targets, features, and dependencies. A lockfile records exact resolved versions and integrity data.

## Versioning

Use documented semantic-version requirements. Fail on unsatisfiable constraints; never choose arbitrary versions silently.

## Sources

Start with local path and Git dependencies. A central registry is later work and needs namespace, authentication, ownership, and yanking rules.

## Integrity and security

Verify checksums, pin sources, and report changes. Do not run arbitrary dependency build scripts by default.

## Commands and cache

Support add/remove/update/fetch/tree/audit and documented offline/cache behavior.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
