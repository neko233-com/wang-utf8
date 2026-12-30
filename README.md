# wang-utf8

English | [简体中文](README-CN.md)

UTF-8 codepoint encode/decode and validation over hex byte windows, using stock `Utf8`.

## API

- `CodepointHex(cp) -> string` (empty on invalid/surrogate)
- `DecodeFirst(hex, bytePos) -> Utf8Char` (`Ok`, `CodePoint`, `Bytes`)
- `ValidateHex(hex) -> bool`, `CountRunes(hex) -> int64` (-1 on invalid)
- `FromCodepoints(cps) -> string`

## Dependency example

```toml
[dependencies]
Utf8Codec = { git = "https://github.com/neko233-com/wang-utf8", branch = "main" }
```

## Test

```bash
wang test tests/Utf8.test.wang
wang test --native tests/Utf8.test.wang
```

0.2 canonical `Utf8Codec` uses stock Utf8, removes redundant dependency. Hex windows max8MiB decoded input, full exact even ASCII hex validation, no malformed suffix laundering; DecodeFirst validates shape and only selected scalar. FromCodepointsChecked validates whole input (max262144 scalars), exact output or ErrorAt/no partial; convenience empty sentinel ambiguous, checked API preferred. CountRunes counts Unicode scalars, not graphemes. Use stock byte-oriented Utf8 for repeated reads/streaming. Mac primary1975465 stock0 strict3/3, no native claim.
