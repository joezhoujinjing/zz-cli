# zz-cli

CLI for the [全国企业采购交易寻源询价系统 OpenAPI](https://apidoc.cneptp.com/zz/guide/guide.html).

## Status
Pre-development. Exploring API surface area before committing to a language / architecture.

## API Test Environment
- Base URL: `https://dev-zapi.cneptp.com`
- Auth: `POST /openapi/token` with `{appKey, appSecret}` → `accessToken` (TTL 7200s, max 2 concurrent)
- Pass `accessToken` as a request header on every subsequent call

## Module Inventory (under exploration in `docs/`)
- `docs/01-price-track.md` — 商品寻源询价 (price reference + suppliers)
- `docs/02-supplier-risk.md` — 供应商风险查询 (18+ blacklists)
- `docs/03-chinese-enterprise.md` — 中资企业信息查询 (工商/司法/经营/IP/舆情/关系)
- `docs/04-misc-modules.md` — 建筑类 / 供应商信用认证 / 企业监控

## Confirmed Findings (initial exploration, manual)
- ✅ Cement reference price live: P.O 32.5R = ¥329/吨 (national, week of 2026-06-08)
- ✅ Diesel price spike: ¥6045 (2026-03-01) → ¥8640 (2026-04-05), +43% in 4 weeks
- ❌ Platform does NOT carry: precious metals, GPU/AI accelerator pricing, financial instruments
- ⚠️ Supplier list = candidate sellers (经营范围匹配), NOT price data contributors
- ⚠️ API does not disclose data provenance
