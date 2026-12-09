# The spirit of formatting

2π Code Humanizer checks and minimally repairs the layout of source code. Each implementation targets one
language and may share nothing with another: not code, not settings, not rule names. What they share is this
document, the principles that decide what a humane layout is and what a repair may do. A language's formatting
contract applies them to its syntax, and where the two disagree, the contract is fixed or the principle is revised
here, never silently overridden.

Humanizing source means adapting mechanically produced or AI-generated source for the people who must understand,
review, debug and maintain it. This purpose matters especially when coding agents can produce more source than a
person can reasonably restyle by hand: the Humanizer gives those agents deterministic, reviewable constraints and
gives maintainers source whose structure remains visible. It does not disguise machine authorship or claim that
layout proves quality. The name does not license arbitrary rewriting or the erasure of a person's valid layout
choices. A Humanizer changes only what a declared rule finds invalid and preserves valid intent exactly.

The principles come from the first implementation, for Java, and its
formatting contract. The notes after them sketch how each would apply to other
languages; they are starting points for a future contract, not promises.

## Principles

The principles form three related groups. The first three constrain what a Humanizer is allowed to change. The
next seven describe the visual grammar that helps a person perceive source relationships. The final two govern
how limits and findings adapt to a real code base. The numbering is stable because language-specific contracts
refer to individual principles.

### Purpose and preservation

1. **Many layouts are humane.** A layout is valid when a reader can see the code's structure in it. The tool checks
   validity, not conformity: it never rewrites valid code into its own preferred form. Where a construct has one
   layout that reads as a table, such as aligned key-value pairs, that layout is required while it fits, because a
   table that is sometimes not a table does not read as one.
2. **Repair is minimal, unambiguous, and safe.** Only diagnosed invalid regions change, and only when there is one
   right repair. Every repair is reparsed, must be idempotent, and must leave the program unchanged, which is checked
   against the parser's tree, not assumed. When nothing is repaired, the bytes are exactly the input's.
3. **Source is data.** Comments, documentation, string and text-block contents, line endings, encodings, and the
   indentation of untouched lines are preserved. A comment is moved only to keep it with the code it describes.

### Visual grammar

4. **Structure is shown by blocks.** A pair of delimiters whose content spans lines is a block: the opening marker
   ends its line, the content is one unit deeper, and the closing marker begins a line at the opening line's
   indentation. Markers opened together on one line close together on one line.
5. **Long lines break at structural boundaries.** Open enclosing blocks first. At the level of an expression,
   break before its lowest-precedence operator before opening delimiters inside its operands. Among operators of
   equal precedence, prefer the last break that leaves the preceding line within the limit. Keep a short literal
   with the following term of the same precedence when they fit on one line. Where the language allows it, repair
   may brace a single-statement body or parenthesize a returned or assigned expression to show its extent. An
   operand that needs a break at a tighter-binding operator can be grouped in parentheses of its own. Report lines
   that still exceed the limit.
6. **Continuations stay visible.** A line that continues an expression begins with what makes it a continuation: an
   operator, or the `.` of a call chain. A keyword that continues a statement, such as `else`, stays with the closing
   marker before it. Continuation indentation is added once per statement, never per wrap, and introduced delimiters
   are preferred to continuation lines, so that code reads as block content in every indentation style.
   A language contract can allow a join at the end of a line when an opt-in text reflow aligns the literal openings
   of successive fragments. The fragments still represent exactly the same text.
7. **One element per line, and diffs of one line.** When a list's elements span lines, each takes a line of its own,
   separators end lines, and a trailing separator follows the last element where the language allows it. Adding,
   removing, or moving an element, an operand, or a statement then changes only its own lines.
8. **Alignment exposes relationships.** Pairs of keys and values, map entries, numbers in columns, and packed lookup
   tables are aligned: values after the longest key, numbers on their decimal points or on the right. This
   whitespace may be semantically irrelevant to a machine, but it is information for a person comparing related
   entries and spotting exceptions. Alignment only ever adds horizontal space; it never pulls content shallower
   than its structural nesting floor.
