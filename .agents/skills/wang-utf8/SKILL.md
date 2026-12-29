---
name: wang-utf8
description: "Encode and validate UTF-8 codepoints over hex byte windows."
---

<!-- wang-library-agent-skill:v1 -->
# wang-utf8

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-utf8`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `9e4172ec931f44862d93b9c4942d41c6c5ed7faf` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: bytes. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `utf8 = { git = "https://github.com/neko233-com/wang-utf8", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import utf8;`. Do not silently update an existing lock.

## Choose the API

`CodepointHex`, `DecodeFirst`, `ValidateHex`, `CountRunes`, `FromCodepoints`

- Validate malformed input and explicit byte position; inspect Ok and bytes consumed before advancing.

## Boundaries

- No normalization, grapheme segmentation or complete Unicode text processing.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Utf8.test.wang`.
- Example from repo root: `wang test tests/Utf8.test.wang --strict -j 1` and `wang test tests/Utf8.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
