---
api_specs:
- filename: legendtrade-ws-asyncapi.yml
  format: yaml
  label: Legend WebSocket API
  slug: websocket
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/legendtrade/asyncapi/legendtrade-ws-asyncapi.yml
- filename: legendtrade-health-api-openapi.yml
  format: yaml
  label: LegendTrade Health API
  slug: legendtrade-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legendtrade/openapi/legendtrade-health-api-openapi.yml
- filename: legendtrade-info-api-openapi.yml
  format: yaml
  label: LegendTrade Info API
  slug: legendtrade-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legendtrade/openapi/legendtrade-info-api-openapi.yml
- filename: legendtrade-market-data-api-openapi.yml
  format: yaml
  label: LegendTrade Market Data API
  slug: legendtrade-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legendtrade/openapi/legendtrade-market-data-api-openapi.yml
- filename: legendtrade-wallets-api-openapi.yml
  format: yaml
  label: LegendTrade Wallets API
  slug: legendtrade-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/legendtrade/openapi/legendtrade-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: legend.trade
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Feb 27 09:07:44 2027 GMT
  host: www.legend.trade
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Dec 27 00:03:30 2026 GMT
  host: docs.legend.trade
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: api.legend.trade
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LegendTrade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LegendTrade, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LegendTrade
provider_slug: legendtrade
slug: legendtrade-domain-security
source_filename: legendtrade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.legend.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:07:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.legend.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 00:03:30 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.legend.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: legend.trade\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/legendtrade/security/legendtrade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- DeFi
- Trading
- Cryptocurrency
- Perpetual Futures
- Social Trading
- Copy Trading
- Market Data
- Hyperliquid
- WebSocket
- Real-Time
---
