---
api_specs:
- filename: metastreams-discovery-api-openapi.yml
  format: yaml
  label: Metastreams Discovery API
  slug: metastreams-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-discovery-api-openapi.yml
- filename: metastreams-ohlcv-api-openapi.yml
  format: yaml
  label: Metastreams Ohlcv API
  slug: metastreams-ohlcv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-ohlcv-api-openapi.yml
- filename: metastreams-prices-api-openapi.yml
  format: yaml
  label: Metastreams Prices API
  slug: metastreams-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-prices-api-openapi.yml
- filename: metastreams-search-api-openapi.yml
  format: yaml
  label: Metastreams Search API
  slug: metastreams-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-search-api-openapi.yml
- filename: metastreams-sessiontokens-api-openapi.yml
  format: yaml
  label: Metastreams Session Tokens API
  slug: metastreams-sessiontokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-sessiontokens-api-openapi.yml
- filename: metastreams-stream-api-openapi.yml
  format: yaml
  label: Metastreams Stream API
  slug: metastreams-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-stream-api-openapi.yml
- filename: metastreams-tokens-api-openapi.yml
  format: yaml
  label: Metastreams Tokens API
  slug: metastreams-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-tokens-api-openapi.yml
- filename: metastreams-trades-api-openapi.yml
  format: yaml
  label: Metastreams Trades API
  slug: metastreams-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-trades-api-openapi.yml
- filename: metastreams-trending-api-openapi.yml
  format: yaml
  label: Metastreams Trending API
  slug: metastreams-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-trending-api-openapi.yml
- filename: metastreams-wallets-api-openapi.yml
  format: yaml
  label: Metastreams Wallets API
  slug: metastreams-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metastreams/openapi/metastreams-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: metastreams.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 04:18:01 2027 GMT
  host: metastreams.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 17:48:38 2027 GMT
  host: docs.metastreams.io
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 24 14:46:57 2027 GMT
  host: api.metastreams.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Metastreams Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metastreams, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Metastreams
provider_slug: metastreams
slug: metastreams-domain-security
source_filename: metastreams-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: metastreams.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 04:18:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.metastreams.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 17:48:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.metastreams.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:46:57 2027 GMT\n  hsts: null\ndomains:\n- domain: metastreams.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metastreams/security/metastreams-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Real-Time Data
- Market Data
---
