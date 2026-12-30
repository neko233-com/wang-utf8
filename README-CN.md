# wang-utf8

[English](README.md) | 简体中文

基于原生 `Utf8` 的 UTF-8 码点编解码与合法性校验（十六进制字节窗口）。

## API

- `CodepointHex(cp) -> string`（非法/代理区返回空串）
- `DecodeFirst(hex, bytePos) -> Utf8Char`（`Ok`、`CodePoint`、`Bytes`）
- `ValidateHex(hex) -> bool`、`CountRunes(hex) -> int64`（非法返回 -1）
- `FromCodepoints(cps) -> string`

## 依赖示例

```toml
[dependencies]
Utf8Codec = { git = "https://github.com/neko233-com/wang-utf8", branch = "main" }
```

## 测试

```bash
wang test tests/Utf8.test.wang
wang test --native tests/Utf8.test.wang
```

0.2 canonical `Utf8Codec` uses stock Utf8, removes redundant dependency. Hex windows max8MiB decoded input, full exact even ASCII hex validation, no malformed suffix laundering; DecodeFirst validates shape and only selected scalar. FromCodepointsChecked validates whole input (max262144 scalars), exact output or ErrorAt/no partial; convenience empty sentinel ambiguous, checked API preferred. CountRunes counts Unicode scalars, not graphemes. Use stock byte-oriented Utf8 for repeated reads/streaming. Mac primary1975465 stock0 strict3/3, no native claim.
