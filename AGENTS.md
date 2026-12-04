# Sensorium: agent primer

A Rust workspace for the input side of the Multimodal Intent Language: it turns observations of the
workspace and of voice into typed token streams and a queryable context. `README.md` has the table of crates.

This file stands alone. Codex and Antigravity load no primer from the folders above this
repository, so nothing here relies on one. `CLAUDE.md` holds `@AGENTS.md`: edit this file only.

## Before a change

- The checks are the `cargo` steps of `.github/workflows/ci.yml`: run each of them before a commit. That file is the list, and this primer does not repeat it. On Linux the build needs `libasound2-dev`.
- Branch off `main` before the first edit. A change lands through a pull request on `broomva/sensorium`; do not push to `main`.

## What the files here do not say

- `broomva/pneuma` depends by path on the `sensorium-context` crate here. A breaking change to the `Observer` trait or to `WorkspaceContext` breaks its build, so check it against a pneuma checkout.
- `README.md` links to `MIL-PROJECT.md` two folders up. That file is not part of this repository, so the link resolves only inside the owner's workspace.
- Before this primer was added, the last commit was from 2026-06-26 (`ffc97b1`). Confirm that the ticket wants work here before starting.

## Boundaries

- This repository is public. Keep credentials, client or personal data, and text from a private repository out of its files, commit messages and pull requests.
- Owner: Broomva. Work is tracked as a ticket in the Broomva team in Linear; name the ticket in the branch and in the pull request.
