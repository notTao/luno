# Luno Security Model

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Identify trust boundaries in compiler, packages, FFI, and runtime.

## Threat model

Consider malicious source, untrusted dependencies, compromised tools, unsafe FFI contracts, malformed archives, and hostile runtime input. The compiler is not a sandbox for generated programs.

## Compiler and build

Parsers and archive readers enforce bounds and handle malformed input safely. Tool invocation avoids shell injection. Dependency build scripts are not run by default.

## FFI and unsafe

Unsafe blocks and FFI declarations are explicit trust boundaries. Document pointer validity, ownership, synchronization, and error behavior. Safe wrappers must uphold contracts.

## Packages and secrets

Verify checksums and source identities. Signing requires trust and revocation rules. Never commit registry credentials or expose them in logs.

## Runtime

Validate lengths, indexes, encodings, and protocol inputs. Use vetted cryptographic libraries.

## Disclosure and limits

Before public release, establish a vulnerability reporting channel. Memory safety does not guarantee application security or eliminate dependency and logic vulnerabilities.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
