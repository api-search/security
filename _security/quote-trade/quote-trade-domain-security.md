---
api_specs:
- filename: quote-trade-authenticated-trading-api-openapi.yml
  format: yaml
  label: Quote.Trade Authenticated Trading API
  slug: quote-trade-authenticated-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quote-trade/openapi/quote-trade-authenticated-trading-api-openapi.yml
- filename: quote-trade-public-market-data-api-openapi.yml
  format: yaml
  label: Quote.Trade Public Market Data API
  slug: quote-trade-public-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quote-trade/openapi/quote-trade-public-market-data-api-openapi.yml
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
  domain: quote.trade
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 21:43:20 2027 GMT
  host: quote.trade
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
- cert_expires: Feb  8 21:43:20 2027 GMT
  host: doc.quote.trade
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
- cert_expires: Feb  8 21:43:20 2027 GMT
  host: app.quote.trade
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Quote.Trade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quote.Trade, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Quote.Trade
provider_slug: quote-trade
slug: quote-trade-domain-security
source_filename: quote-trade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quote.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:43:20 2027 GMT\n  hsts: false\n- host: doc.quote.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:43:20 2027 GMT\n  hsts: false\n- host: app.quote.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:43:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quote.trade\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quote-trade/security/quote-trade-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cryptocurrency
- Trading
- Dark pool
- Artificial Intelligence
- DeFi
---
