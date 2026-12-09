# Why Code Humanizer exists

Code style helps people read software. Shared conventions save time when
several people work on the same code, and predictable formatting can keep
style-only differences out of a diff. Code Humanizer takes those source
control concerns seriously. What drives its decisions is how easily a person
can read, review and maintain the code.

## Consistency, diffs and merges

Canonical formatters can be a good fit when a team wants its tools to produce
the same layout every time. That can prevent competing formatting edits from
different editors. Whole-file formatting also means that adopting a formatter
may touch large parts of a mature project. A later edit can trigger layout
changes beyond the lines the author meant to change. Those extra lines can
hide a behavioral change in review and increase the area in which another
branch might conflict.

A smaller repair keeps the developer's change easier to see and reduces
unrelated changes that can collide. It can also make adoption possible one
patch at a time. The aim is to retain those benefits while giving a person
room to use alignment, grouping or a line break to make an idea easier to
follow.

## Why it matters now

Generators and coding agents can produce changes much faster than a person
can review them. When layout makes the code harder to follow, the time saved
writing it can turn into extra time for the next person. The same problem
shows up in handwritten code. Humanizer treats a layout as part of how the
author communicates with the reader.

## What the language implementations should do

Keep a deliberate layout that already meets the rules. Report a problem
where the choice belongs to the author, and repair it automatically when the
appropriate change is clear. Work with the syntax of the language and keep
the edit as small as possible. Where the implementation can work on lines
touched by a patch, that gives a maintainer a way to keep formatting changes
focused on the current work.

The umbrella project sets the principles and what an implementation should
preserve. Each language implementation owns its exact rules, parser checks,
test evidence and releases. The shared principles explain what to protect and
what evidence a repair should have.
[Why Humanizer cares about style](style.md) · [The spirit of formatting](principles.md)
