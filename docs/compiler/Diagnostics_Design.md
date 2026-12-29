# Luno Compiler Diagnostics Design

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Define structured and actionable compiler diagnostics.

## Structure

A diagnostic has stable code, severity, message, primary source span, optional secondary labels, notes, and suggested fixes.

## Severity

Use error, warning, and note/help. Warnings do not fail builds unless warnings-as-errors is enabled.

## Rendering

Text output shows file, line, column, excerpt, and underline. JSON output supports editor integrations. Handle Unicode display columns consistently.

## Recovery

Continue after recoverable errors to report multiple issues; stop when compiler state is no longer trustworthy.

## Compatibility and tests

Do not reuse diagnostic codes for unrelated meanings. Golden tests verify code, severity, and source range without depending on terminal colors.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
