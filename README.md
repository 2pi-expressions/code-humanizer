# 2π Code Humanizer

[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](LICENSE)
[![Build checks](https://github.com/2pi-expressions/code-humanizer/actions/workflows/check.yml/badge.svg)](https://github.com/2pi-expressions/code-humanizer/actions/workflows/check.yml)

**Code style is for people.** Compilers check syntax. Humanizer uses that syntax to preserve and improve the layout
people rely on to read, review, and maintain code.

An aligned table or a well-placed line break can make code easier to read before the reader starts interpreting
expressions. Code Humanizer gives developers and coding agents rules that preserve these choices and repair layout
that obscures meaning. Read the
[formatting principles](docs/principles.md) that carry across languages.

[Why Code Humanizer exists](docs/why.md) tells what went wrong with whole-file formatters and why generated code
makes it matter more. [Why Humanizer cares about style](docs/style.md) explains how visual groups, alignment, and
author judgment shape the tool.

## Make generated code easier to review

When a code generator or agent produces a change, run Humanizer before handing the diff to a person. Its rules
explain layout findings and apply the smallest unambiguous repair. Valid human layout stays as written, so a
reviewer can focus on the change itself. Give agents the rule findings for issues that still need a decision.

## Language implementations

Layout rules follow each language's syntax and use the shared [formatting principles](docs/principles.md).
[Code Humanizer for Java](https://github.com/2pi-expressions/code-humanizer-java) provides the
`2pih4j` command, Gradle integration, and runnable examples.

## Repository

The [documentation index](docs/README.md) links to the principles, style guidance, and contributor instructions.

AI coding agents start at [AGENTS.md](AGENTS.md). [CLAUDE.md](CLAUDE.md) links to those same instructions.

[License](LICENSE) · [Attribution](NOTICE)

## Behind the project

[The story behind Code Humanizer](docs/provenance.md)

[Build and release](docs/contributors/releasing.md)
