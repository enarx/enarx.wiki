> ⚠️ **Note:** a new version of this documentation is available at:  https://enarx.dev/docs/Contributing/Coding-Style

# Coding style for the Enarx project

This document outlines important code style rules we want to enforce in this project.

**We expect all code submitted to the repository to conform to the [Rust formatting guidelines](https://github.com/rust-dev-tools/fmt-rfcs/blob/master/guide/guide.md)**. All Enarx repositories using Rust enforce this requirement as a gating test for new pull requests.

## Automatic Formatting

Please use [`rustfmt`](https://github.com/rust-lang/rustfmt), Rust's official formatting tool. If not already installed, you can add it using `rustup component add rustfmt`. You can run it on any crate by running `cargo fmt` in a crate's root (the same directory that contains `Cargo.toml`).

Do what `cargo fmt` does. This is the most important rule and supersedes all
other rules. Other rules exist only to catch things that `cargo fmt` doesn't
catch. If a `cargo fmt` rule conflicts with one of the other rules below, then
`cargo fmt` wins.

## Inline Assembly

Inline assembly is necessary in this project. However, inline assembly
statements are also by nature difficult to comprehend. Enforcing a strict,
consistent style on these statements will hopefully make them easier to
understand in spite of their difficulty.

1. Every `asm!()` statement **MUST** have a Rust comment before the statement
   (or its surrounding `unsafe` block) explaining what it does.

2. Inline assembly **MUST** format each assembly instruction as a separate
   string. If more than one instruction is used, each instruction string
   **MUST** appear on a new line.

3. Each assembly instruction string **MAY** have a Rust comment at the end of
   the line explaing what it does. These comments **SHOULD** be vertically
   aligned if practical.

4. Assembly comments **MUST NOT** be used.

5. Instruction operands **SHOULD** be vertically aligned if practical.

6. Long `asm!()` statements containing many instructions **SHOULD** be avoided.
   Find a way to break them up into smaller chunks if at all possible.

7. In longer `asm!()` statements, instruction strings **SHOULD** be logically
   grouped with an empty line between them. Each group **MAY** have a Rust
   comment explaining what the group does.

8. Where practical, `asm!()` statements **SHOULD** be encapsulated by their own
   function.

9. An empty line **SHOULD** be placed between instruction strings and
   arguments in a multi-line `asm!()` statement.

### Example

```rust
// This is a single line asm.
asm!("ud2", options(noreturn));

// This is multi-line asm.
// Instruction operands and comments are aligned vertically.
asm!(
    // Move inputs into the correct registers
    "mov     r10,    {0}",
    "mov     r11,    {1}",

    // Perform summation
    "add     r10,    r11",        // Add the inputs
    "add     r10,    {CONSTANT}", // Add the constant

    CONSTANT = const 42usize,
    in(reg) 7,
    in(reg) 12,
    out("r10") sum,
    out("r11") _,
);
```

## Wrapping

One nice thing that `cargo fmt` does is wrap method invocations to improve
readability. However, in some cases this wrapping is more harmful than
beneficial.

1. Whenever wrapping occurs, consider using an intermediate variable. A good
   rule of thumb is that if a single intermediate variable causes no wrapping
   to occur, it is probably better to use the intermediate variable. This is
   not a hard and fast rule. Try to use good judgement.

2. Wrapping **MUST NOT** occur in any position that can cause a branch.
   Examples of this include the boolean value of an `if` statement or `while`
   loop. This makes understanding the flow of the program more difficult. Use
   an intermediate variable to separate the logic producing the boolean from
   the control flow statements. For example:

```rust
   let dangerous = object
      .produce()
      .aboolean()
      .from()
      .invocations();

   if dangerous {
      ...
   }
```

## Use Declarations

When creating `use` statements, these statement should be divided into groups
separated by an empty line. Empty groups can be omitted altogether (i.e. no
double empty lines). Formatting imports like this allows `cargo fmt` to
sort within the groups, but the groups are always kept in the same relative
order betwen them. The groups are, in order:

1. Reexports from the same crate.
2. Reexports from the `core`, `alloc` or `std`.
3. Reexports from other crates.
4. Imports from the same crate.
5. Imports from the `core`, `alloc` or `std`.
6. Imports from other crates.

### Example

```rust
pub use foo::{Bar, Baz}; // Group #1

use super::Bat; // Group #4

use core::convert::{TryFrom, TryInto}; // Group #5
use core::num::NonZeroU8; // Group #5

use noted::noted; // Group #6
use primordial::Page; // Group #6
```

## Versioning
Enarx uses **[semantic versioning](https://semver.org/)**.

## Comments
Comments should be **complete sentences with proper grammar**.

They should describe both what the code is doing and why it is doing it.

## Variable names
The Enarx project prefers the use of **descriptive variable names that give an idea of what that variable is being used for**. We do not enforce specific guidelines beyond this preference. For example, we will frown upon extremely short C-style names (think `b` with regards to a boolean variable).

## Commit etiquette
Pull requests to Enarx repositories should contain **logical commits**. In other words, commits should only contain changes relevant to one feature or component of the code. This helps repositories maintain a coherent and understandable history of code changes.

To that end, **merge commits are strictly not allowed**. It is expected that any code up for a pull request will be rebased on top of the upstream Enarx repository's `master` branch. Fast-forward-only merges are acceptable if needed.

We recommend reading this [excellent article](https://chris.beams.io/posts/git-commit/) to understand how to write a good git commit message.

If you want to learn more about merging, [this quick video](https://www.youtube.com/watch?v=AJqup7axNX8) outlines the two predominant Git merging strategies. We follow fast-forward merging (the one on the left).

# Where to next?
For more about contributing in general, please read our guide on [how to contribute](https://github.com/enarx/enarx/wiki/How-to-contribute).
