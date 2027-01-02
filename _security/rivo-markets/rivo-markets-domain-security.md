---
api_specs:
- filename: rivo-markets-backtest-api-openapi.yml
  format: yaml
  label: RivoMarkets Backtest API
  slug: rivo-markets-backtest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-backtest-api-openapi.yml
- filename: rivo-markets-create-bot-api-openapi.yml
  format: yaml
  label: RivoMarkets Create Bot API
  slug: rivo-markets-create-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-create-bot-api-openapi.yml
- filename: rivo-markets-delete-bot-api-openapi.yml
  format: yaml
  label: RivoMarkets Delete Bot API
  slug: rivo-markets-delete-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-delete-bot-api-openapi.yml
- filename: rivo-markets-download-bot-trades-api-openapi.yml
  format: yaml
  label: RivoMarkets Download Bot Trades API
  slug: rivo-markets-download-bot-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-download-bot-trades-api-openapi.yml
- filename: rivo-markets-get-bot-api-openapi.yml
  format: yaml
  label: RivoMarkets Get Bot API
  slug: rivo-markets-get-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-get-bot-api-openapi.yml
- filename: rivo-markets-get-market-api-openapi.yml
  format: yaml
  label: RivoMarkets Get Market API
  slug: rivo-markets-get-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-get-market-api-openapi.yml
- filename: rivo-markets-get-paper-account-api-openapi.yml
  format: yaml
  label: RivoMarkets Get Paper Account API
  slug: rivo-markets-get-paper-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-get-paper-account-api-openapi.yml
- filename: rivo-markets-get-trader-api-openapi.yml
  format: yaml
  label: RivoMarkets Get Trader API
  slug: rivo-markets-get-trader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-get-trader-api-openapi.yml
- filename: rivo-markets-list-bots-api-openapi.yml
  format: yaml
  label: RivoMarkets List Bots API
  slug: rivo-markets-list-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-bots-api-openapi.yml
- filename: rivo-markets-list-markets-api-openapi.yml
  format: yaml
  label: RivoMarkets List Markets API
  slug: rivo-markets-list-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-markets-api-openapi.yml
- filename: rivo-markets-list-moves-api-openapi.yml
  format: yaml
  label: RivoMarkets List Moves API
  slug: rivo-markets-list-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-moves-api-openapi.yml
- filename: rivo-markets-list-positions-api-openapi.yml
  format: yaml
  label: RivoMarkets List Positions API
  slug: rivo-markets-list-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-positions-api-openapi.yml
- filename: rivo-markets-list-traders-api-openapi.yml
  format: yaml
  label: RivoMarkets List Traders API
  slug: rivo-markets-list-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-traders-api-openapi.yml
- filename: rivo-markets-list-trades-api-openapi.yml
  format: yaml
  label: RivoMarkets List Trades API
  slug: rivo-markets-list-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-list-trades-api-openapi.yml
- filename: rivo-markets-place-paper-order-api-openapi.yml
  format: yaml
  label: RivoMarkets Place Paper Order API
  slug: rivo-markets-place-paper-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-place-paper-order-api-openapi.yml
- filename: rivo-markets-preview-api-openapi.yml
  format: yaml
  label: RivoMarkets Preview API
  slug: rivo-markets-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-preview-api-openapi.yml
- filename: rivo-markets-stream-api-openapi.yml
  format: yaml
  label: RivoMarkets Stream API
  slug: rivo-markets-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-stream-api-openapi.yml
- filename: rivo-markets-update-bot-api-openapi.yml
  format: yaml
  label: RivoMarkets Update Bot API
  slug: rivo-markets-update-bot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rivo-markets/openapi/rivo-markets-update-bot-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rivo.markets
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 18 23:59:59 2027 GMT
  host: rivo.markets
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 23 20:11:10 2027 GMT
  host: api.rivo.markets
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RivoMarkets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RivoMarkets, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RivoMarkets
provider_slug: rivo-markets
slug: rivo-markets-domain-security
source_filename: rivo-markets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rivo.markets\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.rivo.markets\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:11:10 2027 GMT\n  hsts: null\ndomains:\n- domain: rivo.markets\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rivo-markets/security/rivo-markets-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Prediction Markets
- Trading Terminal
- Copy Trading
- Bots
- Backtesting
- Market Data
---
