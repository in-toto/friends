# Vestige

[Vestige](https://github.com/samvallad33/vestige) is a local-first Rust safety kernel and append-only audit log for AI coding agents (Claude Code, Cursor, Windsurf, Codex CLI, Antigravity).

## How Vestige uses in-toto

When a coding agent runs tests locally, Vestige wraps the execution record in an in-toto Statement v1 payload inside a DSSE envelope signed with an Ed25519 `did:key`. The statement binds the git tree hash, the command that ran, and its exit status.

In CI, `vestige-verify-proof` (or `actions/proof-carrying-pr`) checks the DSSE bundle against pinned keys in `.vestige/trusted-keys` and required commands in `.vestige/witness.toml`. Verification runs completely offline with no cloud dependency and no access to the developer's local log.

## Links

- Repository: https://github.com/samvallad33/vestige
- Proof-carrying PR docs: https://github.com/samvallad33/vestige/blob/main/docs/PROOF-CARRYING-PRS.md
