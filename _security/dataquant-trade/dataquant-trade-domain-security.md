---
api_specs:
- filename: dataquant-trade-candles-api-openapi.yml
  format: yaml
  label: DataQuant Candles API
  slug: dataquant-trade-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-candles-api-openapi.yml
- filename: dataquant-trade-instruments-api-openapi.yml
  format: yaml
  label: DataQuant Instruments API
  slug: dataquant-trade-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-instruments-api-openapi.yml
- filename: dataquant-trade-macro-api-openapi.yml
  format: yaml
  label: DataQuant Macro API
  slug: dataquant-trade-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-macro-api-openapi.yml
- filename: dataquant-trade-quota-api-openapi.yml
  format: yaml
  label: DataQuant Quota API
  slug: dataquant-trade-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-quota-api-openapi.yml
- filename: dataquant-trade-screening-api-openapi.yml
  format: yaml
  label: DataQuant Screening API
  slug: dataquant-trade-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-screening-api-openapi.yml
- filename: dataquant-trade-snapshots-api-openapi.yml
  format: yaml
  label: DataQuant Snapshots API
  slug: dataquant-trade-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataquant-trade/openapi/dataquant-trade-snapshots-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dataquant.trade
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 04:55:48 2027 GMT
  host: app.dataquant.trade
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
- cert_expires: Jan 30 04:53:21 2027 GMT
  host: api.dataquant.trade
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DataQuant Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataQuant, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DataQuant
provider_slug: dataquant-trade
slug: dataquant-trade-domain-security
source_filename: dataquant-trade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: app.dataquant.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 04:55:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.dataquant.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:53:21 2027 GMT\n  hsts: null\ndomains:\n- domain: dataquant.trade\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dataquant-trade/security/dataquant-trade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Data
- Market Data
- Quantitative Research
---
