<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-scanf/brand/main/social/go-ruby-scanf.png" alt="go-ruby-scanf" width="640"></p>

<h1 align="center">go-ruby-scanf</h1>
<p align="center"><strong>Ruby's scanf — the inverse of sprintf — in pure Go, MRI-compatible, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-scanf.github.io">Website</a> ·
  📚 <a href="https://go-ruby-scanf.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-scanf.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-scanf/scanf/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-scanf is a pure-Go (no cgo) reimplementation of Ruby's **scanf** stdlib — the deterministic, interpreter-independent core of MRI's `String#scanf` / `IO#scanf`. It parses values out of an input string according to a scanf format string and returns the converted values, so it is the **inverse of `sprintf`**: where `sprintf("%d", 42)` renders `"42"`, `scanf("42", "%d")` reads `42` back. It covers the full directive grammar — signed/unsigned integers with base detection, hex/octal floats and MRI's quirky float forms, `%s` / `%c`, character-class sets `%[…]`, field widths, assignment suppression `%*`, and MRI's exact stopping semantics — with integers widening transparently to `*big.Int` on overflow. It is a **standalone, reusable** module bound into [go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) by `rbgo` as a native module, just like go-ruby-regexp and go-ruby-erb — differential-tested against MRI, 100% coverage, CI green across 6 arches.

## Repositories

| Repo | What it is |
|------|------------|
| [**scanf**](https://github.com/go-ruby-scanf/scanf) | the library: Ruby's scanf string scanner in pure Go |
| [**docs**](https://github.com/go-ruby-scanf/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-scanf.github.io/docs/) |
| [**go-ruby-scanf.github.io**](https://github.com/go-ruby-scanf/go-ruby-scanf.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-scanf/brand) | logos and brand assets |


## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Extracted from rbgo, reusable by anyone.** A standalone library; `rbgo` binds
  it as a native module, the same pattern as go-ruby-regexp and go-ruby-erb.
- **MRI byte-exact.** Output matches reference Ruby exactly, validated by a
  differential oracle against the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** A faithful port of MRI's `scanf` gem: the `Scan` and `ScanAll` entry points covering integer directives (`%d`/`%i`/`%x`/`%o` with `*big.Int` overflow), float directives (`%a`/`%e`/`%f`/`%g`, hex floats, MRI's quirky forms), `%s` / `%c`, character-class sets `%[…]`, field widths, assignment suppression (`%*`), literal/whitespace matching, and MRI's exact stopping semantics. `%b` is intentionally **absent** — MRI's `scanf` gem has no binary directive. Validated by a **differential oracle** against the system `ruby` / `String#scanf` at 100% coverage, `gofmt` + `go vet` clean, CI green across the six 64-bit Go targets.
Differential-tested against MRI at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x). It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
