---
api_specs:
- filename: delta-exchange-assets-api-openapi.yml
  format: yaml
  label: Delta Exchange Assets API
  slug: delta-exchange-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-assets-api-openapi.yml
- filename: delta-exchange-heartbeat-management-api-openapi.yml
  format: yaml
  label: Delta Exchange Heartbeat Management API
  slug: delta-exchange-heartbeat-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-heartbeat-management-api-openapi.yml
- filename: delta-exchange-orderbook-api-openapi.yml
  format: yaml
  label: Delta Exchange Orderbook API
  slug: delta-exchange-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-orderbook-api-openapi.yml
- filename: delta-exchange-orders-api-openapi.yml
  format: yaml
  label: Delta Exchange Orders API
  slug: delta-exchange-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-orders-api-openapi.yml
- filename: delta-exchange-positions-api-openapi.yml
  format: yaml
  label: Delta Exchange Positions API
  slug: delta-exchange-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-positions-api-openapi.yml
- filename: delta-exchange-products-api-openapi.yml
  format: yaml
  label: Delta Exchange Products API
  slug: delta-exchange-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-products-api-openapi.yml
- filename: delta-exchange-wallet-api-openapi.yml
  format: yaml
  label: Delta Exchange Wallet API
  slug: delta-exchange-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-wallet-api-openapi.yml
- filename: delta-exchange-ohlc-candles-api-openapi.yml
  format: yaml
  label: Delta Exchange OHLC Candles API
  slug: delta-exchange-ohlc-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-ohlc-candles-api-openapi.yml
- filename: delta-exchange-trade-history-api-openapi.yml
  format: yaml
  label: Delta Exchange Trade History API
  slug: delta-exchange-trade-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delta-exchange/openapi/delta-exchange-trade-history-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: delta.exchange
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Mar  8 10:47:56 2027 GMT
  host: www.delta.exchange
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 31 14:01:34 2027 GMT
  host: mcp.delta.exchange
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun  2 05:47:23 2027 GMT
  host: api.india.delta.exchange
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Delta Exchange Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Delta Exchange, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Delta Exchange
provider_slug: delta-exchange
slug: delta-exchange-domain-security
source_filename: delta-exchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.delta.exchange\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 10:47:56 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: mcp.delta.exchange\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 31 14:01:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.india.delta.exchange\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 05:47:23 2027 GMT\n  hsts: null\ndomains:\n- domain: delta.exchange\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n\
  \  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/delta-exchange/security/delta-exchange-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Crypto Exchanges
- Derivatives
- Trading
- Options
- Futures
- Market Data
---
