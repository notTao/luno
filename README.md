# Luno

<p align="center">
  <img src="assets/luno-logo.webp" alt="Luno programming language logo" width="220">
</p>

<h3 align="center">Language for Universal Native Outputs</h3>

<p align="center">
  A general-purpose programming language unifying software development through clean native syntax, cross-platform compilation, and seamless interoperability.
</p>

<p align="center">
  <strong>Designed for versatility. Built for performance. Connected by design.</strong>
</p>

---

## About Luno

Luno is an experimental general-purpose programming language designed to provide a unified approach to software development.

Its goal is to combine a clean and expressive native syntax with a flexible compiler architecture, cross-platform capabilities, and interoperability with existing programming languages and technologies.

Luno aims to support the development of:

- Native desktop applications.
- Video games.
- Web applications.
- Backend services and servers.
- System utilities and developer tools.
- Cross-platform software.

## Design Principles

Luno is being developed around the following principles:

- **Clean Syntax:** A distinctive syntax designed to reduce unnecessary visual complexity.
- **Performance:** Native compilation and efficient execution.
- **Interoperability:** Integration with established languages and external libraries.
- **Cross-platform Development:** A compiler architecture designed to support multiple operating systems and targets.
- **Memory Management:** A hybrid memory model with ownership and deterministic resource management.
- **Extensibility:** An architecture that allows new backends, tools, and language features to be introduced progressively.

## Language Ecosystem

Luno is planned to include several complementary formats:

| Extension | Purpose |
|---|---|
| `.luno` | Main programming language |
| `.lmk` | Luno Markup for declarative interfaces |
| `.lss` | Luno Style Sheet |
| `.ldef` | External library and interoperability definitions |
| `.lpkg` | Luno packages |

Project configuration will be managed through `luno.toml`.

## Compiler Architecture

The compiler is planned to be written in Rust.

Its initial compilation pipeline will use an intermediate representation independent of the final backend.

Planned compilation targets:

- C generation with Clang for the initial implementation.
- LLVM as a future compilation backend.
- Potential native code generation in later development stages.

## Development Status

<blockquote>
Luno is currently in its initial language design and specification phase. It is not yet a production-ready programming language.
</blockquote>

Development will progress through:

1. Language specification.
2. Formal grammar and syntax.
3. Type system and memory model.
4. Runtime and error handling.
5. Foreign Function Interface (FFI).
6. Compiler implementation.
7. Standard library and development tools.
8. Platform expansion.

Features documented as planned are not necessarily implemented.

## Project Structure

The repository will progressively include:

```text
luno/
├── assets/
│   └── luno-logo.webp
├── docs/
│   └── specification/
├── compiler/
├── runtime/
├── std/
├── examples/
├── tests/
├── README.md
├── LICENSE
└── luno.toml
```

## License

Luno is intended to be released under the Apache License 2.0.

See [LICENSE](LICENSE) for details.

---

<p align="center">
  Luno — Language for Universal Native Outputs
</p>

<p align="center">
  Building a language without limiting what it can build.
</p>
