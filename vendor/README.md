# vendor/ — 第三方产物

## `immich-openapi-v4.0.0.json`

Immich 官方 OpenAPI 规范，用于 `make generate` 生成客户端（`app/clients/_immich_gen/`，
gitignored）。**不要手改此文件**；升级版本时整份替换并同步更新本 README 与 `Makefile` 里的 `SPEC`。

| 项 | 值 |
|----|----|
| 来源 | <https://raw.githubusercontent.com/immich-app/immich/v4.0.0/open-api/immich-openapi-specs.json> |
| Immich 版本 | v4.0.0（`info.version` = `4.0.0`） |
| 抓取日期 | 2026-12-24 |
| 文件大小 | 1049249 bytes |
| sha256 | `66642ce25d2f16dfb57127c9faa3ee125404dbff088ea15d496933591e22aab6` |
| 规模 | 211 paths / 475 schemas |

校验：

```bash
sha256sum vendor/immich-openapi-v4.0.0.json
# 66642ce25d2f16dfb57127c9faa3ee125404dbff088ea15d496933591e22aab6
```
