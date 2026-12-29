# Luno Markup (LMK) Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define the planned declarative UI markup format.

## Purpose

`.lmk` describes UI structure and component composition; it complements rather than replaces `.luno`.

## Components

Components expose declared inputs, outputs, and content. Identity, lifecycle, and composition need a separate syntax and runtime proposal.

## State and events

Reactive state and event handling must have explicit update semantics and clear boundaries with Luno functions.

## Control flow and accessibility

Conditional/repeated rendering needs stable identity keys. Markup should express labels, roles, focus, keyboard interaction, and assistive semantics.

## Targets

Native and web rendering are potential targets; portability limits must be explicit. LMK remains planned.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
