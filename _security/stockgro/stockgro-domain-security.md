---
api_specs:
- filename: stockgro-health-api-openapi.yml
  format: yaml
  label: StockGro Health API
  slug: stockgro-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockgro/openapi/stockgro-health-api-openapi.yml
- filename: stockgro-process-api-openapi.yml
  format: yaml
  label: StockGro Process API
  slug: stockgro-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockgro/openapi/stockgro-process-api-openapi.yml
- filename: stockgro-tradeview-intraday-model-api-api-openapi.yml
  format: yaml
  label: StockGro TradeView Intraday Model API
  slug: stockgro-tradeview-intraday-model-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockgro/openapi/stockgro-tradeview-intraday-model-api-api-openapi.yml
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
  domain: stockgro.club
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 20:09:27 2027 GMT
  host: www.stockgro.club
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 31 20:09:27 2027 GMT
  host: api.stockgro.club
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StockGro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StockGro, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StockGro
provider_slug: stockgro
slug: stockgro-domain-security
source_filename: stockgro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stockgro.club\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:09:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.stockgro.club\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:09:27 2027 GMT\n  hsts: null\ndomains:\n- domain: stockgro.club\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stockgro/security/stockgro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Stock Market
- Investing
- Market Data
- Financial Education
- Fintech
- India
- Advisory
- Social Investing
---
