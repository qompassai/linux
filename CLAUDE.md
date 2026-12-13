# CLAUDE.md — linux

Read `AGENTS.md` first: it is the primary instruction file for
this repo. Do not assume another instruction file was auto-loaded.
If anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Repo shape, from its own tree: a Linux kernel tree with a
  Linux-Rust subtree, plus `configs/`, `patches/`, `qemu/`, and
  `scripts/` directories and a Nix flake.
- Skills discovery: `.claude/skills/` is the Claude Code skills
  slot; no skills directory was in evidence at authoring time, so
  check for one before relying on it.
- Memory: current-work notes live at `.agents/memory/current.md`.
  It records mirror standing rules for this tree — Apache-2.0
  licensing and no code pushes without explicit direction,
  mirrors tracking upstream — so read it before assuming this
  repo takes ordinary feature work.
- Build note from the flake header: the Rust surface is a kernel
  subtree whose build is the kernel build system, not a Cargo
  workspace; the flake provides a pinned devShell, and
  `nix flake check` is the gate it names. Do not invent a Cargo
  route for this repo.