9. **Like things together, unlike things apart.** Declarations that span lines are set apart by blank lines; overloads
   stay together; one statement per line; annotations and modifiers keep their runs.
10. **Nesting establishes the indentation floor.** Each semantic nesting level adds one configured unit, spaces or
    tabs but not both. Additional horizontal indentation may express deliberate alignment under principle 8; it is
    not another nesting level. A line may therefore be deeper than its nesting floor to align related content, but
    never shallower. A repair must distinguish structural indentation from alignment instead of normalizing both
    to one mechanical depth.

### Adaptive enforcement

11. **Limits come from the code.** The line limit may be set, or chosen from the code base's own statistics, with
    outliers, exempt lines, and unbreakable content left out. A comment that alone makes a line too long moves to the
    line before, rather than breaking the code.
12. **Every finding explains itself.** Each rule states why it exists and how to satisfy it, in words that apply
    without the tool, so that a person or an agent writes the next code right; settings are named the same everywhere
    the tool runs.

## Applying them to other languages

| Language | Notes |
|---|---|
| Rust | Close to Java: blocks, trailing commas, operator-first continuations, `match` arms as lists. `rustfmt` is canonical, so a humanizer would check and repair only where its findings coexist with `rustfmt --check` or replace it by choice. Macros' bodies are data unless their syntax is known. |
| Go | `gofmt` fixes layout canonically, including tabs and alignment; principle 1 then reduces to what `gofmt` leaves open, such as line length, list shape, and operator placement. Go requires a trailing comma before a closing marker on its own line, which matches principle 7. |
| Zig | `zig fmt` uses trailing commas to choose a list's layout, so principle 7 is already the language's convention; blocks and operator breaks follow principles 4 to 6. |
| C, C++ | Blocks and continuations as for Java; preprocessor lines are opaque data that never move. Templates' angle brackets are blocks. Declarator syntax, `*` and `&`, follows the type as Java's array brackets do. |
| C# | Nearly Java: blocks, attributes as annotations, `=>` bodies like lambdas, collection initializers as lists with trailing commas, `switch` expressions as lists. |
| Python | Indentation is syntax, so principle 10 is the language's and blocks have no closing marker. Brackets are the only line-joining that humans read well: long lines open brackets, and parentheses are introduced around a returned or assigned expression, exactly as principle 5 says. Backslash continuations are invalid layouts. Trailing commas are allowed in every bracketed list. |
| Julia | Blocks end with `end`, a closing marker that begins a line. Operators may not begin a continuation line outside brackets, so introduced parentheses come before operator breaks, as in principle 5. |
| JavaScript, TypeScript | Blocks, objects, and arrays as Java's; trailing commas allowed nearly everywhere; automatic semicolon insertion makes operator-first lines after `return` dangerous, so parentheses after `return` are required before breaking, as principle 5 prefers anyway. |
| Scala | Braces or significant indentation; with indentation, blocks are Python's. Infix operators may begin a line only in some dialects; parentheses are introduced otherwise. |
| Lisp family | Every form is a list: principle 4's markers closing together is the norm, so closing parentheses stack at the end of the last line rather than beginning a line of their own; principle 7 applies to argument lists that span lines. |
| Haskell | Layout is syntax; operator-first continuations, aligned `=` in equations and guards, and leading commas in records are the community's tables, principle 8. A humanizer would check that such tables stay aligned. |

## Names

The family is 2π, "two pi", and this project is the 2π Code Humanizer. Its command-line tools are named `2pih`
followed by a language suffix, `2pih4j` for Java. Java packages begin with `com.twopiexpressions.humanizer`, and Maven
coordinates for the Java implementation use the group `com.2pi-expressions.humanizer` and artifacts named `twopi-humanizer-<language>-<module>`.
Types that build scripts or user code name, such as a Gradle extension, carry the `TwoPi` prefix; other types do not.
