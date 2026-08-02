# Contributing to `.z`

Contributions must preserve the minimal-power architecture and its evidence boundaries.

## Required process

1. Read `AGENTS.md` and the normative documents.
2. Work from an exact commit on a named branch.
3. State the intended claim and the evidence needed to support it.
4. Keep architecture changes separate from implementation changes.
5. Add or update decisions before changing an invariant, variant, authority, trust model, durable format, or release boundary.
6. Run deterministic validation from clean inputs.
7. Record exact commit, tree, dependency identities, tests, failures, cleanup, and residual state.
8. Never add secrets, private host data, generated credentials, machine disks, runtime sockets, or mutable caches.

## Commit discipline

Use focused commits. Do not amend or rewrite a published evidence checkpoint. Do not squash away independently cited checkpoints. Do not force-push protected or shared branches.

## Claim discipline

A contribution may say what it changes and what tests passed. It may not claim certification unless every gate in `docs/CERTIFICATION.md` is satisfied by durable evidence for the exact `.z` tuple.

## Licensing

This repository currently contains no license grant. Submission of a contribution does not by itself create a public license for the repository or its contents. Contributors must have authority to submit their work and must not import incompatible third-party material.
