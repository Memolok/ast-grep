# Patches carried by this fork

This is [Memolok](https://www.memolok.ai)'s fork of [ast-grep](https://github.com/ast-grep/ast-grep). It is ast-grep plus a short list of reviewed patches that upstream has not released, or has decided not to take. This file lists every one of them.

If you are looking for ast-grep itself, use [upstream](https://github.com/ast-grep/ast-grep).

## Branches

- `main` is an exact mirror of upstream's `main`. Nothing is ever committed to it here.
- `memolok` is the default branch: upstream, plus the patches below.

## Carried patches

| Patch | Author | Source | Why it is here | Upstream status |
| --- | --- | --- | --- | --- |
| List nested types in Java, C# and Swift outlines | [AyazAI](https://github.com/AyazAI) | [ast-grep/ast-grep#3264](https://github.com/ast-grep/ast-grep/pull/3264) at `1ab2547f` | `ast-grep outline` leaves out types nested in a class, and lists their members as if they belonged to the outer class | Open |

## What gets in

Upstream, its open pull requests and other public forks are all considered. A patch is carried only if:

- it is useful to the work we do with ast-grep;
- every line of it has been reviewed;
- ast-grep's own tests and formatting check pass with it applied, and it adds no lint failure that upstream's code does not already have.

A patch that upstream declined is carried only with a reason, given in the table. Each patch keeps its original author. When upstream includes a patch, or solves the same problem another way, ours is dropped.

## Contributing

Please send fixes to [upstream](https://github.com/ast-grep/ast-grep), where they help everyone. That is where we send ours.
