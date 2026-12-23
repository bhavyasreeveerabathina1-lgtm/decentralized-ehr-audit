# Security Policy

## Scope

This repository is an **educational cybersecurity and systems research prototype**. It is **not** intended for production deployment, clinical use, or processing real protected health information (PHI).

Before evaluating or extending this codebase, review:

- [`docs/threat-model.md`](docs/threat-model.md) — assumptions, adversary model, and out-of-scope risks.
- [`docs/security-notes.md`](docs/security-notes.md) — cryptographic, ledger-visibility, and authorization boundaries.

## Reporting Issues

If you discover a security flaw or privacy issue in the prototype (for example, accidental data exposure in the benchmark importer, weak boundary checks, or broken cryptographic verification), please report it responsibly by opening a GitHub Security Advisory on this repository or an issue describing the reproduction steps using **synthetic data only**.

Never include real patient data, private keys, `.env` files, or downloaded MIMIC datasets in any issue or pull request.
