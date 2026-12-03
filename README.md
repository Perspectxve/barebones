# Barebones

**A zero-trust open-source crate.**

## Overview

Barebones is an open-source, zero-dependency Rust crate ecosystem built around a zero-trust approach to software development.

As modern software increasingly relies on complex dependency chains, developers inherit vulnerabilities, supply chain risks, and implementation decisions from code they may never have reviewed. Even a single external dependency can introduce dozens of transitive dependencies, expanding the attack surface of an otherwise simple application.

Barebones explores an alternative: implementing fundamental software infrastructure from the ground up using Rust and its standard library, without relying on third-party packages.

## Core Principles

- **Zero external dependencies:** No third-party crates or transitive package dependencies.
- **Zero-trust philosophy:** Code should earn trust through transparency, inspection, and verification.
- **No AI:** Barebones is built from the ground up with hand-written code.
- **Transparency:** Every core algorithm and implementation is accessible and auditable.
- **Security by design:** Minimize the attack surface and prioritize memory safety.
- **Correctness first:** Implementations should be rigorously tested before being optimized.
- **Performance:** Efficiency should be achieved through deliberate engineering rather than dependency abstraction.
- **Modularity:** Independent crates that can be used individually or together.

## Roadmap

| Crate | Description | Status |
|---|---|---|
| `barebones-math` | Numerical computing, linear algebra and tensor operations | In development |
| `barebones-autograd` | Automatic differentiation and computational graphs | Planned |
| `barebones-nn` | Neural network primitives and training algorithms | Planned |
| `barebones-inference` | Efficient neural network inference | Planned |

## Philosophy

In the modern day, software chain attacks are all too common. Barebones rejects that. Everything in barebones is built from scratch so that any vulnerability in the crate comes from its own code or Rust itself.

Removing third-party dependencies does not guarantee security. The Rust compiler, standard library, operating system, and hardware remain part of the trusted computing base. However, reducing unnecessary dependencies makes software easier to understand, audit, maintain, and verify.

## Contributing

Contributions are welcome. All contributions must adhere to the project's zero-external-dependency policy and prioritize correctness, readability, security, and maintainability. Any AI usage in contributions is forbidden.

## Project Status

Barebones is in early development and should not yet be considered production-ready.