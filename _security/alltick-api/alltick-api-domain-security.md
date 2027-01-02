---
api_specs:
- filename: alltick-api-quote-b-api-api-openapi.yml
  format: yaml
  label: AllTick API Quote B API
  slug: alltick-api-quote-b-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alltick-api/openapi/alltick-api-quote-b-api-api-openapi.yml
- filename: alltick-api-quote-stock-b-api-api-openapi.yml
  format: yaml
  label: AllTick API Quote Stock B API
  slug: alltick-api-quote-stock-b-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alltick-api/openapi/alltick-api-quote-stock-b-api-api-openapi.yml
- filename: alltick-api-suspension-api-openapi.yml
  format: yaml
  label: AllTick API Suspension API
  slug: alltick-api-suspension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alltick-api/openapi/alltick-api-suspension-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: alltick.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 05:05:57 2027 GMT
  host: www.alltick.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 05:05:57 2027 GMT
  host: en.apis.alltick.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 11:23:25 2027 GMT
  host: quote.alltick.co
  hsts: null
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
name: AllTick API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AllTick API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: AllTick API
provider_slug: alltick-api
slug: alltick-api-domain-security
source_filename: alltick-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.alltick.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:05:57 2027 GMT\n  hsts: false\n- host: en.apis.alltick.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:05:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: quote.alltick.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:23:25 2027 GMT\n  hsts: null\ndomains:\n- domain: alltick.co\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/alltick-api/security/alltick-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Financial market data
- Real-Time Data
- Stock Market Data
- Forex Data
- Cryptocurrency Data
- Commodities Data
- Tick Data
- WebSocket streaming
- Fintech
- Quantitative Trading
- Market Data API
- Trading Halts
---
