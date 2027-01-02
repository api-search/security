---
api_specs:
- filename: twelvedata-asyncapi.yml
  format: yaml
  label: Twelve Data WebSocket Streaming API
  slug: twelvedata-websocket-streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/twelvedata/asyncapi/twelvedata-asyncapi.yml
- filename: twelvedata-core-data-api-openapi.yml
  format: yaml
  label: Twelve Data Core Data API
  slug: twelvedata-core-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-core-data-api-openapi.yml
- filename: twelvedata-fundamentals-api-openapi.yml
  format: yaml
  label: Twelve Data Fundamentals API
  slug: twelvedata-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-fundamentals-api-openapi.yml
- filename: twelvedata-reference-data-api-openapi.yml
  format: yaml
  label: Twelve Data Reference Data API
  slug: twelvedata-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-reference-data-api-openapi.yml
- filename: twelvedata-technical-indicators-api-openapi.yml
  format: yaml
  label: Twelve Data Technical Indicators API
  slug: twelvedata-technical-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-technical-indicators-api-openapi.yml
- filename: twelvedata-time-series-api-openapi.yml
  format: yaml
  label: Twelve Data Time Series API
  slug: twelvedata-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-time-series-api-openapi.yml
- filename: twelvedata-advanced-api-openapi.yml
  format: yaml
  label: Twelve Data Advanced API
  slug: twelvedata-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-advanced-api-openapi.yml
- filename: twelvedata-analysis-api-openapi.yml
  format: yaml
  label: Twelve Data Analysis API
  slug: twelvedata-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-analysis-api-openapi.yml
- filename: twelvedata-currencies-api-openapi.yml
  format: yaml
  label: Twelve Data Currencies API
  slug: twelvedata-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-currencies-api-openapi.yml
- filename: twelvedata-market-data-api-openapi.yml
  format: yaml
  label: Twelve Data Market Data API
  slug: twelvedata-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-market-data-api-openapi.yml
- filename: twelvedata-money-market-funds-api-openapi.yml
  format: yaml
  label: Twelve Data Money Market Funds API
  slug: twelvedata-money-market-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-money-market-funds-api-openapi.yml
- filename: twelvedata-mutual-funds-api-openapi.yml
  format: yaml
  label: Twelve Data Mutual Funds API
  slug: twelvedata-mutual-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-mutual-funds-api-openapi.yml
- filename: twelvedata-regulatory-api-openapi.yml
  format: yaml
  label: Twelve Data Regulatory API
  slug: twelvedata-regulatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-regulatory-api-openapi.yml
- filename: twelvedata-technical-indicator-api-openapi.yml
  format: yaml
  label: Twelve Data Technical Indicator API
  slug: twelvedata-technical-indicator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-technical-indicator-api-openapi.yml
- filename: twelvedata-etfs-api-openapi.yml
  format: yaml
  label: Twelve Data Etfs API
  slug: twelvedata-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-etfs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: twelvedata.com
    published: true
  dnssec: false
  dnssec_validated: false
  domain: twelvedata.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb  3 07:20:48 2027 GMT
  host: twelvedata.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 07:20:48 2027 GMT
  host: ws.twelvedata.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 07:20:48 2027 GMT
  host: api.twelvedata.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Twelve Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Twelve Data, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Twelve Data
provider_slug: twelvedata
slug: twelvedata-domain-security
source_filename: twelvedata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: twelvedata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:20:48 2027 GMT\n  hsts: false\n- host: ws.twelvedata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:20:48 2027 GMT\n  hsts: null\n- host: api.twelvedata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:20:48 2027 GMT\n  hsts: null\ndomains:\n- domain: twelvedata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - anthropic\n  - apple\n  - google\n  -\
  \ microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: twelvedata.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/twelvedata/security/twelvedata-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Market Data
- Financial Data
- Stocks
- Foreign Exchange
- Cryptocurrency
- Real-Time Data
- Technical Indicators
- Fundamentals
- Real-Time
---
