# Full API Inventory (extracted from VuePress route bundle)

**Source**: `https://apidoc.cneptp.com/zz/assets/js/app.651baf6c.js`
**Total documented pages**: 535

## Top-level modules
| Path | Pages | Description |
|---|---:|---|
| `/guide` | 2 | Integration guide |
| `/common` | 3 | accessToken / error codes / label codes |
| `/price-track` | 28 | Price reference (bp 17 + **mall 11**) |
| `/enterprise` | 103 | Construction-industry-focused enterprise data |
| `/zzapi` | 390 | Chinese enterprise full + risk + cert + usercenter |
| `/pushapi` | 7 | Webhook push specs |

## Largest sub-modules
| Sub-module | Pages | Notes |
|---|---:|---|
| `/zzapi/enterprise/enterprise-intellectual-property-right/` | 95 | Trademarks, patents, copyrights, software copyrights, ISP, CCC, certifications |
| `/enterprise/performance/` | 49 | Construction project performance records |
| `/zzapi/enterprise/enterprise-baseinfo/` | 46 | Business registration info |
| `/zzapi/enterprise/rpnp/` | 44 | "all/extant/history" tri-state of legal-risk entities |
| `/zzapi/enterprise/enterprise-business-risk/` | 39 | Operational risk (abnormal / sanctions / etc.) |
| `/zzapi/enterprise-risk/` | 35 | Standalone risk module (18 was incomplete; actually 35) |
| `/zzapi/enterprise/enterprise-business-info/` | 29 | Operational info (bidding / inspections / hiring) |
| `/zzapi/enterprise-plus/` | 26 | **Likely paid tier** — bidding full picture, industry clusters |
| `/zzapi/enterprise/enterprise-judicial-risk/` | 25 | Judicial risk (executed persons / cases) |

## Key observations
- **rpnp/** = three views (all/extant/history) of the same legal-risk entities — many endpoints come in triples
- **enterprise-plus/** appears to be a premium tier with deep bidding & industry-cluster analytics
- **mall/** sub-module under price-track is for SKU-pool style products (likely where UPC/brand pricing comes from)
- **pushapi/** defines 7 webhook endpoints — risk push, certification push, user lifecycle push — with separate `sign` doc for verification
- Full route list at `docs/00-route-inventory.txt`
