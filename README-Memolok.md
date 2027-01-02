# Memolok's fork of ast-grep

This is [ast-grep](https://github.com/ast-grep/ast-grep) ("upstream") plus reviewed patches that upstream has not released, or has decided not to take. [PATCHES.md](PATCHES.md) lists every one of them, with its author and the reason we carry it. How to use ast-grep itself is in [upstream's documentation](https://ast-grep.github.io/).

**We actively dogfood this fork at Memolok.** Its [releases](https://github.com/Memolok/ast-grep/releases) are what we and our coding agents use to search and rewrite Memolok's own code, and the fixes we write come from problems, limitations, and gaps we meet doing that.

## Installing it

Each release has a wheel for:

- Windows on x86-64
- macOS on Apple silicon
- Linux on x86-64, with glibc 2.28 or later

Open [the latest release](https://github.com/Memolok/ast-grep/releases/latest), copy the link of the wheel for your system, and give it to [uv](https://docs.astral.sh/uv/):

```bash
uv tool install "<link to the wheel>"
```

Or to pip, in a virtual environment:

```bash
pip install "<link to the wheel>"
```

Then check which one you have:

```bash
ast-grep --version
```

The version ends in `+memolok.` and a number. Without that part, it is upstream's.

We publish nothing to PyPI, npm or crates.io, so `pip install ast-grep-cli` and the other commands in upstream's README install upstream's ast-grep.

## Updating it

Do the same with the wheel from the newer release. To be told about new releases, choose **Watch**, **Custom**, then **Releases** on this repository's page.

## Going back to upstream

```bash
uv tool install --force ast-grep-cli
```

## What behaves differently

**A rewrite replaces only what the pattern matched.** Upstream can also delete the code that follows it, such as an `else` branch or a trailing comment. This means that the pattern and the rewrite should end alike: rewriting `return 1` to `return 3;` leaves `return 3;;`. End both in `;`, or neither.

The other differences are in [PATCHES.md](PATCHES.md).

## Reporting a problem

Please try [upstream's latest release](https://github.com/ast-grep/ast-grep/releases/latest) first. If the problem is there too, report it [to upstream](https://github.com/ast-grep/ast-grep/issues), where the fix helps everyone.

If it happens only with this fork, [open an issue here](https://github.com/Memolok/ast-grep/issues/new/choose). Choose the blank one, because the bug report form is upstream's and requires a link to its playground, which does not run our version. Please include the version you have, the command, a short piece of code, what you got and what you expected.

If it is a security problem that only this fork has, please [report it privately](https://github.com/Memolok/ast-grep/security/advisories/new) instead.
