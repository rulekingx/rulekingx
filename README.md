# Hi, I'm rulekingx

Maintaining clean, modular routing rulesets, zero-dependency config validators, and browser-only config generators for **Mihomo (Clash Meta)**, **sing-box 1.14+**, **v2rayN 7.x**, and **iOS / tvOS** network clients.

## Open-Source Rule & Template Repositories

| Repository | Focus | Includes |
| :--- | :--- | :--- |
| [`rulekingx/mihomo-ai-rules`](https://github.com/rulekingx/mihomo-ai-rules) | Mihomo / Clash Meta (FlClash, Clash Verge Rev, Clash Party, Bettbox) | Modular `rule-providers`, JS/YAML overrides, DoH + FakeIP templates |
| [`rulekingx/singbox-ruleset-templates`](https://github.com/rulekingx/singbox-ruleset-templates) | sing-box v1.12–v1.14+ & v2rayN v7.25+ | Native binary `.srs` `rule_set` JSON templates & `validate-config.mjs` schema checker |
| [`rulekingx/ios-proxy-rules`](https://github.com/rulekingx/ios-proxy-rules) | iOS / iPadOS / Apple TV (Shadowrocket, Loon, Clash iOS, Clash Mi) | Lazy `.conf`, Loon `.list`/`.plugin`, tvOS 4K override & `check-rules.mjs` linter |

## Client-Side Browser Config Studios

Pure static browser tools (no subscription upload, all generation runs locally):

- [Mihomo Config Studio](https://mihomo-config-studio.pages.dev/) — Visual YAML & AI/Dev split-routing builder
- [sing-box Rule-Set Studio](https://singbox-ruleset-studio.pages.dev/) — Native `.srs` JSON & TUN/FakeIP builder
- [Shadowrocket & Loon Rules Studio](https://shadowrocket-rules-studio.pages.dev/) — iOS `.conf` & lightweight AdBlock builder

## Validation & Engineering Principles

- **Zero external dependencies**: All schema and syntax checks (`validate-config.mjs`, `check-rules.mjs`) run on stock Node.js 18+.
- **Up-to-date core syntax**: Templates target current stable releases (`sing-box v1.14.11`, `FlClash v0.9.7`, `v2rayN v7.25.6`, `Bettbox v1.20.6`, `Clash Mi v1.0.35`) without deprecated `geoip`/`geosite` or legacy `dns-out` fields.
