# Luno Architecture Decision Record

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Record major technical decisions and unresolved design questions.

## ADR process

Record context, decision, alternatives, consequences, status, and date. Superseded decisions remain in history.

## Accepted direction

Compiler in Rust; initial C generation plus Clang; backend-independent IR; static typing with inference; hybrid ownership/borrowing; Windows x64 first; LNS compact keywords and `lend`; `#` and `/* */` comments.

## License

Apache-2.0 is the proposed license. Confirm repository selection and review dependency licenses before public release.

## Open decisions

Track lifetime annotation syntax, method syntax, visibility syntax, async syntax, exact LDEF serialization, LMK/LSS grammar, and supported ABI details. Do not silently treat proposals as final.

## Change control

Any change affecting language behavior updates the relevant specification, tests, and this record.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
