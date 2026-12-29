# Luno Style Sheet (LSS) Specification

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define the planned styling language for LMK.

## Purpose

`.lss` describes layout, typography, colors, themes, and responsive behavior separately from application logic.

## Selectors and scope

Define component-scoped and global styling explicitly to prevent accidental leakage.

## Layout and themes

Support documented layout primitives such as flex, grid, spacing, alignment, and design tokens. Include light, dark, and custom themes.

## Responsive and cascade

Responsive conditions and cascade/specificity rules must be deterministic and simpler than or deliberately compatible with a documented CSS subset.

## Status

LSS is planned; syntax and rendering semantics are not frozen.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
