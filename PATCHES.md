# Patches carried by this fork

This is [Memolok](https://www.memolok.ai)'s fork of [ast-grep](https://github.com/ast-grep/ast-grep). It is ast-grep plus a short list of reviewed patches that upstream has not released, or has decided not to take. This file lists every one of them.

If you are looking for ast-grep itself, use [upstream](https://github.com/ast-grep/ast-grep).

## Branches

- `main` is an exact mirror of upstream's `main`. Nothing is ever committed to it here.
- `memolok-dev` is upstream's `main` plus the patches below. Patches and upstream updates land here first, once they have been reviewed and tested.
- `memolok` is the default branch, and holds what has been released. It changes only when `memolok-dev` is merged into it for a release.

The [difference between the two](https://github.com/Memolok/ast-grep/compare/memolok...memolok-dev) is what the *next* release will bring.

## Our own fixes

Written by Memolok, for upstream to take. A fix that builds on a patch upstream has not merged yet is offered once it has.

| Fix | Upstream pull request | Why it is here | Upstream status |
| --- | --- | --- | --- |
| Pass clippy on Windows | [ast-grep/ast-grep#3280](https://github.com/ast-grep/ast-grep/pull/3280) | ast-grep's lint check fails on Windows, in code that is only compiled there | Open |
| Keep the code after the pattern when a rule file has a fix | Not offered yet: it builds on [ast-grep/ast-grep#3257](https://github.com/ast-grep/ast-grep/pull/3257) and [ast-grep/ast-grep#3275](https://github.com/ast-grep/ast-grep/pull/3275) | `ast-grep scan` deletes code that the pattern does not mention, such as an `else` branch or a trailing comment. A fix that ends in `;` now needs a pattern that does too | Waiting for those two |

## Fixes from others

Each keeps its original author in the history.

| Patch | Author | Source | Why it is here | Upstream status |
| --- | --- | --- | --- | --- |
| List nested types in Java, C# and Swift outlines | [AyazAI](https://github.com/AyazAI) | [ast-grep/ast-grep#3264](https://github.com/ast-grep/ast-grep/pull/3264) at `1ab2547f` | `ast-grep outline` leaves out types nested in a class, and lists their members as if they belonged to the outer class | Open |
| Work out correctly where a match ends | [wndi1130-dot](https://github.com/wndi1130-dot) | [ast-grep/ast-grep#3257](https://github.com/ast-grep/ast-grep/pull/3257) at `e1d99dab` | Without it, the patch below could cut a rewrite short of a closing bracket | Open |
| Rewrite only what the pattern matched | [Hunter0240](https://github.com/Hunter0240) | [ast-grep/ast-grep#3275](https://github.com/ast-grep/ast-grep/pull/3275) at `7bca8778`, only the change to `crates/config/src/rule/mod.rs`; the test in `crates/cli/tests/run_test.rs` is ours | `ast-grep run --rewrite` deletes code that the pattern does not mention: an `else` branch, a trailing comment, or `from error` after a Python `raise` | Open |

## What gets in

Upstream, its open pull requests and other public forks are all considered. A patch is carried only if:

- it is useful to the work we do with ast-grep;
- every line of it has been reviewed;
- ast-grep's own tests and formatting check pass with it applied, and it adds no lint failure that upstream's code does not already have.

A patch that upstream declined is carried only with a reason, given in the table. Each patch keeps its original author. When upstream includes a patch, or solves the same problem another way, ours is dropped.

## Contributing

Please send fixes to [upstream](https://github.com/ast-grep/ast-grep), where they help everyone. That is where we send ours.
