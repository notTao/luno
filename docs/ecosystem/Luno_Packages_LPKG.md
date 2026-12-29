# Luno Package Format (LPKG) Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define a portable and verifiable package artifact.

## Contents

A package may contain manifest, source, resources, license, integrity metadata, and target-specific artifacts.

## Manifest

Include package name/version, description, license, source layout, dependencies, features, and supported targets.

## Integrity

Record checksums; future signing must define trust, revocation, and publisher identity. A checksum alone does not authenticate a publisher.

## Security

Extraction must prevent path traversal and unsafe archive entries. Installation must not execute package code automatically.

## Compatibility

Include format version and forward-compatibility rules. LPKG remains planned.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
