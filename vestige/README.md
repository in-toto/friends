# Vestige

[Vestige](https://github.com/samvallad33/vestige) is a local-first Rust control plane and safety kernel for AI coding agents. It intercepts tool calls before execution, keeps a signed append-only event log called Strata, and verifies agent test claims with math rather than trusting the model summary.

When a test suite finishes locally, Vestige builds an in-toto Statement v1 payload binding the exact git tree hash, command, and exit code, then seals and signs it as an Ed25519 DSSE envelope using a local `did:key`.

In CI, [proof-carrying-pr-action](https://github.com/samvallad33/proof-carrying-pr-action) reads pinned trusted keys and required commands from the base branch and fails the PR if the proof is missing, tampered with, signed by an untrusted key, or attached to an older tree. Everything verifies offline with no hosted service or API key.
