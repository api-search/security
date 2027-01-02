---
api_specs:
- filename: btc-war-live-market-data-api-market-data-api-openapi.yml
  format: yaml
  label: BTC War Live Market Data API Market data API
  slug: btc-war-live-market-data-api-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btc-war-live-market-data-api/openapi/btc-war-live-market-data-api-market-data-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: btcwar.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  3 21:23:31 2027 GMT
  host: www.btcwar.net
  hsts: false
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
- cert_expires: Feb  3 21:23:31 2027 GMT
  host: btcwar.net
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BTC War Live Market Data API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BTC War Live Market Data API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: BTC War Live Market Data API
provider_slug: btc-war-live-market-data-api
slug: btc-war-live-market-data-api-domain-security
source_filename: btc-war-live-market-data-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.btcwar.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 21:23:31 2027 GMT\n  hsts: false\n- host: btcwar.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 21:23:31 2027 GMT\n  hsts: false\ndomains:\n- domain: btcwar.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/btc-war-live-market-data-api/security/btc-war-live-market-data-api-domain-security.yml
summary_line: TLSv1.3
tags:
- Finance
- Cryptocurrency
- Market Data
- Bitcoin
- Crypto Price
- Binance Spot
- Orderflow
- Market Depth
- JSON-LD
- Schema.org
- OpenAPI
- MCP
- Read Only
- No Authentication
- Agent-Native
- Arazzo
- JSON Schema
- Agent Skills
---
