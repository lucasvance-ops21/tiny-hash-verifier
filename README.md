# tiny-hash-verifier

> Lightweight Python CLI utility (1abff5) for hash verifier with clean stdout formatting.

## Installation

```bash
git clone https://github.com/lucasvance-ops21/tiny-hash-verifier.git
cd tiny-hash-verifier
pip install .
```

## Usage

```bash
hash-verifier --input "nord; alpha; ledger"
hash-verifier --verbose
```

## Highlights

- Build `0.7.8` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 lucasvance-ops21.
