---
api_specs:
- filename: taapi-io-cycle-api-openapi.yml
  format: yaml
  label: TAAPI.IO Cycle API
  slug: taapi-io-cycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-cycle-api-openapi.yml
- filename: taapi-io-divergence-api-openapi.yml
  format: yaml
  label: TAAPI.IO Divergence API
  slug: taapi-io-divergence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-divergence-api-openapi.yml
- filename: taapi-io-indicator-calls-api-openapi.yml
  format: yaml
  label: TAAPI.IO Indicator Calls API
  slug: taapi-io-indicator-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-indicator-calls-api-openapi.yml
- filename: taapi-io-manual-candles-api-openapi.yml
  format: yaml
  label: TAAPI.IO Manual Candles API
  slug: taapi-io-manual-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-manual-candles-api-openapi.yml
- filename: taapi-io-market-data-api-openapi.yml
  format: yaml
  label: TAAPI.IO Market Data API
  slug: taapi-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-market-data-api-openapi.yml
- filename: taapi-io-market-structure-api-openapi.yml
  format: yaml
  label: TAAPI.IO Market Structure API
  slug: taapi-io-market-structure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-market-structure-api-openapi.yml
- filename: taapi-io-math-api-openapi.yml
  format: yaml
  label: TAAPI.IO Math API
  slug: taapi-io-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-math-api-openapi.yml
- filename: taapi-io-momentum-api-openapi.yml
  format: yaml
  label: TAAPI.IO Momentum API
  slug: taapi-io-momentum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-momentum-api-openapi.yml
- filename: taapi-io-pattern-recognition-advanced-api-openapi.yml
  format: yaml
  label: TAAPI.IO Pattern Recognition - Advanced API
  slug: taapi-io-pattern-recognition-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-pattern-recognition-advanced-api-openapi.yml
- filename: taapi-io-pattern-recognition-simple-api-openapi.yml
  format: yaml
  label: TAAPI.IO Pattern Recognition - Simple API
  slug: taapi-io-pattern-recognition-simple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-pattern-recognition-simple-api-openapi.yml
- filename: taapi-io-reference-data-api-openapi.yml
  format: yaml
  label: TAAPI.IO Reference Data API
  slug: taapi-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-reference-data-api-openapi.yml
- filename: taapi-io-statistics-api-openapi.yml
  format: yaml
  label: TAAPI.IO Statistics API
  slug: taapi-io-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-statistics-api-openapi.yml
- filename: taapi-io-trend-api-openapi.yml
  format: yaml
  label: TAAPI.IO Trend API
  slug: taapi-io-trend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-trend-api-openapi.yml
- filename: taapi-io-volatility-api-openapi.yml
  format: yaml
  label: TAAPI.IO Volatility API
  slug: taapi-io-volatility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-volatility-api-openapi.yml
- filename: taapi-io-volume-api-openapi.yml
  format: yaml
  label: TAAPI.IO Volume API
  slug: taapi-io-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taapi-io/openapi/taapi-io-volume-api-openapi.yml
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
  domain: taapi.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 11:48:09 2027 GMT
  host: taapi.io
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
- cert_expires: Feb 27 03:21:50 2027 GMT
  host: v2.taapi.io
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
name: TAAPI.IO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TAAPI.IO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: TAAPI.IO
provider_slug: taapi-io
slug: taapi-io-domain-security
source_filename: taapi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: taapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:48:09 2027 GMT\n  hsts: false\n- host: v2.taapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:21:50 2027 GMT\n  hsts: null\ndomains:\n- domain: taapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/taapi-io/security/taapi-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Finance
- Cryptocurrency
- Technical Analysis
---
