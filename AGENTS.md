# Code Humanizer agent instructions

Start with the [README](README.md), then read the [formatting principles](docs/principles.md).
Each language implementation owns its source rules, tests, and local agent instructions.

- Keep deliberate, readable layouts. Apply a repair only where the rule has a clear fix.
- Keep the checks and repairs independent. An implementation should check that its edits preserve the program
  and reach a stable result on a second pass.
- Verify the links and examples that support any documentation changes. Preserve unrelated working-tree edits.
- Use the [credential guidance](docs/agent-security.md). Commits use the configured author identity.
  Leave remote changes and releases to an authorized maintainer.
