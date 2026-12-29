# Luno Release Process

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define preparation, validation, and publication of releases.

## Readiness

Require passing CI, reviewed changes, updated specifications, changelog, and verified installation artifacts.

## Preparation

Choose version, update manifests, verify compatibility notes, and build from a clean environment.

## Validation

Run formatting, linting, unit, integration, conformance, and platform end-to-end tests.

## Artifacts

Publish checksums and identify target triples and toolchain requirements.

## Tag and publish

Tag the exact tested commit; use protected or signed tags where available. Verify downloads and prepare patch releases for regressions.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
