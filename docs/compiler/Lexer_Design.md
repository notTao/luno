# Luno Lexer Design

**Version:** 0.1.0-draft  
**Status:** Design draft — not an implementation claim

## Purpose

Specify tokenization and source-location tracking.

## Responsibilities

Convert UTF-8 source to tokens, preserve source spans, recognize comments/literals, and report malformed lexical input. Do not perform type checking.

## Tokens

Identifiers, keywords, literals, operators, punctuation, statement separators, and EOF. Preserve trivia if formatter/editor tools need it.

## Aliases

Compact keywords are canonical. Recognized extended forms such as `luno function` normalize to the same token as `lnf`; `luno` remains an identifier outside recognized alias sequences.

## Comments and identifiers

`#` begins a line comment; `/* ... */` is a non-nesting block comment in 0.1. Identifiers use ASCII letters/underscore followed by ASCII letters, digits, or underscore; names are case-sensitive.

## Literals and newlines

Support documented numeric radices, UTF-8 strings, Unicode-scalar characters, and escapes. Newlines inside parentheses continue expressions; ordinary newlines separate statements.

## Testing

Test valid/invalid tokens, aliases, comments, escapes, numeric boundaries, malformed UTF-8, newline continuation, and exact spans.

## Status and maintenance

This document records intended design, not verified implementation. Features remain planned until code exists and tests demonstrate the specified behavior. Changes that affect language semantics must update the relevant specification, tests, and design-decision record together.
