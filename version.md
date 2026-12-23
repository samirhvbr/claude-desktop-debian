# Version — samirhvbr fork of Claude Desktop for Debian

**Current version:** `0.1.1`
**Upstream:** [aaddrick/claude-desktop-debian](https://github.com/aaddrick/claude-desktop-debian) @ `d5637719` (`v3.3.26+claude19.39161.7`)

The **first semver in this file is ours**, and that is not cosmetic: everything
that reads a version here takes the first one it finds. Pointing that at the
upstream's number would hand our tooling a value we do not control, cannot bump,
and that moves on somebody else's schedule — including backwards, when an
upstream reverts ([repodocs ADR-012 and ADR-023][adr]).

**Our history starts where our changes start**, not at the upstream's number, so
this begins at `0.1.0` regardless of how far along they are.

**The upstream's own version fields are theirs and are not edited here.**
Editing them conflicts on every sync.

**A sync is a delivery.** Pulling from `upstream` changes what this fork is, so
it bumps the version above and its entry names the upstream point we moved to —
even when not a line of our own code changed.

Where this fork's CI runs: [`docs/ci.md`](docs/ci.md).

[adr]: https://github.com/samirhvbr/repodocs/blob/master/docs/decisions.md

---

## Changelog

Newest first. Each `##` heading is literally the commit subject. The upstream's
own changelog, where it has one, is left alone: it is their record, not ours.

## 0.1.1 - update.sh merges the upstream instead of requiring a fast-forward

`update.sh` ran `git merge --ff-only upstream/main`. This fork's `main` has
commits of its own, so that command could never succeed and the script stopped
there, before the build. It now does a normal merge, which is how
[ADR-023][adr] says a sync comes in. If the merge fails, the script undoes it,
leaves `main` where it was and exits with an error. When the merge brings
something in, it reminds you to bump this file and prints the upstream point
to record.

Tested in throwaway repositories, with the build and the install switched off:
the upstream ahead of a fork with its own commits, a second run with nothing
new, and a conflict. The old script failed all three.

## 0.1.1 - sync the fork with upstream v3.3.26+claude19.39161.7

Merged upstream `main` at `d5637719`, tagged `v3.3.26+claude19.39161.7`, 695
commits after `4ef1cd86`. It merged clean, with no upstream commit rewritten.
The tree differs from the upstream only in `.claude/settings.json`,
`docs/ci.md`, `update.sh` and `version.md`.

This stops one commit short of the upstream's `main` on purpose. The next one,
`c96ef07a`, only raises Claude Desktop to `19.56994.1`, and no package builds
there: the upstream's own Cowork patch does not fit that version yet. This
fork's CI failed on it in all six package builds.

The build now repacks Claude Desktop `19.39161.7`. The upstream's own
[`CHANGELOG.md`](CHANGELOG.md) says what changed in between.

## 0.1.0 - docs/ci.md says where this fork's CI runs

The fleet's CI machine is open to every repository since 07/10/2026, this
one included. The rule arrives in a file of **our own** rather than in the
upstream's `CLAUDE.md` or `README.md`: a file they do not have never
conflicts on a sync, and their agent context is theirs.

This repository is **public**, so the page says the part that is not
optional: fork pull request approval has to be on before any job of this
repository runs on that machine. A public repository on a self-hosted
runner without it executes a stranger's pull request with effective root
inside the office network.

## 0.1.0 - the fork gets a version of its own, and the upstream point it sits on

Until now this repository had no version of ours at all. It is a fork we own and
modify, so the `X.Y.Z` of the upstream is theirs and there was nothing recording
what *we* had done to it, or from which point. Both questions matter the moment
the fork breaks: *which upstream point is this, and how far past it are we?*

This file answers both, in the shape [repodocs ADR-023][adr] prescribes: our
version first, the upstream point declared on its own line with the project and
the ref, and no edit to the upstream's own version fields.

At this point the fork carries **6 commits of our own** on top of that
upstream point, and none of them were recorded anywhere. This file starts
that record; it does not reconstruct them, because reconstructing entries
after the fact produces a plausible history rather than a true one.
