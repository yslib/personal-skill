---
name: rust-engineering-style
description: Apply Lucida's Rust engineering preferences to compiler and DSL projects, small IR demos, lowering passes, opcode plans, and the Rust side of cross-language ports. Use for trait boundaries, dependency cycles, data-oriented HIR, MIR, or LIR storage, typed entity IDs, side tables, enum record layouts, and per-stage builders.
---

# Rust engineering style

For a Rust compiler or IR demo, implement the stages the task exercises. Keep the source AST recursive where it helps the parser. Give each lowered body its own flat storage, connect records through typed IDs, and use Rust enums to describe the shape of a record.

Follow [IR storage and builders](references/ir-storage.md) to choose which entities need identity, place hot and cold data, and expose construction through a builder borrowing the destination. Trace one expression through lowering and a read-only consumer. Let an actual pass or generic caller justify additional tables.

For a cross-language port, preserve the IR semantics and identity relationships. Apply these conventions to the Rust implementation and use the companion `cpp-engineering-style` skill for the C++ side.

## Choosing a trait boundary

In early designs, start with concrete types. When dependencies form a cycle, first look for responsibilities that belong to different owners or will evolve independently. Compare the cost of keeping the data consistent with the effort of tracing calls through a trait and its implementations. With one implementation and no concrete reuse in sight, prefer the simpler split. A trait can still earn its place with one implementation when dependency inversion makes a real boundary easier to understand. Apply the same reasoning to interfaces and protocols in other languages.

In Kuai, the compiler needs names and signatures while the executor needs initialized values. A session owns both a compiler `SymbolTable` and runtime `Globals`. The compiler takes `&SymbolTable` directly. This avoids a dependency on the session crate and a `SymbolLookup` trait implemented only by `Globals`. The session records a variable in the table only after its initializer succeeds.
